# Design Document — Parlamentarismo às Avessas & Poder Moderador (`pdx_106198`)

Este documento consolida o desenho completo da reconstrução do sistema político imperial brasileiro para o mod `pdx_106198` (Victoria 3 v1.15.3), unindo:

1. **Journal Entry de duas barras** inspirada em `je_the_two_spains` (Conservadores × Liberais + Tensão Política).
2. **`law_poder_moderador`** com a mecânica de **Presidente do Conselho de Ministros** (inspirada no sistema de *Favoritos* de autocracias, mas sem depender de DLC `ip5_content`).
3. **Emendas Eleitorais** (`amendment_eleicoes_indiretas` e `amendment_lei_saraiva`) integradas ao motor de eleições (`on_election_campaign_start` + `call_election`).
4. **Impacto cruzado** com o retrabalho já existente da escravidão (`je_matter_of_slavery`).
5. **Transição limpa para o jogo base** caso a monarquia caia (sem recriar toda a política republicana).

---

## 1. Base Histórica e Historiográfica

- **Parlamentarismo às avessas** (*sorites* de Nabuco de Araújo): o Imperador escolhe o Presidente do Conselho → o gabinete dissolve a Câmara e conduz novas eleições usando a máquina estatal → a eleição fabrica a maioria parlamentar.
- **Poder Moderador + Conselho de Estado (Constituição de 1824):** Art. 98 e 101, V (dissolução da Câmara, nomeação/demissão de ministros); Art. 137 e 142 (Conselho de Estado ouvido antes de exercer o Poder Moderador); Decreto nº 523 (1847), que criou o cargo de Presidente do Conselho de Ministros.
- **Revisão historiográfica** (ex.: estudos na SciELO sobre 1840–1889 e José Murilo de Carvalho): o Parlamento não era mero fantoche; gabinetes também caíam por conflitos reais com a Câmara, divisões internas nos partidos e desgaste com elites provinciais.
- **Sistema eleitoral:** voto indireto censitário em dois graus (1824–1881), marcado por coerção (*Eleições do Cacete*, 1840); **Lei Saraiva (1881)** instituiu voto direto e título de eleitor, mas proibiu o voto de analfabetos, deslocando o peso relativo para setores urbanos e alfabetizados.

---

## 2. Lei e Mecânica do Presidente do Conselho

### 2.1 `law_poder_moderador`
Já existente em `common/laws/brz_slavery_laws.txt` (variante de `law_monarchy`). Mantém seus modificadores atuais e ganha **integração direta** com a interação do Presidente do Conselho:

```pdx
modifier = {
    country_legitimacy_headofstate_add = 20
    country_legitimacy_ideological_incoherence_mult = 0.1
    country_aristocrats_pol_str_mult = 0.25
    country_authority_add = 200
    country_law_enactment_speed_mult = 0.15
    state_decree_cost_mult = -0.20
}
```

> **Nota de limpeza:** no `on_deactivate` (caso a lei seja trocada por república ou outra forma de governo), revogar o Presidente do Conselho, limpar variáveis/modificadores do Parlamento e devolver o fluxo eleitoral ao vanilla (ver Seção 6).

### 2.2 Interação de Personagem: `appoint_presidente_conselho`
Baseada em `game/common/character_interactions/02_favorite_interactions.txt` (`appoint_favorite`), mas implementada como interação própria para **não depender do DLC `ip5_content`** e não ficar presa às leis de `can_have_favorites` (`autocracy`, `oligarchy`, `landed_voting`, `technocracy`).

- **Bloqueio de duplicidade:** ocultar `appoint_favorite` (se ativo) quando `c:BRZ ?= this` e `has_law = law_type:law_poder_moderador`.
- **Requisitos (`potential` / `actor_capacity`):**
  - País possui `law_type:law_poder_moderador`.
  - Personagem não é governante (`is_ruler_of_own_country = no`), não é herdeiro (`is_heir_of_own_country = no`) e ainda não é o Presidente do Conselho atual.
  - Pertence **apenas** a `ig_intelligentsia` (ala **Liberal**) ou `ig_landowners` (ala **Conservadora**).
  - *Cooldown* da interação: **180 dias** (evita spam, igual a `appoint_favorite`).

- **Rastreamento de lado político e alternância:**
  - `var:brz_pm_side` guarda o lado do gabinete atual: `1` = Conservador (`ig_landowners`), `2` = Liberal (`ig_intelligentsia`).
  - `var:brz_pm_consecutive_same` conta quantas nomeações seguidas ocorreram do **mesmo lado** (`0` inicial).
  - `var:brz_pm_appointed_date` registra a data/meses no cargo (opcional, para eventos de desgaste por gabinete longo).

- **Efeitos numéricos ao nomear:**

| Situação | Tensão (`parlamento_tensao_bar`) | Barra Parlamentar (`parlamento_bar`) | Aprovação / Radicais dos IGs |
| :--- | :--- | :--- | :--- |
| **Primeira nomeação** | `0` | `+3` (Liberal) ou `-3` (Conservador) | IG nomeado: `+1` aprovação (decaying, 2 anos) |
| **Alternância** (Conservador ↔ Liberal) | **`-12`** | `+5` (Liberal) ou `-5` (Conservador) | IG nomeado: `+2` aprovação (decaying, 2 anos); IG substituído: `-1` aprovação (decaying, 1 ano); zera `brz_pm_consecutive_same` |
| **2º consecutivo do mesmo lado** (`count = 1`) | **`+10`** | `+4` / `-4` | IG oposto: `-3` aprovação (decaying, 3 anos) e `+5%` radicais |
| **3º+ consecutivo do mesmo lado** (`count >= 2`) | **`+15` + (`5 × excesso`)**, teto `+25` | `+4` / `-4` | IG oposto: `-5` aprovação (decaying, 4 anos) e `+10%` radicais; `+5%` suporte ao movimento republicano (se existir) |

- **Bônus/penalidades por ideologia e traços do Presidente do Conselho:**
  - *Escravidão (`brz_abolitionist_target_bias`):* como `brz_abolitionist_pressure_bar` usa **Target + Drift**, o efeito do PM atual deve ser **somado na nomeação e subtraído exatamente na revogação** (controlado por variável `var:brz_pm_abolition_bias_applied`), evitando vazamento permanente na troca de gabinete:
    - *Ideologias pró-abolição* (`abolitionist`, `humanitarian`, `humanitarian_royalist`, `radical`): **`+4`** em `brz_abolitionist_target_bias` e `+2` no target de `parlamento_bar`.
    - *Ideologias pró-escravidão/tradicionalistas* (`slaver`, `traditionalist`, `royalist`): **`-4`** em `brz_abolitionist_target_bias` e `-2` no target de `parlamento_bar`.
  - *Ideologia reformista/mercado* (`reformer`, `liberal_leader`, `market_liberal`): `+5%` velocidade de promulgação de leis, `+2` no target de `parlamento_bar`.
  - *Traços de habilidade:* modificador de país temporário acoplado ao cargo enquanto o personagem estiver ativo (ex.: `charismatic` → `+10` legitimidade / `-0.2` tensão mensal; `corrupt` → `+0.3` tensão mensal e `-5%` eficiência tributária; `persistent` / `imperious` → `+10%` autoridade).

---

## 3. Journal Entry: `parlamento_je` (Rework estilo "As Duas Espanhas")

Mantemos o ID `parlamento_je` em `common/journal_entries/parlamento_je.txt`, mas reestruturamos usando o mesmo padrão **Target + Drift (`× 0.08`)** já usado em `brz_slavery_bars.txt`.

### 3.1 Ativação e Invalidade
- **Visível (`is_shown_when_inactive`):** `c:BRZ ?= this` e `has_law_or_variant = law_type:law_monarchy`.
- **Ativação (`possible`):** `c:BRZ ?= this`, `has_law_or_variant = law_type:law_monarchy` e **`game_date >= 1840.7.23`** *(Maioridade / início do Segundo Reinado — é a primeira JE política a abrir depois da escravidão, garantindo que já esteja ativa antes da Tarifa Alves Branco de 1844)*.
- **Invalidade (`invalid`):** `NOT = { has_law = law_type:law_poder_moderador }` (ou seja, queda da monarquia / troca para outra forma de governo).

### 3.2 Barra 1 — `parlamento_bar` (Conservadores × Liberais)
- **Escala:** `0` a `100` (inicia em **`50`**).
  - `0–49`: maioria **Conservadora** (Saquaremas).
  - `50`: equilíbrio / impasse.
  - `51–100`: maioria **Liberal** (Luzias).
- **Fórmula mensal (Target + Drift, igual `brz_slavery_bars.txt`):**
  ```text
  mensal = (parlamento_target_value - valor_atual) × 0.08
  ```
- **Composição de `parlamento_target_value`** (base `50`, *clamp* entre `0` e `100`):
  - **Clout dos IGs no governo:**
    - Para cada IG liberal (`ig_intelligentsia`, `ig_industrialists`, `ig_trade_unions`, `ig_petty_bourgeoisie` se não reacionário): `+ (ig_clout × 30)` se no governo, `+ (ig_clout × 10)` se na oposição.
    - Para cada IG conservador (`ig_landowners`, `ig_devout`, `ig_armed_forces` se não radical): `- (ig_clout × 30)` se no governo, `- (ig_clout × 10)` se na oposição.
  - **Presidente do Conselho atual:** `+12` se Liberal (`brz_pm_side = 2`), `-12` se Conservador (`brz_pm_side = 1`).
  - **Emenda eleitoral ativa:**
    - `amendment_eleicoes_indiretas`: `-10` (viés estrutural conservador/rural).
    - `amendment_lei_saraiva`: **`+10`** (viés estrutural liberal/urbano).
  - **Leis estruturais:**
    - `law_slavery_banned`: `+10`; `law_slave_trade`: `-8`; `law_eusebio_queiros`: `-3`.
    - `law_sesmarias`: `-6`; `law_homesteading`: `+8`.
    - `law_hereditary_bureaucrats`: `-5`; `law_appointed_bureaucrats` / `law_elected_bureaucrats`: `+5`.
    - `law_state_religion`: `-4`; `law_total_separation`: `+6`.
    - `law_universal_suffrage`: `+8`; `law_census_voting`: `+4`.
  - **Agenda do Ministério (desfechos das outras JEs do mod):**
    - **Educação:** `brz_edu_bachareis_pleno_m` (`-6`), `brz_edu_bachareis_meio_m` (`-3`); `brz_edu_tecnico_pleno_m` (`+6`), `brz_edu_tecnico_meio_m` (`+3`).
    - **Economia:** `brz_eco_cairu_m` (`-8`), `amendment_abertura_cairuana` (`-4`); `brz_eco_maua_m` (`+8`), `amendment_tarifa_alves_branco` (`+4`).
    - **Religião:** `brz_rel_ultramontana_m` (`-10`); `brz_rel_secular_m` (`+8`); `brz_rel_social_m` (`+6`).
  - **Bônus/penalidades por faixa (substitui as 8 faixas antigas de `0–200`):**

| Faixa de `parlamento_bar` | Modificador aplicado | Intensidade |
| :--- | :--- | :--- |
| `0–20` | `parlamento_conservador` | `1.0` (ex.: `+10%` autoridade, `+15%` clout aristocratas, `-10%` velocidade de leis progressistas, `+5%` infra/ordem) |
| `21–39` | `parlamento_conservador` | `0.5` |
| `40–60` | *Nenhum* (Equilíbrio Parlamentar) | `0` (`+5` legitimidade do chefe de estado opcional) |
| `61–79` | `parlamento_liberal` | `0.5` |
| `80–100` | `parlamento_liberal` | `1.0` (ex.: `+10%` velocidade de promulgação, `+15%` clout urbanos/intelligentsia, `+5%` inovação/tecnologia, `-10%` autoridade) |

### 3.3 Barra 2 — `parlamento_tensao_bar` (Tensão Política / Desgaste do Poder Moderador)
- **Escala:** `0` a `100` (inicia em **`25`**).
- **Diretriz de balanceamento (evitar inflação de tensão):** como praticamente todas as outras JEs do mod injetam pontos em `parlamento_tensao_bar`, **nem toda disputa deve gerar tensão** — mudanças ideológicas/programáticas (ex.: reformas de Patrimonialismo, Alves Branco, Concordata) devem ter impacto **baixo ou moderado** na tensão e pesar mais em `parlamento_bar`. Além disso, a barra precisa de **válvulas reais de alívio** ligadas à prosperidade, estabilidade estatal e vitórias externas.
- **Mudança mensal base:**
  - *Alívios:*
    - **Decaimento natural:** **`-0.7/mês`** se legitimidade `>= 50` (e `-0.3/mês` adicional se `>= 75`).
    - **Com `amendment_lei_saraiva`:** **`-0.4/mês`**.
    - **Patrimonialismo concluído (`brz_estado_burocratico_m`):** **`-0.3/mês`** *(aparelho estatal impessoal absorve crises)*.
    - **Vitória militar recente (`recently_won_war`, nativa de `on_won_war` — 5 anos):** **`-0.3/mês`**.
    - **Prosperidade e SoL:** `average_sol >= 12` (**`-0.2/mês`**) ou `in_default = no` + receita positiva com baixo endividamento / crescimento contínuo do PIB (avaliado por variável trimestral/anual `brz_eco_prosperity_var`: **`-0.2/mês`**).
  - *Pressões:*
    - **Legitimidade baixa (`< 50`):** **`+0.5/mês`** (`< 25`: **`+1.0/mês`**).
    - **Descompasso entre Gabinete e Câmara:** se PM é Conservador e `parlamento_bar >= 65` (ou Liberal e `<= 35`): **`+0.8/mês`**.
    - **Mesmo lado no poder por muito tempo:** se `brz_pm_consecutive_same >= 2`, **`+0.4/mês`** (`+0.4` por nomeação extra).
    - **Patrimonialismo falhou (`brz_estado_capturado_m`):** **`+0.3/mês`**.
    - **Derrota militar recente (`recently_lost_war`, nativa de `on_lost_war` — 5 anos):** **`+0.4/mês`**.
    - **Insolvência / crise fiscal (`in_default = yes`):** **`+0.8/mês`** (e queda de aprovação dos IGs no governo).
- **Eventos de guerra (`on_won_war` / `on_lost_war`):**
  - Verificado em `game/common/on_actions/00_code_on_actions.txt`: o jogo base já expõe `on_won_war` (com `scope:benefitted_from_wargoal`) e `on_lost_war` (com `scope:victim_of_wargoal`), além de gravar automaticamente `recently_won_war` / `recently_lost_war` por 5 anos (`days = 1825`).
  - No `on_won_war`: alívio pontual **`-6`** em `parlamento_tensao_bar` (ou **`-15`** na Vitória Ideal da Bacia do Prata).
  - No `on_lost_war`: alta pontual **`+8`** em `parlamento_tensao_bar` (ou **`+12`/`+20`** na perda de território/humilhação da Bacia do Prata).
- **Modificador dinâmico escalonado** (espelho de `modifier_spain_political_tensions`):
  - Multiplicador = `(valor_atual - 25) / 2` → varia de **`-12.5`** (tensão 0) até **`+37.5`** (tensão 100).
  - Cada unidade do modificador pode aplicar, por exemplo:
    - `country_radicals_from_sol_change_mult = 0.01` (até `+37.5%` no máximo, alívio de `-12.5%` no mínimo)
    - `country_legitimacy_base_add = -0.5` (até `-18.75` em tensão máxima, `+6.25` em tensão mínima)
    - `political_movement_radicalism_add = 0.005` (quando positivo, se aplicável no motor — ou usar apenas `country_radicals_from_sol_change_mult` e eventos de crise).
- **Faixas de risco (pulsos/eventos):**
  - `>= 70`: dispara eventos de **Crise de Gabinete** (perda de confiança da Câmara, queda forçada do PM ou ameaça de golpe).
  - `>= 90`: forte ganho de ativismo para movimentos republicanos/radicais e perda de `pedropoints` (se `je_pedro_brazil` estiver ativa).

### 3.4 Botões da Journal Entry
1. **Dissolver a Câmara (`brz_dissolver_camara_button`):**
   - *Requisito:* `has_law = law_type:law_poder_moderador`, não estar em campanha eleitoral (`in_election_campaign = no`), cooldown de **18 meses**.
   - *Efeito:*
     - `call_election = { months = 3 }`
     - **`+12`** em `parlamento_tensao_bar` (ou **`+20`** se já tiver dissolvido nos últimos 5 anos — variável `brz_recent_dissolution_var`).
     - Aproxima `parlamento_bar` em **`+6` / `-6`** na direção do Presidente do Conselho atual (reflete a "fabricação da maioria").
2. **Promulgar Lei Saraiva (`brz_lei_saraiva_button`):**
   - *Visível:* enquanto `amendment_eleicoes_indiretas` estiver ativa.
   - *Requisito:*
     - `has_technology_researched = democracy` **ou** `game_date >= 1875.1.1`
     - `parlamento_bar >= 60` **ou** Presidente do Conselho Liberal (`var:brz_pm_side = 2`)
     - `parlamento_tensao_bar <= 70` (não dá para aprovar reforma eleitoral no pico de anarquia)
     - Aprovação de `ig_landowners` ≥ `-5` **ou** `ig_landowners` fora do governo.
   - *Efeito:*
     - Remove `amendment_eleicoes_indiretas` e adiciona `amendment_lei_saraiva` na lei de distribuição de poder ativa.
     - **`-15`** em `parlamento_tensao_bar`.
     - **`+10`** em `parlamento_bar` (vitória liberal).
     - `ig_landowners`: `-2` aprovação (decaying, 3 anos); `ig_intelligentsia` e `ig_petty_bourgeoisie`: `+2` aprovação (decaying, 3 anos).
     - Dispara evento narrativo da reforma (1881).
3. **Gabinete da Conciliação (`brz_conciliacao_button` — uso único ou cooldown longo de 20 anos):**
   - *Ideia:* espelha o **Ministério da Conciliação** (Marquês do Paraná, 1853–1857), servindo como válvula de emergência contra picos de tensão — mas com **custos reais** para não virar um botão gratuito.
   - *Requisito:* `parlamento_tensao_bar >= 50`, já ter ocorrido ao menos 1 alternância de PM e `has_variable = brz_conciliacao_active` não estar ativa.
   - *Efeito:*
     - **`-18`** em `parlamento_tensao_bar`.
     - Puxa `parlamento_bar` **`+10`** na direção de `50` (desfaz extremos).
   - *Trade-offs reais (duração: **3 anos / 1095 dias**):*
     - `country_law_enactment_speed_mult = -0.25` *(paralisia legislativa sobre temas polêmicos)*.
     - `country_law_enactment_success_add = -0.10` *(nenhum partido cede fácil em reformas estruturais)*.
     - `country_authority_mult = -0.10` e `country_bureaucracy_mult = -0.05` *(barganha constante por cargos para manter os dois lados na mesa)*.
     - Bloqueia uso de `brz_dissolver_camara_button` e da fraude pesada (*Eleições do Cacete*) durante os 3 anos.

---

## 4. Emendas Eleitorais

### 4.1 `amendment_eleicoes_indiretas` (Sistema de Dois Graus, 1824–1881)
- **Ativação:** no `immediate` da `parlamento_je` (se ainda não tiver `amendment_lei_saraiva`), anexada à lei de distribuição de poder ativa (`law_wealth_voting`, `law_landed_voting` ou `law_census_voting`). Substitui a `amendment_electoral_clientelism` inicial do vanilla (para não acumular penalidades duplicadas).
- **Modificadores:**
  ```pdx
  modifier = {
      country_authority_mult = 0.10
      country_electoral_confidence_impact_mult = -0.35
      country_aristocrats_pol_str_mult = 0.15
      country_clergymen_pol_str_mult = 0.10
      country_aristocrats_voting_power_add = 20
      country_clergymen_voting_power_add = 10
  }
  ```
- **Desativação:**
  - Via botão **Promulgar Lei Saraiva** (`brz_lei_saraiva_button`).
  - Via revogação orgânica (`can_repeal`) quando `parlamento_bar >= 70` e `legitimacy >= legitimacy_to_repeal_amendment` (ou se a lei mudar para `law_universal_suffrage`).

### 4.2 `amendment_lei_saraiva` (Voto Direto + Restrição a Analfabetos, 1881)
Atendendo ao ponto levantado: **não fica limitada apenas a `literacy`**, incluindo bônus explícitos para **burocratas e pops urbanos** para que ela dê vantagem real e perceptível aos **Liberais** na gameplay.

- **Leis permitidas (`allowed_laws`):** `law_landed_voting`, `law_wealth_voting`, `law_census_voting`.
- **Modificadores:**
  ```pdx
  modifier = {
      country_electoral_confidence_impact_mult = 0.15
      country_voting_power_from_literacy_add = 15
      country_bureaucrats_voting_power_add = 25
      country_academics_voting_power_add = 20
      country_engineers_voting_power_add = 15
      country_clerks_voting_power_add = 15
      country_shopkeepers_voting_power_add = 15
      country_capitalists_voting_power_add = 10
      country_bureaucrats_pol_str_mult = 0.15
      country_academics_pol_str_mult = 0.15
      country_aristocrats_pol_str_mult = -0.15
      country_prestige_mult = 0.05
  }
  ```
- **Desativação:**
  - Removida automaticamente ao promulgar `law_universal_suffrage` (pois o fim da exclusão de analfabetos supera o escopo da Lei Saraiva).
  - Pode ser revogada por `can_repeal` caso haja reação conservadora extrema (`parlamento_bar <= 25`, `ig_landowners` no governo e `legitimacy >= legitimacy_to_repeal_amendment`).

> **Nota técnica:** antes de implementar, validar os nomes exatos dos modificadores de `voting_power` por profissão no v1.15.3 (em `00_amendments_historical_04.txt` já confirmamos `country_aristocrats_voting_power_add`, `country_clergymen_voting_power_add`, `country_bureaucrats_voting_power_add`, `country_shopkeepers_voting_power_add` e `country_voting_power_from_literacy_add`).

---

## 5. Integração com Eleições (`on_election_campaign_start`) e Escravidão

### 5.1 Campanha Eleitoral
No `on_election_campaign_start` (apenas para `c:BRZ` com `has_journal_entry = parlamento_je`):

- **Se `amendment_eleicoes_indiretas` estiver ativa:**
  Dispara o evento **"A Máquina Eleitoral"** para o jogador escolher o nível de intervenção:
  1. **Interferência Pesada ("Eleições do Cacete"):** *(bloqueada durante a Conciliação)*
     - Partido do PM atual: **`+0.35` momentum** *(reduzido para **`+0.18`** se `brz_estado_burocratico_m` já estiver ativa — aparelho estatal mais impessoal)*.
     - `parlamento_tensao_bar`: **`+15`**.
     - `parlamento_bar`: **`+8` / `-8`** na direção do PM.
     - `+5%` radicais nos estados mais populosos / no IG de oposição.
  2. **Controle Moderado (Padrão):**
     - Partido do PM atual: **`+0.15` momentum** *(reduzido para **`+0.08`** com `brz_estado_burocratico_m`)*.
     - `parlamento_tensao_bar`: **`+4`**.
     - `parlamento_bar`: **`+4` / `-4`** na direção do PM.
  3. **Isenção da Coroa:**
     - Sem `momentum` extra.
     - `parlamento_tensao_bar`: **`-8`**.
     - `+5` confiança eleitoral (`add_electoral_confidence = 5`, se dentro do escopo).

- **Se `amendment_lei_saraiva` estiver ativa:**
  - Não dispara a fraude pesada.
  - O partido do PM recebe apenas um leve bônus opcional de incumbência (`+0.05` momentum) — ou nenhum — e `parlamento_tensao_bar` cai `-3` ao fim da campanha (`on_election_campaign_end`).

### 5.3 Pressão dos Quartéis sobre o Gabinete *(Exército Interventor)*
Se **`brz_questao_militar_je`** terminar em um dos **3 perfis Interventores** (**#3 `Soldado-Cidadão`**, **#5 `Soldado-Corporação`** ou **#8 `Tutela Reacionária`**) **enquanto a monarquia ainda existir** (`has_law = law_type:law_poder_moderador`):
- **Gatilho de evento (`on_monthly_pulse`, cooldown de 3 anos):** `parlamento_tensao_bar >= 75` **e** `ig_armed_forces` não marginalizado.
- **3 escolhas para o jogador:**
  1. **Ceder aos Quartéis (Troca/Reequilíbrio de Gabinete):** força saída do PM atual (abre seleção ou nomeia líder alinhado), **`-10`** em `parlamento_tensao_bar`, `+2` aprovação de `ig_armed_forces` (3 anos) e `country_military_wages_mult = 0.05` (3 anos).
  2. **Concessão Orçamentária:** mantém o PM atual, mas concede `military_wage_level` / bônus de gastos militares temporários (`country_military_wages_mult = 0.10` por 3 anos), **`-5`** em `parlamento_tensao_bar` e `-1` aprovação dos IGs liberais/civis no governo.
  3. **Desafiar os Quartéis:** mantém o PM sem concessões; **`-1` `pedropoints`** (se `je_pedro_brazil` ativa), `-4` aprovação de `ig_armed_forces` (3 anos) e `+10%` radicais entre oficiais (aproxima a crise republicana/golpe).

*(Nota: se o jogador não tiver o Exército Interventor — ou seja, desfecho Profissional ou Neutro — esse evento não dispara, premiando quem manteve os militares fora da política.)*

### 5.2 Impacto Cruzado com `je_matter_of_slavery`
Conecta diretamente com `common/journal_entries/02_brazilian_slavery.txt` e `common/scripted_progress_bars/brz_slavery_bars.txt`:

| Marco da Escravidão | Efeito em `parlamento_bar` | Efeito em `parlamento_tensao_bar` |
| :--- | :--- | :--- |
| **Lei Eusébio de Queirós** (`law_eusebio_queiros`) | **`+6`** | **`+8`** (se PM Conservador: `+12` — racha interno) |
| **Lei do Ventre Livre** (`amendment_ventre_livre`) | **`+8`** | **`+10`** (se PM Conservador: `+16` — racha histórico de 1871) |
| **Lei dos Sexagenários** (`amendment_sexagenarios`) | **`+8`** | **`+8`** |
| **Lei Áurea** (`law_slavery_banned`) | **`+15`** | **`+15`** (se PM Conservador/Latifundiários fortes) ou **`+5`** (se PM Liberal) |

E no sentido inverso (já descrito em 2.2): o Presidente do Conselho atual soma/subtrai no `brz_abolitionist_target_value` de `brz_abolitionist_pressure_bar` conforme sua ideologia.

---

## 6. Queda da Monarquia — Integração Limpa com o Jogo Base

Conforme definido no design, **não criaremos uma mecânica republicana paralela** após a queda da monarquia. O objetivo é uma passagem limpa para o conteúdo vanilla (`je_coffee_with_milk` / `je_populist_unrest` / `caciquismo`):

No `on_invalid` da `parlamento_je` (e no `on_deactivate` de `law_poder_moderador`):
1. **Limpeza do sistema imperial:**
   - Remove o papel/modificador do Presidente do Conselho atual.
   - Remove `parlamento_conservador`, `parlamento_liberal`, `modifier_brz_political_tensions` e todas as variáveis `brz_pm_*` / `brz_recent_dissolution_var`.
2. **Transição das emendas eleitorais para o vanilla:**
   - Se `amendment_eleicoes_indiretas` ainda estiver ativa **e** o país mantiver uma lei de voto censitário/de riqueza/oligárquico **sem** `country_forbid_electoral_fraud_bool`:
     - Remove `amendment_eleicoes_indiretas`.
     - Restaura a **`amendment_electoral_clientelism`** nativa do jogo (`set_variable = caciquismo_var` + `initialise_caciquismo_effect` ou `inherit_caciquismo_effect`), garantindo que as mecânicas nativas de *caciquismo* e *Café com Leite* continuem funcionando exatamente como no jogo base.
   - Se `amendment_lei_saraiva` estiver ativa:
     - Ela pode simplesmente permanecer na lei (pois é compatível com `law_wealth_voting`/`law_census_voting` e beneficia elites urbanas/alfabetizadas) até ser naturalmente substituída por `law_universal_suffrage` — sem interferir na lógica republicana do vanilla.

---

## 7. Matriz Consolidada de Sinergias com os Outros 9 Docs de Design

Para evitar inflação de `parlamento_tensao_bar`, efeitos programáticos/ideológicos pesam em **`parlamento_bar`** e apenas crises agudas geram saltos fortes de tensão:

| Sistema (`.md`) | Impacto no Parlamento (`parlamento_bar` / `parlamento_tensao_bar`) | Impacto inverso (Parlamento → Sistema) |
| :--- | :--- | :--- |
| **Escravidão** ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)) | Eusébio (`+6` / `+6`–`+10`), Ventre Livre (`+8` / `+8`–`+14`), Sexagenários (`+8` / `+6`), Lei Áurea (`+15` / `+5`–`+12`). | PM soma/subtrai **`±4`** em **`brz_abolitionist_target_bias`** (com limpeza na troca). |
| **Bacia do Prata & Guerras** ([plano_bacia_do_prata.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/plano_bacia_do_prata.md)) | Vitória Ideal `BRZ` (`-15` tensão); Perda territorial (`+12`); Humilhação (`+20` + queda de gabinete). Guerras gerais via `on_won_war` (`-6`) / `on_lost_war` (`+8`) + *drift* de 5 anos. | *Inverso:* PM / tensão podem alimentar instabilidade política no pós-guerra. |
| **Educação** ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)) | `brz_edu_bachareis_*` (`-6`/`-3` em `parlamento_target_value`); `brz_edu_tecnico_*` (`+6`/`+3`). *(Sem tensão direta.)* | `amendment_lei_saraiva` valoriza alfabetização, burocratas e acadêmicos. |
| **Economia** ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)) | `brz_eco_cairu_m` (`-8`) / `brz_eco_maua_m` (`+8`) e emendas comerciais (`-4`/`+4`) no *target*. Alves Branco (`+4` tensão), Crash Encilhamento (`+20`/`+5`), Quebra de Mauá (`+6`). | Crescimento/prosperidade (`SoL >= 12` / receita positiva) alivia **`-0.2/mês`**; `in_default` soma **`+0.8/mês`**. |
| **Saúde** ([design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)) | Revolta da Vacina (`+15` tensão; `-2` gradual); Febre Amarela obrigatória (`+5`). | — |
| **Patrimonialismo** ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)) | Cada reforma (`+2`–`+4` tensão, reduzido na calibração); Falha da JE (`+10` + **`+0.3/mês`**); Sucesso `brz_estado_burocratico_m` (**`-0.3/mês`**). | **`brz_estado_burocratico_m` corta pela metade** o *momentum* da fraude eleitoral em `amendment_eleicoes_indiretas`. |
| **Urbanização & Cultura** ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)) | Av. Central / *"Bota-Abaixo"* (`+8` tensão); Pré-Modernismo crítico (`-2` tensão). | — |
| **Exército** ([design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)) | Praia Vermelha (`+5` tensão, `+4` em `parlamento_bar`); Reprimir Clube Militar (`+8` tensão, `-4` em `parlamento_bar`). | `parlamento_tensao_bar >= 40/60/80` libera botões e puxa para **Interventor**. Perfis Interventores (`#3`, `#5`, `#8`) disparam **Pressão dos Quartéis** quando tensão `>= 75`. |
| **Religião** ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)) | `brz_rel_ultramontana_m` (`-10`), `brz_rel_secular_m` (`+8`), `brz_rel_social_m` (`+6`) no *target*. Registro Civil (`+4` tensão), Enfrentar Bispos (`+10`), Concordata (`+4`). | `parlamento_tensao_bar >= 60` + `var:brz_pm_side = 1` (PM Conservador) acelera `brz_rel_ultramontano_bar` (`+0.05/mês`). |
| **Nordeste** ([design_nordeste_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_nordeste_brasil.md)) | Concluir **IFOCS** ou **Transposição do São Francisco** reduz **`-5`** em `parlamento_tensao_bar`. | — |

---

## 8. Ordem de Implementação e Arquivos Previstos

1. **Fase 1 — Base do Poder Moderador & Presidente do Conselho**
   - `common/laws/brz_slavery_laws.txt` (adicionar `on_deactivate` em `law_poder_moderador`).
   - `common/character_interactions/brz_presidente_conselho.txt` (nova interação `appoint_presidente_conselho`).
   - `common/character_roles/` ou variáveis/modificadores de cargo (se não criar *role* novo, usar variável no personagem + modificador dinâmico no país).
2. **Fase 2 — Rework da `parlamento_je` (Duas Barras)**
   - `common/scripted_progress_bars/parlamento_bar.txt` (`parlamento_bar` 0–100 + `parlamento_tensao_bar` 0–100).
   - `common/scripted_values/brz_parlamento_values.txt` (`parlamento_target_value` e helpers).
   - `common/journal_entries/parlamento_je.txt` (duas barras + botões + `on_invalid` limpo).
   - `common/scripted_buttons/brz_parlamento_buttons.txt` (`brz_dissolver_camara_button`, `brz_lei_saraiva_button`).
   - `common/static_modifiers/brz_parlamento_modifiers.txt` (`parlamento_conservador`, `parlamento_liberal`, `modifier_brz_political_tensions`, bônus de alternância/repetição).
3. **Fase 3 — Emendas e Eleições**
   - `common/amendments/brz_electoral_amendments.txt` (`amendment_eleicoes_indiretas`, `amendment_lei_saraiva`).
   - `common/on_actions/brz_parlamento_on_actions.txt` (hooks em `on_election_campaign_start` e `on_election_campaign_end`).
   - `events/brz_parlamento_events.txt` (evento de campanha eleitoral, Lei Saraiva e crises de gabinete).
4. **Fase 4 — Impacto Cruzado e Localização**
   - Pequenos ganchos em `common/journal_entries/02_brazilian_slavery.txt` e `common/scripted_values/brz_slavery_values.txt` (ou equivalente).
   - `localization/braz_por/brz_parlamento_l_braz_por.yml` e `localization/english/brz_parlamento_l_english.yml`.

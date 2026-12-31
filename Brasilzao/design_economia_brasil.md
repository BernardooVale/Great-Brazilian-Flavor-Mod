# Design Document — Modelo Econômico Brasileiro: Cairu × Mauá & Encilhamento (`pdx_106198`)

Documento de especificação técnica e balanceamento para o retrabalho do sistema econômico brasileiro no mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

A arquitetura unifica as correntes **#2 (Dualidade de Investimentos)** e **#6 (Liberalismo Cairuano × Protecionismo Mauasiano)** do [brainstorm_mecanicas_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/brainstorm_mecanicas_brasil.md) em uma **cadeia de duas Journal Entries** mais **emendas comerciais/econômicas** integradas à legislação nativa da v1.15.3:

1. **JE 1 — O Debate Econômico (`brz_economia_dilema_je`):** corrida de **duas barras concorrentes (`0–100`)**, disparada pelo **fim do tráfico negreiro**, calibrada pelos pesos para terminar no máximo até **1880** (com trava de segurança em `1880.1.1`) — absorve `alvez_branco_je`, `maua_je` e a política de infraestrutura (*Garantia de Juros × Malha Estatal*).
2. **JE 2 — O Encilhamento (`brz_encilhamento_je`, opcional):** adaptada do padrão nativo `je_grunderzeit` ([05_grunderzeit.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/journal_entries/05_grunderzeit.txt)), **sem data *hardcoded***: fica disponível **assim que a JE 1 terminar**, como uma **escolha do jogador** (arriscar a expansão de crédito ou manter prudência monetária), durando **10 anos** (40 trimestres). A dificuldade e a severidade da crise dependem diretamente do vencedor da JE 1.

---

## 1. Base Histórica e Historiográfica

- **Visconde de Cairu (1808 / Tratados de 1810):** inspirado em Adam Smith e nas vantagens comparativas; consagrou o livre-cambismo agroexportador e a baixa tributação sobre importados britânicos (15%).
- **Tarifa Alves Branco (1844):** a historiografia (*Nícia Vilela Luz*, *Flávio Versiani*, *André Villela*, *Gustavo Franco*) destaca que sua intenção primária era **fiscal**, não ideologicamente industrialista. Mesmo assim, ao elevar alíquotas para 30%–60%, criou o guarda-chuva tarifário que viabilizou o surto fabril.
- **Fim do Tráfico (1850) e a Era Mauá:** a extinção do tráfico transatlântico (*Lei Eusébio de Queirós*) liberou capitais antes imobilizados na importação de cativos, impulsionando estaleiros, fundições, bancos e ferrovias de **Irineu Evangelista de Sousa (Barão de Mauá)** (*Celso Furtado*, *Jorge Caldeira*).
- **O Estado no modelo agroexportador:** mesmo quando hegemônica, a elite agrária não era "ausente de Estado" (*Wilson Suzigan*, *Flávio Versiani*). Usava **Garantia de Juros ferroviários (5%–7% a.a.)** para atrair capital externo e, na República, recorreu ao **Convênio de Taubaté (1906)** para socializar estoques e prejuízos do café.
- **Encilhamento (1890) × Ortodoxia (Joaquim Murtinho):** a emissão monetária e a abertura fácil de sociedades anônimas sem base industrial geraram bolha e inflação; já em uma economia com base fabril mais sólida, o mercado de capitais (*Bovespa*) teria absorvido melhor a liquidez.
- **Culminância intelectual (pós-recorte do jogo):** o mesmo dilema ecoaria na clássica *Controvérsia do Planejamento* (**Roberto Simonsen × Eugênio Gudin**, 1944–45).

---

## 2. Estado Inicial do Brasil (1836, v1.15.3)

Verificado em [brz - brazil.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/history/countries/brz%20-%20brazil.txt):
- Lei econômica: **`law_agrarianism`** *(no vanilla o arquivo ativa `law_interventionism` e sobrescreve imediatamente com `law_agrarianism`)*.
- Política comercial: **`law_mercantilism`** (com subsídios altos de importação para `artillery` e `small_arms`).
- Escravidão: **`law_slave_trade`** (a ser substituída por `law_eusebio_queiros`, `law_legacy_slavery` ou `law_slavery_banned`).

---

## 3. Prelúdio (1844) e Gatilho da JE 1

### 3.1 Evento-Prelúdio: `Tarifa Alves Branco` (1844)
Como o jogador pode abolir o tráfico **antes ou depois** de 1844, o evento `alvez_branco.1` deixa de ser uma JE isolada de 1 mês e passa a funcionar em dois cenários:
- **Se ocorrer em `1844.8.12` (antes do fim do tráfico):** salva a variável `brz_alves_branco_choice` (`1` = Abertura/Cairuano, `2` = Tarifa Fiscal/Mauasiano), aplica a emenda correspondente em `lawgroup_trade_policy` e define o **valor inicial** da barra vencedora quando a JE 1 abrir.
- **Se o jogador encerrar o tráfico antes de 1844 (ou o evento ainda não tiver disparado):** a Tarifa Alves Branco aparece como **evento de abertura imediato** (ou primeiro botão obrigatório) dentro da própria `brz_economia_dilema_je`.

| Escolha em Alves Branco (1844) | Emenda aplicada | Efeito imediato | Efeito inicial em `brz_economia_dilema_je` |
| :--- | :--- | :--- | :--- |
| **Manter Abertura (Cairuano)** | `amendment_abertura_cairuana` | `+20` relações com `GBR`; `+2` aprovação `ig_landowners` (3 anos) | **`brz_cairu_bar` inicia em `15`** |
| **Tarifa Alves Branco (Mauasiano)** | `amendment_tarifa_alves_branco` | `-20` relações com `GBR`; `+2` aprovação `ig_industrialists` (3 anos); `+5` tensão em `parlamento_tensao_bar` | **`brz_maua_bar` inicia em `15`** |

### 3.2 Ativação da JE 1 (`brz_economia_dilema_je`)
- **Visível (`is_shown_when_inactive`):** `c:BRZ ?= this` e ainda não concluiu `brz_economia_dilema_je`.
- **Ativação (`possible`):**
  - `c:BRZ ?= this`
  - **`NOT = { has_law = law_type:law_slave_trade }`** *(ativa ao promulgar `law_eusebio_queiros`, `law_legacy_slavery` ou `law_slavery_banned`)*.
  - *Salvaguarda histórica:* opcionalmente adicionar `OR = { NOT = { has_law = law_type:law_slave_trade } game_date >= 1860.1.1 }` apenas se quiser evitar que uma IA atrasada nunca abra a JE.

---

## 4. Emendas Econômicas e Tarifas com `law_free_trade`

### 4.1 Por que usar emendas (e não variantes de lei)
Verificado em [01_trade_policy.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/laws/01_trade_policy.txt) e [00_amendments_enactment_04.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/amendments/00_amendments_enactment_04.txt):
- **`law_free_trade` não tem *boolean* bloqueando tarifas.** Ela apenas não concede `state_tariff_import_add` nem `state_tariff_export_add`.
- Logo, é possível anexar uma emenda à lei comercial ativa (inclusive `law_free_trade`) para liberar tarifas fiscais sem precisar criar uma variante inteira de lei.

### 4.2 Trade-off obrigatório (evitar "melhor dos dois mundos")
Se o jogador jogar com **`law_free_trade`** (que dá `+0.50` subsídio import/export, `+0.25` `state_trade_advantage_mult` e `-0.25` `country_leverage_resistance_mult`), ativar a **Tarifa Alves Branco** **precisa devolver parte desse bônus**:

| Emenda (`allowed_laws`: `law_free_trade`, `law_mercantilism`, `law_protectionism`) | Modificadores exatos | Efeito na JE 1 |
| :--- | :--- | :--- |
| **`amendment_abertura_cairuana`** *(Tratados de Abertura)* | `state_tariff_import_add = -0.10`<br>`state_trade_advantage_mult = 0.10`<br>`country_leverage_resistance_mult = -0.15`<br>`country_loan_interest_rate_mult = -0.05` | Empurra para **Cairuano** (`+0.12`/mês) |
| **`amendment_tarifa_alves_branco`** *(Tarifa Fiscal / Protecionista)* | `state_tariff_import_add = 0.25`<br>`state_tariff_export_add = 0.15`<br>**`state_trade_advantage_mult = -0.15`** *(custo sobre o Free Trade)*<br>`country_leverage_resistance_mult = 0.10`<br>`building_group_bg_manufacturing_throughput_add = 0.03` | Empurra para **Mauasiano** (`+0.12`/mês) |

> **Resultado prático no `law_free_trade`:**
> - **Free Trade + `amendment_abertura_cairuana`:** vantagem comercial total **`+35%`**, tarifas zeradas, juros menores, mas alta vulnerabilidade a *leverage* externo (`-40%` resistência).
> - **Free Trade + `amendment_tarifa_alves_branco`:** libera tarifas (`25%` import / `15%` export), mas a vantagem comercial líquida cai de `+25%` para **`+10%`**, e o jogador ganha `+10%` resistência a *leverage* (líquido `-15%`) e `+3%` throughput manufatureiro.

*As duas emendas são **mutuamente exclusivas**: ativar uma remove a outra automaticamente via `on_activate`.*

### 4.3 Emendas de Infraestrutura (ex-Corrente #2, em `lawgroup_economic_system`)
Ativadas via botões dentro da JE 1 (pesquisada a tecnologia `railways`):

| Emenda (`allowed_laws`: `law_agrarianism`, `law_interventionism`, `law_laissez_faire`) | Modificadores exatos | Efeito na JE 1 |
| :--- | :--- | :--- |
| **`amendment_garantia_juros`** *(Concessões / Agroexportador)* | `building_railway_throughput_add = 0.15`<br>`state_infrastructure_mult = 0.05`<br>**`country_loan_interest_rate_mult = 0.10`** *(calibrado p/ não empilhar demais com o Crash)*<br>**`state_market_access_price_impact = -0.05`** *(bitolas despadronizadas)* | `+0.10`/mês em **Cairuano** |
| **`amendment_malha_estatal`** *(Desenvolvimentismo Estatal)* | `state_market_access_price_impact = 0.05`<br>`state_infrastructure_mult = 0.10`<br>`building_construction_sector_throughput_add = 0.05`<br>**`country_expenses_add = 2500`** *(ou escalado / custo fiscal temporário via evento)* | `+0.10`/mês em **Mauasiano** |

> *Nota sobre `country_expenses_add`:* como um valor fixo escala mal conforme o PIB cresce, na implementação é preferível usar um custo **proporcional** (ex.: `country_bureaucracy_mult` / `country_tax_income_add` negativo escalado) ou um modificador temporário de juros/despesa ao ativar o botão de construção ferroviária.

---

## 5. JE 1 — `brz_economia_dilema_je` (Corrida `0–100`, Prazo até 1880)

### 5.1 Por que duas barras concorrentes (`0–100`)?
No formato de pêndulo (`-100` a `+100`), um jogador equilibrado pode ficar preso perto de `0` indefinidamente. Com **duas barras concorrentes** (mesmo padrão de [design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)), a JE **sempre caminha para um desfecho em ~15–25 anos** (1850 → 1865–1875).

### 5.2 Progressão Mensal das Duas Barras (`0–100`)
Meta de ritmo: **`+0.40` a `+0.75`/mês** na barra dominante → fecha em **11 a 21 anos** após 1850 (antes de 1880).

#### Barra A — `brz_cairu_bar` (Modelo Cairuano / Agroexportador)
| Fonte | Ganho mensal |
| :--- | :---: |
| Base natural (inércia agroexportadora inicial) | **`+0.10`** |
| Lei `law_free_trade` **ou** `law_agrarianism` | **`+0.12`** cada *(máx. `+0.24`)* |
| Emenda `amendment_abertura_cairuana` | **`+0.12`** |
| Emenda `amendment_garantia_juros` | **`+0.10`** |
| Plantações (`bg_plantations`, a cada 15 níveis no país) | **`+0.03`** *(teto `+0.18`)* |
| `ig_landowners` no governo com aprovação ≥ `0` | **`+0.08`** |
| Acordo de investimento externo ativo com Great Power | **`+0.08`** |

#### Barra B — `brz_maua_bar` (Modelo Mauasiano / Protecionista-Industrial)
| Fonte | Ganho mensal |
| :--- | :---: |
| Base natural | **`+0.05`** |
| Lei `law_protectionism` **ou** `law_interventionism` | **`+0.12`** cada *(máx. `+0.24`)* |
| Emenda `amendment_tarifa_alves_branco` | **`+0.12`** |
| Emenda `amendment_malha_estatal` | **`+0.10`** |
| Indústria pesada + manufaturas (`bg_heavy_industry` + `bg_light_industry`, a cada 10 níveis) | **`+0.03`** *(teto `+0.21`)* |
| `building_railway` (≥ 5 níveis em pelo menos 3 estados diferentes) | **`+0.08`** |
| `ig_industrialists` no governo com aprovação ≥ `0` | **`+0.08`** |

### 5.3 Condição de Conclusão (Barra Cheia + Trava de 1880)
A JE 1 encerra **no primeiro** destes dois eventos:
1. **Barra cheia (caminho principal):** `brz_cairu_bar >= 100` **OU** `brz_maua_bar >= 100`.
2. **Teto histórico (`game_date >= 1880.1.1`):** se o jogador acabou o tráfico tarde ou manteve as barras empatadas, encerra em `1880.1.1` vencendo a barra com **maior valor absoluto** (em empate exato, vence a de maior taxa mensal).

**Regra de desfecho e impacto no Encilhamento (binário — sem meio-termo):**

| Situação ao concluir | Vencedor registrado | Modificador permanente da JE 1 | Dificuldade da JE 2 (se o jogador optar por ativá-la) |
| :--- | :--- | :--- | :--- |
| **`brz_cairu_bar` vence** | `brz_eco_cairu` | `brz_eco_cairu_m` | **Severo** |
| **`brz_maua_bar` vence** | `brz_eco_maua` | `brz_eco_maua_m` | **Brando** |

### 5.4 Modificadores Permanentes da JE 1

#### Rota Cairuana (`brz_eco_cairu_m`)
| Modificador (v1.15.3) | Valor |
| :--- | :---: |
| `building_group_bg_plantations_throughput_add` | **`+0.08`** |
| `state_export_advantage_mult` | **`+0.15`** |
| `state_aristocrats_investment_pool_efficiency_mult` | **`+0.15`** |
| `country_loan_interest_rate_mult` | **`-0.10`** |
| `country_leverage_resistance_mult` | **`-0.15`** *(trade-off)* |
| `state_capitalists_investment_pool_efficiency_mult` | **`-0.10`** *(trade-off)* |

#### Rota Mauasiana (`brz_eco_maua_m`)
| Modificador (v1.15.3) | Valor |
| :--- | :---: |
| `building_group_bg_manufacturing_throughput_add` | **`+0.06`** |
| `state_capitalists_investment_pool_efficiency_mult` | **`+0.20`** |
| `country_leverage_resistance_mult` | **`+0.15`** |
| `country_production_tech_research_speed_mult` | **`+0.03`** *(reduzido de `+0.05` para calibrar com Educação)* |
| `state_trade_advantage_mult` | **`-0.10`** *(trade-off)* |
| `country_loan_interest_rate_mult` | **`+0.10`** *(trade-off)* |

### 5.5 Botões da JE 1
1. **Trocar Política Tarifária (`brz_eco_tarifa_alves_branco_btn` / `brz_eco_abertura_cairu_btn`):** alterna entre as duas emendas (*cooldown:* 5 anos).
2. **Fomentar a Era Mauá (`brz_eco_fomentar_maua_btn`):** disponível se `brz_maua_bar >= 40` e `railways` pesquisada; absorve `maua_je` — concede bônus temporário industrial por 5 anos, empurra **`+10`** em `brz_maua_bar` e fortalece `ig_industrialists` (`ideology_maua`). Se `brz_cairu_bar` vencer antes, dispara o evento **Quebra de Mauá**.
3. **Adotar Garantia de Juros / Malha Estatal (`brz_eco_garantia_juros_btn` / `brz_eco_malha_estatal_btn`):** escolhe a emenda de infraestrutura (*cooldown:* 5 anos) — conecta diretamente com a construção de `Central do Brasil`, `Estação da Luz` e o **Declínio do Nordeste (#9)**.

---

## 6. JE 2 — `brz_encilhamento_je` (Opcional, Estilo `je_grunderzeit`, 10–12 Anos)

### 6.1 Ativação (Escolha do Jogador — Sem Data *Hardcoded*)
- **Disponibilidade:** assim que **`brz_economia_dilema_je` for concluída** (sem trava de `game_date >= 1880.1.1`; a data de ~1880 é apenas a **meta de calibragem dos pesos** da JE 1).
- **Como inicia (decisão/evento opt-in):** para não punir quem escolheu o caminho **Cairuano**, o Encilhamento **não dispara à força**. Após a JE 1, o jogador recebe uma escolha (evento ou decisão/botão disponível enquanto não tiver ativado):
  1. **Lançar a Reforma de Crédito (Encilhamento):** ativa `brz_encilhamento_je` — aposta de alto risco/recompensa pelo *boom* especulativo e pela **Consolidação da Bovespa**.
  2. **Manter Prudência Monetária:** **recusa** o Encilhamento — sem *boom*, sem *crash*, mantendo apenas os bônus da JE 1 (opcionalmente com um bônus pequeno e seguro de estabilidade fiscal, ex.: `country_loan_interest_rate_mult = -0.05` por 5 anos).
- **Duração alvo:** **10 anos (`40 trimestres`)** — ajustável para até 12 anos (`48 trimestres`).

### 6.2 Mecânica Trimestral (Adaptada de [05_grunderzeit.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/journal_entries/05_grunderzeit.txt))
Usa variáveis **exclusivas do país** (sem `global_var`):
- `brz_encilhamento_gdp_baseline`: PIB atual salvo no início de cada trimestre.
- `brz_encilhamento_gdp_goal`: `baseline × multiplicador_trimestral`.
- Contador mensal `1 → 2 → 3` (idêntico ao `grunderzeit_quarterly_count_*`).
- `brz_encilhamento_quarters_passed`: conta quantos trimestres já passaram (meta: **`40`**).
- Barra discreta **`brz_encilhamento_bar`** (`0` a **`6`**):
  - Bateu a meta no trimestre → **`+1`** (até o teto `6`).
  - Falhou na meta no trimestre → **`-1`**.
  - Chegou a **`0`** → **Crash do Encilhamento!**

### 6.3 Escalonamento por Desfecho da JE 1

| Desfecho da JE 1 | Meta trimestral do PIB | Valor inicial da barra (`0–6`) | Boom ativo durante a JE | Crash se `bar == 0` |
| :--- | :---: | :---: | :--- | :--- |
| **`Cairuano`** | **`+2.0%` / trimestre** *(~8.2%/ano)* | **`2`** *(alta urgência)* | `+25%` eficiência *investment pool* capitalista; `+15%` construção | **Crise Severa (5 anos):** juros **`+0.25`** *(calibrado p/ o risco de `in_default` em Patrimonialismo)*, throughput manufatureiro **`-0.20`**, `country_minting_mult = -0.25`, **`+20`** tensão em `parlamento_tensao_bar` |
| **`Mauasiano`** | **`+0.9%` / trimestre** *(~3.6%/ano)* | **`5`** *(fácil gerir)* | `+15%` eficiência *investment pool* capitalista; `+10%` construção | **Ajuste Brando (2 anos):** juros **`+0.10`**, throughput manufatureiro **`-0.05`**, **`+5`** tensão |

> **Modificadores cruzados na JE 2 (antes de iniciar / durante o Encilhamento):**
> * **Patrimonialismo falho (`brz_estado_capturado_m`):** **`-1`** na barra inicial *(mínimo `1`)* **e** **`+0.2%`** na meta trimestral *(crédito fácil em Estado capturado vira especulação pura — e o risco combinado de `in_default` com o Crash permanece como efeito dominó intencional, porém calibrado em `+0.25` + `+0.10` de `Garantia de Juros`)*.
> * **Educação Técnica concluída (`brz_edu_tecnico_*`):** **`-0.2%`** na meta trimestral de PIB *(base técnica/engenheiros sustenta melhor a expansão de crédito)*.
> * **Indenização Financeira da Lei Áurea (`brz_slavery_mod.2` opção B):** se o Encilhamento for aberto nos **10 anos seguintes**, inicia com **`+1`** na barra (liquidez injetada pelos títulos de indenização).
> * **Igreja Social (`brz_rel_social_m`):** amortece em **`-25%` / leve redução** o impacto em radicais e tensão de um eventual **Crash do Encilhamento** ou da **Reforma Ortodoxa**.

### 6.4 Vitória: Consolidação da Bovespa
Se o jogador sobreviver aos **`40` trimestres (10 anos)** com `brz_encilhamento_bar >= 1` (ou opcionalmente **vencer mais cedo** após 20 trimestres se mantiver a barra cheia em `6` por 4 trimestres seguidos):
- Absorve `bovespa_je`!
- **Modificador permanente `brz_bovespa_consolidada_m`:**
  - `state_capitalists_investment_pool_efficiency_mult = 0.15`
  - `country_loan_interest_rate_mult = -0.10`
  - `country_prestige_mult = 0.05`
- Evento narrativo celebrando a transição de um mercado especulativo para um mercado de capitais moderno.

### 6.5 Botões da JE 2: Reforma Ortodoxa (`Joaquim Murtinho`) & Lastro Jurídico-Bancário
Durante o Encilhamento, o jogador dispõe de dois botões táticos:
1. **Reforma Ortodoxa (`Joaquim Murtinho`, uso único / `brz_encilhamento_bar <= 2`):**
   - *Efeito:* sobe a barra em **`+2`**, reduz juros em **`-0.15`** por 3 anos e alivia a meta trimestral em **`-0.3%`** por 4 trimestres.
   - *Custo:* `building_group_bg_manufacturing_throughput_add = -0.10` por 3 anos e `-2` aprovação de `ig_industrialists` *(refletindo as falências fabris causadas pela deflação de Murtinho; **não** soma tensão em `parlamento_tensao_bar`, pois a austeridade ortodoxa alinha-se ao interesse agroexportador/latifundiário)*.
2. **Apoio do Código Comercial / Caixa Econômica (`brz_encilhamento_lastro_btn`):**
   - *Requisito:* ter concluído **`brz_ref_codigo_comercial_btn`** ou **`brz_ref_caixa_economica_btn`** ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)).
   - *Efeito (uso único por marco, ativado **quando o jogador quiser** durante o Encilhamento):* **`+1`** em `brz_encilhamento_bar` para cada marco concluído (máximo `+2` ao longo da JE), representando a segurança jurídica e bancária às sociedades anônimas.

---

## 7. Ato Final de *Late-Game* (Pós-Encilhamento / 1906–1930) — *Opcional*

Para fechar o arco econômico brasileiro no século XX **sem depender** de o jogador entrar em `je_coffee_with_milk` vanilla (que jogadores muito otimizados podem nunca acionar):
* **Disponibilidade:** após concluir `brz_encilhamento_je` (ou recusá-lo na opção *Prudência Monetária*). Funciona como **botão/evento independente**, com bônus extra caso `je_coffee_with_milk` esteja ativa.
* **Caminho A — Convênio de Taubaté (se venceu `Cairuano` ou falhou no Encilhamento):**
  * *Efeito:* `building_coffee_plantation_throughput_add = 0.08` e `+2` aprovação `ig_landowners` (5 anos); **custo:** `country_loan_interest_rate_mult = 0.08` (5 anos) e leve aumento de *leverage* externo.
  * *Se `je_coffee_with_milk` ativa:* reforça a estabilidade oligárquica/cafeeira.
* **Caminho B — Diversificação Industrial / Substituição de Importações (se venceu `Mauasiano` e consolidou a Bovespa):**
  * *Efeito:* `building_group_bg_heavy_industry_throughput_add = 0.05` e `building_group_bg_light_industry_throughput_add = 0.05` (5 anos); **custo:** `-2` aprovação `ig_landowners` (5 anos).
  * *Se `je_coffee_with_milk` ativa:* reduz levemente o peso político dos latifundiários no equilíbrio político.

---

## 8. Destino dos Arquivos Antigos do Mod

| Arquivo atual | O que acontece |
| :--- | :--- |
| `common/journal_entries/alvez_branco_je.txt` | **Removido / substituído** → vira evento-prelúdio de 1844 (ou abertura da JE 1). |
| `common/journal_entries/maua_je.txt` | **Removido / substituído** → vira botão/evento da JE 1 + evento *Quebra de Mauá*. |
| `common/journal_entries/encilhamento_je.txt` | **Removido / substituído** → vira `brz_encilhamento_je` (JE 2). |
| `common/journal_entries/bovespa_je.txt` | **Removido / substituído** → vira recompensa de vitória da JE 2. |

---

## 9. Sinergias com Outras Frentes do Mod

- **Escravidão & Pós-Abolição ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)):**
  - Fim do tráfico (`NOT = { has_law = law_type:law_slave_trade }`, sem `_or_variant`) é o **gatilho direto** da JE 1 (dispara corretamente sob `law_eusebio_queiros` e sincroniza com o *Código Comercial* em Patrimonialismo).
  - Assinar **`amendment_lei_de_terras`** empurra **`brz_cairu_bar`** (reforço ao modelo agroexportador/latifundiário).
  - Promulgar **`law_slavery_banned`** dá pequeno impulso em **`brz_maua_bar`** (expansão do mercado de trabalho livre assalariado).
  - **Indenização Financeira na Lei Áurea (`brz_slavery_mod.2` opção B):** dá **`+1`** na barra inicial do **Encilhamento** se ele abrir nos 10 anos seguintes (liquidez injetada pelos títulos de indenização).
- **Educação ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)):**
  - *Cairuano + Bacharéis* (agroexportação, Estado barato, prestígio) vs. *Mauasiano + Técnico* (indústria, mineração, engenharia). Além disso, `amendment_abertura_cairuana` / `brz_eco_cairu_m` empurram **`+0.06`/mês** em `brz_bachareis_bar`, e `amendment_tarifa_alves_branco` / `brz_eco_maua_m` empurram **`+0.06`/mês** em `brz_tecnico_bar`.
  - No sentido inverso, concluir Educação como **Técnico** soma **`+0.05`/mês** em `brz_maua_bar` (e **Bacharéis** soma **`+0.05`/mês** em `brz_cairu_bar`) enquanto a JE 1 estiver ativa — e a rota **Técnica** alivia em **`-0.2%`** a meta trimestral de PIB do **Encilhamento**.
- **Patrimonialismo ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)):**
  - Ativar **`brz_ref_codigo_comercial_btn`** soma **`+4` a `+5`** pontuais em **`brz_maua_bar`** (se `brz_economia_dilema_je` ainda estiver aberta).
  - Falhar a JE (**`brz_estado_capturado_m`**) torna o **Encilhamento** mais arriscado (`-1` na barra inicial + `+0.2%` na meta trimestral).
  - Concluir **Código Comercial** ou **Caixa Econômica** habilita o botão de lastro jurídico-bancário dentro do Encilhamento (`+1` na barra por marco, acionado quando o jogador quiser).
  - *Efeito dominó calibrado (intencional):* o **Crash Cairuano** (`+0.25`) e **`Garantia de Juros`** (`+0.10`) mantêm o risco de `in_default` (falha imediata em Patrimonialismo) real **e intencional**, porém calibrado.
- **Parlamentarismo às Avessas ([design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** `parlamento_je` ativa em **`1840.7.23`** (antes da Tarifa Alves Branco de 1844). *Quebra de Mauá* e *Crash do Encilhamento* somam tensão em `parlamento_tensao_bar`; `brz_eco_cairu_m` (`-8`) / `brz_eco_maua_m` (`+8`) e as emendas comerciais (`-4`/`+4`) puxam o *target* de `parlamento_bar`. *(A **Reforma Ortodoxa / Murtinho** não soma tensão em `parlamento_tensao_bar`, pois alinha-se ao interesse agroexportador/latifundiário.)*
- **Bacia do Prata & Guianas ([plano_bacia_do_prata.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/plano_bacia_do_prata.md)):**
  - Guerra contra o Paraguai em `je_bacia_do_prata` concede **`+6` a `+8`** pontuais em **`brz_maua_bar`** (compras estatais/estaleiros), caso a JE 1 ainda esteja aberta.
  - `brz_eco_cairu_m` (melhor crédito internacional e relações comerciais europeias) concede um pequeno **desconto fiscal** no custo de compra das Guianas (Fase 2).
- **Saúde ([design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)):** surtos portuários (*Febre Amarela* / *Varíola*) dificultam organicamente bater a meta trimestral de PIB do Encilhamento; erradicar *Malária* e *Chagas* favorece o crescimento *late-game*; ferrovias em Minas destravam `brz_expedicao_lassance_btn`; e com **`amendment_malha_estatal`** ativa, facilita a *Expedição de Lassance* e concede **`+0.04`/mês** em `brz_chagas_bar` e `brz_malaria_bar` conforme `building_railway` avança no interior.
- **Urbanização & Cultura ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)):** `amendment_malha_estatal` concede `brz_obras_integracao_estatal_m` (`state_market_access_price_impact = 0.03`, 3 anos) ao construir *Central do Brasil*, *Estação da Luz* e *Central de BH*.
- **Nordeste ([design_nordeste_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_nordeste_brasil.md)):** *Boom do Algodão* soma **`+4` pontuais** (ou `+0.04`/mês) em `brz_cairu_bar`; cada **Polo Urbano** (`brz_ne_polo_urbano_btn`) antes de fechar a JE 1 soma **`+4` pontuais** em `brz_maua_bar`; `amendment_malha_estatal` alivia o custo temporário das obras do São Francisco (ou concede `+0.03` `MAPI` temporário nas obras nordestinas); e `brz_grande_seca` pressiona organicamente a meta trimestral de PIB do **Encilhamento**.
- **Religião ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)):** `brz_rel_ultramontana_m` soma **`+0.04`/mês** em `brz_cairu_bar` (se JE 1 ainda estiver aberta); `brz_rel_social_m` amortece radicais/tensão no *Crash do Encilhamento* ou na *Reforma Ortodoxa*. No sentido inverso (se `brz_questao_religiosa_je` ainda estiver aberta), o **Crash do Encilhamento** soma **`+8` a `+10` pontuais** em `brz_rel_social_bar`, `brz_eco_cairu_m` soma **`+0.04`/mês** em `brz_rel_ultramontano_bar`, e `brz_eco_maua_m` soma **`+0.04`/mês** em `brz_rel_secular_bar` / `brz_rel_social_bar`.
- **Questão Christie (#7):** romper com a Grã-Bretanha empurra **`+10`** em `brz_maua_bar`; ceder empurra **`+10`** em `brz_cairu_bar`.
- **Café com Leite (`je_coffee_with_milk` vanilla):** integrado opcionalmente ao **Ato Final (1906–1930)** — sem bloquear o acesso caso o jogador nunca ative a JE vanilla.

---

## 10. Ordem de Implementação Prevista

1. `common/amendments/brz_economia_amendments.txt` (`amendment_abertura_cairuana`, `amendment_tarifa_alves_branco`, `amendment_garantia_juros`, `amendment_malha_estatal`).
2. `common/scripted_progress_bars/brz_economia_bars.txt` (`brz_cairu_bar`, `brz_maua_bar` `0–100` + `brz_encilhamento_bar` `0–6`).
3. `common/scripted_values/brz_economia_values.txt` (taxas mensais das barras + cálculo trimestral de meta do Encilhamento).
4. `common/static_modifiers/brz_economia_modifiers.txt` (modificadores finais Cairuano/Mauasiano da JE 1, boom/crash do Encilhamento, Murtinho, Bovespa consolidada).
5. `common/scripted_buttons/brz_economia_buttons.txt` (troca de tarifas, Era Mauá, infraestrutura, Reforma Ortodoxa).
6. `common/journal_entries/brz_economia_je.txt` (`brz_economia_dilema_je` e `brz_encilhamento_je`).
7. `events/brz_economia_events.txt` (prelúdio Alves Branco 1844, conclusão JE 1, Era/Quebra de Mauá, abertura/crash/vitória do Encilhamento).
8. Remoção dos 4 arquivos antigos (`alvez_branco_je.txt`, `maua_je.txt`, `encilhamento_je.txt`, `bovespa_je.txt`).
9. Localização em `localization/braz_por/brz_economia_l_braz_por.yml` e `localization/english/brz_economia_l_english.yml`.

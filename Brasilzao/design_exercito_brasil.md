# Design Document — Formação Ideológica do Exército Brasileiro (`pdx_106198`)

Documento de especificação técnica e balanceamento para a mecânica de evolução ideológica e institucional das Forças Armadas (`ig_armed_forces`) no mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

A proposta substitui as Journal Entries isoladas por data fixa (`duque_caxias_je` e `coluna_prestes_je`) por uma **única Journal Entry sistêmica (`brz_questao_militar_je`)**, estruturada em **2 eixos bipolares ortogonais (`0–100`) + 1 barra de Consolidação (`0–100`)**, gerando **8 pacotes distintos** (ideologia própria de IG + conjunto de 3 traços de IG + modificador permanente modesto) conforme a combinação final dos dois eixos — e mantendo o Exército *vanilla* caso ambos permaneçam no terço central.

> **Princípio de balanceamento:** todos os modificadores permanentes são **propositalmente modestos** e **independentes do DLC *Colossus of the South* (`rp1_content`)**, garantindo a mesma profundidade mecânica para qualquer jogador e evitando acúmulo excessivo com os demais sistemas do mod.

---

## 1. Base Histórica e Historiográfica

* **Guarda Nacional vs. Exército Regular & "Tarimbeiros" vs. "Casacas":** no início do Império, a Guarda Nacional (1831) concentrava a força armada nas mãos das oligarquias locais (*coronéis*). Dentro do Exército, coexistiam *tarimbeiros* (oficiais de tropa, forjados em campanha) e *casacas/bacharéis* (oficiais cientificistas formados na Escola Militar).
* **Guerra do Paraguai (1864–1870) (*Wilma Peres Costa*):** divisor de águas corporativo. O Exército saiu do conflito consciente de seu papel na integridade nacional, porém ressentido com o descaso político-orçamentário dos gabinetes civis (*luzias* e *saquaremas*) e cada vez mais avesso à escravidão.
* **Praia Vermelha e Questão Militar (1884–1889) (*Celso Castro*):** a difusão do positivismo (Benjamin Constant) na Escola Militar da Praia Vermelha uniu ciência, república, abolicionismo e uma visão salvacionista do oficialato, inaugurando a consciência corporativa autônoma frente ao poder civil.
* **Jovens Turcos (1910s) e Missão Militar Francesa (1920–1940):** tentativa de modernização técnica (*A Defesa Nacional*, 1913; Lei do Sorteio; Escola de Estado-Maior) voltada ao profissionalismo militar e à contenção do facciosismo político.
* **Tenentismo (anos 1920) vs. Doutrina Góes Monteiro (anos 1930) (*Sergio Murillo Pinto*):** os tenentes (Copacabana 1922, SP 1924, Coluna Prestes) resgataram a intervenção moralizadora contra a oligarquia rural; já Góes Monteiro sintetizou a virada institucional dos anos 1930 na máxima ***"fazer a política do Exército, e não a política no Exército"***.
* **Tipologia de *José Murilo de Carvalho* (*Forças Armadas e Política no Brasil*):** a separação entre **Soldado Profissional**, **Soldado-Cidadão** e **Soldado-Corporação** inspira diretamente os dois eixos ortogonais deste design:
  1. **O que o Exército pensa sobre a sociedade** (`Reacionário ↔ Progressista`).
  2. **Qual papel o Exército acredita ter na política** (`Profissional ↔ Interventor`).

---

## 2. Estado Inicial do Brasil (1836, v1.15.3)

Verificado em [brz - brazil.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/history/countries/brz%20-%20brazil.txt), [00_armed_forces.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/interest_groups/00_armed_forces.txt) e [00_armed_forces_traits.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/interest_group_traits/00_armed_forces_traits.txt):

* **Leis iniciais relevantes:** `law_national_guard`, `law_wealth_voting`, `law_agrarianism`, `law_slave_trade`.
* **Ideologias base de `ig_armed_forces`:** `ideology_jingoist`, `ideology_loyalist`, `ideology_militarist`.
* **Traços iniciais com DLC `rp1_content`:**
  * *Unhappy:* `ig_trait_coronelismo` (`state_radicals_from_political_movements_mult = 0.10`)
  * *Happy:* `ig_trait_clube_militar` (`country_authority_mult = 0.05`)
  * *Loyal:* `ig_trait_patriotic_fervor` (`unit_offense_mult = 0.10`, `unit_defense_mult = 0.10`)
* **Sem DLC `rp1_content`:** `ig_trait_materiel_waste`, `ig_trait_veteran_consultation`, `ig_trait_patriotic_fervor`.
* **Observações técnicas:**
  * `ideology_caudillismo` **não** é aplicada ao Brasil no jogo base (restrita a culturas hispanófonas).
  * `ideology_positivist` existe apenas como ideologia de **personagem** ligada a `je_positivist_movement` (travada por `dlc008` / `rp1_content`).
  * Por isso, ao consolidar `brz_questao_militar_je`, usamos `add_ideology` / `remove_ideology` e `set_ig_trait` diretamente em `ig_armed_forces`, **sem depender de DLC**.

---

## 3. Estrutura da Journal Entry (`brz_questao_militar_je`)

### 3.1 Ativação e Conclusão Única
* **Grupo:** `je_group_brmod`.
* **Visível (`is_shown_when_inactive`):** `c:BRZ ?= this` (enquanto não tiver concluído a JE).
* **Ativação (`possible`):**
  * `c:BRZ ?= this`
  * **`OR`:**
    * `je_bacia_do_prata` está ativa ou concluída, **OU**
    * O Brasil pesquisou `general_staff` (ou `military_drill` + `army_size >= 25`), **OU**
    * `game_date >= 1870.1.1`.
* **Conclusão (`complete`):** **fecha uma única vez** quando `brz_mil_consolidacao_bar >= 100`.
  * Congela os valores atuais de `brz_mil_social_bar` e `brz_mil_politico_bar`.
  * Avalia em qual terço (`0–33`, `34–66`, `67–100`) cada barra caiu.
  * Aplica **1 dos 8 pacotes combinados** (Seção 5) — ou mantém o Exército *vanilla* caso ambas estejam no terço central (`34–66`).
  * Dispara o evento narrativo correspondente e seta `brz_questao_militar_concluida = yes`.
* **Sem `invalid`:** sobrevive à queda da monarquia e a revoluções (`can_revolution_inherit = yes`).

---

## 4. As 3 Barras Scriptadas (`0–100`)

### 4.1 Eixo 1 — `brz_mil_social_bar` *(Visão de Sociedade: Reacionário ↔ Progressista)*
* **Faixas:** **`0–33`** = Reacionário | **`34–66`** = Neutro | **`67–100`** = Progressista.
* **Inicia em:** **`50`**.
* **Modelo:** **Target + Drift** (mesmo padrão de `parlamento_bar` em [design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):
  ```text
  mensal = (brz_mil_social_target - valor_atual) × 0.08
  ```

#### Composição de `brz_mil_social_target` (base `50`, *clamp* `0–100`)

| Fator | Efeito no *Target* | Direção |
| :--- | :---: | :--- |
| **`ig_landowners` no governo** (aprovação ≥ `0`) | **`-12`** | Reacionário |
| **`ig_devout` no governo** (aprovação ≥ `0`) | **`-6`** | Reacionário |
| **`ig_intelligentsia` no governo** (aprovação ≥ `0`) | **`+10`** | Progressista |
| **`ig_industrialists` ou `ig_trade_unions` no governo** (aprovação ≥ `0`) | **`+6`** cada *(máx. `+12`)* | Progressista |
| **Leis de escravidão e terra** | `law_slave_trade`: **`-8`**; `law_eusebio_queiros`: **`-4`**; `law_sesmarias`: **`-4`**; `amendment_lei_de_terras`: **`-4`**; `law_slavery_banned`: **`+10`** *(+ atrito se ainda escravista após guerra no Prata: **`+8`** abolicionismo militar)* | Ambos |
| **Leis de religião** | `law_state_religion`: **`-8`**; `law_padroado_regio`: **`-4`**; `law_total_separation`: **`+10`** | Ambos |
| **Leis de sufrágio** | `law_autocracy` / `law_oligarchy`: **`-8`**; `law_census_voting`: **`+4`**; `law_universal_suffrage`: **`+10`** | Ambos |
| **Emenda eleitoral (Parlamentarismo)** | `amendment_eleicoes_indiretas`: **`-6`**; `amendment_lei_saraiva`: **`+6`** | Ambos |
| **Educação concluída** ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)) | Bacharéis: **`-4`** (pleno) / **`-2`** (meio); Técnico: **`+6`** (pleno) / **`+3`** (meio) | Ambos |
| **Economia concluída** ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)) | Cairuano: **`-6`**; Mauasiano: **`+6`** | Ambos |
| **Questão Religiosa concluída** ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)) | `brz_rel_secular_m`: **`+6`**; `brz_rel_ultramontana_m`: **`-6`**; `brz_rel_social_m`: **`+6`** | Ambos |
| **Impulsos acumulados de botões / eventos** *(variável `brz_mil_social_bias`, teto `±30`)* | `+` ou `-` | Ambos |

---

### 4.2 Eixo 2 — `brz_mil_politico_bar` *(Papel na Política: Profissional ↔ Interventor)*
* **Faixas:** **`0–33`** = Profissional | **`34–66`** = Neutro | **`67–100`** = Interventor.
* **Inicia em:** **`50`**.
* **Modelo:** **Target + Drift**:
  ```text
  mensal = (brz_mil_politico_target - valor_atual) × 0.08
  ```

#### Composição de `brz_mil_politico_target` (base `50`, *clamp* `0–100`)

| Fator | Efeito no *Target* | Direção |
| :--- | :---: | :--- |
| **Soldos militares (`military_wage_level`)** | `very_high`: **`-12`**; `high`: **`-6`**; `low`: **`+10`**; `very_low`: **`+18`** | Ambos |
| **Aprovação de `ig_armed_forces`** | `>= 5` (*loyal*): **`-8`**; `>= 0` (*happy/neutral*): **`-3`**; `<= -5` (*unhappy*): **`+10`**; `<= -10` (*angry*): **`+18`** | Ambos |
| **Lei de Exército (`lawgroup_army_model`)** | `law_professional_army`: **`-8`**; `law_peasant_levies` / `law_national_militia`: **`+6`** | Ambos |
| **Tecnologia militar** | `general_staff` pesquisada: **`-6`**; `military_statistics` / `trench_works`: **`-4`** | Profissional |
| **Tensão Política (`parlamento_tensao_bar`)** | `>= 60`: **`+8`**; `>= 80`: **`+16`** *(várias dissoluções da Câmara / crise civil)* | Interventor |
| **Desfecho da Bacia do Prata** ([plano_bacia_do_prata.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/plano_bacia_do_prata.md)) | Vitória Ideal `BRZ`: **`-10`**; Equilíbrio parcial `ARG/PRG`: **`+8`**; Perda de território/humilhação: **`+18`** | Ambos |
| **Patrimonialismo** ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)) | JE concluída (Estado Burocrático): **`-6`**; JE falhou (Estado Capturado): **`+12`** | Ambos |
| **Impulsos acumulados de botões / eventos** *(variável `brz_mil_politico_bias`, teto `±30`)* | `+` ou `-` | Ambos |

---

### 4.3 Barra 3 — `brz_mil_consolidacao_bar` *(Consolidação Doutrinária, `0 → 100`)*
Inicia em **`0`**. **Sempre avança mesmo que nada aconteça** (garantindo convergência orgânica), mas crises, guerras e reformas aceleram significativamente o fechamento.

| Fonte | Ganho mensal |
| :--- | :---: |
| **Base passiva garantida** *(passagem do tempo — fecha sozinha em ~27 anos se nada acelerar)* | **`+0.30`** |
| Em guerra (`is_at_war = yes`) | **`+0.25`** |
| `ig_armed_forces` com aprovação `<= -5` *(agitação nos quartéis)* | **`+0.15`** |
| `parlamento_tensao_bar >= 60` *(crise civil alimentando politização)* | **`+0.15`** |
| Tecnologia militar pesquisada (`general_staff`, `military_statistics`, `logistics`, `electric_telegraph`) | **`+0.05`** cada *(teto `+0.15`)* |
| `building_barrack` ≥ 25 níveis totais no país | **`+0.08`** |
| `law_professional_army` promulgada | **`+0.07`** |
| **Eventos / Botões da JE** | **`+5` a `+12`** pontuais |

> **Ritmo esperado:**
> * **Campanha pacífica / neutra:** **`+0.35` a `+0.45`/mês** → fecha em **~18–24 anos** (ex.: 1870 → 1888–1894).
> * **Campanha com guerra + crises + botões:** **`+0.65` a `+1.00`/mês** → fecha em **~8–13 anos** (ex.: 1870 → 1878–1883).

---

## 5. Os 8 Pacotes de Desfecho *(Matriz 3×3 — Exceto Neutro+Neutro)*

Ao atingir **`brz_mil_consolidacao_bar = 100`**, os dois eixos são avaliados. Se **ambos** estiverem no terço central (`34–66`), aplica-se o desfecho **Neutro + Neutro** (mantém `ig_armed_forces` com suas ideologias e traços *vanilla*, apenas com evento narrativo curto).

Nos outros **8 casos**, a JE:
1. **Troca a ideologia de `ig_armed_forces`** (remove `ideology_loyalist` quando o desfecho não é alinhado ao status quo e adiciona a **ideologia customizada exclusiva do pacote** — `ideology_brz_mil_*`).
2. **Substitui os 3 traços de IG** via `set_ig_trait` (*unhappy* / *happy* / *loyal*).
3. **Aplica um modificador permanente modesto** no escopo de país (`brz_mil_out_*_m`).

> **Regra de ouro sobre `pol_str`:** todos os desfechos **Profissionais** **reduzem** `interest_group_ig_armed_forces_pol_str_mult` (recompensa estrutural para o poder civil). Todos os desfechos **Interventores** **aumentam** o peso político militar ou a autoridade, com maior risco de atrito civil.

### 5.1 Tabela Geral dos 8 Pacotes

| # | Combinação (`Social` / `Político`) | Nome Histórico | Ideologia customizada (`ig_armed_forces`) | Modificador permanente (`brz_mil_out_*_m`) |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Progressista** (`67–100`)<br>+ **Profissional** (`0–33`) | **Modernizador Legalista**<br>*(Jovens Turcos reformistas)* | `ideology_brz_mil_prog_prof`<br>• Remove `ideology_loyalist`<br>• Aprova: `professional_army`, `public_schools`, `appointed_bureaucrats`, `freedom_of_conscience`<br>• Desaprova: `national_guard`, `hereditary_bureaucrats` | `interest_group_ig_armed_forces_pol_str_mult = -0.15`<br>`country_military_tech_research_speed_mult = 0.05`<br>`country_bureaucracy_mult = 0.03` |
| **2** | **Progressista** (`67–100`)<br>+ **Neutro** (`34–66`) | **Reformista Moderado** | `ideology_brz_mil_prog_neut`<br>• Mantém base + reforma social moderada<br>• Aprova: `slavery_banned`, `census_voting`, `public_schools` | `country_military_tech_spread_mult = 0.04`<br>`country_law_enactment_speed_mult = 0.03` |
| **3** | **Progressista** (`67–100`)<br>+ **Interventor** (`67–100`) | **Soldado-Cidadão**<br>*(Positivismo / Praia Vermelha / Tenentismo)* | `ideology_brz_mil_prog_int`<br>• Remove `ideology_loyalist`<br>• Aprova: `presidential_republic`, `total_separation`, `universal_suffrage`, `interventionism`, `professional_army`<br>• Desaprova: `monarchy`, `state_religion`, `landed_voting` | `interest_group_ig_armed_forces_pol_str_mult = 0.15`<br>`country_law_enactment_speed_mult = 0.05`<br>`country_authority_mult = 0.05`<br>`state_radicals_from_political_movements_mult = 0.05` |
| **4** | **Neutro** (`34–66`)<br>+ **Profissional** (`0–33`) | **Soldado Profissional**<br>*(Doutrina Caxias — o "Grande Mudo")* | `ideology_brz_mil_neut_prof`<br>• Remove `ideology_militarist` (mantém `loyalist` + `jingoist`)<br>• Aprova: `professional_army`, `appointed_bureaucrats`<br>• Neutro em política civil/religiosa | `interest_group_ig_armed_forces_pol_str_mult = -0.20`<br>`unit_defense_mult = 0.05`<br>`unit_army_experience_gain_mult = 0.08` |
| **5** | **Neutro** (`34–66`)<br>+ **Interventor** (`67–100`) | **Soldado-Corporação**<br>*(Doutrina Góes Monteiro — "Política do Exército")* | `ideology_brz_mil_neut_int`<br>• Remove `ideology_loyalist`<br>• Aprova: `corporate_state`, `presidential_republic`, `interventionism`, `secret_police`, `professional_army`<br>• Desaprova: `landed_voting`, `national_militia` | `interest_group_ig_armed_forces_pol_str_mult = 0.20`<br>`country_authority_mult = 0.08`<br>`state_turmoil_effects_mult = -0.05`<br>`country_bureaucracy_mult = 0.03` |
| **6** | **Reacionário** (`0–33`)<br>+ **Profissional** (`0–33`) | **Legalista Conservador**<br>*(Ordem e hierarquia sem golpe)* | `ideology_brz_mil_reac_prof`<br>• Mantém `ideology_loyalist`<br>• Aprova: `monarchy`, `state_religion`, `appointed_bureaucrats`, `professional_army`<br>• Desaprova: `universal_suffrage`, `council_republic` | `interest_group_ig_armed_forces_pol_str_mult = -0.15`<br>`state_turmoil_effects_mult = -0.05`<br>`unit_morale_recovery_mult = 0.05` |
| **7** | **Reacionário** (`0–33`)<br>+ **Neutro** (`34–66`) | **Conservador Moderado** | `ideology_brz_mil_reac_neut`<br>• Mantém `ideology_loyalist`<br>• Aprova: `monarchy`, `landed_voting`, `state_religion`<br>• Desaprova: `total_separation`, `universal_suffrage` | `country_authority_mult = 0.05`<br>`country_military_goods_cost_mult = -0.03` |
| **8** | **Reacionário** (`0–33`)<br>+ **Interventor** (`67–100`) | **Tutela Reacionária**<br>*("Poder Moderador Conservador")* | `ideology_brz_mil_reac_int`<br>• Remove `ideology_loyalist`? *(mantém se monarquia forte; desaprova democracia)*<br>• Aprova: `autocracy`, `oligarchy`, `secret_police`, `state_religion`, `agrarianism`<br>• Desaprova: `universal_suffrage`, `guaranteed_liberties`, `total_separation` | `interest_group_ig_armed_forces_pol_str_mult = 0.20`<br>`country_authority_mult = 0.10`<br>`state_turmoil_effects_mult = -0.08`<br>`country_military_tech_research_speed_mult = -0.05` |

---

### 5.2 Traços Customizados da IG (`set_ig_trait`, independentes de DLC)

Em vez de criar 24 traços diferentes, definimos **conjuntos curtos e reutilizáveis** combinados de forma distinta para cada um dos 8 pacotes:

| Slot | Traço | Gatilho | Modificador | Usado nos pacotes |
| :--- | :--- | :---: | :--- | :--- |
| **Unhappy** | `ig_trait_brz_desperdicio_tecnico` | *unhappy* | `country_military_goods_cost_mult = 0.12` | **#1, #4, #6** *(Profissionais)* |
| **Unhappy** | `ig_trait_brz_fermentacao_quartel` | *unhappy* | `state_radicals_from_political_movements_mult = 0.12` | **#2, #3** *(Progressistas)* |
| **Unhappy** | `ig_trait_brz_coronelismo_mod` | *unhappy* | `state_radicals_from_political_movements_mult = 0.10`<br>`country_bureaucracy_mult = -0.03` | **#5, #7, #8** *(Interventores/Reacionários)* |
| **Happy** | `ig_trait_brz_estado_maior` | *happy* | `country_military_tech_research_speed_mult = 0.08` | **#1, #4** |
| **Happy** | `ig_trait_brz_clube_reformista` | *happy* | `country_law_enactment_speed_mult = 0.05` | **#2, #3** |
| **Happy** | `ig_trait_brz_clube_militar_mod` | *happy* | `country_authority_mult = 0.05` | **#5, #7** |
| **Happy** | `ig_trait_brz_disciplina_hierarquica` | *happy* | `state_turmoil_effects_mult = -0.05`<br>`country_authority_mult = 0.03` | **#6, #8** |
| **Loyal** | `ig_trait_brz_guarda_legalidade` | *loyal* | `unit_defense_mult = 0.08`<br>`unit_morale_recovery_mult = 0.08` | **#1, #4, #6** |
| **Loyal** | `ig_trait_brz_missao_civilizadora` | *loyal* | `unit_offense_mult = 0.08`<br>`country_military_tech_spread_mult = 0.05` | **#2, #3** |
| **Loyal** | `ig_trait_brz_doutrina_seguranca` | *loyal* | `unit_offense_mult = 0.08`<br>`unit_defense_mult = 0.08` | **#5, #7, #8** |

---

## 6. Botões da Journal Entry *(Agência do Jogador)*

Todos possuem *cooldown* para evitar *spam* e servem para empurrar os eixos e acelerar a consolidação:

| Botão | Requisitos (`possible`) | Efeito nos eixos | Efeito secundário / Custo |
| :--- | :--- | :--- | :--- |
| **`brz_mil_btn_doutrina_caxias`**<br>*(Institucionalizar a Doutrina Caxias — absorve `duque_caxias_je`)* | • `military_wage_level >= medium`<br>• `has_technology_researched = general_staff` **ou** `has_law_or_variant = law_type:law_professional_army` | **`-10`** em `brz_mil_politico_bias`<br>**`+8`** em `brz_mil_consolidacao_bar` | `ig_armed_forces`: `+1` aprovação *(3 anos)*;<br>`country_military_wages_mult = 0.05` *(3 anos)* |
| **`brz_mil_btn_praia_vermelha`**<br>*(Círculos Científicos da Praia Vermelha)* | • `building_university >= 3` no país<br>• `has_technology_researched = empiricism` | **`+10`** em `brz_mil_social_bias`<br>**`+6`** em `brz_mil_politico_bias`<br>**`+8`** em `brz_mil_consolidacao_bar` | `ig_intelligentsia`: `+1` aprovação *(2 anos)*;<br>`ig_devout`: `-1` aprovação *(2 anos)*;<br>`+5` em `parlamento_tensao_bar` *(se ativa)* |
| **`brz_mil_btn_jovens_turcos`**<br>*(Missão de Instrução / Jovens Turcos)* | • `has_technology_researched = military_statistics` **ou** `trench_works`<br>• `army_size >= 30` | **`-10`** em `brz_mil_politico_bias`<br>**`+5`** em `brz_mil_social_bias`<br>**`+10`** em `brz_mil_consolidacao_bar` | `country_military_tech_research_speed_mult = 0.05` *(5 anos)*;<br>`country_military_goods_cost_mult = 0.05` *(3 anos)* |
| **`brz_mil_btn_reprimir_clube`**<br>*(Enquadrar o Clube Militar / Ordem Tradicional)* | • `ig_armed_forces` com aprovação `<= 0` **ou** `parlamento_tensao_bar >= 40` | **`-10`** em `brz_mil_social_bias`<br>**`+8`** em `brz_mil_politico_bias`<br>**`+8`** em `brz_mil_consolidacao_bar` | `ig_landowners`: `+1` aprovação *(2 anos)*;<br>`ig_armed_forces`: `-2` aprovação *(2 anos)*;<br>`+8` em `parlamento_tensao_bar` *(se ativa)* |
| **`brz_mil_btn_extinguir_guarda_nacional`**<br>*(Centralizar Forças Estaduais / Fim da Guarda Nacional)* | • `has_law_or_variant = law_type:law_professional_army`<br>• `NOT = { has_law = law_type:law_national_guard }` | **`-8`** em `brz_mil_politico_bias`<br>**`+6`** em `brz_mil_consolidacao_bar` | `ig_landowners`: `-2` aprovação *(3 anos)*;<br>`state_turmoil_effects_mult = -0.03` *(permanente)* |

---

## 7. Eventos de Ponte & Destino dos Arquivos Antigos

| Arquivo / Tema | Como entra na nova mecânica |
| :--- | :--- |
| **`duque_caxias_je.txt`** | **Removido** → absorvido por `brz_mil_btn_doutrina_caxias` e pelo pacote **#4 (`Soldado Profissional`)**. |
| **`coluna_prestes_je.txt`** | **Removido** → absorvido como evento de *flavor* / agitação caso `brz_mil_social_bar >= 67` e `brz_mil_politico_bar >= 67` (ou no encerramento do pacote **#3 `Soldado-Cidadão`**). |
| **Revolta da Praia Vermelha (1904)** | Evento-ponte opcional quando `brz_obras_av_central_btn` / Revolta da Vacina ocorrer enquanto `brz_questao_militar_je` estiver ativa (`+8` em `brz_mil_social_bar` ou `-8` se reprimida com firmeza). |
| **Questão Religiosa ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md))** | Botões da JE já injetam **`+8`** (`brz_rel_btn_enfrentar_bispos`) ou **`-8`** (`brz_rel_btn_concordata`) em `brz_mil_social_bias`; `law_padroado_regio` aplica **`-4`** e os desfechos aplicam **`+6` / `-6` / `+6`** no *target* de `brz_mil_social_bar`. |

### 7.1 Ganchos Pós-Consolidação

* **Engenharia Militar & Missão Rondon:** caso o Exército consolide como **Profissional** ou **Progressista** (**#1, #2, #3, #4**), desbloqueia um botão/evento único após pesquisar `electric_telegraph` ou `railways` (*Comissão de Linhas Telegráficas e Engenharia Militar*). Concede bônus modesto de infraestrutura e `state_construction_mult` em `STATE_MATO_GROSSO`, `STATE_GOIAS` ou `STATE_AMAZONAS` *(dialogando com Bacia do Prata, Marcha para o Oeste e São Francisco/IFOCS)*.
* **Ameaça de Pronunciamento (`je_pedro_brazil`):** caso o Exército consolide em **Soldado-Cidadão (#3)** ou **Soldado-Corporação (#5)** enquanto a monarquia ainda existir, **e** `parlamento_tensao_bar >= 70` com `ig_armed_forces` infeliz (`<= -5`), dispara um evento de **Ameaça de Pronunciamento** (perda de `pedropoints` e/ou ativação antecipada de pressão republicana).

---

## 8. Sinergias com as Outras Frentes do Mod

* **Bacia do Prata ([plano_bacia_do_prata.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/plano_bacia_do_prata.md)):** principal gatilho e termômetro do eixo *Profissional ↔ Interventor* (vitória ideal empurra para Caxias; perda de território/humilhação empurra forte para Interventor). No sentido inverso, ativar **`brz_mil_btn_doutrina_caxias`** ou **`brz_mil_btn_extinguir_guarda_nacional`** reduz/remove o debuff inicial de mobilização (`-0.15`) na guerra contra o Paraguai.
* **Parlamentarismo às Avessas ([design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** `parlamento_tensao_bar >= 60` acelera a consolidação e empurra para *Interventor*. No sentido inverso, se `brz_questao_militar_je` terminar em perfil **Interventor** (**#3**, **#5** ou **#8**) enquanto a monarquia ainda existir, atingir **`parlamento_tensao_bar >= 75`** dispara o evento **Pressão dos Quartéis sobre o Gabinete** (ceder e trocar PM, dar aumento militar ou desafiar os quartéis).
* **Educação ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)):** o desfecho *Bacharéis vs. Técnico* influencia diretamente `brz_mil_social_target`. Além disso, ativar o botão **Colégios Militares** (`brz_educacao_bachareis_je`) soma **`+6`** em `brz_mil_consolidacao_bar` e **`-4`** em `brz_mil_politico_bias` se `brz_questao_militar_je` ainda estiver ativa.
* **Economia ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)):** *Mauasiano* puxa para *Progressista* (`+6`); *Cairuano* puxa para *Reacionário* (`-6`).
* **Patrimonialismo ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)):** concluir a reforma burocrática empurra para *Profissional* (`-6`); falhar (Estado Capturado) empurra para *Interventor* (`+12`).
* **Saúde ([design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)) & Urbanização ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)):** a Revolta da Vacina / *"Bota-Abaixo"* se conecta ao evento opcional da Escola Militar da Praia Vermelha; ativar **Goiânia** ou **Brasília** enquanto `brz_questao_militar_je` estiver ativa soma **`+4`** em `brz_mil_consolidacao_bar` *(dimensão geopolítica de interiorização)*. A *Missão Rondon* (pós-consolidação) também dialoga com a *Marcha para o Oeste* (`GO`, `MT`, `AM`).
* **Escravidão & Pós-Abolição ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)):**
  * `law_eusebio_queiros`, `law_sesmarias` e `amendment_lei_de_terras` puxam `brz_mil_social_target` para *Reacionário* (`-4` cada).
  * Lutar uma guerra regional com escravidão ativa estimula o abolicionismo militar (`+8` em `brz_mil_social_target`).
  * **Abolição sem indenização (`brz_slavery_mod.2`, opção A):** soma **`+8`** em `brz_mil_politico_bias` (*Interventor*) e **`+5`** em `brz_mil_consolidacao_bar`.
  * **Retorno bidirecional em `brz_abolitionist_target_bias`:** consolidar um pacote **Progressista (`#1, #2, #3`)** antes da Lei Áurea soma **`+6`** em `brz_abolitionist_target_bias`.
  * **Pós-Abolição (`ex_escravos_je`):** se ainda aberta após a consolidação militar, pacotes **Progressistas (`#1, #2, #3`)** dão leve impulso mensal em *Integração Plena*; pacotes **Reacionários (`#6, #7, #8`)** dão leve impulso mensal em *Integração Precária* / *Segregação Extrema*.
* **Nordeste ([design_nordeste_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_nordeste_brasil.md)):**
  * Escolher **Omissão Governamental** na `brz_grande_seca` soma **`+6`** em `brz_mil_politico_bias` (*Interventor*) e **`+4`** em `brz_mil_consolidacao_bar`.
  * No evento **A Indústria da Seca** (IFOCS com `brz_modernizacao_estatal_bar < 3`), *tolerar os coronéis* aplica **`-4`** em `brz_mil_social_bias` (*Reacionário*); *combater o desvio* aplica **`+4`** (*Progressista*).
* **Questão Religiosa ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)):** `law_padroado_regio` aplica **`-4`** em `brz_mil_social_target`, e os desfechos religiosos concluídos antes da consolidação militar aplicam **`+6`** (`brz_rel_secular_m` / `brz_rel_social_m`) ou **`-6`** (`brz_rel_ultramontana_m`). O evento-ponte **Triângulo de Canudos** também soma **`+4`** em `brz_mil_consolidacao_bar` / `brz_mil_politico_bias` se `brz_questao_militar_je` estiver ativa. *(Checagem de teto combinado: `Tutela Reacionária #8` `+0.10` + `Igreja Ultramontana` `+0.08` = `+0.18` em `country_authority_mult`, mantido dentro do patamar saudável.)*

---

## 9. Ordem de Implementação Prevista

1. `common/ideologies/brz_military_ideologies.txt` (as 8 ideologias customizadas `ideology_brz_mil_*`).
2. `common/interest_group_traits/brz_military_traits.txt` (os 10 traços modulares de `ig_armed_forces`).
3. `common/static_modifiers/brz_military_modifiers.txt` (os 8 modificadores permanentes `brz_mil_out_*_m` + modificadores temporários dos botões).
4. `common/scripted_progress_bars/brz_military_bars.txt` (`brz_mil_social_bar`, `brz_mil_politico_bar`, `brz_mil_consolidacao_bar`).
5. `common/scripted_buttons/brz_military_buttons.txt` (os 5 botões de impulso/reforma).
6. `common/journal_entries/brz_military_je.txt` (`brz_questao_militar_je` com cálculo mensal *Target + Drift* e resolução dos 8 pacotes + caso neutro).
7. `events/brz_military_events.txt` (evento de abertura, eventos dos botões, evento de conclusão para cada um dos 8 pacotes + neutro, e evento-ponte da Praia Vermelha / Coluna Prestes).
8. Remoção de `duque_caxias_je.txt` e `coluna_prestes_je.txt`.
9. Localização em `localization/braz_por/brz_military_l_braz_por.yml` e `localization/english/brz_military_l_english.yml`.

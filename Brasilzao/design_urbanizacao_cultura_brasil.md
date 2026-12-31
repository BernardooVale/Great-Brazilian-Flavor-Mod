# Design Document — Urbanização, Grandes Obras & Cultura Brasileira (`pdx_106198`)

Documento de especificação técnica e balanceamento para o retrabalho do desenvolvimento urbano, das grandes obras, das cidades planejadas e dos movimentos culturais/literários do Brasil no mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

A proposta substitui decisões soltas (`bondinho`, `central_brasil`, `central_bh`, `estrada_real`, `estacao_luz`) e Journal Entries por data fixa (`academia_letras_je`, `semana_arte_moderna_je`) por **duas Journal Entries sistêmicas e independentes**, sem datas *hardcoded*:

1. **`brz_grandes_obras_je`** — *Belle Époque Tropical, Estações & Cidades Planejadas*: painel de obras públicas em **3 frentes**, reaproveitando os monumentos já existentes (`building_cristo_redentor` sem trava de DLC, `building_brasilia`, `building_teatro_amazonas` e `building_ouro_preto`).
2. **`brz_cultura_je`** — *Das Letras Românticas à Antropofagia*: **escada linear de 4 marcos** (`0 → 4`), acompanhando a evolução literária e artística brasileira (Romantismo → Realismo/ABL → Pré-Modernismo → Semana de Arte Moderna & Antropofagia), com escolha entre **2 tipos de bônus modestos** em cada marco.

> **Princípio de balanceamento:** ambas as JEs priorizam ***flavor* histórico e identidade nacional**. Todos os modificadores permanentes e temporários são **propositalmente modestos**, calibrados para não quebrar a economia nem empilhar excessivamente com os sistemas já especificados.

---

## 1. Base Histórica e Historiográfica

### 1.1 Urbanização e *Belle Époque Tropical*
* **Reforma Pereira Passos (1902–1906):** articulada à política sanitarista de Oswaldo Cruz, combinou **higienismo** e **reforma urbana ao estilo Haussmann** (abertura da Avenida Central, remodelação do porto do Rio de Janeiro, Theatro Municipal e infraestrutura moderna).
* **Contradição social (*"Bota-Abaixo"*):** a demolição de cortiços centrais sem oferta habitacional expulsou a população de baixa renda, elevou tensões urbanas (que convergiram na Revolta da Vacina de 1904) e acelerou a ocupação dos morros/favelização.
* **Referências principais:** Jaime Larry Benchimol (*Pereira Passos: um Haussmann tropical*), Sidney Chalhoub (*Cidade Febril*; *Trabalhador, lar e botequim*), José Murilo de Carvalho (*Os Bestializados*) e Maurício de Almeida Abreu (*Evolução Urbana do Rio de Janeiro*).

### 1.2 Cidades Planejadas (*Marcha para o Oeste* e Interiorização)
* **Belo Horizonte (1897 — Aarão Reis):** substituição de Ouro Preto; urbanismo geométrico ortogonal com diagonais, inspirado no ecletismo higienista e no rompimento simbólico com o passado colonial/aurífero.
* **Goiânia (1933 — Atílio Correia Lima):** inserida na *Marcha para o Oeste*; conceito de *Cidade-Jardim* e patrimônio **Art Déco**.
* **Brasília (1960 — Lucio Costa / Oscar Niemeyer):** *pós-1936 (alt-history / late-game, como o SUS em Saúde)*; urbanismo modernista da *Carta de Atenas* no Planalto Central.
* **Palmas (1989):** *pós-1936 (flavor tardio)*; última capital planejada do século XX no Brasil, já em transição do modernismo para o debate pós-moderno.
* **Referências principais:** Cristiano Pereira Alencar Arrais (*Projeções urbanas: Belo Horizonte, Goiânia e Brasília*, UFMG), Ricardo Trevisan (*Cidades Novas*) e Renato Leão Rego (*Palmas, the last capital city planned in twentieth-century Brazil*, *URBE*/SciELO).

### 1.3 Movimentos Literários e Artísticos (1836–1936)
* **Romantismo / Indianismo (1836–1881):** Gonçalves de Magalhães, Gonçalves Dias e José de Alencar. Construção mítica e ufanista da identidade nacional pós-Independência, porém idealizada.
* **Realismo / Naturalismo (1881–1900):** Machado de Assis (*Memórias Póstumas de Brás Cubas*) e Aluísio Azevedo (*O Cortiço*). Crítica social e urbana, culminando na **Academia Brasileira de Letras (1897)**.
* **Pré-Modernismo (1902–1922):** Euclides da Cunha (*Os Sertões*), Lima Barreto (*Policarpo Quaresma*) e Monteiro Lobato (*Urupês*). Ruptura com o ufanismo ao expor o contraste entre o **Brasil oficial** (cosmopolita) e o **Brasil real** (sertão, subúrbios, burocracia e abandono sanitário).
* **Semana de Arte Moderna (1922) & Antropofagia (1928):** Mário de Andrade, Oswald de Andrade, Anita Malfatti e Heitor Villa-Lobos. Rejeição da cópia acadêmica europeia em favor da *deglutição crítica* das vanguardas e da valorização da cultura popular/mestiça.
* **Referências principais:** Antonio Candido e Alfredo Bosi.

---

## 2. Estado Atual do Jogo Base (v1.15.3) e do Mod

### 2.1 Recursos nativos verificados em `game/`
* **Cristo Redentor já existe no jogo base:** `building_cristo_redentor` ([08_monuments.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/buildings/08_monuments.txt)) e `je_cristo_redentor` ([02_cristo_redentor.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/journal_entries/02_cristo_redentor.txt)).
  * *Problema atual:* `je_cristo_redentor` é travada por **`dlc = dlc008`** e **`has_dlc_feature = rp1_content`** (*Colossus of the South*).
  * *Solução no mod:* **reaproveitar `building_cristo_redentor`**, mas **substituir `je_cristo_redentor`** (override `REPLACE:` ou absorção em `brz_grandes_obras_je`) **sem trava de DLC**.
* **Fervor cultural brasileiro:** `je_brazilian_nation_building` ([02_brazilian_nation_building.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/journal_entries/02_brazilian_nation_building.txt)) usa `cu:brazilian.culture_current_fervor >= 65` para integrar `cu:paulista`, `cu:sulista`, `cu:nordestino` e `cu:amazonic`. Nossa JE cultural dialoga diretamente com isso via `country_education_fervor_add`.
* **JEs nativas de arte:** `je_romanticism`, `je_realism`, `je_camera` e `je_film` ([00_art_jes.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/journal_entries/00_art_jes.txt)) usam `building_art_academy` e seus PMs.
* **Mapa (`state_regions`):** em [07_south_america.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/map_data/state_regions/07_south_america.txt) existe `STATE_GOIAS`, mas **não existe `STATE_TOCANTINS`**. Portanto, **Palmas** entra como bônus temporário em **`STATE_GOIAS`**.
* **Tecnologias verificadas (v1.15.3):** `railways`, `reinforced_concrete`, `pneumatic_tools`, `electrical_generation`, `radio`, `urbanization`, `romanticism`, `mass_communication`, `modern_sewerage`, `realism`, `steel_frame_buildings`, `camera`, `philosophical_pragmatism`, `elevator`, `central_planning`, `psychoanalysis`, `film`.

### 2.2 Monumentos e overrides já presentes no mod
* [14_new_monuments.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/buildings/14_new_monuments.txt): `building_ouro_preto` (`STATE_MINAS_GERAIS`), `building_teatro_amazonas` (`STATE_AMAZONAS`, `rubber_mastication`) e `building_brasilia` (`STATE_GOIAS`, `central_planning`).
* [mod_monuments.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/production_methods/mod_monuments.txt): já aplica `REPLACE:pm_default_building_cristo_redentor` (`state_migration_pull_mult = 0.25`, `country_prestige_add = 50`) — **ajuste aprovado:** reduzir `state_migration_pull_mult` para **`0.20`** para balancear o acúmulo de atração migratória.
* [14_new_monuments.txt (PMs)](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/production_methods/14_new_monuments.txt): `pm_default_building_brasilia` concede `country_prestige_add = 25`, `building_government_administration_throughput_add = 0.1`, `country_authority_add = 50` *(country-scoped, workforce-scaled)*.

---

## 3. JE 1 — `brz_grandes_obras_je` *(Belle Époque Tropical, Estações & Cidades Planejadas)*

### 3.1 Ativação e Conclusão
* **Grupo:** `je_group_brmod`.
* **Visível (`is_shown_when_inactive`):** `c:BRZ ?= this` (enquanto não tiver concluído todos os marcos).
* **Ativação (`possible`):**
  * `c:BRZ ?= this`
  * `OR`: `has_technology_researched = railways` **ou** `has_technology_researched = modern_sewerage`.
* **Conclusão (`complete`):** sem bônus extra de encerramento — cada botão/obra já entrega seu próprio modificador modesto. A JE permanece aberta até o jogador concluir os marcos das 3 frentes (ou os 7 marcos principais, deixando `Brasília`/`Palmas` como botões *late-game* quando `central_planning` for pesquisada).

---

### 3.2 Frente 1 — Reforma da Capital *(Belle Époque Tropical — RJ)*

| Botão / Marco | Requisitos (`possible`) | Custo / Atrito temporário | Efeito *(modesto)* |
| :--- | :--- | :--- | :--- |
| **`brz_obras_av_central_btn`**<br>*(Abertura da Av. Central / "Bota-Abaixo")* | • `STATE_RIO_DE_JANEIRO` com `building_urban_center >= 10`<br>• `has_technology_researched = modern_sewerage` **ou** `steel_frame_buildings` | • `add_radicals` moderado no estrato baixo em `STATE_RIO_DE_JANEIRO`<br>• **`+8`** em `parlamento_tensao_bar` *(se ativa)*<br>• **`brz_obras_bota_abaixo_rescaldo_m`** por **2 anos (`730 dias`)**: `state_turmoil_effects_mult = 0.10`, `state_construction_mult = -0.05` (RJ) | **Permanente (RJ):**<br>`brz_obras_av_central_m`:<br>`state_infrastructure_add = 8`<br>`state_migration_pull_mult = 0.05` *(reduzido de `0.08`)* |
| **`brz_obras_bondinho_btn`**<br>*(Bondinho do Pão de Açúcar — absorve `bondinho`)* | • `STATE_RIO_DE_JANEIRO` com `total_urbanization >= 15`<br>• `has_technology_researched = steel_frame_buildings` | • Evento narrativo curto *(sem penalidade)* | **Permanente (RJ):**<br>`brz_obras_bondinho_m`:<br>`state_migration_pull_mult = 0.05` *(reduzido de `0.06`)*<br>**País:** `country_prestige_add = 5` |
| **Cristo Redentor**<br>*(Override sem trava de DLC de `je_cristo_redentor`)* | • `STATE_RIO_DE_JANEIRO`<br>• `has_technology_researched = pneumatic_tools`<br>• `has_technology_researched = reinforced_concrete`<br>• `NOT = { has_law_or_variant = law_type:law_state_atheism }` | • Construção da maravilha (`construction_cost_monument`) | **Desbloqueia `building_cristo_redentor`** *(reaproveita o monumento vanilla e o `pm_default_building_cristo_redentor` do mod, com `state_migration_pull_mult` ajustado de `0.25` para **`0.20`**)* + **bônus temáticos sem atrito** conforme desfecho religioso *(Seção 6)* |

> **Regra do override do Cristo Redentor:** em `common/journal_entries/`, substituir `je_cristo_redentor` removendo `dlc = dlc008` e `has_dlc_feature = rp1_content`, mantendo a verificação de `STATE_RIO_DE_JANEIRO`, `pneumatic_tools`, `reinforced_concrete` e `NOT = { has_law_or_variant = law_type:law_state_atheism }`. O evento de conclusão de `building_cristo_redentor` também passa a funcionar para qualquer jogador (com ou sem DLC).

---

### 3.3 Frente 2 — Estações Ferroviárias *(Absorve Decisões Antigas)*

As decisões `central_brasil`, `estacao_luz`, `central_bh` e `estrada_real` viram botões dentro da JE, com modificadores recalibrados para manter o padrão modesto:

| Botão | Estado-alvo | Requisitos (`possible`) | Efeito permanente | Efeito temporário *(3 anos / 1095 dias)* |
| :--- | :--- | :--- | :--- | :--- |
| **`brz_obras_central_brasil_btn`**<br>*(Central do Brasil)* | `STATE_RIO_DE_JANEIRO` | `building_railway >= 5` em RJ | `brz_estacao_ferro_m`:<br>`state_infrastructure_add = 5` | `brz_obras_canteiro_m`:<br>`state_construction_mult = 0.10` |
| **`brz_obras_estacao_luz_btn`**<br>*(Estação da Luz)* | `STATE_SAO_PAULO` | `building_railway >= 5` em SP | `brz_estacao_ferro_m`:<br>`state_infrastructure_add = 5` | `brz_obras_canteiro_m`:<br>`state_construction_mult = 0.10` |
| **`brz_obras_central_bh_btn`**<br>*(Central de BH)* | `STATE_MINAS_GERAIS` | `building_railway >= 5` em MG | `brz_estacao_ferro_m`:<br>`state_infrastructure_add = 5` | `brz_obras_canteiro_m`:<br>`state_construction_mult = 0.10` |
| **`brz_obras_estrada_real_btn`**<br>*(Estrada Real RJ–MG)* | `STATE_RIO_DE_JANEIRO` e `STATE_MINAS_GERAIS` | *Central do Brasil* e *Central de BH* concluídas | **RJ e MG:** `brz_estrada_real_m` (`state_infrastructure_add = 5`)<br>**MG:** `brz_estrada_real_ouro_m` (`building_gold_mine_throughput_add = 0.08` — *reduzido do `0.15` antigo*) | — |

> **Impacto cruzado com Economia:** se `amendment_malha_estatal` ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)) estiver ativa ao clicar em qualquer estação, o estado recebe também `brz_obras_integracao_estatal_m` por **3 anos** (`state_market_access_price_impact = 0.03`).

---

### 3.4 Frente 3 — Cidades Planejadas *(Marcha para o Oeste)*

Todas as cidades planejadas concedem **bônus temporários de estado (5 anos / 1825 dias)** — sem mudança de capital. **Brasília** adicionalmente **desbloqueia a maravilha `building_brasilia`**. **Palmas** é aplicada como *flavor* tardio em `STATE_GOIAS` (já que `STATE_TOCANTINS` não existe no mapa).

| Botão / Cidade | Estado-alvo | Requisitos (`possible`) | Modificador temporário *(5 anos)* | Extra |
| :--- | :--- | :--- | :--- | :--- |
| **`brz_cidade_bh_btn`**<br>*(Belo Horizonte — 1897)* | `STATE_MINAS_GERAIS` | • `has_technology_researched = railways`<br>• `has_technology_researched = steel_frame_buildings` **ou** `modern_sewerage` | `brz_cidade_bh_m`:<br>`state_construction_mult = 0.10`<br>`state_migration_pull_mult = 0.10`<br>`state_infrastructure_add = 5` | Evento narrativo sobre a substituição simbólica de Ouro Preto e o plano de Aarão Reis |
| **`brz_cidade_goiania_btn`**<br>*(Goiânia — 1933)* | `STATE_GOIAS` | • `has_technology_researched = reinforced_concrete`<br>• `building_railway >= 2` em GO | `brz_cidade_goiania_m`:<br>`state_construction_mult = 0.10`<br>`state_migration_pull_mult = 0.12`<br>`building_group_bg_agriculture_throughput_add = 0.05` | Evento narrativo sobre a *Marcha para o Oeste* e o plano Art Déco de Atílio Correia Lima; se `brz_questao_militar_je` ativa, **`+4`** em `brz_mil_consolidacao_bar` |
| **`brz_cidade_brasilia_btn`**<br>*(Brasília — pós-1936, alt-history)* | `STATE_GOIAS` | • `has_technology_researched = central_planning`<br>• Botão *Goiânia* concluído | `brz_cidade_brasilia_m`:<br>`state_construction_mult = 0.12`<br>`state_migration_pull_mult = 0.15` | **Seta `brz_brasilia_unlocked = yes`**, liberando a construção de **`building_brasilia`** *(sem mudar a capital)*; se `brz_questao_militar_je` ativa, **`+4`** em `brz_mil_consolidacao_bar` |
| **`brz_cidade_palmas_btn`**<br>*(Palmas — pós-1936, flavor tardio)* | `STATE_GOIAS` *(sem `STATE_TOCANTINS`)* | • `has_technology_researched = central_planning`<br>• Botão *Brasília* concluído | `brz_cidade_palmas_m`:<br>`state_infrastructure_add = 5`<br>`state_migration_pull_mult = 0.08` | Evento narrativo de *flavor* sobre a interiorização tardia do Brasil Central |

> **Nota sobre `building_brasilia`:** em [14_new_monuments.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/buildings/14_new_monuments.txt), adicionar `has_variable = brz_brasilia_unlocked` no `possible` / `can_build_government` para que a maravilha seja efetivamente destravada pelo botão da JE.

---

## 4. JE 2 — `brz_cultura_je` *(Das Letras Românticas à Antropofagia)*

### 4.1 Estrutura e Ativação
* **Formato:** **escada linear de 4 marcos** (`brz_cultura_bar`, discreta `0 → 4`, iniciando em `0`).
* **Grupo:** `je_group_brmod`.
* **Visível (`is_shown_when_inactive`):** `c:BRZ ?= this` (enquanto não concluiu os 4 marcos).
* **Ativação (`possible`):**
  * `c:BRZ ?= this`
  * `has_technology_researched = romanticism`
  * `any_scope_state = { any_scope_building = { is_building_type = building_art_academy level >= 1 } }`
* **Progressão:** cada botão de marco só é liberado quando o **marco anterior** tiver sido concluído (escada linear). Ao clicar, soma **`+1`** em `brz_cultura_bar` e dispara um evento narrativo curto onde o jogador escolhe entre **2 tipos de bônus modestos**.
* **Conclusão (`complete`):** `brz_cultura_bar >= 4` *(sem bônus adicional além da escolha do 4º marco)*.

---

### 4.2 Os 4 Marcos Lineares e Escolhas de Bônus

| # | Marco (Botão) | Requisitos (`possible`) | Opção A — **Identidade / Prestígio** | Opção B — **Acadêmica / Cultural** |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **`brz_cultura_romantismo_btn`**<br>*(Romantismo & Indianismo — Alencar, Gonçalves Dias)* | • `has_technology_researched = romanticism`<br>• `building_art_academy >= 1` (no país) | **`brz_cultura_romantismo_a_m`** *(permanente)*:<br>`country_education_fervor_add = 5`<br>`country_prestige_add = 5`<br>+ **`+1`** aprovação `ig_intelligentsia` *(3 anos)* | **`brz_cultura_romantismo_b_m`** *(permanente)*:<br>`building_art_academy_throughput_add = 0.04` *(país)* |
| **2** | **`brz_cultura_realismo_btn`**<br>*(Realismo & ABL — Machado de Assis; absorve `academia_letras_je`)* | • Barra `>= 1`<br>• `has_technology_researched = realism`<br>• `building_art_academy >= 3` (no país) | **`brz_cultura_realismo_a_m`** *(permanente)*:<br>`country_prestige_add = 10`<br>**RJ:** `state_migration_pull_mult = 0.03` *(permanente)* | **`brz_cultura_realismo_b_m`** *(permanente)*:<br>`country_society_tech_research_speed_mult = 0.02`<br>`building_art_academy_throughput_add = 0.04` *(país)*<br>+ se `je_matter_of_slavery` ativa: **`+2`** em `brz_abolitionist_target_bias` |
| **3** | **`brz_cultura_pre_modernismo_btn`**<br>*(Pré-Modernismo: O Brasil Real — Euclides da Cunha, Lima Barreto, Lobato)* | • Barra `>= 2`<br>• `has_technology_researched = mass_communication` **ou** `camera`<br>• `building_art_academy >= 4` (no país) | **`brz_cultura_pre_mod_a_m`** *(permanente)*:<br>`country_education_fervor_add = 5`<br>*(narrativa reativa a `brz_patrimonialismo_je`, `brz_saude_je`, `brz_nordeste_je` — `brz_ifocs_done` / `brz_sf_transposicao_done` / `brz_grande_seca` — e romarias/Canudos)* | **`brz_cultura_pre_mod_b_m`** *(permanente)*:<br>`country_society_tech_research_speed_mult = 0.01`<br>*(+ **`-2`** tensão em `parlamento_tensao_bar`, se ativa)* |
| **4** | **`brz_cultura_semana_22_btn`**<br>*(Semana de Arte Moderna & Antropofagia — absorve `semana_arte_moderna_je`)* | • Barra `>= 3`<br>• `has_technology_researched = film` **ou** `psychoanalysis`<br>• `STATE_SAO_PAULO` com `building_art_academy >= 5` | **Vanguarda Antropofágica (`brz_cultura_antropofagia_m`):**<br>`country_prestige_add = 10`<br>`country_society_tech_research_speed_mult = 0.02`<br>+ **`-1`** aprovação `ig_landowners` e `ig_devout` *(3 anos)* | **Síntese Acadêmica (`brz_cultura_sintese_m`):**<br>`building_art_academy_throughput_add = 0.05`<br>`country_prestige_add = 5`<br>*(sem atrito político)* |

> **Checagem de teto máximo acumulado (JE 2 completa):**
> * `country_prestige_add`: no máximo **`+25`** *(contra `+35` somado de `academia_letras_m` `+25` + `semana_arte_moderna_m` `+10` antigos)*.
> * `country_society_tech_research_speed_mult`: no máximo **`+0.05`** *(5% — reduzido de `+0.07` para calibrar com Educação/Religião)*.
> * `building_art_academy_throughput_add`: no máximo **`+0.13`** *(13%)*.
> * `country_education_fervor_add`: no máximo **`+10`** *(ajuda organicamente em `je_brazilian_nation_building`)*.

---

## 5. Destino dos Arquivos Antigos do Mod

| Arquivo / ID atual | O que acontece |
| :--- | :--- |
| `bondinho` (`brasil_mod_decisions.txt` + `bondinho_m`) | **Removido** → vira `brz_obras_bondinho_btn` em `brz_grandes_obras_je`. |
| `central_brasil`, `central_bh`, `estacao_luz`, `estrada_real` (`brasil_mod_decisions.txt`) | **Removidos** → viram botões da Frente 2 em `brz_grandes_obras_je`. |
| `je_cristo_redentor` (vanilla `02_cristo_redentor.txt`) | **Substituído (`REPLACE:`)** no mod para remover `dlc = dlc008` e `has_dlc_feature = rp1_content`, mantendo `building_cristo_redentor` e `pm_default_building_cristo_redentor`. |
| `academia_letras_je.txt` e `events/academia_letras.txt` | **Removidos** → absorvidos pelo Marco 2 de `brz_cultura_je`. |
| `semana_arte_moderna_je.txt` e `events/semana_arte_moderna.txt` | **Removidos** → absorvidos pelo Marco 4 de `brz_cultura_je`. |
| `building_teatro_amazonas`, `building_ouro_preto`, `building_brasilia` (`14_new_monuments.txt`) | **Mantidos** (`building_brasilia` passa a exigir `has_variable = brz_brasilia_unlocked`). |
| `palacio_itamaraty` e `arquivos_museu_nacional` (`brasil_mod_decisions.txt`) | **Mantidos** (ou podem ser reavaliados separadamente). |

---

## 6. Sinergias com Outras Frentes do Mod

* **Saúde ([design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)):**
  * Concluir **Av. Central / *"Bota-Abaixo"*** **reduz** a chance de novos surtos de *Febre Amarela* em `STATE_RIO_DE_JANEIRO` (efeito higienista); se ocorrer junto à **Revolta da Vacina**, soma atrito extra (mais radicais / `+3` tensão).
  * No **Marco 3 (*Pré-Modernismo*)**, se `brz_saude_je` ainda estiver aberta, escolher o marco concede **`+5` a `+8` pontuais** em `brz_chagas_bar` e `brz_malaria_bar` (pressão pelo saneamento rural).
* **Educação ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)):** a rota **Bacharelista** já concede `building_art_academy_throughput_add` (`+10%` pleno / `+5%` meio-termo), reforçando naturalmente a JE cultural. Em contrapartida, ativar os marcos *Romantismo* ou *Realismo/ABL* soma **`+4`** pontuais em `brz_bachareis_bar` (se `brz_educacao_dilema_je` estiver aberta); e fundar **Belo Horizonte** (`brz_cidade_bh_btn`) concede bônus opcional temporário (`+5%` construção em `MG` por 2 anos) ao ativar **UFMG** (sem ser requisito).
* **Patrimonialismo ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)):** `brz_patrimonialismo_m` reduz `state_construction_mult`, tornando a execução das grandes obras mais sentida até a reforma do Estado; o *Pré-Modernismo* (Lima Barreto) também referencia o patrimonialismo ainda ativo.
* **Economia ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)):** `amendment_malha_estatal` dá sinergia local de `state_market_access_price_impact = 0.03` (3 anos) ao construir as estações ferroviárias.
* **Parlamentarismo às Avessas ([design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** o *"Bota-Abaixo"* soma **`+8`** em `parlamento_tensao_bar`; a escolha acadêmica/crítica no *Pré-Modernismo* reduz **`-2`**.
* **Construção da Nação (`je_brazilian_nation_building` vanilla):** o bônus `country_education_fervor_add` da rota Identidade/Prestígio em `brz_cultura_je` ajuda a elevar o *fervor* brasileiro para integrar as culturas regionais.
* **Pós-Abolição & Escravidão ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)):**
  * Acionar **Av. Central / "Bota-Abaixo"** dá impulso pontual em **`Integração Precária`** se `ex_escravos_je` ainda estiver aberta (expulsão da população pobre/negra para os morros).
  * Escolher **Realismo & ABL** (Marco 2, Opção B) soma **`+2`** em **`brz_abolitionist_target_bias`** se `je_matter_of_slavery` ainda estiver ativa.
  * Escolher **Vanguarda Antropofágica** (Marco 4, Opção A) dá impulso pontual em **`Integração Plena`** se `ex_escravos_je` ainda estiver aberta.
* **Exército ([design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)):**
  * **Av. Central / *"Bota-Abaixo"*** e *Revolta da Vacina* se conectam ao evento-ponte opcional **Revolta da Praia Vermelha (1904)** (`+8` ou `-8` em `brz_mil_social_bar` se `brz_questao_militar_je` ativa).
  * **Cidades Planejadas (`Goiânia` e `Brasília`):** se `brz_questao_militar_je` ainda estiver ativa, cada uma soma **`+4`** em **`brz_mil_consolidacao_bar`** *(dimensão geopolítica de interiorização da Marcha para o Oeste)*.
* **Nordeste ([design_nordeste_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_nordeste_brasil.md)):**
  * **Marco 3 (`Pré-Modernismo`)** reage diretamente a `brz_ifocs_done`, `brz_sf_transposicao_done` e ocorrências de `brz_grande_seca` (*Os Sertões*, Euclides da Cunha).
* **Religião ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)):**
  * **`je_cristo_redentor` (apenas bônus, sem atritos):** no evento de conclusão da maravilha, o desfecho religioso concede um bônus temático **sem penalidades**:
    * **Ultramontana:** `ig_devout` **`+2`** aprovação *(3 anos)*.
    * **Igreja Social:** `ig_devout` **`+1`** aprovação *(3 anos)* + leve alívio de `turmoil` em `STATE_RIO_DE_JANEIRO` *(3 anos)*.
    * **Secularismo:** celebração cívico-cultural (`+5` prestígio pontual, sem atrito com `ig_devout`).
  * **Marco 3 (`Pré-Modernismo`)** dialoga com o evento de **Romarias e Catolicismo Popular (Canudos / Padre Cícero)**.
  * **Marco 4 (`Antropofagia` — Opção A)** mantém o leve atrito com `ig_devout` (`-1` aprovação por 3 anos).
* **Nota de balanceamento (`state_migration_pull_mult` calibrado):** `building_cristo_redentor` reduzido de `+25%` para **`+20%`**, `Av. Central` de `+8%` para **`+5%`** e `Bondinho` de `+6%` para **`+5%`**, equilibrando o acúmulo com `je_south_america_migration`, `je_brz_post_abolition_immigration` e a erradicação da Febre Amarela (`+4%`).

---

## 7. Ordem de Implementação Prevista

1. `common/scripted_progress_bars/brz_urbanizacao_cultura_bars.txt` (`brz_cultura_bar`, `0–4`).
2. `common/static_modifiers/brz_urbanizacao_cultura_modifiers.txt` (modificadores da Reforma da Capital, Estações, 4 Cidades Planejadas e 8 opções da escada cultural).
3. `common/scripted_buttons/brz_urbanizacao_cultura_buttons.txt` (botões das 3 frentes de `brz_grandes_obras_je` + 4 botões lineares de `brz_cultura_je`).
4. `common/journal_entries/brz_urbanizacao_cultura_je.txt` (`brz_grandes_obras_je`, `brz_cultura_je` e override `REPLACE:je_cristo_redentor` sem trava de DLC).
5. Ajuste em `common/production_methods/mod_monuments.txt` (`pm_default_building_cristo_redentor`: reduzir `state_migration_pull_mult` de `0.25` para **`0.20`**).
6. Ajuste em `common/buildings/14_new_monuments.txt` (`building_brasilia` exigindo `has_variable = brz_brasilia_unlocked`).
7. `events/brz_urbanizacao_cultura_events.txt` (eventos de Av. Central, Bondinho, estações, 4 cidades planejadas, conclusão do Cristo Redentor reativa à Religião e 4 marcos culturais com opções A/B).
8. Remoção das entradas antigas (`bondinho`, `central_brasil`, `central_bh`, `estrada_real`, `estacao_luz`, `academia_letras_je`, `semana_arte_moderna_je`).
9. Localização em `localization/braz_por/brz_urbanizacao_cultura_l_braz_por.yml` e `localization/english/brz_urbanizacao_cultura_l_english.yml`.

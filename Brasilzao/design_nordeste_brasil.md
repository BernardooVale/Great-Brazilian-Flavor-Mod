# Design Document — Declínio e Reconstrução do Nordeste (`pdx_106198`)

Documento de especificação técnica e balanceamento para a mecânica do **Declínio do Nordeste** no mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

A proposta substitui o modificador ocioso `grande_seca_m` e o bônus estático inicial do Rio São Francisco por uma **Journal Entry sistêmica (`brz_nordeste_je`)** baseada em:
1. **Desgaste progressivo da economia tradicional** (brando em 1836, agravado após a **Lei Eusébio de Queirós** e o tráfico interprovincial já existente em `brz_slavery_mod.3`).
2. **Conjuntura externa (Boom do Algodão)** vinculada à Guerra Civil Americana.
3. **Secas nativas (`drought`) e condição climática customizada (`brz_grande_seca`)** disparadas por pulso aleatório ponderado, com efeito visual real no mapa.
4. **Dois caminhos viáveis:** *deixar o declínio seguir* (concentração econômica e demográfica no Centro-Sul/Amazônia) ou *reconstruir e ressignificar o Nordeste* (São Francisco em 3 estágios até a **Transposição**, **IOCS/IFOCS** e **Polos Urbanos de Indústria Leve**).

> **Princípio de balanceamento:** os modificadores de `MAPI` são propositalmente mantidos em **`+0.05`** (em vez de `+0.10`) para evitar empilhamento excessivo acima de 100% com outros bônus do mod (`baia_de_todos_santos`, `bovespa_m`, tecnologia e leis). O foco é **diferenciação regional real e escolhas estratégicas**, não bônus gratuitos.

---

## 1. Base Histórica e Historiográfica

A literatura econômica e social explica o declínio do Nordeste no século XIX como o encontro de quatro fatores estruturais:

* **Perda de termos de troca e "atrofiamento" (*Celso Furtado* — *Formação Econômica do Brasil*):**
  * **Açúcar:** concorrência caribenha (Cuba) e do açúcar de beterraba europeu derrubou preços internacionais. Os engenhos entraram na "armadilha da quantidade": dobravam o volume produzido apenas para manter a receita estagnada, desgastando solos e renda.
  * **Algodão:** superado pela escala do Sul dos EUA, com apenas um **boom efêmero durante a Guerra Civil Americana (1861–1865)** seguido de colapso de preços.
  * **Resultado interno:** sem alternativas urbanas/industriais, o excedente populacional refluiu para o interior em uma pecuária de subsistência de baixa produtividade.
* **Tráfico interprovincial (*Robert Slenes, Hebe Mattos, Sidney Chalhoub*):**
  * Após 1850 (Lei Eusébio de Queirós), senhores endividados venderam mais de 200 mil cativos para RJ/SP/MG. Foi alívio de caixa imediato para as elites locais, mas **descapitalizou a capacidade produtiva** dos engenhos no médio prazo.
* **Periferização política (*Evaldo Cabral de Mello* — *O Norte Agrário e o Império, 1871–1889*):**
  * Perda de peso orçamentário e político das províncias do "Norte Agrário" diante da hegemonia do Centro-Sul cafeeiro.
* **Secas, retirantes e obras públicas (*Gerald Greenfield, María Verónica Secreto, Tyrone Cândido, Marcus Vinicius Queiroz*):**
  * A **Grande Seca de 1877–1879** matou 400–500 mil pessoas, quadruplicou Fortaleza e impulsionou a migração em massa para o **Ciclo da Borracha na Amazônia** (incluindo a Madeira-Mamoré).
  * No Império predominou o improviso (frentes de trabalho e socorros de emergência, apesar dos debates técnicos de **André Rebouças**). Na República surgiram **IOCS (1909)** e **IFOCS (1919)** (embrião do DNOCS) — frequentemente capturados pelo coronelismo (*"indústria da seca"*).

---

## 2. Escopo Geográfico

O recorte abrange os **6 estados do semiárido e da zona açucareira/algodoeira clássica**, **excluindo `STATE_MARANHAO`** (historicamente mais ligado à Amazônia/Norte):

| Estado | `state_region` | Traits atuais no mod ([gbf_south_america_traits.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/state_traits/gbf_south_america_traits.txt)) | Papel no arco |
| :--- | :--- | :--- | :--- |
| **Bahia** | `STATE_BAHIA` | `reconcavo`, `mata_atlantica`, `sertao`, `sao_francisco_river`, `baia_de_todos_santos` | Polo açucareiro/portuário, São Francisco, Recôncavo e Medicina |
| **Pernambuco** | `STATE_PERNAMBUCO` | `sertao`, `mata_atlantica`, `sao_francisco_river` | Polo açucareiro/têxtil, São Francisco e Direito do Recife |
| **Ceará** | `STATE_CEARA` | `sertao` | Epicentro da Grande Seca, algodão e pioneirismo abolicionista |
| **Paraíba** | `STATE_PARAIBA` | `sertao`, `mata_atlantica` | Zona açucareira + algodão e semiárido |
| **Rio Grande do Norte** | `STATE_RIO_GRANDE_DO_NORTE` | `sertao`, `mata_atlantica` | Zona açucareira + algodão e semiárido |
| **Piauí** | `STATE_PIAUI` | `sertao` | Pecuária e interior do semiárido |

> **Atenção técnica:** `STATE_SAO_PAULO` e `STATE_RIO_DE_JANEIRO` também possuem `state_trait_mata_atlantica` em [07_south_america.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/map_data/state_regions/07_south_america.txt). Portanto, **não** devemos alterar o `state_trait_mata_atlantica` original; criaremos um trait separado (`state_trait_mata_atlantica_desgastada`) aplicado **apenas** em `BA`, `PE`, `PB` e `RN`.

---

## 3. Evolução dos `state_traits`

### 3.1 Rio São Francisco (3 estágios — `BA` e `PE`)

Substitui o valor atual de `+20` de infraestrutura logo em 1836 por uma progressão estilo JE da Amazônia ([02_amazonas.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/journal_entries/02_amazonas.txt)):

| Estágio | Chave | Nome sugerido | Modificadores |
| :---: | :--- | :--- | :--- |
| **1 (1836)** | `state_trait_sao_francisco_river` | Rio São Francisco (Trecho Encachoeirado) | `state_infrastructure_add = 5` |
| **2** | `state_trait_sao_francisco_navegavel` | Rio São Francisco (Navegação a Vapor) | `state_infrastructure_add = 15`<br>`state_market_access_price_impact = 0.05` |
| **3** | `state_trait_sao_francisco_transposicao` | Rio São Francisco (Irrigação e Transposição) | `state_infrastructure_add = 25`<br>`state_market_access_price_impact = 0.05`<br>`building_group_bg_agriculture_throughput_add = 0.10`<br>`building_group_bg_plantations_throughput_add = 0.05` |

* **Efeito nacional da Transposição (Estágio 3):** além do *upgrade* do trait em `BA` e `PE`, define a variável de país `brz_sf_transposicao_done = yes`, que **reduz a chance e a severidade das secas em todos os 6 estados do Nordeste** (`BA`, `PE`, `CE`, `PB`, `RN`, `PI`), representando os canais de integração hídrica (projeto alternativo de *late game*, anos 1910–1930).
* **Nota sobre `MAPI`:** mantido em `0.05` no Estágio 2 e no Estágio 3 (não sobe para `0.10`) para preservar margem segura frente aos demais bônus de `MAPI` do mod.

### 3.2 Mata Atlântica Desgastada (`BA`, `PE`, `PB`, `RN`)

| Fase | Trait no estado | Modificadores |
| :--- | :--- | :--- |
| **Original (1836)** | `state_trait_mata_atlantica` | `building_sugar_plantation_throughput_add = 0.20`<br>`building_group_bg_logging_throughput_add = 0.10` |
| **Desgaste pós-1850** | `state_trait_mata_atlantica_desgastada` | `building_sugar_plantation_throughput_add = -0.10`<br>`building_group_bg_logging_throughput_add = -0.05` |

* **Como ocorre a transição:**
  * **1836–1849 (declínio brando):** os estados ainda mantêm `state_trait_mata_atlantica`, mas recebem o modificador temporário/regional leve `brz_ne_estagnacao_branda_m` (`building_sugar_plantation_throughput_add = -0.10`, `state_migration_pull_mult = -0.05`) — resultando em um saldo ainda positivo, porém corroído.
  * **Após promulgar `law_eusebio_queiros` (ou em 1850+ com tráfico interprovincial ativo):** evento **O Esvaziamento dos Engenhos** substitui `state_trait_mata_atlantica` por `state_trait_mata_atlantica_desgastada` em `BA`, `PE`, `PB` e `RN`, e agrava a atração migratória (`state_migration_pull_mult = -0.15`), somando-se aos modificadores de exportação de escravos já existentes em `brz_slavery_mod.3`.
  * **Nota:** esse trait **não precisa** virar um "bônus de açúcar de volta" na reconstrução — a recuperação econômica aposta na **ressignificação urbana/industrial** (Seção 6.3), mantendo fiel a perda de competitividade dos engenhos tradicionais.

### 3.3 Sertão e Convivência com as Secas (`BA`, `PE`, `CE`, `PB`, `RN`, `PI`)

| Estágio | Chave | Modificadores |
| :--- | :--- | :--- |
| **Inicial (1836)** | `state_trait_sertao` *(já existente)* | `building_group_bg_ranching_throughput_add = 0.10`<br>`state_infrastructure_add = -5`<br>`building_group_bg_agriculture_throughput_add = -0.05`<br>`building_group_bg_plantations_throughput_add = -0.05` |
| **Pós-IFOCS** | `state_trait_sertao_irrigado` *(novo)* | `building_group_bg_ranching_throughput_add = 0.15`<br>`state_infrastructure_add = 0`<br>`building_group_bg_agriculture_throughput_add = 0.05`<br>`building_group_bg_plantations_throughput_add = 0` |

---

## 4. Secas Nativas e Condição Climática Customizada (`brz_grande_seca`)

Conforme verificado em [harvest_condition_types.md](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/harvest_condition_types/harvest_condition_types.md), a v1.15.3 permite criar uma **condição climática própria** em `common/harvest_condition_types/` com gráficos nativos de seca no mapa (`graphics = drought`).

### 4.1 Definição proposta: `brz_grande_seca`

```pdx
brz_grande_seca = {
    area_type = land
    has_animation = yes

    trigger = {
        any_scope_state = {
            OR = {
                has_state_trait = state_trait_sertao
                has_state_trait = state_trait_sertao_irrigado
            }
        }
    }

    incompatible_with = flood
    incompatible_with = torrential_rains
    incompatible_with = moderate_rainfall
    incompatible_with = drought

    range = {
        integer_range = {
            min = 2
            max = 3
        }
    }

    duration = {
        fixed_range = {
            min = 78   # ~1,5 ano
            max = 156  # ~3 anos
        }
    }

    modifier = {
        # Throughput agrário e pecuário (multiplicado pela intensidade)
        building_group_bg_agriculture_throughput_add = -0.10
        building_group_bg_plantations_throughput_add = -0.08
        building_group_bg_ranching_throughput_add = -0.10

        # Infraestrutura e subsistência
        building_group_bg_agriculture_infrastructure_usage_mult = 0.10
        building_group_bg_plantations_infrastructure_usage_mult = 0.10
        state_peasants_consumption_multiplier_add = 0.04

        # Impacto humano / êxodo
        state_mortality_mult = 0.03
        state_migration_pull_mult = -0.10
    }

    intensity = {
        fixed_range = {
            min = 3
            max = 6
        }
    }

    chance = {
        value = 0 # Disparada prioritariamente pelo pulso da JE para controle de ritmo
    }

    color = { 194 82 28 }
    icon = "gfx/interface/icons/harvest_condition_icons/drought.dds"
    map_texture = "gfx/map/map_painting/harvest_conditions_map_patterns/harvest_conditions_bad.dds"
    graphics = drought
}
```

### 4.2 Pulso aleatório e atenuação pelas obras

No `on_monthly_pulse` (ou `on_yearly_pulse`) de `brz_nordeste_je`, sorteia-se a chance de ocorrer:
* **Seca regional comum (`start_harvest_condition = drought`):** mantém o fenômeno nativo recorrente no semiárido.
* **A Grande Seca (`start_harvest_condition = brz_grande_seca`):** evento raro e devastador (com *cooldown* nacional de **10 a 15 anos**), disparando o evento narrativo **A Grande Seca** com 3 escolhas:
  1. **Socorros Públicos e Frentes de Trabalho:** custo temporário no orçamento (`country_expenses_add` ou modificador de gastos) → reduz mortalidade e radicais no epicentro (`state_mortality_mult = -0.06`, `state_radicals_from_sol_change_mult = -0.20` por 24 meses).
  2. **Fomentar Migração para a Amazônia:** estimula êxodo do Ceará/Sertão (`state_migration_pull_mult = -0.25` por 24 meses) e concede bônus temporário em `STATE_AMAZONAS`/`STATE_PARA` (`state_migration_pull_mult = 0.25`, `building_rubber_plantation_throughput_add = 0.05` por 36 meses).
  3. **Omissão Governamental:** sem custo fiscal imediato, mas agrava mortalidade, radicais e reduz a aprovação de `cu:nordestino` / prestígio (`country_prestige_add = -10`).

**Como as obras reduzem o risco/efeito:**

| Estágio de infraestrutura | Chance relativa de `brz_grande_seca` | Modificador atenuante em estados afetados |
| :--- | :---: | :--- |
| Sem obras | `100%` (base) | Penalidade integral |
| **IOCS/IFOCS ativa** (`brz_ifocs_done`) | **`-50%`** | `state_mortality_mult` compensado em `-0.02`, `state_food_security_add = 0.05` |
| **Transposição do São Francisco** (`brz_sf_transposicao_done`) | **`-60%`** *(acumulado: apenas ~20% da base)* | `building_group_bg_agriculture_throughput_add = +0.10`, `state_mortality_mult = -0.02` em **todos os 6 estados** |

---

## 5. Eventos Conjunturais

### 5.1 O Fôlego do Algodão (Guerra Civil Americana)
* **Gatilho:** `c:CSA` existe e está em guerra com `c:USA` (verificando apenas uma vez via variável global/de país `brz_cotton_boom_triggered`).
* **Efeito durante a guerra:** aplica `brz_boom_algodao_m` em `STATE_CEARA`, `STATE_PERNAMBUCO`, `STATE_PARAIBA` e `STATE_RIO_GRANDE_DO_NORTE`:
  * `building_cotton_plantation_throughput_add = 0.25`
  * `state_migration_pull_mult = 0.08`
* **Desfecho (ao fim da guerra civil):** remove `brz_boom_algodao_m` e aplica `brz_crise_algodao_m` por **48 meses**:
  * `building_cotton_plantation_throughput_add = -0.15`
  * `state_radicals_from_sol_change_mult = 0.10`
* *Intenção de design:* reproduz o ciclo histórico de euforia e ressaca sem depender de um *top 3* permanente sem fim.

### 5.2 O Esvaziamento dos Engenhos (pós-Eusébio de Queirós)
* **Gatilho:** **`NOT = { has_law = law_type:law_slave_trade }`** *(sem `_or_variant`, sincronizando com `brz_economia_dilema_je` e `brz_ref_codigo_comercial_btn` ao promulgar `law_eusebio_queiros`)* — ou `year >= 1852` com `brz_slavery_mod.3` já ocorrido.
* **Efeito:** remove `brz_ne_estagnacao_branda_m`, troca `state_trait_mata_atlantica` por `state_trait_mata_atlantica_desgastada` em `BA`, `PE`, `PB` e `RN`, e habilita oficialmente a pressão da **Questão do Nordeste** (caso a JE ainda não esteja ativa desde 1836).

---

## 6. Estrutura da Journal Entry (`brz_nordeste_je`)

### 6.1 Ativação e Conclusão
* **Ativação:** ativa desde **1836** para `c:BRZ` (com o quadro ainda brando, servindo como termômetro regional).
* **Botões (`scripted_button`):**
  1. `brz_sf_navegacao_btn` — *Navegação a Vapor no São Francisco*
  2. `brz_sf_transposicao_btn` — *Projeto de Transposição do São Francisco*
  3. `brz_ne_ifocs_btn` — *Criar a IFOCS (Obras Contra as Secas)*
  4. `brz_ne_polo_urbano_btn` — *Polos Urbanos e Indústria Leve no Nordeste* *(repetível para `BA`, `PE` e `CE`)*
* **Conclusão (Rota de Reconstrução):** atingir os 4 marcos (São Francisco no Estágio 3, IFOCS ativa e polos urbanos implantados em `BA`, `PE` e `CE`) remove os debuffs residuais e concede um pequeno bônus nacional de prestígio/coesão (`country_prestige_add = 15`, impulso em `cu:nordestino` se `je_brazilian_nation_building` estiver ativa).
* **Não conclusão (Rota Histórica — Deixar Acontecer):** não há *game over* nem punição artificial de encerramento; o jogador simplesmente economiza caixa/construção, aceita o fluxo migratório para o Sudeste e Amazônia, e convive com as secas e a menor relevância econômica regional.

### 6.2 Detalhamento dos Botões e Requisitos

| Botão | Requisitos | Custo / Efeito imediato | Recompensa |
| :--- | :--- | :--- | :--- |
| **`brz_sf_navegacao_btn`**<br>*(São Francisco — Estágio 2)* | • Possuir `STATE_BAHIA` e `STATE_PERNAMBUCO`<br>• Tecnologia: `steam_donkey` ou `railways`<br>• Pelo menos 1 nível de `building_railway` em `BA` ou `PE` | • Modificador temporário de investimento estatal (24 meses) | • Evolui `state_trait_sao_francisco_river` → `state_trait_sao_francisco_navegavel` em `BA` e `PE` (`+15` infra, `+0.05` `MAPI`) |
| **`brz_sf_transposicao_btn`**<br>*(São Francisco — Estágio 3)* | • `state_trait_sao_francisco_navegavel` ativo<br>• Tecnologia: `reinforced_concrete` ou `electrical_generation`<br>• `building_railway` nível ≥ 2 em `BA` **e** `PE` | • Modificador pesado de obra pública (36 meses) | • Evolui → `state_trait_sao_francisco_transposicao` em `BA` e `PE` (`+25` infra, `+0.05` `MAPI`, `+10%` agric., `+5%` plantações)<br>• Seta `brz_sf_transposicao_done = yes`: **reduz severidade/chance das secas nos 6 estados** |
| **`brz_ne_ifocs_btn`**<br>*(IFOCS — Obras Contra as Secas)* | • Tecnologia: `modern_sewerage` ou `steel_frame_buildings`<br>• `building_government_administration` nível ≥ 2 em `CE`, `PE` ou `BA`<br>• Burocracia positiva | • Custo burocrático/fiscal temporário (24 meses)<br>• Se **`brz_modernizacao_estatal_bar < 3`** *(ver Seção 7)*, dispara evento de **"Indústria da Seca"** com 2 escolhas | • Seta `brz_ifocs_done = yes`<br>• Evolui `state_trait_sertao` → `state_trait_sertao_irrigado` nos 6 estados<br>• Reduz em `50%` a chance de `brz_grande_seca` |
| **`brz_ne_polo_urbano_btn`**<br>*(Polos Urbanos e Indústria Leve — `BA`, `PE`, `CE`)* | • No estado alvo (`BA`, `PE` ou `CE`):<br>  - `building_urban_center` ≥ 3<br>  - `building_textile_mill` ≥ 3 **ou** `building_food_industry` ≥ 3<br>  - `building_railway` ≥ 1 | • Cooldown de 365 dias por uso<br>• Custo modesto de incentivo industrial (12 meses) | • Modificador permanente no estado (`brz_ne_polo_urbano_m` — ver abaixo) |

### 6.3 Bônus dos Polos Urbanos (chaves válidas v1.15.3)

Como `building_group_bg_light_industry_throughput_add` **não existe** em `01_building_modifier_types.txt` na v1.15.3, usamos **bônus diretos para as indústrias ligadas à matriz regional** + eficiência de construção de indústria leve (que **existe** no jogo base):

* **`brz_ne_polo_urbano_m` (permanente em `BA`, `PE` ou `CE` após o botão):**
  * `building_textile_mill_throughput_add = 0.12` *(algodão nordestino)*
  * `building_food_industry_throughput_add = 0.10` *(beneficiamento de açúcar/alimentos)*
  * `building_furniture_manufactory_throughput_add = 0.08` *(marcenaria/manufatura leve)*
  * `building_group_bg_light_industry_construction_efficiency_add = 0.10` *(estímulo à indústria leve)*
  * `state_migration_pull_mult = 0.10` *(freia o êxodo regional)*

*(Opcional: `brz_ne_polo_urbano_ba_m` pode dar leve destaque a `building_paper_mill_throughput_add` ou `building_glassworks_throughput_add` em `BA`, se quisermos diferenciar Salvador de Recife e Fortaleza.)*

---

## 7. Impactos Cruzados com Outros Sistemas do Mod

* **Escravidão & Pós-Abolição ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)):**
  * **Gatilho sincronizado:** `Esvaziamento dos Engenhos` usa `NOT = { has_law = law_type:law_slave_trade }` (sem `_or_variant`), disparando junto com `brz_economia_dilema_je` e `brz_ref_codigo_comercial_btn` ao promulgar `law_eusebio_queiros`; `brz_slavery_mod.3` (tráfico interprovincial) agrava a transição.
  * **Ceará pioneiro:** se `brz_grande_seca` atingir `STATE_CEARA` antes da Lei Áurea, soma **`+2` a `+4`** em **`brz_abolitionist_target_bias`** (acelerando o gatilho de `brz_slavery_mod.5`).
  * **Pós-abolição (`ex_escravos_je`):** `brz_grande_seca` ativa empurra **`Integração Precária` / `Segregação Extrema`**; concluir **Polos Urbanos**, **IFOCS** ou **Transposição** dá leve impulso em **`Integração Plena`** (emprego livre fora dos engenhos falidos).
* **Economia e Investimentos ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)):**
  * **Boom do Algodão:** soma **`+4` pontuais** (ou `+0.04`/mês enquanto ativo) em **`brz_cairu_bar`**, caso `brz_economia_dilema_je` ainda esteja aberta.
  * **Polos Urbanos (`brz_ne_polo_urbano_btn`):** cada polo concluído antes de fechar a JE 1 soma **`+4` pontuais** em **`brz_maua_bar`**.
  * **Malha Estatal (`amendment_malha_estatal`):** alivia o custo temporário das obras do São Francisco (ou concede `state_market_access_price_impact = 0.03` temporário por 3 anos nas obras nordestinas, espelhando as estações de Urbanização).
  * **Encilhamento (`brz_encilhamento_je`):** uma `brz_grande_seca` atingindo 2–3 estados pressiona organicamente o PIB e dificulta bater a meta trimestral.
* **Parlamentarismo às Avessas ([design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** concluir **IFOCS** ou **Transposição do São Francisco** reduz **`-5`** em `parlamento_tensao_bar` (vitória de integração nacional).
* **Patrimonialismo ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)):** criar a IFOCS com **`brz_modernizacao_estatal_bar < 3`** gera o evento **"A Indústria da Seca"** com 2 opções: **Combater o desvio** (perda de aprovação de `ig_landowners` e `+4` em `parlamento_tensao_bar`, mantendo a eficácia integral da IFOCS) ou **Tolerar os coronéis** (`+2` aprovação de `ig_landowners`, sem tensão política, mas com eficiência fiscal e redução de mortalidade atenuadas temporariamente).
* **Educação ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)):** concluir a rota **Técnica** (`brz_edu_tecnico_pleno_m` / `meio_m`) concede pequeno desconto de custo/duração em **`brz_sf_transposicao_btn`** e **`brz_ne_ifocs_btn`** (obras de engenharia hidráulica).
* **Religião ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)):** `brz_grande_seca` ativa empurra **`+0.05`/mês** em `brz_rel_social_bar` (solidariedade aos retirantes) e aumenta a chance de disparar o evento-ponte **Triângulo de Canudos / Catolicismo Popular** (conectando Nordeste, Religião, Exército e o Marco 3 de Cultura).
* **Cultura e Nação ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)):** concluir a reconstrução pode facilitar a integração de `cu:nordestino` em `je_brazilian_nation_building`; o **Marco 3 (`Pré-Modernismo`)** reage diretamente a `brz_ifocs_done`, `brz_sf_transposicao_done` e ocorrências de `brz_grande_seca` (*Os Sertões*, Euclides da Cunha).
* **Exército ([design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)):** escolher **Omissão Governamental** na `brz_grande_seca` soma **`+6`** em `brz_mil_politico_bias` (*Interventor*) e **`+4`** em `brz_mil_consolidacao_bar`. No evento **A Indústria da Seca** (IFOCS com `brz_modernizacao_estatal_bar < 3`), *tolerar os coronéis* aplica **`-4`** em `brz_mil_social_bias` (*Reacionário*); *combater o desvio* aplica **`+4`** (*Progressista*). A *Missão Rondon* (pós-consolidação) também dialoga com a engenharia/interiorização do São Francisco e IFOCS.

---

## 8. Arquivos a Criar / Modificar na Implementação

* **`common/state_traits/gbf_south_america_traits.txt`:** ajustar `state_trait_sao_francisco_river` para `+5` infra; adicionar `state_trait_sao_francisco_navegavel`, `state_trait_sao_francisco_transposicao`, `state_trait_mata_atlantica_desgastada` e `state_trait_sertao_irrigado`.
* **`common/harvest_condition_types/brz_harvest_conditions.txt`** *(novo)*: definir `brz_grande_seca` com `graphics = drought`.
* **`common/static_modifiers/brasil_mod_modifiers.txt`:** substituir/reaproveitar `grande_seca_m` e adicionar `brz_ne_estagnacao_branda_m`, `brz_boom_algodao_m`, `brz_crise_algodao_m`, `brz_ne_polo_urbano_m` e modificadores temporários de custo de obras/socorros.
* **`common/journal_entries/brz_nordeste_je.txt`** *(novo)*: JE `brz_nordeste_je` com pulso aleatório ponderado das secas.
* **`common/scripted_buttons/brz_nordeste_buttons.txt`** *(novo)*: os 4 botões (`brz_sf_navegacao_btn`, `brz_sf_transposicao_btn`, `brz_ne_ifocs_btn`, `brz_ne_polo_urbano_btn`).
* **`events/brz_nordeste_events.txt`** *(novo)*: eventos do *Fôlego do Algodão*, *Esvaziamento dos Engenhos*, *A Grande Seca*, *A Indústria da Seca* e conclusões dos projetos do São Francisco / IFOCS / Polos Urbanos.
* **`localization/braz_por/` e `localization/english/`:** chaves de localização para traits, `brz_grande_seca`, JE, botões, modificadores e eventos.

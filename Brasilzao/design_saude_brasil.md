# Design Document — Sistema de Saúde, Medicina Tropical e Vacinação (`pdx_106198`)

Documento de especificação técnica e balanceamento para o retrabalho do sistema de saúde pública brasileira no mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

A proposta substitui as três Journal Entries isoladas por data fixa (`oswaldo_cruz_je`, `carlos_chagas_je`, `revolta_vacina_je`), a decisão `ministerio_edu_saude` e o modificador ocioso `febre_amarela_m` por uma **única Journal Entry sistêmica (`brz_saude_je`)** sem datas *hardcoded*, acompanhada de:
1. **Duas leis-variante exclusivas do Brasil** (`parent =`): **Santas Casas de Misericórdia** (`law_brz_santas_casas`) e **Sistema Único de Saúde — SUS** (`law_brz_sus`).
2. **Três regiões geográficas customizadas** (`common/geographic_regions/`) que delimitam (e pintam no mapa) onde cada surto pode ocorrer.
3. **Quatro barras de pesquisa/erradicação (`0–100`)**: **Febre Amarela**, **Varíola**, **Malária** e **Doença de Chagas**.
4. **Quatro eventos independentes de dilema sanitário** (Campanha Obrigatória × Gradual — sem guerra civil na Revolta da Vacina).
5. **Quatro botões de institutos e expedições** com requisitos próprios, trazendo os grandes médicos brasileiros **apenas via eventos** (sem criar personagens/agitadores).

> **Princípio de balanceamento:** o foco desta mecânica é o ***flavor* histórico e a identidade do Brasil**, não bônus pesados. Todos os modificadores permanentes são **propositalmente modestos**.

---

## 1. Base Histórica e Historiográfica

* **Império — Santas Casas e controle portuário:** a assistência médica aos pobres dependia de irmandades religiosas e beneficentes (**Santas Casas de Misericórdia**), enquanto a ação estatal se concentrava em quarentenas portuárias para evitar que epidemias paralisassem o comércio e a imigração.
* **Primeira República — A "geração de ouro" da medicina tropical:** **Oswaldo Cruz** (Manguinhos/Fiocruz, 1900), **Vital Brazil** (Butantan, 1901), **Adolpho Lutz**, **Emílio Ribas** e **Carlos Chagas** (descoberta integral da Doença de Chagas em 1909) transformaram o Brasil em polo mundial de bacteriologia, soroterapia e entomologia médica.
* **Campanhas Urbanas e Revolta da Vacina (1904):** o combate vertical e autoritário à varíola e à febre amarela nos portos e na capital — somado ao *"Bota-Abaixo"* — gerou forte resistência popular, mas erradicou os grandes surtos urbanos.
* **Saneamento Rural (anos 1910):** as expedições de Carlos Chagas e Belisário Penna revelaram que o interior sofria com endemias crônicas (malária e Chagas), levando a ciência brasileira para além dos portos.
* **Legado (SUS — 1988):** como recompensa final alt-histórica/tardía por erradicar as quatro grandes doenças e construir sua rede científica, o país coroa essa trajetória com o **SUS**.

---

## 2. Estado Inicial do Brasil (1836, v1.15.3)

Verificado em [brz - brazil.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/history/countries/brz%20-%20brazil.txt) e [01_health_system.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/laws/01_health_system.txt):
* O Brasil começa **sem lei de saúde definida** (cai em **`law_no_health_system`**).
* Cadeia nativa de `lawgroup_health_system`:
  * `law_no_health_system` → `law_charitable_health_system` (`medical_degrees`) → `law_private_health_insurance` / `law_public_health_insurance` (`pharmaceuticals`).
* Tecnologias médicas relevantes em [30_society.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/technology/technologies/30_society.txt):
  * `medical_degrees` → `pharmaceuticals` → `quinine` (já desativa `state_trait_malaria` no jogo base) → `modern_sewerage` → `malaria_prevention` → `antibiotics`.

---

## 3. Leis Exclusivas do Brasil (`parent =`)

A v1.15.3 suporta nativamente leis-filhas via `parent =`, herdando automaticamente as posturas ideológicas dos IGs.

### 3.1 `law_brz_santas_casas` (Variante de `law_charitable_health_system`)
Substitui `law_charitable_health_system` **apenas para `c:BRZ`**.

* **Parent:** `law_charitable_health_system`
* **Visibilidade (`is_visible` / `can_enact`):** exclusiva do Brasil (`c:BRZ ?= this`). Na `law_charitable_health_system` original, adicionar `NOT = { c:BRZ ?= this }` via *override* ou substituição direta do grupo apenas se necessário para evitar duplicata na interface.
* **Desbloqueio:** `medical_degrees`.
* **Modificadores (comparado ao vanilla):**

| Modificador (v1.15.3) | `law_charitable_health_system` (vanilla) | `law_brz_santas_casas` |
| :--- | :---: | :---: |
| `country_institution_cost_institution_health_system_mult` | `-0.20` | **`-0.25`** *(forte apoio filantrópico)* |
| `state_mortality_mult` *(instituição)* | `-0.03` | **`-0.03`** |
| `interest_group_ig_devout_pol_str_mult` *(instituição)* | `+0.10` | **`+0.12`** *(irmandades católicas)* |
| `state_pollution_reduction_health_mult` *(instituição)* | `-0.10` | **`-0.10`** |
| `state_food_security_add` *(instituição)* | `+0.02` | **`+0.03`** *(assistência/caridade)* |

> *Bônus singelos: destaca o papel real das Santas Casas (um pouco mais baratas e solidárias, porém dando mais força à Igreja/`ig_devout`).*

### 3.2 `law_brz_sus` (Variante de `law_public_health_insurance`)
Recompensa final ao concluir as **4 barras (`100%`)** em `brz_saude_je`.

* **Parent:** `law_public_health_insurance`
* **Como é liberada / aplicada (regra híbrida):**
  * Ao concluir `brz_saude_je`, seta a variável `brz_saude_sus_unlocked = yes`.
  * **Se o Brasil já estiver em `law_public_health_insurance`:** troca **automaticamente** via `activate_law = law_type:law_brz_sus`.
  * **Caso contrário** (ex.: está em `law_brz_santas_casas`, `law_private_health_insurance` ou `law_no_health_system`): a lei `law_public_health_insurance` fica **ocultada/substituída** para o Brasil por `law_brz_sus`, cabendo ao jogador promulgá-la no Congresso.
* **Desbloqueio:** `pharmaceuticals` + `has_variable = brz_saude_sus_unlocked`.
* **Modificadores (comparado ao vanilla — modestos e exclusivos):**

| Modificador (v1.15.3) | `law_public_health_insurance` (vanilla) | `law_brz_sus` |
| :--- | :---: | :---: |
| `country_institution_cost_institution_health_system_mult` | `0` | **`-0.10`** *(rede pública/Fiocruz/Butantan)* |
| `state_mortality_mult` *(instituição)* | `-0.05` | **`-0.06`** |
| `state_pollution_reduction_health_mult` *(instituição)* | `-0.15` | **`-0.18`** |
| `state_standard_of_living_add` *(instituição)* | `+0.50` | **`+0.50`** |
| `state_migration_pull_mult` *(instituição)* | `0` | **`+0.01`** *(máx. `+0.05` no nível 5 — calibrado p/ evitar acúmulo excessivo)* |
| `state_pop_qualifications_mult` *(instituição)* | `0` | **`+0.02`** |

---

## 4. Regiões Geográficas Customizadas (Surtos no Mapa)

Em `common/geographic_regions/brz_saude_regions.txt` (usando os IDs validados em [07_south_america.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/map_data/state_regions/07_south_america.txt)), definimos **3 regiões** que determinam onde os surtos podem ocorrer e permitem destacar a área no mapa/tooltip:

| Região Geográfica | Estados (`state_regions`) | Doenças associadas |
| :--- | :--- | :--- |
| **`brz_saude_portos_region`** *(Portos e Litoral Urbano)* | `STATE_RIO_DE_JANEIRO`, `STATE_SAO_PAULO`, `STATE_BAHIA`, `STATE_PERNAMBUCO`, `STATE_PARA`, `STATE_MARANHAO` | **Febre Amarela** e **Varíola** |
| **`brz_saude_malaria_region`** *(Bacia Amazônica e Tropical Úmida)* | `STATE_AMAZONAS`, `STATE_PARA`, `STATE_ACRE`, `STATE_MATO_GROSSO`, `STATE_MARANHAO`, `STATE_PIAUI`, `STATE_CEARA`, `STATE_BAHIA` | **Malária** |
| **`brz_saude_chagas_region`** *(Interior e Sertão)* | `STATE_MINAS_GERAIS`, `STATE_GOIAS`, `STATE_BAHIA`, `STATE_MATO_GROSSO`, `STATE_PIAUI`, `STATE_CEARA`, `STATE_PARAIBA`, `STATE_RIO_GRANDE_DO_NORTE`, `STATE_PERNAMBUCO` | **Doença de Chagas** |

> *Nota sobre Varíola:* também pode atingir estados muito urbanizados fora do litoral (ex.: `STATE_MINAS_GERAIS` se `state_urbanization_rate` for alto), mas a região portuária mantém o foco claro no mapa.

---

## 5. JE Principal — `brz_saude_je` (A Luta Sanitária)

### 5.1 Ativação e Conclusão (Sem Datas Fixas)
* **Visível (`is_shown_when_inactive`):** `c:BRZ ?= this` (enquanto não tiver concluído `brz_saude_je`).
* **Ativação (`possible`):**
  * `c:BRZ ?= this`
  * **`OR`:**
    * `NOT = { has_law = law_type:law_no_health_system }` *(promulgou Santas Casas, Privada ou Pública)*, **OU**
    * `has_technology_researched = pharmaceuticals`.
* **Conclusão (`complete`):** todas as 4 barras atingem **`100`**:
  * `brz_febre_amarela_bar >= 100`
  * `brz_variola_bar >= 100`
  * `brz_malaria_bar >= 100`
  * `brz_chagas_bar >= 100`
* **Ao concluir:**
  * Remove definitivamente todos os modificadores de surto ativos no país.
  * Seta `brz_saude_sus_unlocked = yes`.
  * Aplica a regra híbrida do SUS (troca automática se já estiver em `law_public_health_insurance`; caso contrário, substitui na lista de leis).
  * Dispara evento narrativo de encerramento celebrando a consolidação da saúde pública brasileira.

---

### 5.2 As 4 Barras de Pesquisa e Erradicação (`0–100`)

Meta de ritmo: com instituição nível 2–3, alguns institutos ativados e 1–2 surtos ao longo da campanha, cada barra fecha em torno de **`+0.35` a `+0.80`/mês** (~10–22 anos por doença após o início, permitindo concluir todas com folga antes de 1936).

#### Fontes comuns (aplicam-se às 4 barras)
| Fonte | Ganho mensal |
| :--- | :---: |
| Base natural (se `institution_health_system >= 1`) | **`+0.05`** |
| Nível de `institution_health_system` | **`+0.04`** por nível *(teto `+0.20`)* |
| **Impacto cruzado — Educação:** possui `brz_edu_bachareis_pleno_m` | **`+0.08`** |
| **Impacto cruzado — Educação:** possui `brz_edu_bachareis_meio_m` | **`+0.04`** |
| `building_university` (níveis totais no país, a cada 5 níveis) | **`+0.02`** *(teto `+0.10`)* |
| **Surto ativo da própria doença** (em ≥ 1 estado do país) | **`+0.25`** *(urgência científica)* |
| Tecnologia `pharmaceuticals` pesquisada | **`+0.05`** |
| Tecnologia `modern_sewerage` pesquisada | **`+0.05`** |
| Tecnologia `antibiotics` pesquisada | **`+0.15`** |

#### Fontes específicas por doença
| Barra | Tecnologia específica | Botão / Instituto que acelera | Recompensa singela ao bater `100` *(modificador permanente no país)* |
| :--- | :--- | :--- | :--- |
| **`brz_febre_amarela_bar`** | `quinine` (`+0.05`) | **Manguinhos** (`+0.15`/mês) e **Serviço Sanitário de SP** (`+0.12`/mês) | `state_migration_pull_mult = 0.04`<br>`building_port_throughput_add = 0.03` |
| **`brz_variola_bar`** | `modern_sewerage` (`+0.05`) | **Manguinhos** (`+0.15`/mês) e **Instituto Butantan** (`+0.08`/mês) | `state_mortality_mult = -0.02`<br>`state_turmoil_effects_mult = -0.03` |
| **`brz_malaria_bar`** | `quinine` (`+0.10`) e `malaria_prevention` (`+0.15`) | **Expedição de Lassance** (`+0.12`/mês) e **Instituto Butantan** (`+0.08`/mês) | `building_group_bg_rubber_throughput_add = 0.05`<br>`building_group_bg_logging_throughput_add = 0.03` |
| **`brz_chagas_bar`** | `malaria_prevention` (`+0.08`) | **Expedição de Lassance** (`+0.18`/mês) | `building_group_bg_agriculture_throughput_add = 0.03`<br>`building_railway_throughput_add = 0.03` |

*(Além disso, a escolha **Obrigatória** no evento de cada doença adiciona **`+0.20`/mês** na barra correspondente, contra **`+0.08`/mês** na escolha **Gradual** — detalhado na seção 7.)*

---

## 6. Surtos Regionais (Surtos Temporários)

A cada **18–30 meses** (enquanto houver pelo menos uma doença `< 100`), o pulso mensal da JE pode disparar um surto em um estado elegível dentro da respectiva região geográfica (máximo de **1 surto ativo por doença** ao mesmo tempo, e no máximo **2 surtos simultâneos** no país para não frustrar o jogador).

Cada surto dura **2 anos (`730 dias`)**, dá debuffs modestos no estado **e** ativa o bônus de **`+0.25`/mês** na barra da respectiva doença:

| Surto (modificador de estado) | Região | Duração | Debuffs no estado |
| :--- | :--- | :---: | :--- |
| **`brz_surto_febre_amarela_m`** *(substitui o ocioso `febre_amarela_m`)* | `brz_saude_portos_region` | 2 anos | `state_mortality_mult = 0.05`<br>`state_migration_pull_mult = -0.25`<br>`building_port_throughput_add = -0.10` |
| **`brz_surto_variola_m`** | `brz_saude_portos_region` | 2 anos | `state_mortality_mult = 0.06`<br>`state_standard_of_living_add = -0.50`<br>`building_group_bg_manufacturing_throughput_add = -0.05` |
| **`brz_surto_malaria_m`** | `brz_saude_malaria_region` | 2 anos | `state_mortality_mult = 0.04`<br>`building_group_bg_rubber_throughput_add = -0.10`<br>`building_group_bg_logging_throughput_add = -0.10` |
| **`brz_surto_chagas_m`** | `brz_saude_chagas_region` | 2 anos | `state_mortality_mult = 0.03`<br>`building_group_bg_agriculture_throughput_add = -0.08`<br>`building_railway_throughput_add = -0.05` |

> **Mitigação:** se `institution_health_system >= 3`, a chance de novos surtos cai pela metade; ao bater **`100`** na barra de uma doença, ela é removida da rotação de surtos para sempre (e qualquer surto ativo dela é encerrado imediatamente).

---

## 7. Os 4 Dilemas de Campanha Sanitária (Sem Guerra Civil)

Quando **cada barra** atingir **`40`**, dispara um evento independente para aquela doença (apenas uma vez por doença). Os grandes médicos aparecem **somente na narrativa dos eventos**, sem serem criados como personagens.

Em todos os 4 eventos, o jogador escolhe entre **Campanha Obrigatória (Rápida / Com Atrito)** ou **Campanha Gradual (Lenta / Segura)**.

> **Revolta da Vacina (Varíola):** como definido no escopo, **não dispara guerra civil nem secessão**. O impacto é representado como crise social/política localizada (radicais no estado, tensão em `parlamento_tensao_bar`, leve perda de aprovação e *turmoil* temporário).

| Doença (`barra >= 40`) | Evento & Figura Histórica | Opção A — **Obrigatória / Drástica** | Opção B — **Gradual / Voluntária** |
| :--- | :--- | :--- | :--- |
| **Varíola** | **A Revolta da Vacina** *(Oswaldo Cruz)* | **`+0.20`/mês** em `brz_variola_bar` *(+10 instantâneo)*;<br>***Custo (crise urbana, sem guerra):*** `add_radicals` moderado no `STATE_RIO_DE_JANEIRO` (estrato baixo), `brz_revolta_vacina_rescaldo_m` por 3 anos (`state_turmoil_effects_mult = 0.15`), **`+15`** tensão em `parlamento_tensao_bar`, `-2` aprovação `ig_trade_unions`/`ig_petty_bourgeoisie` (3 anos). *(Se ocorrer junto ao *"Bota-Abaixo"*, soma `+3` tensão extra e dispara o evento-ponte da **Revolta da Praia Vermelha** em `brz_questao_militar_je`.)* | **`+0.08`/mês** em `brz_variola_bar`;<br>`-2` tensão em `parlamento_tensao_bar` (ou nenhum efeito negativo);<br>sem radicais |
| **Febre Amarela** | **A Mata-Mosquitos** *(Oswaldo Cruz & Emílio Ribas)* | **`+0.20`/mês** em `brz_febre_amarela_bar` *(+10 instantâneo)*;<br>***Custo:*** `brz_despesa_campanha_m` por 3 anos (`country_bureaucracy_mult = -0.05`), **`+5`** tensão em `parlamento_tensao_bar`, radicais leves no `STATE_RIO_DE_JANEIRO` e `STATE_SAO_PAULO` | **`+0.08`/mês** em `brz_febre_amarela_bar`;<br>sem custo administrativo ou radicais |
| **Malária** | **Saneamento das Fronteiras e Obras** *(Adolpho Lutz & Carlos Chagas)* | **`+0.20`/mês** em `brz_malaria_bar` *(+10 instantâneo)*;<br>***Custo:*** `country_institution_cost_institution_health_system_mult = 0.10` por 3 anos | **`+0.08`/mês** em `brz_malaria_bar`;<br>sem custo extra de instituição |
| **Doença de Chagas** | **Reforma Sanitária Rural** *(Carlos Chagas & Belisário Penna)* | **`+0.20`/mês** em `brz_chagas_bar` *(+10 instantâneo)*;<br>***Custo:*** `-2` aprovação `ig_landowners` por 3 anos *(oposição à inspeção de casas de pau-a-pique/fazendas)*, `country_bureaucracy_mult = -0.03` por 2 anos | **`+0.08`/mês** em `brz_chagas_bar`;<br>sem atrito com `ig_landowners` |

---

## 8. Botões de Institutos e Expedições (Com Requisitos)

Todos os 4 botões ficam dentro de `brz_saude_je` e são de **uso único** (cada um dispara um evento narrativo curto apresentando o instituto e seus médicos).

| Botão | Requisitos para liberar (`possible`) | Custo ao ativar | Efeito permanente |
| :--- | :--- | :--- | :--- |
| **`brz_instituto_manguinhos_btn`**<br>*(Instituto Oswaldo Cruz — RJ)* | • `has_technology_researched = pharmaceuticals`<br>• `institution_health_system >= 2`<br>• `STATE_RIO_DE_JANEIRO` com `building_university >= 3` | Modificador temporário de 3 anos: `country_institution_cost_institution_health_system_mult = 0.08` | **`+0.15`/mês** em Febre Amarela e **`+0.15`/mês** em Varíola;<br>País: `country_society_tech_research_speed_mult = 0.02` *(evento de Oswaldo Cruz)* |
| **`brz_instituto_butantan_btn`**<br>*(Instituto Butantan — SP)* | • `has_technology_researched = pharmaceuticals`<br>• `institution_health_system >= 2`<br>• `STATE_SAO_PAULO` com `building_university >= 2` (ou `building_urban_center >= 5`) | Modificador temporário de 3 anos: `country_bureaucracy_mult = -0.03` | **`+0.08`/mês** em Varíola e **`+0.08`/mês** em Malária;<br>Estado (`SP`): `state_mortality_mult = -0.02` *(evento de Vital Brazil)* |
| **`brz_servico_sanitario_sp_btn`**<br>*(Serviço Sanitário de SP)* | • `has_technology_researched = modern_sewerage` **ou** `quinine`<br>• `STATE_SAO_PAULO` com `building_port >= 2` | Modificador temporário de 2 anos: `country_bureaucracy_mult = -0.03` | **`+0.12`/mês** em Febre Amarela;<br>Estado (`SP`): `state_migration_pull_mult = 0.05` *(evento de Emílio Ribas & Adolpho Lutz)* |
| **`brz_expedicao_lassance_btn`**<br>*(Expedição de Lassance — MG/Interior)* | • `has_technology_researched = railways`<br>• `STATE_MINAS_GERAIS` com `building_railway >= 2`<br>• `institution_health_system >= 2` | Modificador temporário de 2 anos: `country_bureaucracy_mult = -0.03` | **`+0.18`/mês** em Chagas e **`+0.12`/mês** em Malária;<br>Estado (`MG`): `state_mortality_mult = -0.02` *(evento de Carlos Chagas)* |

> *Por que esses requisitos?* Todos evitam datas fixas e recompensam o jogador que desenvolve saúde, ferrovias, portos e universidades — conectando organicamente o progresso econômico/educacional à medicina.

---

## 9. Destino dos Arquivos Antigos do Mod

| Arquivo / ID atual | O que acontece |
| :--- | :--- |
| `common/journal_entries/oswaldo_cruz_je.txt` e `events/oswaldo_cruz.txt` | **Removidos** → absorvidos pelo botão/evento de Manguinhos e pelo dilema da Febre Amarela/Varíola. |
| `common/journal_entries/carlos_chagas_je.txt` e `events/carlos_chagas.txt` | **Removidos** → absorvidos pelo botão/evento da Expedição de Lassance e pelo dilema da Doença de Chagas. |
| `common/journal_entries/revolta_vacina_je.txt` e `events/revolta_vacina.txt` | **Removidos** → absorvidos pelo evento de dilema da Varíola (sem guerra civil). |
| `ministerio_edu_saude` (`brasil_mod_decisions.txt`) | **Removido** (conforme alinhado, excluído do novo fluxo). |
| `febre_amarela_m` (`brasil_mod_modifiers.txt`) | **Substituído** pelos 4 modificadores regionais `brz_surto_*_m`. |

---

## 10. Sinergias com Outras Frentes do Mod

* **Educação ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)):** o caminho **Bacharelista** (`brz_edu_bachareis_pleno_m` / `meio_m`) acelera diretamente as 4 barras de pesquisa (`+0.08` / `+0.04`/mês), reforçando a tradição das Faculdades de Medicina. Em contrapartida, ativar o botão **UFRJ** (`brz_educacao_bachareis_je`) soma **`+5`** em `brz_febre_amarela_bar` e `brz_variola_bar` se `brz_saude_je` ainda estiver ativa.
* **Parlamentarismo às Avessas ([design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** as campanhas obrigatórias (especialmente a **Revolta da Vacina**) somam tensão em `parlamento_tensao_bar`.
* **Economia ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)):** construir ferrovias em Minas libera a *Expedição de Lassance*; erradicar Malária e Chagas melhora borracha, madeira, agricultura e ferrovias (favorecendo o PIB no *late-game*). Em sentido inverso, surtos portuários de **Febre Amarela** e **Varíola** dificultam organicamente bater a meta trimestral de PIB do **Encilhamento**; e com **`amendment_malha_estatal`** ativa, facilita a *Expedição de Lassance* e concede **`+0.04`/mês** em `brz_chagas_bar` e `brz_malaria_bar` conforme `building_railway` avança no interior.
* **Urbanização e Cultura ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)):**
  * Concluir **Av. Central / *"Bota-Abaixo"*** **reduz** a chance de novos surtos de *Febre Amarela* em `STATE_RIO_DE_JANEIRO` (efeito higienista); se ocorrer junto à **Revolta da Vacina**, soma atrito extra (mais radicais / `+3` tensão).
  * No **Marco 3 (*Pré-Modernismo*)**, se `brz_saude_je` ainda estiver aberta, escolher o marco concede **`+5` a `+8` pontuais** em `brz_chagas_bar` e `brz_malaria_bar` (pressão pelo saneamento rural).
* **Imigração pós-abolição (`je_brz_post_abolition_immigration`):** erradicar Febre Amarela eleva a atração migratória nos portos (`+4%`). *(Nota de balanceamento: reavaliar o `state_migration_pull_mult` acumulado no Rio de Janeiro junto aos demais bônus urbanos e migratórios; `law_brz_sus` foi reduzido para `+0.01`/nível.)*
* **Exército ([design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)):** a **Revolta da Vacina** (Opção A) / *"Bota-Abaixo"* dispara o evento-ponte da **Revolta da Praia Vermelha (1904)** quando `brz_questao_militar_je` está ativa (`±8` em `brz_mil_social_bias`).
* **Religião ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)):** usar `has_law_or_variant = law_type:law_charitable_health_system` para contabilizar `law_brz_santas_casas`; `ideology_brz_igreja_social` já herda aprovação de `law_brz_sus` via `parent = law_public_health_insurance`.
* **Pós-Abolição ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)):** surtos ativos de **Febre Amarela**, **Varíola** ou **Chagas** aceleram **`Integração Precária`** / **`Segregação Extrema`** em `ex_escravos_je`, refletindo o abandono sanitário da população recém-liberta.
* **Orinoco / Guianas ([plano_bacia_do_prata.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/plano_bacia_do_prata.md) — Fase 2):** incluir os estados das Guianas (quando comprados/conquistados) em `brz_saude_malaria_region` / lógica de erradicação da Malária e Febre Amarela.

---

## 11. Ordem de Implementação Prevista

1. `common/geographic_regions/brz_saude_regions.txt` (3 regiões geográficas para os surtos).
2. `common/laws/brz_saude_laws.txt` (`law_brz_santas_casas` e `law_brz_sus` com `parent =` e regras de visibilidade/substituição).
3. `common/scripted_progress_bars/brz_saude_bars.txt` (4 barras `0–100`).
4. `common/scripted_values/brz_saude_values.txt` (fórmulas mensais de progresso de cada doença).
5. `common/static_modifiers/brz_saude_modifiers.txt` (4 surtos, 4 recompensas de erradicação, custos dos botões e rescaldos das campanhas obrigatórias).
6. `common/scripted_buttons/brz_saude_buttons.txt` (4 botões de institutos/expedições com requisitos).
7. `common/journal_entries/brz_saude_je.txt` (`brz_saude_je` + pulso mensal de surtos e gatilhos dos 4 dilemas).
8. `events/brz_saude_events.txt` (4 eventos de institutos, 4 dilemas de campanha sanitária e evento final do SUS).
9. Remoção dos arquivos/entradas antigas (`oswaldo_cruz_je`, `carlos_chagas_je`, `revolta_vacina_je`, `ministerio_edu_saude`).
10. Localização em `localization/braz_por/brz_saude_l_braz_por.yml` e `localization/english/brz_saude_l_english.yml`.

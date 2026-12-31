# Design Document — Questão Religiosa & Relações Igreja–Estado (`pdx_106198`)

Documento de especificação técnica e balanceamento para a mecânica religiosa e institucional do Brasil no mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

A proposta substitui o evento isolado por data fixa (`questao_religiosa_je`, travado entre `1872.3.3` e `1872.4.3`) por:
1. Uma **lei parente inicial (`law_padroado_regio`, `parent = law_freedom_of_conscience`)** representando o Padroado e o registro paroquial de cidadania em 1836.
2. Uma **única Journal Entry sistêmica (`brz_questao_religiosa_je`)**, **ativa desde 1836**, que centraliza todas as decisões — do **Fim do Padroado / Registro Civil** até a crise **Trono × Altar** e o desfecho permanente entre **3 caminhos ideológicos** (**Secularismo**, **Ultramontanismo** e **Igreja Social**).

> **Princípio de balanceamento:** assim como em Educação, Patrimonialismo e Exército, todos os modificadores permanentes são **propositalmente modestos** e **independentes de DLC**, evitando acúmulo excessivo com os demais sistemas do mod e mantendo o foco em *flavor*, identidade nacional e *trade-offs* reais.

---

## 1. Base Histórica e Historiográfica

* **Regalismo / Padroado Régio e Beneplácito Régio (Constituição de 1824):** o Brasil combinava religião oficial com submissão administrativa da Igreja ao Estado (*regalismo*). O Imperador nomeava bispos, provia benefícios e exigia o *Beneplácito Régio* para que qualquer bula papal valesse no país.
* **Cidadania Tutelada e Registro Paroquial (1824–1891):** durante quase todo o Império, **a paróquia era o cartório** — batismos, casamentos religiosos e óbitos paroquiais eram os documentos oficiais de cidadania. Não-católicos (como imigrantes protestantes) enfrentavam entraves jurídicos severos até o **Decreto nº 9.886/1888** (registro civil), os **Decretos nº 119-A e 181/1890** (fim do Padroado e casamento civil obrigatório) e a **Constituição de 1891** (Estado laico, casamento civil gratuito, cemitérios secularizados e ensino público laico).
* **Ultramontanismo e Questão Religiosa (1872–1875):** impulsionados por Pio IX (*Syllabus Errorum*, *Quanta Cura*, Concílio Vaticano I), bispos como **Dom Vital** (Olinda) e **Dom Macedo Costa** (Pará) tentaram purificar a Igreja da tutela estatal e da **Maçonaria**. Os interditos sobre irmandades maçônicas levaram ao julgamento e prisão dos bispos (1874) e à anistia (1875), rachando a aliança histórica **"Trono e Altar"**.
* **A Igreja e a Escravidão no Brasil:** no imaginário popular e em debates de época circulava a ideia de que africanos poderiam ser escravizados por "não terem alma". Do ponto de vista historiográfico e documental, a Santa Sé condenou oficialmente essa tese desde *Sublimis Deus* (1537) e reprovou o tráfico em *In Supremo Apostolatus* (1839); **porém**, na prática concreta do Brasil colonial e imperial, o clero e as ordens religiosas **possuíram escravizados em larga escala**, recorreram a justificativas teológicas paternalistas (como a *maldição de Cam*) e resistiram a reformas emancipacionistas junto aos latifundiários. Por isso, na rota **Ultramontana** deste design, `ig_devout` assume postura **escravocrata** enquanto a escravidão vigorar.
* **Catolicismo Popular vs. Romanização:** o projeto ultramontano também combateu irmandades leigas, beatos e romarias sertanejas, formando o pano de fundo de tensões como **Canudos (1896–1897)** e **Padre Cícero / Juazeiro**.
* **Da *Rerum Novarum* (1891) à Restauração Católica e ao prelúdio da Teologia da Libertação:** após a separação de 1891, a Igreja reorganizou-se em torno da **Doutrina Social da Igreja** (Leão XIII, *Rerum Novarum*, 1891), rejeitando tanto o liberalismo laico quanto o socialismo. No Brasil dos anos 1920–1930, isso se materializou com **Dom Sebastião Leme**, o **Centro Dom Vital (1922)**, a **Ação Católica** e a **Liga Eleitoral Católica (1932)** — historicamente mais corporativista, mas que neste design serve de ponte para uma rota **Igreja Social** mais progressista em direitos trabalhistas e bem-estar social (sem romper com o caráter religioso nem se tornar socialista).

---

## 2. Estado Inicial do Brasil (1836, v1.15.3)

Verificado em [brz - brazil.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/history/countries/brz%20-%20brazil.txt), [00_church_and_state.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/laws/00_church_and_state.txt) e [00_devout.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/interest_groups/00_devout.txt):

* **Lei religiosa base do vanilla:** **`law_freedom_of_conscience`** *(mantida como lei parente de `law_padroado_regio`)*.
* **Tecnologia inicial:** o Brasil **já começa com `empiricism`** pesquisada (`law_total_separation` já está desbloqueada desde o dia 1).
* **Grupo de interesse:** `ig_devout` é renomeado automaticamente para **`ig_catholic_church`** (pois `country_has_state_religion = rel:catholic`).
  * **Ideologias base:** `ideology_pious`, `ideology_moralist`, `ideology_patriarchal`.
  * **Traços base:** `ig_trait_pious_fiction` (infeliz: `-10%` acesso à educação), `ig_trait_divine_right` (feliz: `+10%` autoridade) e `ig_trait_be_fruitful_and_multiply` (leal: `+2.5%` natalidade).

---

## 3. A Lei Parente: `law_padroado_regio`

### 3.1 Lei Parente vs. Emenda (Implicações Técnicas)
Na v1.15.3, o jogo base já usa `parent = ...` em `00_church_and_state.txt` (ex.: `law_caesaropapism` com `parent = law_state_religion`, `law_millet_system` e `law_people_of_the_book`). Comparação direta entre usar uma **lei parente** ou uma **emenda**:

| Critério | **Lei Parente** (`law_padroado_regio`) *(adotado)* | Emenda (`amendment_padroado_*`) |
| :--- | :--- | :--- |
| **Visibilidade na UI** | Aparece diretamente no painel principal de leis (`lawgroup_church_and_state`), deixando claro o regime brasileiro de imediato. | Fica mais escondida como sub-emenda da lei. |
| **Compatibilidade com o vanilla** | Herda todas as posições ideológicas dos IGs de `law_freedom_of_conscience` e mantém `has_law_or_variant = law_type:law_freedom_of_conscience` verdadeiro. | Também mantém `law_freedom_of_conscience` ativa. |
| **Revogação / Fim do Padroado** | Muito limpa: promulgar `law_freedom_of_conscience` ou `law_total_separation` (ou usar o botão da JE) desativa `law_padroado_regio` via `on_deactivate`. | Exige `remove_amendment` explícito em cada transição. |
| **Ponto de atenção** | Se o jogador promulgar `law_state_religion` diretamente, perde `law_padroado_regio` automaticamente. Controlamos isso marcando `brz_padroado_abolido = yes` apenas quando sair para `law_freedom_of_conscience`/`law_total_separation`/botão (e restringindo `is_visible` para que outros países não a vejam e o jogador não a reative depois de abolida). | Permite coexistir simultaneamente com `law_state_religion` e `law_freedom_of_conscience`. |

### 3.2 Definição de `law_padroado_regio`
* **`group`:** `lawgroup_church_and_state`
* **`parent`:** `law_freedom_of_conscience` *(mantém a base liberalizante/tolerante do vanilla em 1836)*
* **`progressiveness`:** `-10` *(ligeiramente atrás de `law_freedom_of_conscience` = `0`, mas muito acima de `law_state_religion` = `-50`)*
* **`is_visible`:** `c:BRZ ?= this` e `NOT = { has_variable = brz_padroado_abolido }`
* **`on_deactivate`:** se o país mudar para `law_freedom_of_conscience`, `law_total_separation` ou `law_state_atheism`, define `brz_padroado_abolido = yes` e notifica a secularização do registro civil.

#### Modificadores de `law_padroado_regio` (comparados a `law_freedom_of_conscience`)

| Modificador (v1.15.3) | `law_freedom_of_conscience` (vanilla) | **`law_padroado_regio`** (1836) | Justificativa |
| :--- | :---: | :---: | :--- |
| `interest_group_ig_devout_pol_str_mult` | `+0.15` | **`+0.22`** | Igreja como braço civil/paroquial |
| `country_authority_add` | `+100` | **`+140`** | Controle regalista (Beneplácito) |
| `state_bureaucracy_population_base_cost_factor_mult` | `0` | **`-0.03`** | *Lado "bom":* paróquia faz papel de cartório |
| `state_tax_capacity_mult` | `0` | **`-0.03`** | *Penalidade:* registros precários fora do controle fiscal |
| `country_state_religion_wages_mult` | `+0.05` | **`+0.07`** | Favorecimento a católicos |
| `country_non_state_religion_wages_mult` | `-0.05` | **`-0.07`** | Limbo jurídico de acatólicos |
| `country_acceptance_state_religion_add` | `+20` | **`+22`** | Cidadania plena apenas pelo batismo católico |
| `country_acceptance_shared_religious_trait_add` | `+15` | **`+10`** | Entraves a imigrantes protestantes (casamento/registro) |
| `country_acceptance_shared_religious_trait_group_add` | `+5` | **`0`** | Menor aceitação de minorias religiosas |
| `country_acceptance_no_shared_religious_trait_add` | `0` | **`-10`** | Exclusão civil de não-cristãos |
| `country_allow_conversion_*` | Igual ao vanilla | Igual ao vanilla | Mantém conversão até segunda cidadania |

---

## 4. Estrutura da Journal Entry (`brz_questao_religiosa_je`)

### 4.1 Visibilidade, Ativação e Conclusão
* **Grupo:** `je_group_brmod`.
* **Ativa desde 1836:** centraliza **todas** as decisões religiosas (do fim do Padroado/Registro Civil à crise dos bispos e aos 3 destinos da Igreja).
* **Sem `invalid` rígido:** sobrevive à queda da monarquia e a revoluções (`can_revolution_inherit = yes`).
* **Conclusão (`complete`):** fecha uma única vez quando **qualquer uma** das 3 barras atingir **`100`**:
  * `scripted_bar_progress = { name = brz_rel_secular_bar value >= 100 }` **OU**
  * `scripted_bar_progress = { name = brz_rel_ultramontano_bar value >= 100 }` **OU**
  * `scripted_bar_progress = { name = brz_rel_social_bar value >= 100 }`
* **Regra de desempate** (caso duas cruzem `100` no mesmo pulso mensal): vence a de maior progresso bruto; em empate literal, vence a de maior ganho mensal atual.

---

## 5. As 3 Barras Concorrentes (`0–100`)

Todas as 3 barras **existem e são visíveis desde 1836**, mas possuem ritmos e condições bem distintos — de modo que a **Igreja Social** começa praticamente parada e **só acelera de fato no *late game*** (quando os operários ganham peso político e a agenda social/trabalhista entra em pauta).

### 5.1 Barra 1 — `brz_rel_secular_bar` *(Vitória Maçônica / Secularismo)*
Inicia em **`0`**.

| Fonte | Ganho mensal |
| :--- | :---: |
| Base natural (se `law_padroado_regio` ainda **não** foi abolida) | **`+0.05`** |
| `law_padroado_regio` **abolida** (`brz_padroado_abolido = yes`) | **`+0.15`** |
| Lei `law_total_separation` (ou `law_state_atheism`) | **`+0.25`** |
| Lei `law_public_schools` | **`+0.10`** |
| `ig_intelligentsia` no governo (aprovação ≥ `0`) | **`+0.10`** |
| `ig_devout` fora do governo **e** `clout < 0.15` | **`+0.08`** |
| Tecnologia `philosophical_pragmatism` ou `human_rights` pesquisada | **`+0.08`** |
| Exército no perfil **Progressista** (`brz_mil_social_bar >= 67` ou ideologia progressista) | **`+0.08`** |
| **Patrimonialismo concluído** (`brz_estado_burocratico_m`) | **`+0.06`** |
| **Educação Técnica concluída** (`brz_edu_tecnico_*`) | **`+0.04`** |
| **Economia Mauasiana concluída** (`brz_eco_maua_m`) | **`+0.04`** |
| `ig_devout` em oposição com aprovação `<= -5` *(reação maçônica/estatal)* | **`+0.05`** |

### 5.2 Barra 2 — `brz_rel_ultramontano_bar` *(Igreja Ultramontana / Reação Católica)*
Inicia em **`0`**.

| Fonte | Ganho mensal |
| :--- | :---: |
| Base natural (enquanto `law_padroado_regio` **ou** `law_state_religion` ativa) | **`+0.05`** |
| Lei `law_state_religion` | **`+0.30`** |
| Lei `law_religious_schools` | **`+0.15`** |
| Lei `law_charitable_health_system` *(ou variante `law_brz_santas_casas` — usar `has_law_or_variant`)* | **`+0.08`** |
| `ig_devout` no governo (aprovação ≥ `0`) | **`+0.15`** |
| `ig_landowners` no governo (aprovação ≥ `0`) | **`+0.08`** |
| Escravidão ainda vigente (`NOT = { has_law = law_type:law_slavery_banned }`) | **`+0.06`** |
| Exército no perfil **Reacionário** (`brz_mil_social_bar <= 33` ou ideologia reacionária) | **`+0.08`** |
| **Patrimonialismo falho** (`brz_estado_capturado_m`) | **`+0.06`** |
| **Economia Cairuana concluída** (`brz_eco_cairu_m`) | **`+0.04`** |
| `parlamento_tensao_bar >= 60` com PM Conservador (`var:brz_pm_side = 1`) | **`+0.05`** |

### 5.3 Barra 3 — `brz_rel_social_bar` *(Igreja Social / Precursora da Teologia da Libertação)*
Inicia em **`0`**. **Visível desde 1836**, mas **travada na prática no início** porque quase todas as suas fontes dependem de **força operária, leis sociais e tecnologias de fim de jogo**:

| Fonte | Ganho mensal |
| :--- | :---: |
| Base natural | **`0.00`** *(não avança sozinha no século XIX)* |
| **Poder político dos operários (`ig_trade_unions`):** | |
| • `ig_trade_unions` com `clout >= 0.08` | **`+0.15`** |
| • `ig_trade_unions` com `clout >= 0.15` *(cumulativo)* | **`+0.20`** *(total `+0.35`)* |
| • `ig_trade_unions` com `clout >= 0.25` *(cumulativo)* | **`+0.20`** *(total `+0.55`)* |
| • `ig_trade_unions` no governo (aprovação ≥ `0`) | **`+0.10`** |
| **Tecnologias sociais/trabalhistas:** | |
| • `labor_movement` pesquisada | **`+0.10`** |
| • `socialism` **ou** `human_rights` pesquisada | **`+0.10`** |
| **Leis sociais / trabalhistas / associação já ativas:** | |
| • `law_regulatory_bodies` ou `law_worker_protections` | **`+0.08`** |
| • `law_wage_subsidies` ou `law_old_age_pension` | **`+0.08`** |
| • `law_right_to_associate` ou `law_corporatized_unions` | **`+0.06`** |
| • `law_restricted_child_labor` ou `law_compulsory_primary_school` | **`+0.06`** |
| **Vínculo religioso preservado:** `NOT = { has_law = law_type:law_state_atheism }` | *(condição necessária p/ qualquer ganho da barra)* |
| **Apoio assistencial / crise social:** | |
| • `law_charitable_health_system` *(Santas Casas ativas — usar `has_law_or_variant`)* | **`+0.06`** |
| • `ig_devout` com `clout >= 0.08` e fora de `law_state_religion` | **`+0.06`** |
| • `brz_grande_seca` ativa *(solidariedade aos retirantes)* | **`+0.05`** |
| • **Economia Mauasiana concluída** (`brz_eco_maua_m`) | **`+0.04`** |

> **Leitura de ritmo:** entre 1836 e ~1885, `brz_rel_social_bar` tende a ficar próxima de `0` (salvo se o jogador industrializar cedo e fortalecer `ig_trade_unions`). Quando os operários ganham peso político + `labor_movement` + leis sociais, ela pode crescer de **`+0.60` a `+1.10`/mês** — e **fecha a qualquer momento em que atingir `100`** (sem janela de datas fixa).

---

## 6. Botões Centralizados na `brz_questao_religiosa_je`

| # | Botão | Requisitos (`possible`) | Efeito nas barras | Custo / Atrito político |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **`brz_rel_btn_registro_civil`**<br>*(Registro Civil, Casamento Civil & Cemitérios)* | • `has_law = law_type:law_padroado_regio`<br>• `bureaucracy >= 0`<br>• `has_technology_researched = empiricism` **ou** `human_rights` | • Remove `law_padroado_regio` e ativa **`law_freedom_of_conscience`** *(marca `brz_padroado_abolido = yes`)*<br>• **`+18`** em `brz_rel_secular_bar`<br>• **`-5`** em `brz_rel_ultramontano_bar` | • `country_bureaucracy_mult = -0.04` *(3 anos)*<br>• `ig_devout`: **`-3`** aprovação *(3 anos)*<br>• `ig_intelligentsia`: **`+2`** aprovação *(2 anos)*<br>• **`+6`** em `parlamento_tensao_bar` *(se ativa)* |
| **2** | **`brz_rel_btn_enfrentar_bispos`**<br>*(Sustentar a Maçonaria e Punir os Bispos)* | • `game_date >= 1865.1.1` **ou** `ig_devout` aprovação `<= -3`<br>• *Cooldown:* **10 anos** | • **`+20`** em `brz_rel_secular_bar`<br>• **`+8`** em `brz_mil_social_bias` *(Exército Progressista)* | • `ig_devout`: **`-4`** aprovação *(4 anos)*<br>• `ig_landowners`: **`-1`** aprovação *(2 anos)*<br>• **`+10`** em `parlamento_tensao_bar` *(crise Trono × Altar)*<br>• *Sem perda de `pedropoints`:* opor-se aos bispos ultramontanos e os desfechos não-reacionários têm sinergia com a autoridade civil da monarquia |
| **3** | **`brz_rel_btn_concordata`**<br>*(Anistiar os Bispos / Concordata com Roma)* | • `game_date >= 1865.1.1` **ou** `ig_devout` aprovação `<= -3`<br>• *Cooldown:* **10 anos** | • **`+20`** em `brz_rel_ultramontano_bar`<br>• **`-8`** em `brz_mil_social_bias` *(Exército Reacionário)* | • `ig_intelligentsia`: **`-3`** aprovação *(3 anos)*<br>• `ig_devout`: **`+3`** aprovação *(4 anos)*<br>• `ig_landowners`: **`+1`** aprovação *(2 anos)*<br>• **`+4`** em `parlamento_tensao_bar` |
| **4** | **`brz_rel_btn_acao_catolica`**<br>*(Encíclica Social & Ação Católica / Centro Dom Vital)* | • `has_technology_researched = labor_movement`<br>• `ig_trade_unions` com `clout >= 0.08`<br>• `NOT = { has_law = law_type:law_state_atheism }`<br>• *Cooldown:* **10 anos** | • **`+20`** em `brz_rel_social_bar`<br>• **`-5`** em `brz_rel_ultramontano_bar` | • `ig_landowners`: **`-2`** aprovação *(3 anos)*<br>• `ig_industrialists`: **`-1`** aprovação *(2 anos)*<br>• `ig_trade_unions` e `ig_devout`: **`+2`** aprovação *(3 anos)*<br>• `country_bureaucracy_mult = -0.02` *(2 anos)* |

---

## 7. Os 3 Desfechos Permanentes (Ideologias, Traços e Modificadores)

Ao completar a JE, **1 dos 3 pacotes abaixo** é aplicado permanentemente em `ig_devout` e no país:

### 7.1 Caminho 1 — Secularismo / Vitória Maçônica (`brz_rel_secular_bar >= 100`)
* **Mudanças em `ig_devout`:**
  * Mantém ideologias base (Igreja derrotada, não reformada).
  * Substitui `ig_trait_divine_right` por um traço neutro/enfraquecido ou mantém os traços base com penalidade de força política no modificador nacional.
* **Efeito imediato em leis:** se ainda estiver em `law_padroado_regio`, remove-a e ativa `law_freedom_of_conscience` (seta `brz_padroado_abolido = yes`). Não força `law_total_separation`, mas reduz a resistência política a promulgá-la.
* **Modificador nacional (`brz_rel_secular_m`):**
  | Modificador (v1.15.3) | Valor |
  | :--- | :---: |
  | `interest_group_ig_devout_pol_str_mult` | **`-0.15`** |
  | `interest_group_ig_devout_pop_attraction_mult` | **`-0.10`** |
  | `country_society_tech_research_speed_mult` | **`+0.03`** *(reduzido de `+0.04` para calibrar com Educação/Cultura)* |
  | `country_acceptance_shared_religious_trait_add` | **`+5`** |
  | `country_acceptance_no_shared_religious_trait_add` | **`+5`** |
  | `country_authority_mult` | **`-0.05`** |

### 7.2 Caminho 2 — Igreja Ultramontana / Reacionária (`brz_rel_ultramontano_bar >= 100`)
* **Mudanças em `ig_devout`:**
  * Remove `ideology_moralist` e adiciona **`ideology_brz_ultramontana`**, que:
    * **Igreja e Estado:** aprova forte `law_state_religion`, desaprova `law_freedom_of_conscience`, desaprova forte `law_total_separation` e `law_state_atheism`.
    * **Instituições religiosas:** aprova `law_religious_schools` e `law_charitable_health_system`.
    * **Escravidão (`lawgroup_slavery`):** **desaprova `law_slavery_banned`**, **aprova `law_slave_trade` e `law_legacy_slavery`** *(reforçando a aliança com `ig_landowners` enquanto a escravidão existir)*.
    * **Ordem/autoridade:** aprova `law_monarchy` e `law_autocracy`/`law_landed_voting` (neutro em `wealth_voting`); desaprova `law_universal_suffrage`.
  * **Acomodação pós-abolição (evento dedicado):** no mesmo padrão do evento que retira o escravismo dos latifundiários (`brz_slavery_mod.9`), se **`law_slavery_banned`** for promulgada após consolidar `ideology_brz_ultramontana`, dispara um evento curto que troca `ideology_brz_ultramontana` por **`ideology_brz_ultramontana_pos_abolicao`** (mantendo toda a postura ultramontana/autoritária/religiosa, porém **sem** o bloco escravocrata em `lawgroup_slavery`, evitando revolta eterna por uma causa já encerrada).
* **Modificador nacional (`brz_rel_ultramontana_m`):**
  | Modificador (v1.15.3) | Valor |
  | :--- | :---: |
  | `interest_group_ig_devout_pol_str_mult` | **`+0.20`** |
  | `interest_group_ig_devout_pop_attraction_mult` | **`+0.10`** |
  | `country_authority_mult` | **`+0.08`** |
  | `state_birth_rate_mult` | **`+0.03`** |
  | `state_education_access_add` | **`-0.03`** |
  | `country_acceptance_no_shared_religious_trait_add` | **`-5`** |

### 7.3 Caminho 3 — Igreja Social / Precursora da Teologia da Libertação (`brz_rel_social_bar >= 100`)
* **Mudanças em `ig_devout`:**
  * Remove `ideology_patriarchal` (mantém `ideology_pious` e `ideology_moralist`, **preservando apoio a instituições religiosas** e **não** tornando a Igreja socialista/ateia).
  * Adiciona **`ideology_brz_igreja_social`**, validada com os nomes exatos de leis da v1.15.3:
    * **Instituições religiosas *(mantidas)*:**
      * `lawgroup_education_system`: aprova `law_religious_schools`, neutro `law_public_schools`, desaprova `law_no_schools` e `law_private_schools`.
      * `lawgroup_health_system`: aprova `law_charitable_health_system`, aprova `law_public_health_insurance`, desaprova `law_no_health_system` e `law_private_health_insurance`.
    * **Bem-estar social (`lawgroup_welfare`):** aprova `law_wage_subsidies` e `law_old_age_pension`, neutro `law_poor_laws`, desaprova `law_no_social_security`.
    * **Direitos trabalhistas (`lawgroup_labor_rights`):** aprova `law_regulatory_bodies` e `law_worker_protections`, desaprova `law_no_workers_rights`.
    * **Direitos de associação (`lawgroup_labour_associations`):** aprova `law_right_to_associate` e `law_corporatized_unions`, neutro `law_guild_system`, desaprova `law_combination_acts` e `law_anti_strike_laws` *(mantém distância do controle estritamente socialista de `law_factory_councils`: neutro/desaprova)*.
    * **Trabalho infantil (`lawgroup_childrens_rights`):** aprova `law_compulsory_primary_school` e `law_restricted_child_labor`, desaprova forte `law_child_labor_allowed`.
    * **Escravidão (`lawgroup_slavery`):** aprova forte `law_slavery_banned`, desaprova `law_slave_trade` e `law_legacy_slavery`.
  * Substitui `ig_trait_pious_fiction` por **`ig_trait_brz_pastoral_social`** (quando infeliz: `-0.05` `state_turmoil_effects_mult`? Não — um debuff leve e coerente, ou manter `ig_trait_pious_fiction` e trocar `ig_trait_divine_right` por **`ig_trait_brz_doutrina_social`**: feliz → `state_turmoil_effects_mult = -0.08` e `state_mortality_mult = -0.02`).
* **Modificador nacional (`brz_rel_social_m`):**
  | Modificador (v1.15.3) | Valor |
  | :--- | :---: |
  | `interest_group_ig_devout_pol_str_mult` | **`-0.10`** *(Igreja mais fraca politicamente, porém mais social)* |
  | `state_turmoil_effects_mult` | **`-0.06`** |
  | `state_radicals_from_political_movements_mult` | **`-0.05`** *(amortecimento reformista pacífico frente ao socialismo/movimentos radicais)* |
  | `state_mortality_mult` | **`-0.02`** |
  | `country_law_enactment_speed_mult` | **`+0.03`** |
  | `interest_group_ig_landowners_approval_add` | **`-1`** *(atrito permanente moderado com a oligarquia rural)* |

---

## 8. Eventos de *Flavor* Dinâmicos (Pulsos da JE)

Disparados dentro de `brz_questao_religiosa_je` por condições reais (sem travar em 1 mês fixo):
1. **O Conflito das Irmandades (D. Vital e D. Macedo Costa):** dispara após `1865` (ou com `ig_devout` infeliz + `ig_intelligentsia` no governo) — apresenta o dilema de interferência nas irmandades maçônicas, empurrando `+8` para Secularismo ou Ultramontanismo.
2. **A Questão dos Cemitérios e do Casamento Civil:** dispara enquanto `law_padroado_regio` estiver ativa e houver imigração relevante ou `empiricism`/`human_rights` — pressiona o jogador a ativar o botão de Registro Civil.
3. **Triângulo de Canudos / Catolicismo Popular (Religião + Nordeste + Exército + Cultura):** evento-ponte único disparado quando `brz_grande_seca` ou alto `turmoil` ocorrer em `STATE_BAHIA` ou `STATE_CEARA` durante a República ou pós-Padroado (`brz_padroado_abolido = yes`). Conecta 4 frentes:
   * **Religião:** `+6` em `brz_rel_ultramontano_bar` *(romanização / repressão)* ou `+6` em `brz_rel_social_bar` *(tolerância assistencial)*.
   * **Exército:** `+4` em `brz_mil_consolidacao_bar` / `brz_mil_politico_bias` *(intervenção armada no sertão, se `brz_questao_militar_je` ativa)*.
   * **Cultura:** habilita a variante reativa de *Os Sertões* (Euclides da Cunha) no Marco 3 (`Pré-Modernismo`).
4. **A Chegada da *Rerum Novarum*:** dispara uma vez após `labor_movement` pesquisada — apresenta oficialmente a encíclica social ao país e dá `+8` em `brz_rel_social_bar`.

---

## 9. Destino dos Arquivos Antigos do Mod

| Arquivo / ID atual | O que acontece |
| :--- | :--- |
| `common/journal_entries/questao_religiosa_je.txt` | **Substituído** por `brz_questao_religiosa_je.txt`. |
| `events/questao_religiosa.txt` | **Substituído** por `events/brz_religiao_events.txt`. |
| `n_questao_religiosa_m`, `n_questao_religiosa_apr_m`, `s_questao_religiosa_m`, `s_questao_religiosa_apr_m` (`brasil_mod_modifiers.txt`) | **Removidos** → substituídos pelos modificadores de `brz_religiao_modifiers.txt`. |

---

## 10. Sinergias com Outras Frentes do Mod

* **Parlamentarismo às Avessas ([design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** `ig_devout` já puxa `parlamento_bar` para Conservadores; os botões da JE somam tensão em `parlamento_tensao_bar` (`+4`–`+6` Registro Civil, `+10` Punir Bispos, `+4` Concordata); e os desfechos (`brz_rel_ultramontana_m` `-10`, `brz_rel_secular_m` `+8`, `brz_rel_social_m` `+6`) entram no *target* de `parlamento_bar`.
* **Exército ([design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)):** preenche exatamente o gancho já previsto (`+8` em `brz_mil_social_bias` ao enfrentar os bispos; `-8` ao ceder na Concordata). Além disso, `law_padroado_regio` aplica **`-4`** em `brz_mil_social_target`, e caso `brz_questao_religiosa_je` conclua antes da militar, os desfechos aplicam **`+6`** (`brz_rel_secular_m` / `brz_rel_social_m`) ou **`-6`** (`brz_rel_ultramontana_m`) no *target* de `brz_mil_social_bar`.
* **Patrimonialismo ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)):** `law_padroado_regio` ecoa a lógica patrimonialista (paróquia barata substituindo o cartório estatal, porém com `-3%` capacidade tributária). Além disso, abolir o Padroado (`brz_padroado_abolido = yes`) é **pré-requisito** para ativar os botões **`brz_ref_ministerio_publico_btn`** e **`brz_ref_codigo_civil_btn`**. No sentido inverso (se `brz_questao_religiosa_je` ainda estiver aberta), **`brz_estado_burocratico_m`** empurra **`+0.06`/mês** em `brz_rel_secular_bar`, **`brz_estado_capturado_m`** empurra **`+0.06`/mês** em `brz_rel_ultramontano_bar`, e ativar **`brz_ref_codigo_civil_btn`** soma **`+6`** pontuais em `brz_rel_secular_bar`.
* **Escravidão & Pós-Abolição ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)):**
  * A rota **Ultramontana** dá apoio escravocrata explícito a `ig_devout`, fortalecendo o bloco ruralista caso o jogador demore a abolir.
  * A rota **Igreja Social** empurra **`Integração Plena`** e alivia **`Segregação Extrema`** se `ex_escravos_je` ainda estiver aberta — e soma **`brz_abolitionist_target_bias`** se `je_matter_of_slavery` ainda estiver ativa.
  * **Grande Imigração (`je_brz_post_abolition_immigration`):** enquanto `law_padroado_regio` estiver ativa, penalizar (`-50%`) ou travar os botões de imigração da **Alemanha** e do **Japão**, criando incentivo concreto para promulgar o **Registro Civil**.
* **Nota técnica (`has_law_or_variant`):** em todas as checagens de `law_charitable_health_system` nas barras Ultramontana e Social, usar **`has_law_or_variant = law_type:law_charitable_health_system`** para contabilizar corretamente a variante `law_brz_santas_casas`.
* **Saúde ([design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)):** `law_charitable_health_system` (Santas Casas) alimenta tanto a barra Ultramontana quanto a barra Social; a Igreja Social preserva apoio tanto à saúde caritativa quanto à saúde pública.
* **Educação ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)):** `law_religious_schools` impulsiona tanto Bacharéis quanto Ultramontanismo; a Igreja Social mantém apoio às escolas religiosas. Além disso, `brz_rel_ultramontana_m` empurra **`+0.05`/mês** em `brz_bachareis_bar` e reforça o botão **PUC** (`+2` aprovação `ig_devout` por 3 anos); `brz_rel_secular_m` e `brz_rel_social_m` empurram **`+0.05`/mês** em `brz_tecnico_bar`; Secularismo gera leve atrito na **PUC** (`-1` `ig_intelligentsia` por 2 anos); e **Igreja Social** isenta `law_public_schools` e dá `+1` aprovação temporária de `ig_trade_unions` no botão **CEFETs**. No sentido inverso (se `brz_questao_religiosa_je` ainda estiver aberta), ativar **PUC** soma **`+6` pontuais** em `brz_rel_ultramontano_bar` (ou **`+4`** em `brz_rel_social_bar` se `labor_movement` pesquisada) e concluir a rota **Técnica** soma **`+0.04`/mês** em `brz_rel_secular_bar`.
* **Urbanização e Cultura ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)):** a vanguarda da Semana de 22 já reduz aprovação de `ig_devout`, gerando atrito coerente com uma Igreja Ultramontana. Além disso, o desfecho religioso concede **apenas bônus (sem atritos)** na conclusão de `je_cristo_redentor`: Ultramontana (`+2` aprovação `ig_devout`, 3 anos), Igreja Social (`+1` aprovação `ig_devout` + leve alívio de `turmoil` no RJ, 3 anos) e Secularismo (`+5` prestígio pontual). O **Marco 3 (`Pré-Modernismo`)** também dialoga com o **Triângulo de Canudos / Catolicismo Popular**.
* **Economia ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)):** `brz_rel_ultramontana_m` soma **`+0.04`/mês** em `brz_cairu_bar` (se `brz_economia_dilema_je` ainda estiver aberta); `brz_rel_social_m` amortece radicais e tensão em um eventual **Crash do Encilhamento** ou na **Reforma Ortodoxa (Joaquim Murtinho)**. No sentido inverso (se `brz_questao_religiosa_je` ainda estiver aberta), o **Crash do Encilhamento** soma **`+8` a `+10` pontuais** em `brz_rel_social_bar`, `brz_eco_cairu_m` soma **`+0.04`/mês** em `brz_rel_ultramontano_bar`, e `brz_eco_maua_m` soma **`+0.04`/mês** em `brz_rel_secular_bar` / `brz_rel_social_bar`.
* **Nordeste ([design_nordeste_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_nordeste_brasil.md)):** `brz_grande_seca` ativa empurra **`+0.05`/mês** em `brz_rel_social_bar` (solidariedade aos retirantes) e aumenta a chance de disparar o **Triângulo de Canudos / Catolicismo Popular**.
* **Jogo do Caribe ([plano_bacia_do_prata.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/plano_bacia_do_prata.md) — Fase 3):** enquanto `law_padroado_regio` estiver ativa, o Brasil sofre penalidade de aceitação/relações com territórios e imigrantes não-católicos no Caribe (ilhas protestantes/holandesas/britânicas).

---

## 11. Ordem de Implementação Prevista

1. `common/laws/brz_religiao_laws.txt` (`law_padroado_regio`, `parent = law_freedom_of_conscience`).
2. `common/history/countries/` (ajustar setup inicial de `c:BRZ` para ativar `law_padroado_regio`).
3. `common/ideologies/brz_religiao_ideologies.txt` (`ideology_brz_ultramontana`, `ideology_brz_igreja_social`).
4. `common/interest_group_traits/brz_religiao_traits.txt` (`ig_trait_brz_doutrina_social`).
5. `common/scripted_progress_bars/brz_religiao_bars.txt` (`brz_rel_secular_bar`, `brz_rel_ultramontano_bar`, `brz_rel_social_bar`).
6. `common/static_modifiers/brz_religiao_modifiers.txt` (modificadores finais das 3 rotas + custos temporários dos botões).
7. `common/scripted_buttons/brz_religiao_buttons.txt` (4 botões da JE).
8. `common/journal_entries/brz_questao_religiosa_je.txt` (JE ativa desde 1836 + `on_complete`).
9. `events/brz_religiao_events.txt` (eventos de pulso + conclusão das 3 rotas + remoção do Padroado).
10. Remoção dos arquivos/modificadores antigos de `questao_religiosa`.
11. Localização em `localization/braz_por/brz_religiao_l_braz_por.yml` e `localization/english/brz_religiao_l_english.yml`.

# Design Document — Dualidade Educacional: Bacharéis × Técnica (`pdx_106198`)

Documento de especificação técnica e balanceamento para o retrabalho do sistema de educação brasileira no mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

A proposta transforma decisões soltas (`colegio_pedro_segundo`, `ufop`, `ufmg`, `usp`, `gabinete_portugues_leitura_*`, etc.) em uma **cadeia de duas Journal Entries**:
1. **JE 1 — O Dilema Educacional (`brz_educacao_dilema_je`):** corrida de **duas barras concorrentes (`0–100`)** sem data fixa, que define o perfil intelectual do país.
2. **JE 2 — Rede de Instituições (Bacharelista ou Técnica):** destravada conforme o vencedor da JE 1, liberando 4 marcos institucionais (cada um com seu próprio bônus, **sem bônus adicional ao concluir a JE 2**).

> **Princípio de balanceamento:** como esta é uma mecânica mais voltada ao *flavor* e à identidade do país do que a uma crise sistêmica pesada, todos os modificadores permanentes são **propositalmente modestos** — suficientes para o jogador querer completá-los e sentir diferença, sem quebrar o equilíbrio econômico ou tecnológico.

---

## 1. Base Histórica e Historiográfica

- **Ato Adicional de 1834:** descentralizou o ensino primário e secundário para as províncias sem transferir receita adequada, enquanto a Corte manteve o monopólio do ensino superior — consolidando o analfabetismo de base ao lado de ilhas de excelência.
- **Bacharelismo e Estado Imperial** (*José Murilo de Carvalho — A Construção da Ordem*): as Faculdades de Direito de Olinda/Recife e São Paulo (1827) e as de Medicina (RJ/BA) formaram uma elite homogênea, burocrática e formalista que ajudou a preservar a unidade territorial, mas reforçou o estigma escravocrata contra o trabalho manual.
- **Colégio Pedro II (1837):** modelo de ensino secundário humanístico/propedêutico voltado ao preparo para o ensino superior.
- **Ensino Técnico (Império → República):**
  - No Império, a formação de ofícios tinha caráter assistencialista (*Casas de Educandos Artífices*, *Asilo de Meninos Desvalidos* de 1874).
  - As exceções científicas de ponta foram a **Escola Politécnica do Rio** (herdeira da Real Academia Militar de 1810) e a **Escola de Minas de Ouro Preto (1876)** (Claude Henri Gorceix, foco prático/laboratorial em mineração e metalurgia).
  - Em **1909** (Nilo Peçanha), as **Escolas de Aprendizes Artífices** (19 escolas federais) criaram a base da rede que evoluiria para Liceus Industriais → Escolas Técnicas → **CEFETs / IFs**.
- **Anos 1920–1934:** criação da **Universidade do Rio de Janeiro (1920)** (futura UFRJ), **UMG/UFMG (1927)**, **Reforma Francisco Campos (1931)**, **Manifesto dos Pioneiros da Educação Nova (1932)** (Anísio Teixeira, Fernando de Azevedo, Lourenço Filho) e **USP (1934)** (junto à tradição da **Poli-USP** de 1893).

---

## 2. Estado Inicial do Brasil (1836, v1.15.3)

Verificado em `game/common/history/`:
- Tecnologia: o Brasil **já começa com `empiricism`** pesquisada.
- Lei de educação: começa com **`law_no_schools`** (sem instituição de escolas).
- Prédios iniciais: já possui `building_university` em `STATE_RIO_DE_JANEIRO` e `STATE_SAO_PAULO`.

Por isso, **o gatilho ideal não depende de data** e sim de **sair de `law_no_schools`**, o momento em que o jogador efetivamente cria o sistema escolar do país.

---

## 3. JE 1 — `brz_educacao_dilema_je` (Corrida de Duas Barras)

### 3.1 Ativação e Conclusão (Sem Limbo)
- **Visível (`is_shown_when_inactive`):** `c:BRZ ?= this` (e ainda não concluiu `brz_educacao_dilema_je`).
- **Ativação (`possible`):**
  - `c:BRZ ?= this`
  - `NOT = { has_law = law_type:law_no_schools }` *(ativa ao promulgar `law_religious_schools`, `law_private_schools` ou `law_public_schools`)*.
- **Conclusão (`complete`):** dispara automaticamente assim que **qualquer uma** das duas barras atingir **`100`**:
  - `scripted_bar_progress = { name = brz_bachareis_bar value >= 100 }` **OU**
  - `scripted_bar_progress = { name = brz_tecnico_bar value >= 100 }`
- **Sem `invalid` rígido:** se o jogador temporariamente voltar para `law_no_schools`, as barras apenas param de progredir por lei (evitando perder o progresso acumulado).

### 3.2 Regra do Meio-Termo (≥ 75%)
Ao completar a JE 1, compara-se o valor da barra perdedora:

| Situação no momento do término | Vencedor | Multiplicador do bônus permanente | JE 2 liberada |
| :--- | :--- | :--- | :--- |
| **Bacharéis = 100** e Técnico **< 75** | Bacharéis (Pleno) | **`100%`** (`brz_edu_bachareis_pleno_m`) | `brz_educacao_bachareis_je` |
| **Bacharéis = 100** e Técnico **≥ 75** | Bacharéis (Meio-Termo) | **`50%`** (`brz_edu_bachareis_meio_m`) | `brz_educacao_bachareis_je` |
| **Técnico = 100** e Bacharéis **< 75** | Técnico (Pleno) | **`100%`** (`brz_edu_tecnico_pleno_m`) | `brz_educacao_tecnico_je` |
| **Técnico = 100** e Bacharéis **≥ 75** | Técnico (Meio-Termo) | **`50%`** (`brz_edu_tecnico_meio_m`) | `brz_educacao_tecnico_je` |

> **Regra de desempate** (caso ambas cruzem `100` no mesmo pulso mensal): comparar o valor exato de progresso bruto; em empate literal, vence a barra com maior taxa mensal atual. Em ambos os casos o modificador entra com **`50%`**, pois a barra perdedora estará ≥ 75.

---

### 3.3 Progressão Mensal das Duas Barras (`0–100`)

Ambas iniciam em **`0`**. A ideia é que uma campanha focada feche a corrida em torno de **15–25 anos** após instituir escolas (aprox. `+0.4` a `+0.7`/mês na barra principal), enquanto uma campanha mista chegue mais perto do meio-termo.

#### Barra A — `brz_bachareis_bar` (Tradição Bacharelista)
| Fonte | Ganho mensal |
| :--- | :--- |
| Base natural (herança imperial/jurídica) | **`+0.10`** |
| Lei `law_religious_schools` **ou** `law_private_schools` | **`+0.15`** |
| `building_art_academy` (níveis totais no país) | **`+0.02`** por nível *(teto `+0.20`)* |
| `building_government_administration` (níveis totais no país) | **`+0.005`** por nível *(teto `+0.15`)* |
| `ig_landowners` **ou** `ig_intelligentsia` no governo com aprovação ≥ `0` | **`+0.05`** cada *(máx. `+0.10`)* |
| `law_slavery_banned` ainda **não** promulgada *(estigma do trabalho manual)* | **`+0.05`** |
| Nível de `institution_schools` | **`+0.02`** por nível *(teto `+0.10`)* |

| **Impactos cruzados com outras frentes *(se ativas/concluídas)*** | |
| • `amendment_abertura_cairuana` **ou** `brz_eco_cairu_m` *(Economia)* | **`+0.06`** |
| • `brz_rel_ultramontana_m` *(Religião)* | **`+0.05`** |
| • `brz_estado_capturado_m` *(Patrimonialismo — falha)* | **`+0.05`** |

#### Barra B — `brz_tecnico_bar` (Tradição Técnico-Científica)
| Fonte | Ganho mensal |
| :--- | :--- |
| Base natural | **`+0.05`** |
| Lei `law_public_schools` | **`+0.20`** |
| `building_construction_sector` (níveis totais no país) | **`+0.01`** por nível *(teto `+0.20`)* |
| Prédios industriais e de mineração (`bg_manufacturing` + `bg_mining`, a cada 10 níveis) | **`+0.02`** por bloco de 10 níveis *(teto `+0.20`)* |
| `ig_industrialists` **ou** `ig_trade_unions` no governo com aprovação ≥ `0` | **`+0.05`** cada *(máx. `+0.10`)* |
| Tecnologia pesquisada: `mechanical_tools` / `steelworking` / `bessemer_process` | **`+0.05`** *(se pelo menos 1)* / **`+0.10`** *(se ≥ 2)* |
| Nível de `institution_schools` | **`+0.02`** por nível *(teto `+0.10`)* |
| **Impactos cruzados com outras frentes *(se ativas/concluídas)*** | |
| • `amendment_tarifa_alves_branco` **ou** `brz_eco_maua_m` *(Economia)* | **`+0.06`** |
| • `brz_rel_secular_m` **ou** `brz_rel_social_m` *(Religião)* | **`+0.05`** |
| • `brz_estado_burocratico_m` *(Patrimonialismo — sucesso)* | **`+0.05`** |

> **Nota de ritmo:** com `institution_schools` nível 2–3, leis ativas e expansão normal, a barra líder deve crescer em torno de **`+0.40` a `+0.65`/mês** (13–21 anos para bater `100`).

### 3.4 Botões de Impulso na JE 1 (Opcional, para agência do jogador)
Permitem que o jogador empurre ativamente um dos lados caso queira direcionar o desfecho:

1. **`brz_priorizar_humanidades_button`** (*Priorizar Cátedras e Direito*):
   - *Cooldown:* **5 anos** (`1825 dias`).
   - *Custo:* `-50` autoridade ou pequeno modificador temporário (`-5%` `country_bureaucracy_mult` por 2 anos — custo administrativo).
   - *Efeito:* **`+12`** em `brz_bachareis_bar`; `+2` aprovação de `ig_intelligentsia` e `+1` de `ig_landowners` por 2 anos.
2. **`brz_priorizar_tecnico_button`** (*Fomentar Escolas Técnicas e Ofícios*):
   - *Cooldown:* **5 anos** (`1825 dias`).
   - *Custo:* `country_expenses_add` / modificador temporário (`+5%` `country_institution_cost_institution_schools_mult` por 2 anos).
   - *Efeito:* **`+12`** em `brz_tecnico_bar`; `+2` aprovação de `ig_industrialists` por 2 anos e `-1` de `ig_landowners` por 2 anos.

---

## 4. Bônus Permanentes da JE 1 (Modestos e Equilibrados)

Todos os modificadores abaixo foram validados em `game/common/modifier_type_definitions/` na v1.15.3.

### 4.1 Caminho Bacharelista (`brz_edu_bachareis_pleno_m` vs. `meio_m`)

| Modificador (v1.15.3) | Pleno (`100%`) | Meio-Termo (`50%`) | Justificativa temática |
| :--- | :---: | :---: | :--- |
| `building_art_academy_throughput_add` | **`+0.10`** (`+10%`) | **`+0.05`** (`+5%`) | Letras, filosofia e produção cultural |
| `building_government_administration_throughput_add` | **`+0.05`** (`+5%`) | **`+0.025`** (`+2.5%`) | Burocracia treinada em Direito |
| `state_bureaucracy_population_base_cost_factor_mult` | **`-0.05`** (`-5%`) | **`-0.025`** (`-2.5%`) | Eficiência administrativa estatal |
| `state_mortality_mult` | **`-0.03`** (`-3%`) | **`-0.015`** (`-1.5%`) | Tradicionais faculdades de Medicina |
| `country_institution_cost_institution_schools_mult` | **`-0.08`** (`-8%`) | **`-0.04`** (`-4%`) | Menor custo de estrutura/laboratórios |
| `country_prestige_mult` | **`+0.05`** (`+5%`) | **`+0.025`** (`+2.5%`) | Reconhecimento diplomático e intelectual |
| `country_society_tech_research_speed_mult` | **`+0.05`** (`+5%`) | **`+0.025`** (`+2.5%`) | Foco em humanidades e ciências sociais |
| `interest_group_ig_intelligentsia_pol_str_mult` | **`+0.05`** (`+5%`) | **`+0.025`** (`+2.5%`) | Peso político da elite letrada |
| `interest_group_ig_landowners_pol_str_mult` | **`+0.05`** (`+5%`) | **`+0.025`** (`+2.5%`) | Aliança com os bacharéis rurais |
| `interest_group_ig_petty_bourgeoisie_pol_str_mult` | **`+0.05`** (`+5%`) | **`+0.025`** (`+2.5%`) | Funcionalismo e profissões liberais |

> **Nota sobre "apoio dos IGs":** como `approval_add` permanente pode tornar a gestão política trivial demais, a opção mais limpa e equilibrada é usar `pol_str_mult = +0.05` permanente + um pequeno bônus de aprovação **temporário** (`+2` por 5 anos) no evento de conclusão. Se preferir `approval_add` permanente, `+1` no pleno / `0` (ou `+1` por 10 anos) no meio-termo.

### 4.2 Caminho Técnico (`brz_edu_tecnico_pleno_m` vs. `meio_m`)

| Modificador (v1.15.3) | Pleno (`100%`) | Meio-Termo (`50%`) | Justificativa temática |
| :--- | :---: | :---: | :--- |
| `building_construction_sector_throughput_add` | **`+0.05`** (`+5%`) | **`+0.025`** (`+2.5%`) | Engenharia civil e obras públicas |
| `building_group_bg_manufacturing_throughput_add` | **`+0.04`** (`+4%`) | **`+0.02`** (`+2%`) | Operários e engenheiros na indústria |
| `building_group_bg_mining_throughput_add` | **`+0.04`** (`+4%`) | **`+0.02`** (`+2%`) | Engenharia de minas e metalurgia |
| `country_production_tech_research_speed_mult` | **`+0.05`** (`+5%`) | **`+0.025`** (`+2.5%`) | Foco em STEM e produção |
| `state_pop_qualifications_mult` | **`+0.10`** (`+10%`) | **`+0.05`** (`+5%`) | Formação técnica e profissionalizante |
| `country_institution_cost_institution_schools_mult` | **`+0.10`** (`+10%`) | **`+0.05`** (`+5%`) | *Trade-off:* laboratórios e oficinas mais caros |

> **Trade-off implícito:** além de ser ligeiramente mais cara (`+10%` no custo da instituição), a rota Técnica não ganha o desconto de burocracia nem o bônus imediato de prestígio/pesquisa social; em compensação, acelera a base produtiva no médio/longo prazo.

---

## 5. JE 2 — Rede de Instituições (Sem Bônus ao Concluir)

Ambas as JEs de seguimento funcionam como um **painel de 4 botões** (`scripted_buttons`). A JE 2 é concluída automaticamente quando os 4 botões forem ativados — **sem conceder modificador extra de conclusão**, pois cada instituição já entrega seu próprio bônus permanente.

> **Correção técnica importante em relação ao mod antigo:** em [brasil_mod_decisions.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/decisions/brasil_mod_decisions.txt), `ufmg_m` e `usp_m` colocavam `country_production_tech_research_speed_mult` e `country_tech_research_speed_mult` dentro de um modificador aplicado no **estado**. Na nova implementação, **bônus de estado** (`state_*`, `building_*` local) ficam no estado alvo, e **bônus nacionais** (`country_*`) devem ser aplicados no **escopo de país**.

### 5.1 `brz_educacao_bachareis_je` (Caminho Bacharelista)

| Instituição (Botão) | Requisitos sugeridos | Escopo | Modificador permanente (modesto) |
| :--- | :--- | :--- | :--- |
| **Colégio Pedro II** | `STATE_RIO_DE_JANEIRO` com `building_university >= 3` | Estado (`RJ`) | `state_education_access_add = 0.03`<br>`state_pop_qualifications_mult = 0.05` |
| **Colégios Militares** | `has_technology_researched = general_staff` (ou `army_size >= 25`) e `building_barrack >= 5` em `RJ` | País | `state_education_access_add = 0.01` *(ou `building_barrack_throughput_add = 0.02`)*<br>`country_military_tech_spread_mult = 0.05`<br>`interest_group_ig_armed_forces_pol_str_mult = 0.03`<br>*Se `brz_questao_militar_je` ativa:* **`+6`** `brz_mil_consolidacao_bar` e **`-4`** `brz_mil_politico_bias` |
| **UFRJ** *(Universidade do Rio de Janeiro)* | `STATE_RIO_DE_JANEIRO` com `building_university >= 7` e `has_technology_researched = philosophical_pragmatism` | Estado (`RJ`) + País | Estado: `state_education_access_add = 0.03`<br>País: `country_society_tech_research_speed_mult = 0.02`, `country_prestige_add = 10`<br>*Se `brz_saude_je` ativa:* **`+5`** em `brz_febre_amarela_bar` e `brz_variola_bar` |
| **PUC** *(Pontifícia Universidade Católica)* | `building_university >= 5` em `RJ` **e** `NOT = { has_law = law_type:law_state_atheism }` | País | `state_education_access_wealth_add = 0.002`<br>`country_institution_cost_institution_schools_mult = -0.05`<br>`interest_group_ig_devout_approval_add = 1` *(ou +2 decaying por 5 anos)*<br>*Com Religião:* **Ultramontana** → `+2` aprovação `ig_devout` (3 anos); **Secularismo** → `-1` aprovação `ig_intelligentsia` (2 anos) |

#### Nota Histórica sobre a PUC e Opções Substitutas (pré-1936)
A **PUC-Rio** foi fundada historicamente em **1941** (5 anos após o recorte de 1836–1936 do jogo). Ela está mantida acima como decisão de *design/flavor*, mas caso no futuro queira substituir por uma instituição estritamente dentro da época:

1. **Faculdades de Direito de Olinda/Recife e São Paulo** (1827 — *Largo de São Francisco* e *Convento de São Francisco*): foco em `building_government_administration_throughput_add` e `country_bureaucracy_mult = 0.02` (em `PE`/`SP`).
2. **Academia Brasileira de Letras (ABL)** (1897): pode absorver `academia_letras_je` existente no mod — bônus de `building_art_academy_throughput_add = 0.05` e `country_prestige_add = 10`.
3. **Real Gabinete Português de Leitura** (1837): já existe em 3 decisões antigas (`gabinete_portugues_leitura_*`) — pode dar `state_education_access_add = 0.02` e `country_society_tech_spread_mult = 0.03`.
4. **Universidade Mackenzie** (1870/1896, SP — ensino confessional protestante/presbiteriano) ou **Faculdade de Medicina da Bahia / Rio** (1808/1832 — `state_mortality_mult = -0.02`).

---

### 5.2 `brz_educacao_tecnico_je` (Caminho Técnico)

| Instituição (Botão) | Requisitos sugeridos | Escopo | Modificador permanente (modesto) |
| :--- | :--- | :--- | :--- |
| **UFOP** *(Escola de Minas de Ouro Preto)* | `STATE_MINAS_GERAIS` com `building_university >= 3` e `has_technology_researched = dynamite` (ou `nitroglycerin`) | Estado (`MG`) | `state_education_access_add = 0.02`<br>`building_group_bg_mining_throughput_add = 0.08` |
| **UFMG** *(Universidade de Minas Gerais)* | `STATE_MINAS_GERAIS` com `building_university >= 7` *(não exige BH)* | Estado (`MG`) + País | Estado: `state_education_access_add = 0.03`<br>País: `country_production_tech_research_speed_mult = 0.02`<br>*Bônus opcional se **Belo Horizonte** (`brz_cidade_bh_btn`) já tiver sido fundada:* `+5%` `state_construction_mult` em `MG` por 2 anos |
| **USP** *(Universidade de São Paulo / Poli-USP)* | `STATE_SAO_PAULO` com `building_university >= 7` | Estado (`SP`) + País | Estado: `state_education_access_add = 0.03`<br>País: `country_tech_research_speed_mult = 0.03` |
| **CEFETs** *(Escolas de Aprendizes Artífices)* | `has_law = law_type:law_public_schools` **ou** `has_technology_researched = steel_frame_buildings` + `building_construction_sector >= 10` no país | País | `state_pop_qualifications_mult = 0.05`<br>`building_construction_sector_throughput_add = 0.03`<br>*Se `brz_rel_social_m` (Igreja Social) ativa:* isenta o requisito de `law_public_schools` e dá `+1` aprovação temporária de `ig_trade_unions` |

---

## 6. Destino dos Arquivos Antigos do Mod

| Arquivo/ID atual | O que acontece |
| :--- | :--- |
| `colegio_pedro_segundo` (`brasil_mod_decisions.txt`) | **Removido** → vira botão em `brz_educacao_bachareis_je`. |
| `ufop`, `ufmg`, `usp` (`brasil_mod_decisions.txt`) | **Removidos** → viram botões em `brz_educacao_tecnico_je`. |
| `gabinete_portugues_leitura_*` (`brasil_mod_decisions.txt`) | Opcional: manter como decisões de *flavor* independentes ou transformar em eventos/botões extras caso substitua a PUC. |
| `arquivos_museu_nacional` (`brasil_mod_decisions.txt`) | Mantido independente (ou integrado como evento de impulso em `brz_educacao_dilema_je`). |
| `academia_letras_je.txt` | Mantido independente (ou absorvido como evento ligado à rota Bacharelista). |

---

## 7. Sinergias com Outras Frentes do Mod

- **Parlamentarismo às Avessas ([design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** a `amendment_lei_saraiva` dá peso eleitoral a alfabetização, burocratas e acadêmicos; além disso, `brz_edu_bachareis_*` (`-6`/`-3`) e `brz_edu_tecnico_*` (`+6`/`+3`) entram no *target* de `parlamento_bar`.
- **Economia ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)):** *Mauasiano + Técnico* potencializa industrialização pesada; *Cairuano + Bacharéis* mantém o aparelho estatal barato. As emendas comerciais e desfechos da JE 1 de Economia empurram **`+0.06`/mês** na respectiva barra da JE 1 de Educação. No sentido inverso, concluir Educação como **Técnico** soma **`+0.05`/mês** em `brz_maua_bar` (e **Bacharéis** soma **`+0.05`/mês** em `brz_cairu_bar`) enquanto `brz_economia_dilema_je` estiver aberta — e a rota **Técnica** alivia em **`-0.2%`** a meta trimestral de PIB do **Encilhamento**.
- **Saúde ([design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)):** o `-3%` de mortalidade dos Bacharéis (Medicina) ameniza os surtos, e `brz_edu_bachareis_pleno_m` (`+0.08`/mês) / `meio_m` (`+0.04`/mês) aceleram as 4 barras médicas. Em contrapartida, o botão **UFRJ** soma **`+5`** em `brz_febre_amarela_bar` e `brz_variola_bar` se `brz_saude_je` ainda estiver ativa.
- **Patrimonialismo ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)):** concluir a rota **Bacharelista** aplica agravante patrimonialista (`brz_patrimonialismo_bacharel_*_m`) enquanto `brz_patrimonialismo_je` estiver aberta. No sentido inverso, `brz_estado_capturado_m` empurra **`+0.05`/mês** em `brz_bachareis_bar` e `brz_estado_burocratico_m` empurra **`+0.05`/mês** em `brz_tecnico_bar`.
- **Exército ([design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)):** `brz_mil_social_target` lê Bacharéis (`-4`/`-2`) vs. Técnico (`+6`/`+3`). O botão **Colégios Militares** soma **`+6`** em `brz_mil_consolidacao_bar` e **`-4`** em `brz_mil_politico_bias` se `brz_questao_militar_je` estiver ativa.
- **Orinoco / Guianas ([plano_bacia_do_prata.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/plano_bacia_do_prata.md) — Fase 2):** concluir a rota **Bacharelista** (`brz_edu_bachareis_*`) dá pequeno bônus de prestígio/aceitação diplomática nas negociações de compra das Guianas (tradição do Itamaraty / Barão do Rio Branco).
- **Pós-Abolição ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)):** concluir o caminho **Técnico** (`brz_edu_tecnico_*`) dá bônus mensal na barra **`Integração Plena`** de `ex_escravos_je` (quebra do estigma contra o trabalho manual); já o caminho **Bacharelista** (`brz_edu_bachareis_*`) empurra levemente **`Integração Precária`**.
- **Religião ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)):** `law_religious_schools` alimenta Bacharéis e Ultramontanismo. `brz_rel_ultramontana_m` empurra **`+0.05`/mês** em `brz_bachareis_bar` e reforça o botão **PUC** (`+2` aprovação `ig_devout` por 3 anos); `brz_rel_secular_m` e `brz_rel_social_m` empurram **`+0.05`/mês** em `brz_tecnico_bar`; Secularismo gera leve atrito na **PUC** (`-1` `ig_intelligentsia` por 2 anos); e **Igreja Social** isenta `law_public_schools` e dá `+1` aprovação temporária de `ig_trade_unions` no botão **CEFETs**. No sentido inverso (se `brz_questao_religiosa_je` ainda estiver aberta), ativar **PUC** soma **`+6` pontuais** em `brz_rel_ultramontano_bar` (ou **`+4`** em `brz_rel_social_bar` se `labor_movement` pesquisada) e concluir a rota **Técnica** soma **`+0.04`/mês** em `brz_rel_secular_bar`.
- **Urbanização & Cultura ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)):** Bacharéis reforça `brz_cultura_je` via `building_art_academy_throughput_add`; os marcos *Romantismo* e *Realismo/ABL* somam **`+4`** pontuais em `brz_bachareis_bar` se a JE 1 ainda estiver aberta; e **Belo Horizonte** (`brz_cidade_bh_btn`) concede bônus opcional temporário (`+5%` construção em `MG` por 2 anos) ao ativar **UFMG** (sem ser requisito).
- **Nordeste ([design_nordeste_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_nordeste_brasil.md)):** concluir a rota **Técnica** (`brz_edu_tecnico_pleno_m` / `meio_m`) concede pequeno desconto de custo/duração em **`brz_sf_transposicao_btn`** e **`brz_ne_ifocs_btn`** (obras de engenharia hidráulica).

### Checagem de acúmulo (*stacking* calibrado entre os 9 docs)
- **`country_society_tech_research_speed_mult`:** Bacharéis Pleno (`+5%`) + UFRJ (`+2%`) + Manguinhos (`+2%`) + Cultura JE 2 (`+5%` máx.) + Secularismo (`+3%`) = **`+17%` máx.** *(reduzido de `+21%`)*.
- **`country_production_tech_research_speed_mult`:** Técnico Pleno (`+5%`) + UFMG (`+2%`) + Mauá (`+3%`) = **`+10%` máx.** *(reduzido de `+13%`; + `3%` de pesquisa geral da USP = `+13%`)*.
- **`state_bureaucracy_population_base_cost_factor_mult`:** Bacharéis Pleno (`-5%`) + Patrimonialismo inicial (`-9%`) + Código Civil (`-3%`) + Padroado Régio (`-3%`) = **`-20%`** *(temporário até a reforma do Estado e fim do Padroado)*.

---

## 8. Ordem de Implementação Prevista

1. `common/scripted_progress_bars/brz_educacao_bars.txt` (`brz_bachareis_bar` e `brz_tecnico_bar`, `0–100`).
2. `common/scripted_values/brz_educacao_values.txt` (fórmulas mensais de progresso com tetos).
3. `common/static_modifiers/brz_educacao_modifiers.txt` (`pleno_m`, `meio_m`, modificadores das 8 instituições e custos dos botões de impulso).
4. `common/scripted_buttons/brz_educacao_buttons.txt` (2 botões de impulso na JE 1 + 8 botões das JEs 2).
5. `common/journal_entries/brz_educacao_je.txt` (`brz_educacao_dilema_je`, `brz_educacao_bachareis_je`, `brz_educacao_tecnico_je`).
6. `events/brz_educacao_events.txt` (eventos narrativos de conclusão da JE 1 — Pleno vs. Meio-Termo para cada lado).
7. Remoção das decisões antigas duplicadas em `common/decisions/brasil_mod_decisions.txt`.
8. Localização em `localization/braz_por/brz_educacao_l_braz_por.yml` e `localization/english/brz_educacao_l_english.yml`.

# Referência de Mecânicas de Flavor — Victoria 3 (1.10 a 1.15)

Este documento mapeia as mecânicas utilizadas pelos desenvolvedores do Victoria 3 para adicionar *flavor* histórico entre as atualizações **1.10** e **1.15** (baseado nos arquivos reais de `game/` da versão 1.15.3), explicando **como cada padrão funciona por baixo dos panos** e **como adaptá-los ao mod do Brasil (`pdx_106198/`)**.

---

## Sumário

1. [A evolução do design (1.10–1.15)](#1-a-evolução-do-design-110115)
2. [As primitivas técnicas reutilizáveis](#2-as-primitivas-técnicas-reutilizáveis)
   - [2.1 Journal Entries com múltiplos `outcome`](#21-journal-entries-com-múltiplos-outcome)
   - [2.2 Amendments (Emendas de Leis)](#22-amendments-emendas-de-leis)
   - [2.3 Scripted Progress Bars e o padrão *Pivot*](#23-scripted-progress-bars-e-o-padrão-pivot)
   - [2.4 Scripted Buttons](#24-scripted-buttons)
   - [2.5 Custom JE Widgets (`gui/journal_entry_widgets/`)](#25-custom-je-widgets-guijournal_entry_widgets)
   - [2.6 `scaling_modifiers_while_active`](#26-scaling_modifiers_while_active)
   - [2.7 Interações de personagem, ações diplomáticas e upgrades de decretos](#27-interações-de-personagem-ações-diplomáticas-e-upgrades-de-decretos)
3. [Mapa detalhado por atualização / DLC](#3-mapa-detalhado-por-atualização--dlc)
   - [1.10 — National Awakening (`dlc014`, `05_` / `ip3`) — Áustria e Bálcãs](#110--national-awakening-dlc014-05--ip3--áustria-e-bálcãs)
   - [1.12 — Iberian Twilight (`dlc016`, `06_` / `ip4`) — Espanha e Portugal](#112--iberian-twilight-dlc016-06--ip4--espanha-e-portugal)
   - [1.13 — The Great Wave (`dlc018`, `07_` / `ep2`) — Japão](#113--the-great-wave-dlc018-07--ep2--japão)
   - [1.15 — State and Revolution (`dlc019`, `08_`, `09_` / `ip5`) — Rússia](#115--state-and-revolution-dlc019-08-09--ip5--rússia)
4. [Aplicações práticas para o Brasil](#4-aplicações-práticas-para-o-brasil)
5. [Checklist de arquivos de referência no jogo base](#5-checklist-de-arquivos-de-referência-no-jogo-base)

---

## 1. A evolução do design (1.10–1.15)

Antes da 1.10, o *flavor* da maioria dos países dependia de *Journal Entries* binários (`complete` / `fail`) somados a cadeias de eventos aleatórios. Entre a **1.10** e a **1.15**, a Paradox consolidou uma arquitetura muito mais interativa e modular:

| Versão | DLC (nome oficial) | ID / Prefixo | Foco principal | Grande inovação de design |
| :--- | :--- | :--- | :--- | :--- |
| **1.10** | *National Awakening* | `dlc014` / `05_` / `ip3` | Áustria, Hungria e Bálcãs | JEs de integração granular por botões + emendas institucionais históricas |
| **1.12** | *Iberian Twilight* | `dlc016` / `06_` / `ip4` | Espanha, Portugal, Cuba, Filipinas | Barras duplas com *pivot* dinâmico + JEs mestre/sub-JEs + negociação de leis com emendas |
| **1.13** | *The Great Wave* | `dlc018` / `07_` / `ep2` | Japão (Bakumatsu → Meiji → Zaibatsu) | Widgets customizados dentro de JEs (retrato + lista de facções/daimyos) + JEs ligados a companhias |
| **1.15** | *State and Revolution* | `dlc019` / `08_`, `09_` / `ip5` | Rússia (Czarismo → Revolução → URSS) | Painel de comando completo (5 widgets), moeda interna (`tsarpoints_var`), pool dinâmico de missões, upgrades de decretos e 3 barras concorrentes |

---

## 2. As primitivas técnicas reutilizáveis

### 2.1 Journal Entries com múltiplos `outcome`

Em vez de apenas `complete` e `fail`, os JEs modernos usam vários blocos `outcome = { ... }` independentes. Cada bloco define sua própria cor, cabeçalho, condição de disparo e efeito de conclusão.

```pdx
outcome = {
	header = je_the_two_spains_liberal_header
	effect_header = je_the_two_spains_on_liberal_victory_header
	color = "gold_positive"
	conclusion_desc = je_the_two_spains_liberal_conclusion_desc
	flags = { historical } # opcional: marca o desfecho histórico
	trigger = {
		# condições desse final específico
	}
	effect = {
		trigger_event = { id = ... }
	}
	event_outcome_desc = { ... } # mostra uma prévia do resultado no tooltip
}
```

**Por que usar:** evita "gambiarras" com `if/else` gigantes dentro de `on_complete` e deixa o jogador ver claramente *quais* finais existem e o que precisa para atingir cada um (ex.: Império estável vs. golpe militar vs. república oligárquica).

---

### 2.2 Amendments (Emendas de Leis)

Documentação oficial do jogo: `game/common/amendments/amendments.md`.

Uma *amendment* é uma **sub-regra anexada a uma lei ativa**. Ela evita a explosão combinatória de criar dezenas de variantes de leis (como `law_wealth_voting_coronelismo`, `law_census_voting_coronelismo`, etc.) porque uma mesma emenda pode listar várias leis em `allowed_laws`.

Campos principais:
- `parent = law_key`: define a lei "pai" que determina como IGs e movimentos políticos enxergam a emenda.
- `allowed_laws = { ... }`: em quais leis ativas a emenda pode ser anexada.
- `modifier = { ... }`: modificadores somados à lei.
- `tax_modifier_very_low` … `tax_modifier_very_high`: modificadores que dependem do nível de imposto.
- `institution` + `institution_modifier`: bônus/penalidades aplicados à instituição associada.
- `possible = { ... }`: quando a emenda pode ser adicionada.
- `can_repeal = { ... }`: condição para revogar (muito usado para "trancar" vícios históricos até o jogador cumprir requisitos!).
- `would_sponsor = { ... }`: usado pelo sistema de **negociação de leis** — decide quais IGs oferecem apoiar a lei em troca de aprovar essa emenda.
- `amendment_activism_multiplier`: quanto radicalismo/ativismo de movimento a emenda gera.
- `on_activate` / `on_deactivate`: efeitos disparados quando entra ou sai de vigor.

**Exemplo real ouro para o Brasil** — `amendment_electoral_clientelism` (`game/common/amendments/00_amendments_historical_04.txt`):
- Pode ser anexada a `law_oligarchy`, `law_landed_voting`, `law_wealth_voting`, `law_census_voting` e `law_universal_suffrage`.
- Dá `+10%` de autoridade e `-25%` de impacto de confiança eleitoral.
- **Trava de revogação:** exige `legitimacy >= legitimacy_to_repeal_amendment` **e** `var:electoral_fraud_abolish_var >= 5` (ou seja, você não simplesmente clica em "revogar caciquismo" no dia 1; precisa desmontar o sistema antes).
- É patrocinada (`would_sponsor`) por `ig_landowners`, `ig_industrialists` ou qualquer IG com `approval > 0`.

E o contraponto direto no mesmo arquivo é `amendment_tradition_of_free_elections`, que usa `country_forbid_electoral_fraud_bool = yes` e só pode ser revogada se o governante e um IG poderoso no governo desejarem ditadura.

---

### 2.3 Scripted Progress Bars e o padrão *Pivot*

As barras ficam em `game/common/scripted_progress_bars/` e são acopladas ao JE via `scripted_progress_bar = nome_da_barra`. Um mesmo JE pode ter **2 ou 3 barras**.

As barras mais antigas simplesmente somavam/subtraíam um valor fixo por mês, o que fazia a barra "bater no teto" ou "zerar" rápido demais. Desde a 1.12, os devs passaram a usar o **padrão *pivot* (equilíbrio dinâmico)**:

```pdx
monthly_progress = {
	progress_condition = {
		limit = {
			owner = {
				has_variable = two_spains_pivot_var
				has_variable = two_spains_current_var
			}
		}
		add = {
			desc = "two_spains_progress_bar_moderating_factor_tt"
			value = owner.var:two_spains_pivot_var
			subtract = owner.var:two_spains_current_var
			multiply = 0.05 # velocidade de convergência
		}
	}
}
```

**Como funciona na prática:**
1. Um `script_value` calcula o **ponto de equilíbrio** (`pivot_var`, de 0 a 100) com base no estado real do país (força dos IGs, aprovação, leis, turmoil, economia, guerras).
2. A barra lê o próprio valor atual (`current_var`) via `"scope:journal_entry.scripted_bar_progress(nome_da_barra)"`.
3. Todo mês, a barra anda uma fração (`multiply = 0.05`, ou seja, 5% da distância) em direção ao `pivot_var`.
4. **Resultado:** a barra nunca foge do controle sem motivo. Se o jogador enfraquece os conservadores, o *pivot* muda e o pêndulo desliza gradualmente para o lado liberal; se há uma crise, o *pivot* pula e a barra acelera.

Também vale notar:
- Barras **semanais** (`weekly_progress`) são usadas para ameaças iminentes, como `je_ip4_coup_progress_bar` (golpe militar), onde generais com `golpista_var` empurram a barra para cima e `loyalty` / `country_coup_resistance` empurram para baixo.
- Barras **customizadas visualmente** aceitam `progress_texture`, `background_texture`, `glow_texture`, `marker = yes`, `left_icon` e `right_icon` (excelente para representar cabo-de-guerra entre dois lados!).

---

### 2.4 Scripted Buttons

Ficam em `game/common/scripted_buttons/` e são declarados dentro do JE via `scripted_button = nome_do_botao`.

Estrutura básica (`matter_of_hungary_dual_monarchy_button` em `05_austria_buttons.txt`):
- `visible = { ... }`: esconde o botão quando já concluído ou irrelevante.
- `possible = { ... }`: requisitos (leis, tecnologia, estados, paz, etc.).
- `selected = { ... }`: estado visual para botões de alternância/em progresso.
- `effect = { ... }`: efeitos executados (criar país, mudar variável, disparar evento, adicionar emenda).
- `ai_chance = { ... }`: chance de a IA clicar no botão.

**Usos criativos vistos na 1.10–1.15:**
- **Checklist de integração**: `je_danubian_federation` tem 10 botões (um por cultura) + 1 botão final.
- **Gestão de crise**: `je_tenpo_crisis` usa botões para medidas emergenciais (combater estocagem de arroz, ordenança frugal, confiscar terras).
- **Negociação de lei**: `06_negotiation_buttons.txt` e `06_government_petition_buttons.txt` oferecem "encerrar" ou "estender" prazo.
- **Planos econômicos**: `00_ip5_04_buttons.txt` permite escolher foco industrial (indústria pesada, leve, transporte, agricultura, eletrificação) ou até "trapacear nos números" (`je_five_year_plan_cheat_button`) / "reduzir metas".

---

### 2.5 Custom JE Widgets (`gui/journal_entry_widgets/`)

Desde a 1.13 (`ep2_japan_widgets.gui`) e expandido na 1.15 (`tsarpoints_widgets.gui`), um JE pode embutir **painéis de GUI customizados** diretamente nos containers internos da janela de Journal Entry:

```pdx
widget = {
	gui = "gui/journal_entry_widgets/tsarpoints_widgets.gui"
	name = "widget_je_tsarpoints_characters"
	container = "custom_widget_container_je_icon"
}
```

Containers disponíveis usados pela Paradox:
- `custom_widget_container_je_icon` — substitui ou complementa o ícone do JE (ex.: retrato grande do Imperador ou do Czar).
- `custom_widget_container_2` — área para modificadores/recursos ativos.
- `custom_widget_container_buttons` — grade customizada de botões.
- `custom_widget_container_3` — listas dinâmicas (ex.: lista de daimyos e suas lealdades no Japão; lista de missões/sub-JEs ativos e em destaque na Rússia).

> **Dica de escopo:** widgets customizados dão um acabamento absurdo, mas exigem editar `.gui` + `scripted_guis`. Para prototipar rápido no mod do Brasil, dá para fazer 90% da lógica apenas com JE + barras + botões + emendas, e adicionar widget GUI depois para a mecânica principal (como o Poder Moderador).

---

### 2.6 `scaling_modifiers_while_active`

Permite aplicar um modificador enquanto o JE está ativo cujo multiplicador acompanha automaticamente uma variável ou `script_value` — sem precisar ficar fazendo `remove_modifier` / `add_modifier` em todo pulso mensal.

```pdx
scaling_modifiers_while_active = {
	modifier = modifier_tsarpoints
	value = {
		value = var:tsarpoints_var
	}
}
```

**Uso atual no jogo base:** `08_tsarpoints.txt` e `00_communism.txt`. É muito mais limpo e performático para representar **nível de autoridade do imperador, prestígio militar, grau de corrupção patrimonialista ou estabilidade regencial**.

---

### 2.7 Interações de personagem, ações diplomáticas e upgrades de decretos

- **Character Interactions (`common/character_interactions/`)**: ex.: `proclaim_regent_monarch` (`00_iberian_interactions.txt`) — permite que um regente vire monarca após `var:regency_years > 10` e sem herdeiro, aplicando um modificador cuja força depende da `popularity` do personagem.
- **Diplomatic Actions (`common/diplomatic_actions/`)**: ex.: `58_tsarpoints_install_subject_ruler.txt` — ação exclusiva desbloqueada por mecânica de *flavor* para impor governantes em súditos.
- **Upgrade de decretos (padrão Tsarpoints)**: em vez de criar um botão que apenas dá bônus passivo em um estado, a Rússia **substitui decretos base por versões melhoradas** (`decree_promote_social_mobility_tsarpoints`, etc.) e os reverte automaticamente (`tsarpoints_replace_decree`) caso a monarquia caia.

---

## 3. Mapa detalhado por atualização / DLC

### 1.10 — *National Awakening* (`dlc014`, `05_` / `ip3`) — Áustria e Bálcãs

**Tema:** manter um império conservador e multiétnico funcionando sob pressão nacionalista.

- **`je_metternich`** (`05_metternich.txt`):
  - Amarra o destino do país a um **estadista chave** (`metternich_scope`), ao **herdeiro** (`franz_joseph_scope`) e à presença de um IG no governo (`landowners_out_var`).
  - Falha se houver revolução em andamento (`civil_war_progress >= 0.25`), Primavera dos Povos (`had_springtime_revolution`) ou se os latifundiários ficarem mais de 6 meses fora do governo.
- **`je_matter_of_hungary` e `je_austrian_neo_absolutism`** (`05_austria_journal_entries.txt`):
  - Usa barra de pressão constitucional (`austrian_neo_absolutism_constitutional_pressure_progress_bar`) e botões em `05_austria_buttons.txt` (Monarquia Dual, integrar Crown Lands, abolir autonomia, abolir obrigações feudais, concordata papal).
- **`je_danubian_federation`** (`05_danubian_federation.txt`):
  - Sistema de **integração cultural modular**: 10 botões separados (um por cultura), contando `count_integrated_cultures` (precisa de ≥ 5) e `count_disqualified_cultures` antes de liberar o ato final.
  - Possui um JE espelho para observadores (`je_danubian_federation_observer`) onde outros países podem apoiar ou rejeitar cooperação.
- **Emendas históricas** (`00_amendments_content_04.txt`, `00_amendments_historical_04.txt`):
  - `amendment_geheime_staatskonferenz` (com variantes Metternich e Kolowrat) e `amendment_reinstated_fueros`.
- **Outros arcos relevantes**: `je_grunderzeit`, `je_the_hungry_forties`, `je_technocracy`, `je_standestaat`, `je_kaiserforum`, `je_prestige_goods_*` (`05_prestige_goods.txt`).
- **Volume:** 20 arquivos de eventos em `events/balkans_events/`, companhias em `00_companies_ip3.txt` e `00_companies_austria_hungary.txt`.

---

### 1.12 — *Iberian Twilight* (`dlc016`, `06_` / `ip4`) — Espanha e Portugal

**Tema:** polarização ideológica crônica, golpes de Estado, crises fiscais/privatizações e reconstrução de esferas coloniais.

- **`je_the_two_spains`** (`06_the_two_spains.txt`):
  - **Duas barras simultâneas:** `je_two_spains_progress_bar` (pêndulo liberal vs. conservador usando padrão *pivot*) e `je_two_spains_tension_bar` (tensão política que escala `modifier_spain_political_tensions` diretamente).
  - Múltiplos `outcome` para vitória liberal, vitória conservadora, colapso ou compromisso.
- **`je_devorismo` e `je_portugal_regeneration`** (`06_portugal_politics.txt`):
  - `je_devorismo` é um excelente exemplo de **JE fiscal/econômico**: termina se o país quitar dívidas (`gold_reserves > 0` e `taking_loans = no`) **ou** se privatizar uma fração específica dos edifícios (`country_ownership_fraction = 0`).
  - `je_portugal_regeneration` usa **JE mestre + sub-JEs temáticos** (obras públicas, agricultura, instituições). O mesmo padrão se repete na Espanha em `06_economic_regeneration.txt` (6 sub-JEs setoriais).
- **Negociação de leis e emendas** (`06_negotiation_buttons.txt`, `06_government_petition_buttons.txt`, `00_amendments_enactment_04.txt`):
  - Popularizou o uso de emendas como moeda de troca política para aprovar leis difíceis.
- **Conteúdo lusófono direto** (`06_lusosphere.txt`, `06_portugal_buttons.txt`):
  - `je_portugal_and_brazil` e `je_portugal_united_kingdom` lidam diretamente com as relações Portugal–Brasil e a memória do Reino Unido.
- **Outros arcos relevantes**: `je_the_first_carlist_war` (barra de placar de guerra civil), `je_cuba_*` (barra de lealdade/independência), `je_lands_of_anarchy` (3 barras tribais simultâneas no Marrocos), `je_vernacular_policy` (política linguística) e `proclaim_regent_monarch`.
- **Volume:** 29 arquivos de eventos em `events/iberia_events/`, companhias em `00_companies_ip4.txt`.

---

### 1.13 — *The Great Wave* (`dlc018`, `07_` / `ep2`) — Japão

**Tema:** transição de uma oligarquia feudal descentralizada para um Estado industrial dominado por conglomerados.

- **`je_meiji_restoration`** (`00_meiji_restoration.txt`):
  - Usa `ep2_japan_widgets.gui` com dois widgets: retrato do imperador e **lista de daimyos** (`widget_je_meiji_restoration_daimyos_list`).
  - Em `on_weekly_pulse`, executa `country_calculate_and_cache_daimyo_loyalties_per_state`, calculando o alinhamento pró-Xogunato vs. pró-Imperador **por região/facção**.
  - Cria e acompanha um movimento político exclusivo (`movement_meiji_restorationist`).
- **`je_zaibatsu`** (`07_zaibatsu.txt`):
  - Mecânica exemplar de **poder econômico corporativo**: ativa quando as companhias históricas (`Mitsui`, `Mitsubishi`, `Yasuda`, `Sumitomo`) atingem um número mínimo de níveis (`country_levels_owned_by_zaibatsu` e `fraction_of_country_levels_owned_by_zaibatsu`).
  - **Alternância dinâmica de modificador:** em `on_weekly_pulse`, troca entre `modifier_zaibatsu_oligarchy` e `modifier_zaibatsu_oligarchy_democratic` dependendo de o país ter sufrágio ou não.
  - A IA escolhe estrategicamente entre `ai_zaibatsu_curtail` (conter os zaibatsu) ou `ai_zaibatsu_cement` (solidificar a oligarquia + estratégia de imperialismo econômico).
- **Emendas exclusivas** (`00_amendments_ep2_04.txt`):
  - `amendment_taikunate`, `amendment_zaibatsu_oligopoly_1` / `_2` e `amendment_reformed_shinsengumi`.
- **Outros arcos relevantes**: `je_sakoku` (`07_sakoku.txt`), `je_tenpo_crisis` (`07_tenpo_crisis.txt`), `je_taming_the_north` (Hokkaido), `je_iwakura_mission`, `je_shinbutsu_bunri` / `je_elevate_buddhism`, `je_colonize_korea` e rivalidade de barras em `00_ep2_ryukyu_rivalry_progress_bars.txt`.
- **Volume:** 16 arquivos de eventos em `events/japan_events/`, companhias em `00_companies_ep2.txt`.

---

### 1.15 — *State and Revolution* (`dlc019`, `08_`, `09_` / `ip5`) — Rússia

**Tema:** autocracia personalizada do monarca, reformas vs. reação, cisão do movimento revolucionário e industrialização forçada.

- **`je_tsarpoints_master`** (`08_tsarpoints.txt`):
  - É a mecânica mais complexa do jogo hoje. Usa **5 widgets customizados** (`tsarpoints_widgets.gui`): personagens, modificadores, botões, lista de JEs ativos e JE em destaque.
  - Mantém um recurso próprio (`tsarpoints_var`) ligado a `scaling_modifiers_while_active`.
  - **Pool modular de missões:** combina JEs de grandes eixos (*Great Reform*, *Gendarme of Europe*, *Crown of Perfection*, *Unshakable Autocracy*, *Heir of Alexander*), um pool geral (`je_tp_pool_*`: Duma, burocracia, educação, fronteira, exército, marinha) e favoritos da corte (`je_tp_fav_*`: finanças, paroquial, indústria, justiça social, bajulador, Rasputin, guerra).
  - **Upgrades de decretos:** permite aprimorar 7 decretos base em versões `*_tsarpoints` e reverte todos se a monarquia acabar.
  - **Ação diplomática exclusiva:** `58_tsarpoints_install_subject_ruler.txt`.
- **`je_bolsheviks`** (`08_bolsheviks.txt`):
  - **Três barras concorrentes** usando o padrão *pivot*: `je_bolshevik_bar`, `je_menshevik_bar` e `je_left_sr_bar` (de 0 a 200).
  - Divide o apoio popular (`bolshevik_labor` vs. `menshevik_labor`, intelectuais e camponeses) para decidir qual facção lidera a revolução.
- **Revolução e economia dirigida**:
  - `je_russian_revolution`, `je_russia_provisional_government`, `je_russia_civil_war`, `je_reform_or_revolution` e `09_forest_of_bayonets.txt`.
  - Botões de industrialização e Planos Quinquenais em `00_ip5_04_buttons.txt` (com opções de foco setorial, trabalho forçado, reduzir metas ou fraudar resultados).
- **Emendas específicas** (`00_amendments_ip5_04.txt`):
  - `amendment_orthodox_conversions`, `amendment_factory_councils`, `amendment_bourgeois_specialists` e `amendment_cossacks`.
- **Periferias e identidade**:
  - `je_russification`, `je_congress_poland` e `je_ukraine_cultural_renaissance` / `je_belarus_cultural_renaissance`.
- **Volume:** 17 arquivos de eventos em `events/russia_events/`, companhias em `00_companies_ip5.txt`.

---

## 4. Aplicações práticas para o Brasil

Cruzando essas primitivas com os temas presentes nos documentos de design de `pdx_106198/`:

| Tema do mod do Brasil | Padrão de inspiração | Como funcionaria na prática |
| :--- | :--- | :--- |
| **Parlamentarismo às Avessas & Voto de Cabresto** | `amendment_electoral_clientelism` + `amendment_tradition_of_free_elections` (1.12) | Emendas acopladas às leis de sufrágio. Travadas por `can_repeal` atrás de uma variável (ex.: `coronelismo_desmontado_var >= 5`) que só sobe com educação, urbanização, reforma eleitoral ou crises políticas. |
| **Patrimonialismo & Burocracia** | `amendment_preserved_bureaucratic_caste` + `je_devorismo` (1.12) | Emenda que aumenta custo administrativo / reduz eficiência fiscal enquanto dá poder político às elites tradicionais; JE de saneamento fiscal com múltiplos desfechos (austeridade, privatização/concessões ou calote). |
| **Poder Moderador & Dom Pedro II** | `je_tsarpoints_master` simplificado (1.15) + `je_metternich` (1.10) | Uma variável `poder_moderador_var` com `scaling_modifiers_while_active` e botões de arbitragem (ex.: dissolver gabinete, nomear senador, conceder anistia). O custo é desgastar a legitimidade da Coroa com os IGs que ficam fora do governo. |
| **Polarização Regência → Império → República** | `je_the_two_spains` (1.12) | Barra de **eixo político** com *pivot* dinâmico (Conservadores/Saquaremas vs. Liberais/Luzias) + barra de **tensão institucional** que escala penalidades e pode disparar `je_ip4_coup_progress_bar` (golpe militar/republicano). |
| **Escravidão & Abolicionismo** | `je_bolsheviks` (1.15) + `amendment_american_fugitive_slaves_act` (1.12) | Três barras concorrentes com *pivot*: **Escravocratas**, **Abolicionistas Gradualistas** (Ventre Livre/Sexagenários) e **Abolicionistas Radicais**. Cada lei intermediária pode ser uma emenda/passo que desloca o *pivot* e altera o suporte dos movimentos. |
| **Exército, Questão Militar & Tenentismo** | `je_ip4_coup_progress_bar` (1.12) + `je_meiji_restoration` (1.13) | Barra semanal de golpe alimentada pela força e baixa lealdade dos generais/oficiais (`golpista_var`) contra a resistência civil do regime. Em versão avançada, uma lista regional de guarnições/comandantes leais ao Império vs. República. |
| **Economia Cafeeira & Barões** | `je_zaibatsu` (1.13) + `je_spa_economic_regeneration_master` (1.12) | JE mestre de modernização econômica com sub-JEs (ferrovias, café/valorização, indústria leve, migração). Um JE estilo `zaibatsu` pode medir quantos níveis pertencem às oligarquias/companhias exportadoras e alternar modificadores entre Império e República Oligárquica. |
| **Nordeste, Secas & Regionalismos** | `je_taming_the_north` (1.13) + upgrades de decretos (1.15) + `je_danubian_federation` (1.10) | Botões de resposta regional (obras contra secas, irrigação, migração/colonização, anistia de revoltas) e decretos provinciais aprimorados desbloqueados após investimento em infraestrutura. |
| **Regência Prolongada** | `proclaim_regent_monarch` (1.12) | Interação de personagem ou botão de crise caso Pedro II morra/seja impedido cedo, permitindo decisões dinásticas com impacto escalado pela popularidade. |

### Sugestão de ordem de implementação (do mais simples ao mais complexo)
1. **Emendas (`common/amendments/`)**: altíssimo impacto de imersão, baixo risco técnico e sem necessidade de GUI customizada.
2. **Scripted Progress Bars com *pivot* + Scripted Buttons**: o coração de 90% dos JEs modernos (fácil de balancear e ler pelo jogador).
3. **JEs com múltiplos `outcome` + `scaling_modifiers_while_active`**: deixam a progressão limpa e eliminam hacks de eventos mensais.
4. **JE mestre + sub-JEs** e **upgrades de decretos**: ótimos para grandes arcos econômicos ou regionais.
5. **Custom JE Widgets (`gui/journal_entry_widgets/`)**: deixar por último apenas para o sistema principal (ex.: Poder Moderador ou lista de lealdades regionais/militares).

---

## 5. Checklist de arquivos de referência no jogo base

Caminhos relativos a `c:\Victoria.3.v1.15.3.ALL.DLC\Victoria 3\game\`:

- **Documentação oficial de emendas:** `common/amendments/amendments.md`
- **Emendas históricas (clientelismo, eleições livres, 2ª Emenda, Lei dos Escravos Fugitivos):** `common/amendments/00_amendments_historical_04.txt`
- **Emendas de conteúdo (Áustria/Ibéria):** `common/amendments/00_amendments_content_04.txt`
- **Emendas do Japão:** `common/amendments/00_amendments_ep2_04.txt`
- **Emendas da Rússia:** `common/amendments/00_amendments_ip5_04.txt`
- **JE Metternich (estadista + IG fora do governo):** `common/journal_entries/05_metternich.txt`
- **JE Federação Danubiana (checklist por botões):** `common/journal_entries/05_danubian_federation.txt`
- **JE As Duas Espanhas (barra dupla com *pivot*):** `common/journal_entries/06_the_two_spains.txt`
- **JE Devorismo (fiscal/privatização):** `common/journal_entries/06_portugal_politics.txt`
- **JE Lusosfera (relações Portugal–Brasil):** `common/journal_entries/06_lusosphere.txt`
- **JE Restauração Meiji (widget de daimyos):** `common/journal_entries/00_meiji_restoration.txt`
- **JE Zaibatsu (níveis de companhia + alternância de modificador):** `common/journal_entries/07_zaibatsu.txt`
- **JE Tsarpoints (5 widgets + pool + decretos aprimorados):** `common/journal_entries/08_tsarpoints.txt`
- **JE Bolcheviques (3 barras concorrentes com *pivot*):** `common/journal_entries/08_bolsheviks.txt`
- **Barras de golpe e Duas Espanhas:** `common/scripted_progress_bars/00_ip4_victoria_progress_bars.txt`
- **Barras concorrentes (Bolcheviques/Mencheviques/SR):** `common/scripted_progress_bars/00_ip5_bolshevik_bars.txt`
- **Botões da Áustria:** `common/scripted_buttons/05_austria_buttons.txt`
- **Botões de planos econômicos (Rússia):** `common/scripted_buttons/00_ip5_04_buttons.txt`
- **Interação de regente:** `common/character_interactions/00_iberian_interactions.txt`
- **Widgets customizados de JE:** `gui/journal_entry_widgets/ep2_japan_widgets.gui` e `gui/journal_entry_widgets/tsarpoints_widgets.gui`

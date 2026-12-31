# Design Document — Escravidão, Pós-Abolição & Grande Imigração (`pdx_106198`)

Documento consolidado de tudo o que **já foi implementado** nesta frente no mod **`pdx_106198`** (Victoria 3 **v1.15.3**) e das **novas sinergias/frentes planejadas** com os demais documentos de design do Brasil.

---

## 1. Filosofia e Princípios

* **Sem *hard-coding* de datas:** o jogador deve sentir as pressões estruturais que D. Pedro II enfrentou (força latifundiária, tráfico, pressão britânica, transição gradual), mas nada impede abolir cedo (ex.: 1838) via sorte política ou guerra civil.
* **Sem trava de DLC para o conteúdo do mod:** `je_matter_of_slavery` (rework) e os eventos `brz_slavery_mod.*` não possuem `dlc = dlc008`. Já `je_aberdeen_act` e os eventos originais `brazilian_slavery.*` continuam restritos a `dlc008`.
* **Sistema *Target + Drift*:** evita barras que saturam em `100` cedo e matam a dinâmica do meio/fim de jogo.
* **3 caminhos claros para o fim da escravidão:**
  1. **Via lei direta** (mais difícil: alta resistência latifundiária e risco de *setback*).
  2. **Via guerra civil** (improvável, mas possível em caso de impasse prolongado ou reforma brusca).
  3. **Via reformista do mod** (`law_eusebio_queiros` → `amendment_ventre_livre` → `amendment_sexagenarios` → virada ideológica dos Latifundiários → `law_legacy_slavery` → Lei Áurea).

---

## 2. O Que Já Foi Implementado (Mapa de Arquivos)

| Componente | Arquivo | Status |
| :--- | :--- | :---: |
| **Leis (`parent =`)** | [brz_slavery_laws.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/laws/brz_slavery_laws.txt) | Implementado |
| **Override de Reforma Agrária** | [01_land_reform.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/laws/01_land_reform.txt) | Implementado |
| **Ideologia Latifundiária BRZ** | [brz_slavery_ideologies.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/ideologies/brz_slavery_ideologies.txt) | Implementado |
| **Ideologias Progressivas (Bonifácio / Liberalismo Social)** | [00_ig_mod_ideologies.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/ideologies/00_ig_mod_ideologies.txt) | Implementado |
| **Emendas Nativas** | [brz_slavery_amendments.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/amendments/brz_slavery_amendments.txt) | Implementado |
| **Valores *Target + Drift*** | [brz_slavery_values.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/scripted_values/brz_slavery_values.txt) | Implementado |
| **Barras de Progresso** | [brz_slavery_bars.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/scripted_progress_bars/brz_slavery_bars.txt) | Implementado |
| **Botões da Escravidão + Override Golden Law** | [brz_slavery_buttons.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/scripted_buttons/brz_slavery_buttons.txt) / [03_brazilian_slavery_scripted_buttons.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/scripted_buttons/03_brazilian_slavery_scripted_buttons.txt) | Implementado |
| **Modificadores da Escravidão & Pós-Abolição** | [brz_slavery_modifiers.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/static_modifiers/brz_slavery_modifiers.txt) | Implementado |
| **JEs de Escravidão e Pressão Latifundiária** | [02_brazilian_slavery.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/journal_entries/02_brazilian_slavery.txt) | Implementado |
| **JE Pós-Abolição (3 barras)** | [ex_escravos_je.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/journal_entries/ex_escravos_je.txt) | Implementado |
| **JE Antiga Lei de Terras (desativada)** | [lei_terras_je.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/journal_entries/lei_terras_je.txt) | Desativado |
| **Eventos `brz_slavery_mod.1`–`.9`** | [brz_slavery_mod_events.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/events/brz_slavery_mod_events.txt) | Implementado |
| **JE Grande Imigração Pós-Abolição** | [brz_immigration_je.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/journal_entries/brz_immigration_je.txt) / [brz_immigration_buttons.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/scripted_buttons/brz_immigration_buttons.txt) / [brz_immigration_modifiers.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/static_modifiers/brz_immigration_modifiers.txt) | Implementado |
| **JEs Antigas de Imigração (desativadas)** | [imigracao_italiana_je.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/journal_entries/imigracao_italiana_je.txt) / [imigracao_jap_je.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/journal_entries/imigracao_jap_je.txt) | Desativado |
| **Localizações (PT-BR / EN + `replace/`)** | `brz_slavery_mod_l_*.yml` e `replace/brz_slavery_replace_l_*.yml` | Implementado |

---

## 3. Resumo das Mecânicas Implementadas

### 3.1 Leis-Variante e Ideologias
* **`law_poder_moderador`** (`parent = law_monarchy`): inicializada para `c:BRZ`. Mantém a base de `law_monarchy` e adiciona `country_law_enactment_speed_mult = 0.15` e `state_decree_cost_mult = -0.20` (sem alterar a autoridade direta). *(Será integrada ao `appoint_presidente_conselho` em [design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md).)*
* **`law_sesmarias`** (`parent = law_tenant_farmers`): única variante visível para `c:BRZ` no lugar de `law_tenant_farmers` / `law_latifundias` / `law_expanded_latifundias`. Efeitos: `country_aristocrats_pol_str_mult = 0.40`, `state_aristocrats_investment_pool_efficiency_mult = -0.10`, `country_peasants_pol_str_mult = -0.25`, `+0.05` throughput agrícola/plantações.
* **`law_eusebio_queiros`** (`parent = law_slave_trade`): *"para inglês ver"*. Mantém **`interest_group_ig_landowners_pol_str_mult = 0.35`** (somada às duas emendas `-0.05` cada, iguala o `+0.25` de `law_legacy_slavery`), `country_influence_mult = -0.15`. **Não encerra** `je_aberdeen_act` da Inglaterra, mas **reduz pela metade** `aberdeen_act_enforced_brz`, a contribuição britânica na barra (`+0.5` → `+0.25`) e derruba as chances de apreensão naval (`10%/5%` → `4%/1%`).
* **`ideology_brazilian_slavocrat`:** substitui `ideology_pro_slavery` nos Latifundiários de `c:BRZ`. Aprova `law_slave_trade` e `law_eusebio_queiros`, mas **desaprova `law_legacy_slavery`**. Ao reunir `law_eusebio_queiros` + `amendment_ventre_livre` + `amendment_sexagenarios`, dispara `brz_slavery_mod.9` trocando de volta para `ideology_pro_slavery` (destravando `law_legacy_slavery`).
* **Progressão de `ig_intelligentsia` (sem conflito com as demais ideologias da IG):**
  * `ideology_jose_bonifacio`: inicia neutra em `law_homesteading`; evolui para `ideology_jose_bonifacio_reformed` (`approve`) ao assinar a **Lei de Terras** (`brz_slavery_mod.1`).
  * `ideology_liberalismo_social`: inicia neutra em `law_multicultural`; evolui para `ideology_liberalismo_social_integrated` (`strongly_approve`) ao alcançar **Integração Plena** (`brz_slavery_mod.6`).

### 3.2 Emendas Nativas (`common/amendments/`)
Todas aplicadas com `sponsor = PREV.ig:...` (escopo correto da v1.15.3):
* **`amendment_lei_de_terras`** (`law_tenant_farmers`, `law_sesmarias`, `law_latifundias`, `law_expanded_latifundias`, `law_commercialized_agriculture`): `state_migration_pull_mult = -0.25`, `country_aristocrats_pol_str_mult = 0.20`, `country_peasants_pol_str_mult = -0.15`. Disparada **uma única vez** como evento (`brz_slavery_mod.1`) sempre que o Brasil sai de `law_slave_trade` (inclusive para `law_eusebio_queiros`). Recusar exige `ig_landowners` com `clout < 0.25` **ou** `brz_landowner_pressure_bar < 60`.
* **`amendment_ventre_livre`** (transferível entre leis escravistas, descartada na abolição): botão em `je_matter_of_slavery` exigindo `law_eusebio_queiros` ou `law_legacy_slavery` + Pressão Abolicionista `>= 50`. Reduz `pol_str` de `ig_landowners` (`-0.05`) e radicalismo de `movement_anti_slavery`, enquanto aumenta suporte e pressão abolicionista.
* **`amendment_sexagenarios`** (transferível entre leis escravistas, descartada na abolição): exige `ventre_livre` ativa + Pressão Abolicionista `>= 70`.

### 3.3 Duas JEs Separadas (Espaçamento Limpo) com *Target + Drift* (`× 0.08/mês`)
* **`je_matter_of_slavery`** (`brz_abolitionist_pressure_bar`, 5 faixas `0–19`, `20–39`, `40–59`, `60–79`, `80–100`):
  * Alvo dinâmico (`brz_abolitionist_target_value`): alfabetização (`20%–50%`), clout urbano (`15%–40%`), **apoio** ao `movement_anti_slavery`, **boas relações com a GBR abolicionista**, Intelligentsia no governo / Latifundiários marginais, Grandes Potências abolicionistas e emendas. *(Não há freio por `law_eusebio_queiros`.)*
* **`je_brazilian_landowners_pressure`** (`brz_landowner_pressure_bar`, reacionária):
  * Alvo baixo em repouso (`15`), subindo com **apoio** ao `movement_pro_slavery`, clout de `ig_landowners` (`25%–40%`), desaprovação/raiva e `law_sesmarias`; reduz com `amendment_lei_de_terras`. *(Vitórias militares não fortalecem latifundiários.)*
* **Indenização Financeira na Lei Áurea (`brz_slavery_mod.2`):** substitui a perda incondicional de `pedro_point` do vanilla (`golden_law_button` sobrescrito). **Sem indenização:** perde `1 pedro_point` e irrita forte os barões. **Com indenização:** custo fiscal por 5 anos, **preserva `pedro_point`** e reduz o atrito.

### 3.4 Eventos Regionais
* **Tráfico Interprovincial (`brz_slavery_mod.3`):** sazonal entre exportadores (`BA`, `PE`, `CE`, `MA`, `PB`, `RN`, `PI`) e receptores (`RJ`, `SP`, `MG`).
* **Alforrias Urbanas (`brz_slavery_mod.4`):** sutil em `RJ`, `BA` e `PE`.
* **Abolição Provincial (`brz_slavery_mod.5`):** exige Pressão Abolicionista `>= 70` e (`law_legacy_slavery` ou `ventre_livre` + `sexagenarios` ativas); informa o estado e o motivo.

### 3.5 Pós-Abolição (`ex_escravos_je`) & Grande Imigração (`je_brz_post_abolition_immigration`)
* **`ex_escravos_je`:** 3 barras independentes (`0–100`) — a primeira a chegar em `100` define o final:
  * **Integração Plena (`brz_slavery_mod.6`):** funde `cu:afro_brazilian` em `cu:brazilian` + bônus de coesão/prestígio + desbloqueia `ideology_liberalismo_social_integrated`.
  * **Integração Precária (`brz_slavery_mod.7`):** modificador permanente de racismo estrutural.
  * **Segregação Extrema (`brz_slavery_mod.8`):** modificador severo + alto radicalismo `afro_brazilian`.
* **`je_brz_post_abolition_immigration`:** ativada ao abolir a escravidão, com bônus base **`+5%`**, **`timeout = 10950` (30 anos)**, botão de subsídio (5 anos) e 3 botões (**Itália**, **Alemanha**, **Japão**) exigindo `average_sol` do Brasil superior ao do respectivo país (`+25%` por 20 anos). *(Nota: futuramente pode adotar também a meta dinâmica `1.5M × estados` inspirada em `je_south_america_migration`.)*

---

## 4. Novas Frentes de Sinergia (Aprovadas para Implementação)

Estas conexões foram levantadas ao cruzar os 9 documentos de design do mod e também foram documentadas nos respectivos arquivos `.md`:

### 4.1 `je_brz_post_abolition_immigration` × `law_padroado_regio` (Religião)
* Enquanto `law_padroado_regio` estiver ativa ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)), os botões de **Alemanha** e **Japão** ficam penalizados (`-50%` no bônus de atração ou bloqueados até a abolição do Padroado / Registro Civil), dando motivo prático e histórico para secularizar o registro civil.

### 4.2 `ex_escravos_je` × Educação, Saúde, Patrimonialismo, Cultura e Religião
| Sistema | Condição | Impacto proposto em `ex_escravos_je` |
| :--- | :--- | :--- |
| **Educação** ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)) | Rota **Técnica** concluída (`brz_edu_tecnico_*`) | Bônus mensal em **`Integração Plena`** *(quebra do estigma do trabalho manual)* |
| **Educação** | Rota **Bacharelista** concluída (`brz_edu_bachareis_*`) | Leve bônus mensal em **`Integração Precária`** |
| **Saúde** ([design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)) | Surtos ativos (`Febre Amarela`, `Varíola`, `Chagas`) | Impulso mensal em **`Integração Precária` / `Segregação Extrema`** |
| **Patrimonialismo** ([design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)) | `brz_estado_burocratico_m` (sucesso) | Bônus mensal em **`Integração Plena`** |
| **Patrimonialismo** | `brz_estado_capturado_m` (falha) | Bônus mensal em **`Integração Precária` / `Segregação Extrema`** |
| **Urbanização** ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)) | Botão **Av. Central / "Bota-Abaixo"** | Impulso pontual em **`Integração Precária`** *(se `ex_escravos_je` aberta)* |
| **Cultura** ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)) | Marco 4 — **Antropofagia** (Opção A) | Impulso pontual em **`Integração Plena`** *(se `ex_escravos_je` aberta)* |
| **Religião** ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)) | Desfecho **Igreja Social** | Impulso em **`Integração Plena`** + alívio em **`Segregação Extrema`**; se `je_matter_of_slavery` ainda estiver ativa, soma **`brz_abolitionist_target_bias`** |
| **Exército** ([design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)) | Pacotes **Progressistas** (`#1, #2, #3`) vs. **Reacionários** (`#6, #7, #8`) | *Progressistas:* leve impulso mensal em **`Integração Plena`** (e **`+6`** em `brz_abolitionist_target_bias` se pré-Lei Áurea). *Reacionários:* leve impulso mensal em **`Integração Precária` / `Segregação Extrema`**. |
| **Nordeste** ([design_nordeste_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_nordeste_brasil.md)) | `brz_grande_seca` ativa vs. **Polos Urbanos / IFOCS / Transposição** | Seca ativa empurra **`Integração Precária` / `Segregação Extrema`**; se atingir `STATE_CEARA` antes da Lei Áurea, soma **`+2` a `+4`** em `brz_abolitionist_target_bias` (`brz_slavery_mod.5`). Reconstrução regional dá leve impulso em **`Integração Plena`**. |

### 4.3 `je_matter_of_slavery` × `brz_economia_dilema_je` (Cairu × Mauá & Encilhamento)
* Assinar **`amendment_lei_de_terras`** empurra **`brz_cairu_bar`** (reforço ao modelo agroexportador/latifundiário).
* Aprovar **`law_slavery_banned`** dá um pequeno impulso em **`brz_maua_bar`** (expansão do mercado de trabalho livre assalariado).
* **Indenização Financeira (`brz_slavery_mod.2` opção B):** gancho narrativo/mecânico futuro caso `brz_encilhamento_je` ainda não tenha sido aberta (injeção pesada de liquidez vs. pressão na dívida pública).

### 4.4 `brz_abolitionist_target_bias` (Suporte a Impulsos Externos no *Target + Drift*)
* Como `brz_abolitionist_pressure_bar` agora usa **Target + Drift (`× 0.08`)**, qualquer evento externo que adicione `+15` pontual diretamente na barra será puxado de volta para o alvo em poucos meses.
* **Solução padrão (a implementar em [brz_slavery_values.txt](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/common/scripted_values/brz_slavery_values.txt)):** adicionar a variável **`brz_abolitionist_target_bias`** (análogo ao `brz_mil_social_bias` de [design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)) para receber impulsos permanentes/temporários de outras JEs (como **Voluntários da Pátria** na Bacia do Prata com **`+8` temporário + `+2` permanente**, **Igreja Social** em Religião, **Exército Progressista** com **`+6`**, **Marco 2 — Realismo Opção B** em Cultura com **`+2`**, e o **Presidente do Conselho** de [design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md), somando na nomeação e subtraindo na revogação).
* **Abolição sem indenização (`brz_slavery_mod.2`, opção A) → Exército:** soma **`+8`** em `brz_mil_politico_bias` (*Interventor*) e **`+5`** em `brz_mil_consolidacao_bar` (ver [design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)).

---

## 5. Notas Técnicas e Pontos de Balanceamento

* **`has_law` vs. `has_law_or_variant`:**
  * Em `brz_economia_dilema_je` e no **Código Comercial** (Patrimonialismo), **manter `NOT = { has_law = law_type:law_slave_trade }`** (sem `_or_variant`) para disparar corretamente ao entrar em `law_eusebio_queiros`.
  * Em [design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md), usar **`has_law_or_variant = law_type:law_charitable_health_system`** para contabilizar `law_brz_santas_casas`.
* **Revisão de `state_migration_pull_mult` acumulado:** valores calibrados em [design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md) — `building_cristo_redentor` (**`+20%`**, reduzido de `+25%`), `Av. Central` (**`+5%`**, reduzido de `+8%`), `Bondinho` (**`+5%`**, reduzido de `+6%`), `Febre Amarela` (`+4%`) e `bacia_prata_level_2` (**já ajustado** para `+2%` nos estados da bacia e `+5%` no interior).

# Plano de Design: A Questão da Bacia do Prata (e Expansões Geopolíticas)

Documento de especificação técnica e balanceamento para o mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

O objetivo é modelar a disputa pela **Bacia do Prata** como um sistema estratégico inspirado no *Great Game* (`je_great_game_control`), no qual a **Guerra do Paraguai** emerge como consequência orgânica da disputa por poder, território e livre navegação fluvial entre **Brasil**, **Argentina**, **Uruguai** e **Paraguai**.

---

## 1. Visão Geral da Arquitetura (v1.15.3)

| Componente | Arquivo sugerido | Papel |
| :--- | :--- | :--- |
| Região geográfica customizada | `common/geographic_regions/gbf_platine_regions.txt` | Define `geographic_region_bacia_do_prata` (12 estados) e prepara `geographic_region_caribe` para a Fase 3. |
| Journal Entry compartilhado | `common/journal_entries/gbf_bacia_do_prata_je.txt` | `je_bacia_do_prata` com `context = none`, `should_be_involved`, `map_color` dinâmico, barras e múltiplos `outcome`. |
| State traits escalonados | `common/state_traits/gbf_south_america_traits.txt` | Versões base → `_level_1` (Parcial) → `_level_2` (Total), trocadas via `remove_state_trait` / `add_state_trait` (padrão do `je_amazonas`). |
| Botões scriptados | `common/scripted_buttons/gbf_bacia_do_prata_buttons.txt` | Reivindicação de *claims*, Bloqueio Naval no Prata (`BRZ`), Voluntários da Pátria (`BRZ`), etc. |
| Modificadores estáticos | `common/static_modifiers/gbf_bacia_do_prata_modifiers.txt` | Bônus/debuffs temporários (Bloqueio Naval de 5 anos, humilhação, reconhecimento uruguaio, Questão Militar). |
| Efeitos & triggers auxiliares | `common/scripted_effects/` e `common/scripted_triggers/` | Checagens de vitória, troca de *state traits*, resolução resiliente (inclusive pré-JE) e limpeza de variáveis. |
| Eventos de flavor/escalada | `events/gbf_bacia_do_prata_events.txt` | Abertura, reivindicações, Missão Saraiva/Oribe e Rosas (inspiração em `brazil_expanded`), rota alternativa paraguaia e encerramentos. |

---

## 2. Região Geográfica: `geographic_region_bacia_do_prata`

Lista fechada de **12 estados** (sem `STATE_CHACO` e sem `STATE_ALTO_PARAGUAY`):

### Estados do Brasil (7)
* `STATE_RIO_GRANDE_DO_SUL`
* `STATE_SANTA_CATARINA`
* `STATE_PARANA`
* `STATE_SAO_PAULO`
* `STATE_MATO_GROSSO` *(alto curso / interior — bônus ampliado)*
* `STATE_GOIAS` *(alto curso / interior — bônus ampliado)*
* `STATE_MINAS_GERAIS` *(alto curso / interior — bônus ampliado)*

### Estados da Argentina (3)
* `STATE_BUENOS_AIRES`
* `STATE_SANTA_FE`
* `STATE_CORRIENTES`

### Estado do Uruguai (1)
* `STATE_URUGUAY`

### Estado do Paraguai (1)
* `STATE_BAJO_PARAGUAY`

> **Nota técnica:** se a Argentina ainda existir sob a tag `PLT` no início do jogo, todos os triggers/efeitos devem aceitar `c:ARG` ou `c:PLT` (ex.: `OR = { c:ARG ?= this c:PLT ?= this }`).

---

## 3. Ativação, Duração e Resiliência

* **Ativação normal:** o `je_bacia_do_prata` torna-se ativo assim que **qualquer** país envolvido (`BRZ`, `ARG`/`PLT`, `URU`, `PRG`) pesquisar **`nationalism`** (tecnologia da Era 2).
* **Visibilidade prévia (`should_show_when_not_involved` / lobby):** os 4 países podem enxergar o JE ou ter acesso ao estado da disputa no mapa assim que `nationalism` for pesquisado por alguém na região.
* **Resiliência para vitórias precoces (pré-JE):**
  * Como um jogador experiente de Brasil frequentemente já subjuga Uruguai/Paraguai/Argentina antes de pesquisar `nationalism`, o JE **não deve depender de eventos intermediários** para validar a vitória.
  * No bloco `immediate` (e no `on_monthly_pulse` inicial), checa-se imediatamente se algum país já cumpre sua condição de vitória Ideal ou Parcial. Se já cumprir a Ideal, o JE aplica os *state traits*, `pedropoints`, prestígio e encerra normalmente sem travar nem desperdiçar recompensas.
  * Da mesma forma, se `PRG` ou `URU` já tiverem sido anexados antes do JE iniciar, as condições deles são automaticamente ignoradas sem gerar erros de escopo nulo (`exists = c:PRG` / `is_country_alive = yes`).
* **Regra universal de independência:** **nenhum país pode ser súdito** (`is_subject = no`) para conquistar qualquer vitória (parcial ou ideal). Para a vitória do Uruguai, exige-se ainda explicitamente que **Uruguai e Paraguai não sejam súditos de ninguém**.

---

## 4. Botões de Reivindicação (*Claims* Progressivos)

Em vez de distribuir *claims* gratuitamente em 1836, Brasil, Argentina e Paraguai ganham acesso a **botões próprios** no JE (exigindo `nationalism` e `is_subject = no`) para reivindicar os estados necessários às suas vitórias.

| País | Botão | Estados reivindicados | Requisitos | Custos / Efeitos |
| :--- | :--- | :--- | :--- | :--- |
| **Brasil** | *Reivindicar a Banda Oriental* | `STATE_URUGUAY` | `has_technology_researched = nationalism`, `is_subject = no`, `navy_size >= 15` (ou projeção naval ≥ rival), `country_rank >= minor_power` | `+8` Infâmia, `-25` relações com `URU` e `ARG`/`PLT`, adiciona *claim* em `STATE_URUGUAY`. |
| **Argentina** | *Reclamar a Província Oriental* | `STATE_URUGUAY`, `STATE_BAJO_PARAGUAY` | `has_technology_researched = nationalism`, `is_subject = no`, `army_size >= 15` | `+10` Infâmia, `-25` relações com `URU`, `PRG` e `BRZ`, adiciona *claims* nos dois estados. |
| **Paraguai** | *A Grande Bacia Guarani* | `STATE_CORRIENTES`, `STATE_SANTA_FE`, `STATE_URUGUAY` | `has_technology_researched = nationalism`, `is_subject = no`, `army_size >= 12` (ou ter concluído parte de `je_modernizing_paraguay`) | `+12` Infâmia, `-30` relações com `ARG`/`PLT`, `URU` e `BRZ`, adiciona *claims* nos três estados. |

> **Observação:** *claims* também podem ser concedidos via eventos de escalada inspirados no `brazil_expanded` (ex.: Missão Saraiva / crise Blanco-Colorado).

---

## 5. Sistema de *State Traits* Escalonados (Padrão `je_amazonas`)

Assim como o JE de desenvolvimento da Amazônia (`state_trait_amazon_rainforest` → `_level_1` → `_level_2`), a bacia usará troca real de *state traits* no `state_region` (via `remove_state_trait` + `add_state_trait`).

* **Todos os 12 estados** se beneficiam do acesso desimpedido ao rio.
* **Estados do interior/alto curso (`STATE_MATO_GROSSO`, `STATE_GOIAS`, `STATE_MINAS_GERAIS`)** recebem **bônus maiores**, refletindo o salto logístico e econômico de sair do isolamento geográfico.

### Valores sugeridos para os *traits*

#### A) Estados do curso principal e foz (`RS`, `SC`, `PR`, `SP`, `BUENOS_AIRES`, `SANTA_FE`, `CORRIENTES`, `URUGUAY`, `BAJO_PARAGUAY`)
| Nível | Identificador | Efeitos |
| :--- | :--- | :--- |
| **Base (0)** | *traits atuais do mapa* | Mantém o estado inicial (`state_trait_parana_river`, `state_trait_uruguay_river`, `state_trait_paraguay_river`, etc.). |
| **Parcial (1)** | `state_trait_bacia_prata_level_1` | `state_infrastructure_add = 10`<br>`state_market_access_price_impact = 0.05`<br>`state_trade_capacity_mult = 0.10`<br>`building_group_bg_agriculture_throughput_add = 0.05`<br>`building_group_bg_ranching_throughput_add = 0.05` |
| **Total (2)** | `state_trait_bacia_prata_level_2` | `state_infrastructure_add = 25`<br>`state_market_access_price_impact = 0.10`<br>`state_trade_capacity_mult = 0.25`<br>`building_group_bg_agriculture_throughput_add = 0.10`<br>`building_group_bg_ranching_throughput_add = 0.10`<br>`state_migration_pull_mult = 0.02` *(restrito aos estados da bacia)* |

#### B) Estados do interior / alto curso (`MATO_GROSSO`, `GOIAS`, `MINAS_GERAIS`)
| Nível | Identificador | Efeitos |
| :--- | :--- | :--- |
| **Parcial (1)** | `state_trait_bacia_prata_interior_level_1` | `state_infrastructure_add = 20`<br>`state_market_access_price_impact = 0.10`<br>`state_construction_mult = 0.05`<br>`building_group_bg_agriculture_throughput_add = 0.08`<br>`building_group_bg_ranching_throughput_add = 0.08` |
| **Total (2)** | `state_trait_bacia_prata_interior_level_2` | `state_infrastructure_add = 40`<br>`state_market_access_price_impact = 0.20`<br>`state_construction_mult = 0.10`<br>`building_group_bg_agriculture_throughput_add = 0.15`<br>`building_group_bg_ranching_throughput_add = 0.15`<br>`building_group_bg_mining_throughput_add = 0.10`<br>`state_migration_pull_mult = 0.05` *(restrito a MT/GO/MG)* |

> **Regra de aplicação:** os *traits* são aplicados aos estados controlados pelo país vencedor (e opcionalmente pelos seus súditos na região). Em caso de vitória parcial do Brasil/Paraguai/Argentina, aplica-se `level_1`; na vitória ideal, faz-se o *upgrade* de `level_1` (ou base) para `level_2`.
>
> **Nota de balanceamento (revisão futura):** reavaliar a presença e o valor de `state_migration_pull_mult` em `state_trait_bacia_prata_level_2` (`+10%`) e `interior_level_2` (`+15%`) ao integrar com `je_south_america_migration`, `je_brz_post_abolition_immigration` e os modificadores urbanos do Rio de Janeiro.

---

## 6. Matriz de Vitórias, Recompensas e Encerramento

### Regra global obrigatória
Em **todas** as linhas abaixo, exige-se `is_subject = no` para o vencedor.

| País | Tier | Condições exatas | Recompensas principais |
| :--- | :--- | :--- | :--- |
| **Brasil (`BRZ`)** | **Parcial ("Boa")** | `is_subject = no` + controla `STATE_URUGUAY` (direto/súdito) + possui tratados ativos de **`transit_rights`** e **`trade_privilege`** com `ARG`/`PLT` (se `ARG`/`PLT` existir e não for súdito do Brasil). | `level_1` nos estados brasileiros da bacia (e `interior_level_1` em MT/GO/MG); `+10%` prestígio por 5 anos. |
| **Brasil (`BRZ`)** | **Ideal ("Máxima")** | `is_subject = no` + controla direta ou indiretamente (**próprio ou súdito**) **todos os 12 estados** de `geographic_region_bacia_do_prata`. | `level_2` em todos os 12 estados (`interior_level_2` em MT/GO/MG); `+20%` prestígio por 10 anos; **`+2` `pedropoints`**. |
| **Argentina (`ARG`/`PLT`)** | **Parcial ("Boa")** | `is_subject = no` + controla `BUENOS_AIRES`, `SANTA_FE`, `CORRIENTES` e **`STATE_URUGUAY`** (direto/súdito). | `level_1` nos estados argentinos/uruguaios da bacia; `+10%` prestígio por 5 anos. |
| **Argentina (`ARG`/`PLT`)** | **Ideal ("Máxima")** | `is_subject = no` + controla `BUENOS_AIRES`, `SANTA_FE`, `CORRIENTES`, `STATE_URUGUAY` e **`STATE_BAJO_PARAGUAY`** (direto/súdito) **+** **humilhou o Brasil** (variável `arg_humiliated_brz = yes`, registrada via `on_wargoal_enforced` de `humiliation` contra `BRZ`). | `level_2` nos estados platinos da bacia; `+20%` prestígio por 10 anos. *(Dispara penalidade pesada no Brasil — ver seção 8.)* |
| **Paraguai (`PRG`)** | **Parcial ("Boa")** | `is_subject = no` + possui tratados ativos de **`transit_rights`** e **`trade_privilege`** com `ARG`/`PLT` **e** `URU`. | `level_1` em `STATE_BAJO_PARAGUAY`; `+10%` prestígio por 5 anos; modificador de escoamento comercial (`+15%` capacidade comercial por 5 anos). |
| **Paraguai (`PRG`)** | **Ideal ("Máxima")** | `is_subject = no` + controla direta ou indiretamente `STATE_BAJO_PARAGUAY`, `STATE_CORRIENTES`, `STATE_SANTA_FE` e `STATE_URUGUAY`. | `level_2` nos estados conquistados; `+25%` prestígio por 10 anos; título/evento de Potência Regional. |
| **Uruguai (`URU`)** | **Única (Sobrevivência)** | `is_subject = no` + `c:PRG` (se existir) também `is_subject = no` + **120 meses contínuos (10 anos)** em paz (`is_at_war = no`) + relações **≥ `20`** com `BRZ` **e** `ARG`/`PLT` (enquanto `nationalism` estiver ativo no JE). | **Remove os *claims*** de `BRZ` e `ARG`/`PLT` em `STATE_URUGUAY`; aplica `mod_suica_da_america` permanente ou por 20 anos (`state_migration_pull_mult = 0.25`, `state_trade_capacity_mult = 0.20`, `country_prestige_mult = 0.15`). |

### Condição de Encerramento do `je_bacia_do_prata`
O JE encerra definitivamente quando ocorrer **qualquer uma** das situações abaixo:
1. Vitória **Ideal** do Brasil; **ou**
2. Vitória **Ideal** da Argentina; **ou**
3. Vitória **Ideal** do Paraguai; **ou**
4. Vitória do **Uruguai** **+** Vitória **Parcial** de **Brasil**, **Paraguai** *ou* **Argentina**.

> Vitórias parciais alcançadas antes do encerramento **já concedem seus bônus `level_1`** imediatamente (registradas em variáveis globais `bacia_brz_partial_won`, `bacia_arg_partial_won`, `bacia_prg_partial_won`), mas mantêm o JE aberto caso o país busque a vitória Ideal ou até que o Uruguai feche o equilíbrio regional.

---

## 7. Botões Especiais do Brasil

### A) Bloqueio Naval no Prata *(Conexão com `je_brazil_navy`)*
* **Objetivo:** dar ao Brasil uma ferramenta prática para arrancar `transit_rights`, `trade_privilege` e acordos de sujeição/paz sem precisar apenas de guerra total.
* **Requisitos:**
  * `root = c:BRZ`, `is_subject = no`.
  * Ter a maior projeção naval da América do Sul (`NOT = { any_country_in_south_america = { naval_power_projection > root.naval_power_projection } }`) **ou** já ter concluído `je_brazil_navy`.
  * Cooldown de **10 anos** (`days = 3650`).
* **Efeitos (duração: `5 anos` / `days = 1825`):**
  * Aplica `mod_brz_bloqueio_naval_prata` em `BRZ` (`country_influence_mult = 0.15`, `country_diplomatic_pact_cost_mult = -0.15`, `country_leverage_generation_mult = 0.25`).
  * Aplica `mod_alvo_bloqueio_prata` em `ARG`/`PLT`, `URU` e `PRG` (que não sejam súditos do Brasil): reduz levemente renda aduaneira/comércio e **aumenta a variável/peso de aceitação diplomática da IA** para tratados (`transit_rights`, `trade_privilege`, garantia/protetorado) com o Brasil.
  * Custo: `-5` a `-10` de relações com os alvos e pequeno custo de manutenção naval enquanto ativo (`country_expenses_add` ou `-5%` autoridade). **Não gera tensão** em `parlamento_tensao_bar`.

### B) Voluntários da Pátria *(Conexão com `je_matter_of_slavery`)*
* **Visibilidade / Ativação:** disponível quando o Brasil está em guerra contra qualquer país envolvido em `je_bacia_do_prata` (`any_enemy_country = { ... }`), com cooldown por guerra (ou 5 anos).
* **Ramo 1 — Com Escravidão ativa** (`NOT = { has_law_or_variant = law_type:law_slavery_banned }`):
  * Dá bônus militar por **3 anos** (`days = 1095`): `country_conscription_rate_mult = 0.20`, `unit_recovery_rate_add = 0.05`, `unit_morale_recovery_mult = 0.15`.
  * **Efeito em `je_matter_of_slavery` (*Target + Drift*):** soma **`+8` temporário** (por **3–5 anos**) **+** **`+2` permanente** na variável **`brz_abolitionist_target_bias`** (em vez de somar direto na barra, pois a barra usa *Target + Drift* em [design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md) e um bônus direto seria drenado de volta em poucos meses).
  * `-3` aprovação de `ig_landowners` por 3 anos.
  * Efeito de alforria parcial / criação de libertos (ex.: converte uma fração de escravos em trabalhadores livres/militares ou dispara evento de *flavor* sobre a contradição de armar cativos).
* **Ramo 2 — Fallback sem Escravidão** (`has_law_or_variant = law_type:law_slavery_banned`):
  * Estrutura condicional (`if / else`) pronta para receber o efeito customizado de fallback definido pelo autor do mod.

---

## 8. Impacto no Exército, Questão Militar e Pedro II

Os efeitos negativos pesados sobre o Brasil **não** disparam durante o andamento normal do JE — eles são reservados para **derrotas graves ou desfecho desfavorável**.

| Cenário final / evento para `BRZ` | `pedropoints` (só no final!) | Impacto no Exército (`ig_armed_forces`) e debuffs |
| :--- | :--- | :--- |
| **Vitória Ideal do Brasil** | **`+2`** | `+20%` prestígio (10 anos); aprovação positiva das Forças Armadas (`+2` por 5 anos). Sem debuff de Questão Militar. |
| **Equilíbrio com Uruguai + Vitória Parcial do Brasil** | **`0`** | Debuff leve: `-5%` prestígio por 2 anos e `+5%` poder político de `ig_armed_forces` por 5 anos (sem crise grave). |
| **Equilíbrio com Uruguai + Vitória Parcial de `ARG` ou `PRG`** | **`-1`** | Debuff moderado: `-10%` prestígio por 5 anos, `-2` aprovação de `ig_armed_forces` por 5 anos e `+10%` poder político militar. |
| **Brasil perde território para o Paraguai** *(durante ou no fim)* | **`-2`** | **Questão Militar forte:** `-15%` prestígio por 10 anos, `+25%` poder político de `ig_armed_forces` por 10 anos, `-4` aprovação dos militares enquanto não houver aumento de orçamento/prestígio. |
| **Brasil é humilhado pela Argentina** *(ou Vitória Ideal da Argentina / Paraguai)* | **`-3`** | **Crise Militar severa:** `-20%` prestígio por 10 anos, `+35%` poder político de `ig_armed_forces` por 10 anos, `-5` aprovação dos militares, radicais entre oficiais (`+20%`) e evento desencadeador da **Questão Militar**. |

> **Consistência com `je_pedro_brazil`:** todos os ajustes de `pedropoints` são aplicados **exclusivamente no encerramento definitivo do JE** (exceto se você decidir no futuro ligar um evento de humilhação avulsa).
>
> **Impacto no Parlamento (`parlamento_tensao_bar` — [design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** no encerramento, **Vitória Ideal `BRZ`** reduz **`-15`** em `parlamento_tensao_bar`; **perda territorial** soma **`+12`**; **humilhação / vitória ideal de `ARG` ou `PRG`** soma **`+20`** e pode forçar crise de gabinete. *(Guerras gerais também aliviam/pressionam a tensão via `on_won_war` / `on_lost_war` nativos.)*

---

## 9. Relação com o Vanilla (`02_paraguay.txt`) e `brazil_expanded`

* **Paraguai vanilla:** manter `je_francocracia` → `je_modernizing_paraguay` → `je_expanding_paraguay` ativos; eles fornecem fortificação natural (Humaitá/Ybycuí) e expansão orgânica sem precisar de hacks artificiais (como quartel nível 34).
* **Inspiração em `brazil_expanded`:** aproveitar apenas a **narrativa e opções de escalada** (Guerra contra Oribe e Rosas, Missão Saraiva, rota alternativa de aliança com o Paraguai contra a Argentina) como eventos opcionais dentro do `on_monthly_pulse` do `je_bacia_do_prata`.
* **Balanceamento militar inicial da Guerra do Paraguai:** caso o conflito ecloda entre `BRZ` e `PRG`, aplicar temporariamente (`days = 365` a `540`) um bônus defensivo de terreno/fortificação ao Paraguai (`unit_defense_mult = 0.15`) e um debuff inicial de mobilização ao Brasil (`country_conscription_rate_mult = -0.15`), que é aliviado pelo botão **Voluntários da Pátria** — **e reduzido ou removido** se o Brasil já tiver reformado as Forças Armadas (`brz_mil_btn_doutrina_caxias` ou `brz_mil_btn_extinguir_guarda_nacional` em [design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)).

---

## 9.1 Sinergias Aprovadas com os Outros Documentos de Design

| Documento | Fase | Sinergia aprovada |
| :--- | :---: | :--- |
| **[design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)** | Fase 1 | *Voluntários da Pátria* aplica **`brz_abolitionist_target_bias`** (`+8` por 3–5 anos + `+2` permanente) em vez de somar direto na barra *Target + Drift*. `state_migration_pull_mult` de `level_2` reduzido para `+0.02` (geral) / `+0.05` (interior) e restrito aos estados da bacia. |
| **[design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)** | Fase 1 | **Zero tensão** no *Bloqueio Naval no Prata* (e mínima/zero nos botões de *claims*). Os saltos em `parlamento_tensao_bar` (`-15` Vitória Ideal, `+12` perda territorial, `+20` humilhação) ficam restritos ao desfecho da JE. |
| **[design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)** | Fase 1 | Prata alimenta `brz_mil_politico_target` (`-10` / `+8` / `+18`) e `brz_mil_social_target` (`+8` abolicionismo militar). No sentido inverso, ativar **`brz_mil_btn_doutrina_caxias`** ou **`brz_mil_btn_extinguir_guarda_nacional`** reduz/remove o debuff inicial de mobilização (`-0.15`) na guerra contra o Paraguai. |
| **[design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)** | Fase 2 | Incluir os estados das **Guianas** (quando comprados/conquistados) em `brz_saude_malaria_region` / lógica de erradicação da Malária e Febre Amarela. |
| **[design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)** | Fase 1 | Guerra contra o Paraguai durante `je_bacia_do_prata` concede **`+6` a `+8`** pontuais em **`brz_maua_bar`** (compras estatais/estaleiros), caso `brz_economia_dilema_je` ainda esteja aberta. |
| **[design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)** | Fase 2 | **`brz_eco_cairu_m`** (crédito internacional e boas relações comerciais europeias) concede **pequeno desconto fiscal** no custo de compra das Guianas. |
| **[design_patrimonialismo_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_patrimonialismo_brasil.md)** | Fase 2 | **`brz_estado_burocratico_m`** (conclusão da reforma estatal) melhora a **aceitação diplomática das potências europeias** nas negociações de compra das Guianas. |
| **[design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)** | Fase 2 | **`brz_edu_bachareis_*`** (tradição jurídica/diplomática do Itamaraty e Barão do Rio Branco) dá pequeno bônus de prestígio/aceitação nas negociações fronteiriças das Guianas. |
| **[design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)** | Fase 3 | Na disputa do **Caribe (`BRZ` vs `USA`)**, manter **`law_padroado_regio`** ativa penaliza aceitação/relações com territórios e imigrantes não-católicos (ilhas protestantes/holandesas/britânicas). |

---

## 10. Expansões Futuras (Fases 2 e 3)

### Fase 2 — Delta do Orinoco e Compra das Guianas
* **Escopo:** JE mais curto e focado exclusivamente no Brasil (`je_compra_guianas`).
* **Mecânica:**
  * Desbloqueia *claims* históricas e **tratativas diplomáticas de compra** das três Guianas (britânica, holandesa e francesa), seguindo o padrão de 3 passos da Compra do Acre em [ideias_brazil_expanded.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/ideias_brazil_expanded.md) (decisão → JE de melhoria de relações / pagamento temporário → transferência de estado), com alternativa militar caso a potência europeia recuse.
  * Benefício econômico focado no Delta do Orinoco (`state_trait_orinoco_river` / infraestrutura e extração futura de petróleo, já presente em `gbf_south_america_traits.txt`).

### Fase 3 — "O Jogo do Caribe" (`BRZ` vs `USA`)
* **Gatilho:** ativa somente após o Brasil concluir a Fase 2 (controlar as Guianas) e possuir rank `>= major_power`.
* **Arquitetura:** reaproveita **exatamente o mesmo template** do `je_bacia_do_prata`:
  * `geographic_region_caribe` (ilhas do Caribe).
  * `context = none`, `should_be_involved` para `BRZ` e `USA` (e nações caribenhas independentes, se houver).
  * `map_color` dinâmico + disputa de influência, tratados e sujeitos entre a projeção imperial brasileira e a Doutrina Monroe estadunidense.

---

## 11. Ordem Sugerida de Implementação (Fase 1)

1. `common/geographic_regions/gbf_platine_regions.txt` (12 estados).
2. `common/state_traits/gbf_south_america_traits.txt` (`level_1` / `level_2` para estados padrão e do interior).
3. `common/static_modifiers/gbf_bacia_do_prata_modifiers.txt` (Bloqueio Naval, Voluntários, Suíça da América, Questão Militar, prestígio).
4. `common/scripted_triggers/` e `common/scripted_effects/` (checagens de vitória, *trait swap* resiliente, registro de humilhação via `on_wargoal_enforced`).
5. `common/journal_entries/gbf_bacia_do_prata_je.txt` (`je_bacia_do_prata` + `map_color` + múltiplos `outcome`).
6. `common/scripted_buttons/gbf_bacia_do_prata_buttons.txt` (*claims*, Bloqueio Naval, Voluntários da Pátria com fallback).
7. `events/gbf_bacia_do_prata_events.txt` + localização em `braz_por/` e `english/`.
8. **Testes:** cenário normal (1850+), cenário de vitória precoce (BRZ já com súditos antes de `nationalism`), cenário de equilíbrio uruguaio, e cenário de humilhação/derrota.

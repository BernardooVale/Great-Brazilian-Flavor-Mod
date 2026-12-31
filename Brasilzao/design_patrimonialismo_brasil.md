# Design Document — Patrimonialismo × Eficiência Estatal (`pdx_106198`)

Documento de especificação técnica e balanceamento para a mecânica burocrática do Brasil no mod **`pdx_106198`** (Victoria 3 **v1.15.3**).

A proposta transforma as decisões soltas `caixa`, `diario_oficial`, `tribunal_contas` e o evento por data fixa `codigo_civil_je` em uma **única Journal Entry sistêmica (`brz_patrimonialismo_je`)**, modelada como uma **escada irreversível de reformas institucionais** inspirada em **`je_tp_tsar_great_reform` (Alexandre II)** ([08_tsarpoints.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/journal_entries/08_tsarpoints.txt)) — com **condição real de falha** caso o país perca o controle burocrático do Estado.

> **Princípio de balanceamento:** esta é uma mecânica voltada ao ***flavor* histórico e à identidade institucional do Brasil**. Todos os modificadores (penalidades iniciais, custos de reforma e bônus finais) são **propositalmente pequenos**, calibrados para **não** gerar acúmulo excessivo com os sistemas econômicos, políticos e educacionais já especificados.

---

## 1. Base Histórica e Historiográfica

* **Patrimonialismo e Estamento Burocrático (*Raymundo Faoro — Os Donos do Poder*, 1958):** herança lusa em que as fronteiras entre o público e o privado são difusas. O Estado antecede a sociedade civil e abriga um **estamento burocrático** que trata cargos públicos como prebendas, orientando politicamente a economia.
* **Estado Oligárquico-Patrimonial (*Luiz Carlos Bresser-Pereira*):** entre 1822 e 1930, o Brasil combina um regime politicamente **oligárquico** (elites agrárias) com uma administração **patrimonial** (empreguismo, favor e cooptação). A transição estrutural para um modelo **burocrático weberiano** (impessoal e meritocrático) só ganha impulso nos anos 1930 — coroando o recorte do jogo com a **Lei nº 184/1936** (Conselho Federal do Serviço Público Civil, embrião do **DASP** de 1938).
* **Elite Letrada e Ordem (*José Murilo de Carvalho — A Construção da Ordem*; *Simon Schwartzman*):** a burocracia imperial foi recrutada majoritariamente entre bacharéis de Direito. Ela preservou a unidade territorial e a estabilidade, mas reforçou a confusão entre pertencimento ao estamento letrado e acesso ao aparelho de Estado.
* **O Pacto Imperial (*Miriam Dolhnikoff*):** a máquina estatal nunca impôs centralização pura de cima para baixo — precisava negociar continuamente com elites provinciais (e, na República Velha, com o coronelismo).

### Linha do tempo institucional (1836–1936)
| Ano | Marco histórico | Papel na mecânica |
| :---: | :--- | :--- |
| **1850** | Código Comercial (Lei nº 556) | Botão 1 — segurança jurídica mercantil após o fim do tráfico |
| **1861** | Caixa Econômica e Monte de Socorro (Decreto nº 2.723) | Botão 2 — poupança popular e crédito público garantido |
| **1862** | Diário Oficial do Império (Lei nº 1.177) | Botão 3 — publicidade e regularidade dos atos oficiais |
| **1890** | Tribunal de Contas da União (Rui Barbosa) | Botão 4 — controle externo do orçamento público |
| **1890** | Ministério Público Federal (Decreto nº 848) | Botão 5 — fiscalização da legalidade e defesa do interesse público |
| **1916** | Código Civil (Clóvis Beviláqua) | Botão 6 — codificação civil e consolidação da ordem jurídica *(inclui, como desdobramento, as bases para concursos/proto-DASP de 1936)* |

---

## 2. Estado Inicial do Brasil (1836, v1.15.3)

Verificado em [brz - brazil.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/history/countries/brz%20-%20brazil.txt) e [00_political_setup.txt](file:///c:/Victoria.3.v1.15.3.ALL.DLC/Victoria%203/game/common/scripted_effects/00_political_setup.txt):
* Lei de burocracia inicial: **`law_appointed_bureaucrats`** (aplicada via `effect_starting_politics_conservative`).
* Como o jogo base já inicia o Brasil fora de `law_hereditary_bureaucrats`, o patrimonialismo brasileiro é representado **como camada institucional própria** (`brz_patrimonialismo_m`), e **retroceder** para `law_hereditary_bureaucrats` aciona o risco de falha da JE.

---

## 3. Estrutura da Journal Entry (`brz_patrimonialismo_je`)

### 3.1 Visibilidade e Ativação
* **Ativa desde 1836** (`is_shown_when_inactive` / `possible` para `c:BRZ ?= this`, ou adicionada no `immediate` / `on_actions` de início de campanha).
* **Barra de progresso (`brz_modernizacao_estatal_bar`):** discreta, de **`0` a `6`** (inicia em **`0`**). Cada botão de reforma ativado soma **`+1`** de forma **irreversível**.
* **Conclusão (`complete`):** `scripted_bar_progress = { name = brz_modernizacao_estatal_bar value >= 6 }` (todos os 6 botões concluídos).
  * Remove definitivamente o modificador patrimonialista (e eventual agravante Bacharelista).
  * Aplica o modificador permanente **`brz_estado_burocratico_m`**.
  * Dispara evento narrativo de encerramento celebrando a consolidação da administração pública moderna.

### 3.2 Condições de Falha (`fail` — Perda de Controle Burocrático)
A escada é irreversível, **mas a JE pode falhar** caso o Estado perca o controle de sua própria máquina administrativa. Para evitar falhas injustas por quedas momentâneas de 1 semana, o déficit burocrático e a crise fiscal usam um **contador de tolerância (`brz_patrimonialismo_fail_months`)**:

| Condição de falha | Regra |
| :--- | :--- |
| **Retrocesso Patrimonial** | Promulgar **`law_hereditary_bureaucrats`** *(falha imediata se mantida por 12 meses consecutivos — ou imediata no `on_enact` via aviso/evento)* |
| **Colapso Burocrático** | **`bureaucracy < 0`** (ou `approaching_bureaucracy_shortage = yes`) por **`24` meses acumulados/consecutivos** *(contador cai `-1`/mês quando `bureaucracy >= 0`)* |
| **Insolvência do Tesouro** | **`in_default = yes`** (falência estatal — perda do controle fiscal). **Risco cruzado intencional:** um **Crash do Encilhamento (Cairuano)** que leve à falência aciona automaticamente esta falha. |

> **Nota de risco cruzado (intencional):** o empilhamento de custos temporários em `country_bureaucracy_mult` entre botões de **Patrimonialismo** (`-2%` a `-5%`), **Saúde** (`-3%`) e **Religião** (`-4%` no Registro Civil) é **intencional** — obriga o jogador a escalonar suas reformas, com o contador de **24 meses (`brz_patrimonialismo_fail_months`)** evitando falhas por quedas curtas.

> **Consequência da falha (`on_fail`):**
> * A escada de reformas é encerrada (sem acesso ao modificador final `brz_estado_burocratico_m`).
> * O país mantém um modificador residual **`brz_estado_capturado_m`** (redução branda em relação ao estágio atual, mas com penalidades permanentes de `state_tax_waste_add = 0.05`, `country_loan_interest_rate_mult = 0.04` e `state_construction_mult = -0.03`).
> * Dispara evento narrativo de **Captura do Estado** (`+10` tensão em `parlamento_tensao_bar`, caso `parlamento_je` esteja ativa).
> * *Opcional (alternativa mais suave):* manter uma única decisão de emergência tardia (`has_technology_researched = central_planning` + `bureaucracy >= 0` + 5 anos de estabilidade) para pelo menos remover `brz_estado_capturado_m`, sem ganhar o bônus final.

---

## 4. O Estado Patrimonialista (Degraus `0 → 6`)

O modificador **`brz_patrimonialismo_m`** escala linearmente conforme os degraus ainda **não reformados**:

$$\text{intensidade} = 6 - \text{progresso da barra}$$

*(Ou seja: `6` no início em 1836, caindo para `5, 4, 3, 2, 1` a cada botão concluído, e `0` ao completar a JE.)*

### 4.1 Tabela de Valores Exatos (Estágio 0 vs. Por Degrau)

Todos os modificadores abaixo foram validados em `game/common/modifier_type_definitions/` na **v1.15.3**.

| Modificador (v1.15.3) | Por degrau (`× 1`) | Estágio 0 (Início, `× 6`) | Estágio 3 (Metade, `× 3`) | Estágio 6 (Fim) | Papel |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`state_bureaucracy_population_base_cost_factor_mult`** | **`-0.015`** | **`-0.09`** (`-9%`) | `-0.045` | `0` | *Lado "bom":* aparelho frouxo e barato |
| **`interest_group_ig_landowners_pol_str_mult`** | **`+0.015`** | **`+0.09`** (`+9%`) | `+0.045` | `0` | *Lado "bom":* elite agrária cooptada |
| **`interest_group_ig_petty_bourgeoisie_pol_str_mult`** | **`+0.01`** | **`+0.06`** (`+6%`) | `+0.03` | `0` | *Lado "bom":* funcionalismo e clientelismo urbano |
| **`interest_group_ig_intelligentsia_pop_attraction_mult`** | **`+0.005`** | **`+0.03`** (`+3%`) | `+0.015` | `0` | *Lado "bom":* atração à Intelectualidade (sem inflar `pol_str`) |
| **`interest_group_ig_landowners_approval_add`** | *via estático* | **`+1`** *(enquanto barra `< 3`)* | `0` | `0` | Satisfação inicial por não mexer nos privilégios |
| **`interest_group_ig_petty_bourgeoisie_approval_add`** | *via estático* | **`+1`** *(enquanto barra `< 3`)* | `0` | `0` | Satisfação inicial por manter empreguismo |
| **`state_tax_waste_add`** | **`+0.01`** | **`+0.06`** (`+6%`) | `+0.03` | `0` | *Penalidade:* desperdício e vazamento fiscal |
| **`country_government_dividends_efficiency_add`** | **`-0.015`** | **`-0.09`** (`-9%`) | `-0.045` | `0` | *Penalidade:* ineficiência em dividendos estatais |
| **`state_capitalists_investment_pool_efficiency_mult`** | **`-0.008`** | **`-0.048`** (`-4.8%`) | `-0.024` | `0` | *Penalidade:* menor eficiência de investimento privado |
| **`country_loan_interest_rate_mult`** | **`+0.008`** | **`+0.048`** (`+4.8%`) | `+0.024` | `0` | *Penalidade:* risco institucional e juros maiores |
| **`state_construction_mult`** | **`-0.006`** | **`-0.036`** (`-3.6%`) | `-0.018` | `0` | *Penalidade:* morosidade em licitações/obras |

> **Nota sobre o bônus de aprovação:** como `approval_add` escala mal multiplicado por 6 (`+6` seria absurdamente alto), o ideal é aplicá-lo via um modificador discreto **`brz_patrimonialismo_elite_satisfeita_m`** (`+1` aprovação para `ig_landowners` e `ig_petty_bourgeoisie`) que permanece ativo **apenas enquanto `brz_modernizacao_estatal_bar < 3`** e é removido ao atingir a metade da escada.

### 4.2 Aprofundamento pela Rota Bacharelista (Impacto Cruzado com Educação)
Conforme o princípio de [design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md), se o Brasil concluir a JE 1 de Educação pelo caminho **Bacharelista** **enquanto `brz_patrimonialismo_je` ainda estiver ativa**, o estamento letrado consolida a cultura do favor e aprofunda os traços patrimonialistas:

| Condição (de `design_educacao_brasil.md`) | Modificador extra aplicado (enquanto `brz_patrimonialismo_je` ativa) | Efeitos |
| :--- | :--- | :--- |
| **`brz_edu_bachareis_pleno_m`** | **`brz_patrimonialismo_bacharel_pleno_m`** | `state_tax_waste_add = 0.03`<br>`country_government_dividends_efficiency_add = -0.05`<br>`state_construction_mult = -0.02`<br>`interest_group_ig_intelligentsia_pop_attraction_mult = 0.02` *(atração extra)* |
| **`brz_edu_bachareis_meio_m`** | **`brz_patrimonialismo_bacharel_meio_m`** | `state_tax_waste_add = 0.015`<br>`country_government_dividends_efficiency_add = -0.025`<br>`state_construction_mult = -0.01`<br>`interest_group_ig_intelligentsia_pop_attraction_mult = 0.01` |

* **Remoção:** esse agravante é **removido automaticamente ao concluir os 6 degraus** de `brz_patrimonialismo_je` (a profissionalização estatal quebra o vínculo entre bacharelismo e patrimonialismo — mas o jogador mantém os bônus de Educação normalmente).
* **Lado Técnico:** não aplica agravante nem bônus direto no patrimonialismo (efeito neutro).

---

## 5. Os 6 Botões da Escada de Reformas

Todos os botões podem ser ativados **em qualquer ordem**, desde que cumpram seus requisitos reais (sem datas *hardcoded*). Cada clique:
1. Avança **`+1`** em `brz_modernizacao_estatal_bar` (reduzindo 1 degrau de `brz_patrimonialismo_m`).
2. Dispara um evento narrativo curto de *flavor*.
3. Gera um atrito político leve e temporário (**`+4`** em `parlamento_tensao_bar`, se `parlamento_je` estiver ativa, e **`-1`** aprovação decaying por 2 anos em `ig_landowners` e/ou `ig_petty_bourgeoisie`).

| # | Botão | Marco histórico | Requisitos (`possible`) | Custo temporário (2 anos) | Efeito próprio permanente *(calibrado p/ não empilhar demais)* |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **`brz_ref_codigo_comercial_btn`**<br>*(Código Comercial)* | 1850 | • `has_technology_researched = banking` **ou** `currency_standards`<br>• `NOT = { has_law = law_type:law_slave_trade }` *(sem `_or_variant`, para destravar com `law_eusebio_queiros`)* | `country_bureaucracy_mult = -0.03` | `state_capitalists_investment_pool_efficiency_mult = 0.03`<br>+ **`+4` a `+5`** pontuais em `brz_maua_bar` *(se `brz_economia_dilema_je` aberta)*<br>*(calibrado p/ não somar demais com Mauá/Bovespa)* |
| **2** | **`brz_ref_caixa_economica_btn`**<br>*(Caixa Econômica)* | 1861 | • `has_technology_researched = investment_banks`<br>• `bureaucracy >= 0` | `country_bureaucracy_mult = -0.02` | `country_loan_interest_rate_mult = -0.03`<br>*(reduzido do `-0.05` antigo para calibrar com Cairu/Bovespa)* |
| **3** | **`brz_ref_diario_oficial_btn`**<br>*(Diário Oficial da União)* | 1862 | • `has_technology_researched = central_archives`<br>• `building_government_administration >= 10` (em pelo menos 1 estado) | `state_decree_cost_mult = 0.05` | `country_bureaucracy_mult = 0.05`<br>*(reduzido do `+0.10` antigo)* |
| **4** | **`brz_ref_tribunal_contas_btn`**<br>*(Tribunal de Contas — TCU)* | 1890 | • `has_technology_researched = central_planning`<br>• `bureaucracy >= 0`<br>• `approaching_bureaucracy_shortage = no` | `country_bureaucracy_mult = -0.04` | `state_tax_capacity_mult = 0.05`<br>*(reduzido do `+0.10` antigo)* |
| **5** | **`brz_ref_ministerio_publico_btn`**<br>*(Ministério Público)* | 1890 | • `has_technology_researched = empiricism`<br>• `has_variable = brz_padroado_abolido` *(fim do Padroado / Registro Civil)*<br>• `has_law_or_variant = law_type:law_appointed_bureaucrats` **ou** `law_elected_bureaucrats`<br>• `NOT = { has_law = law_type:law_hereditary_bureaucrats }` | `country_bureaucracy_mult = -0.03` | `state_tax_waste_add = -0.01`<br>`state_turmoil_effects_mult = -0.03` |
| **6** | **`brz_ref_codigo_civil_btn`**<br>*(Código Civil)* | 1916 | • `has_technology_researched = civilizing_mission` **ou** `human_rights`<br>• `has_variable = brz_padroado_abolido` *(fim do Padroado / Registro Civil)*<br>• `has_law_or_variant = law_type:law_appointed_bureaucrats` **ou** `law_elected_bureaucrats`<br>• `building_university >= 5` *(total no país)*<br>• `bureaucracy >= 0` | `country_bureaucracy_mult = -0.05` *(3 anos)*;<br>`-2` aprovação `ig_landowners` e `ig_petty_bourgeoisie` *(3 anos)* | `country_bureaucracy_mult = 0.03`<br>`state_bureaucracy_population_base_cost_factor_mult = -0.03`<br>*(absorve `codigo_civil_je`)* |

---

## 6. Recompensa Final — `brz_estado_burocratico_m`

Ao completar os **6 botões** (`brz_modernizacao_estatal_bar >= 6`), o país perde `brz_patrimonialismo_m`, `brz_patrimonialismo_elite_satisfeita_m` e eventual agravante Bacharelista, recebendo o modificador permanente modesto **`brz_estado_burocratico_m`**:

| Modificador (v1.15.3) | Valor | Nota de calibração |
| :--- | :---: | :--- |
| `country_bureaucracy_mult` | **`+0.03`** | Somado aos botões (3 e 6) dá `+0.11` total |
| `state_tax_capacity_mult` | **`+0.03`** | Somado ao TCU dá `+0.08` total |
| `country_government_dividends_efficiency_add` | **`+0.04`** | Encerra o ciclo de dividendos desperdiçados |
| `country_loan_interest_rate_mult` | **`-0.02`** | Somado à Caixa (`-0.03`) dá **`-0.05`** total *(evita quebrar com Cairu `-0.10` / Bovespa `-0.10`)* |
| `state_capitalists_investment_pool_efficiency_mult` | **`+0.02`** | Somado ao Código Comercial (`+0.03`) dá **`+0.05`** total *(evita quebrar com Mauá `+0.20` / Bovespa `+0.15`)* |

> **Checagem de teto combinado (Burocracia + Economia):**
> - **Juros da dívida (`country_loan_interest_rate_mult`):** no máximo **`-0.05`** vindo da Burocracia (contra `-0.05` antigo só na Caixa).
> - **Eficiência do *investment pool* capitalista:** no máximo **`+0.05`** vindo da Burocracia.
> - Mesmo em uma campanha perfeita com **Cairu** ou **Bovespa**, os bônus burocráticos atuam como *flavor* coerente e não rompem o equilíbrio econômico do jogo.

---

## 7. Destino dos Arquivos Antigos do Mod

| Arquivo / ID atual | O que acontece |
| :--- | :--- |
| `caixa` (`brasil_mod_decisions.txt` + `caixa_m`) | **Removido** → vira `brz_ref_caixa_economica_btn` (calibrado de `-0.05` para `-0.03`). |
| `diario_oficial` (`brasil_mod_decisions.txt` + `diario_oficial_m`) | **Removido** → vira `brz_ref_diario_oficial_btn` (calibrado de `+0.10` para `+0.05`). |
| `tribunal_contas` (`brasil_mod_decisions.txt` + `tribunal_contas_m`) | **Removido** → vira `brz_ref_tribunal_contas_btn` (calibrado de `+0.10` para `+0.05`). |
| `common/journal_entries/codigo_civil_je.txt` e `events/codigo_civil.txt` | **Removidos** → absorvidos por `brz_ref_codigo_civil_btn`. |

---

## 8. Sinergias com Outras Frentes do Mod

* **Educação ([design_educacao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_educacao_brasil.md)):** concluir a rota **Bacharelista** aprofunda as penalidades do patrimonialismo (e reforça a atração à `ig_intelligentsia`) enquanto a escada não for concluída. Em contrapartida, se `brz_educacao_dilema_je` ainda estiver aberta, `brz_estado_capturado_m` empurra **`+0.05`/mês** em `brz_bachareis_bar` e `brz_estado_burocratico_m` empurra **`+0.05`/mês** em `brz_tecnico_bar`.
* **Parlamentarismo às Avessas ([design_parlamentarismo_avessas.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_parlamentarismo_avessas.md)):** cada reforma soma **`+2` a `+4`** em `parlamento_tensao_bar` (calibrado para evitar inflação de tensão); falhar a JE soma **`+10`** (e **`+0.3/mês`** de tensão via `brz_estado_capturado_m`). Já concluir a JE (**`brz_estado_burocratico_m`**) dá **`-0.3/mês`** na tensão e **corta pela metade** o *momentum* da fraude eleitoral em `amendment_eleicoes_indiretas`.
* **Economia ([design_economia_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_economia_brasil.md)):** `brz_ref_codigo_comercial_btn` e `brz_ref_caixa_economica_btn` foram propositalmente calibrados para somarem no máximo `-0.05` em juros e `+0.05` em eficiência do *investment pool* capitalista (incluindo o bônus final). Além disso:
  * Ativar **`brz_ref_codigo_comercial_btn`** soma **`+4` a `+5`** pontuais em **`brz_maua_bar`** (se `brz_economia_dilema_je` estiver aberta).
  * Falhar a JE (**`brz_estado_capturado_m`**) deixa o **Encilhamento** mais arriscado (`-1` na barra inicial + `+0.2%` na meta trimestral).
  * Concluir **Código Comercial** ou **Caixa Econômica** habilita o botão de lastro jurídico-bancário dentro de `brz_encilhamento_je` (`+1` na barra por marco, acionado quando o jogador quiser).
  * O **Crash Cairuano** (`+0.25`) e **`Garantia de Juros`** (`+0.10`) foram calibrados para manter o efeito dominó de `in_default` como risco real **e intencional**, mas não punitivo demais.
* **Escravidão & Pós-Abolição ([design_escravidao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_escravidao_brasil.md)):** sair de `law_slave_trade` (**`NOT = { has_law = law_type:law_slave_trade }`**, sem `_or_variant`) libera o **Código Comercial** (sincronia histórica de 1850 com a Lei Eusébio de Queirós). Além disso, concluir a JE (**`brz_estado_burocratico_m`**) dá bônus mensal em **`Integração Plena`** em `ex_escravos_je`, enquanto falhar (**`brz_estado_capturado_m`**) empurra **`Integração Precária` / `Segregação Extrema`**.
* **Religião ([design_religiao_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_religiao_brasil.md)):** `law_padroado_regio` ecoa a lógica patrimonialista (paróquia barata substituindo o cartório estatal, porém com `-3%` capacidade tributária). Além disso, **`brz_ref_ministerio_publico_btn`** e **`brz_ref_codigo_civil_btn`** exigem **`brz_padroado_abolido = yes`**, e o custo temporário em `country_bureaucracy_mult` do Registro Civil (`-4%`) empilha intencionalmente com as reformas burocráticas. No sentido inverso (se `brz_questao_religiosa_je` ainda estiver aberta), **`brz_estado_burocratico_m`** empurra **`+0.06`/mês** em `brz_rel_secular_bar`, **`brz_estado_capturado_m`** empurra **`+0.06`/mês** em `brz_rel_ultramontano_bar`, e ativar **`brz_ref_codigo_civil_btn`** soma **`+6`** pontuais em `brz_rel_secular_bar`.
* **Nordeste ([design_nordeste_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_nordeste_brasil.md)):** criar a **IFOCS** (`brz_ne_ifocs_btn`) com **`brz_modernizacao_estatal_bar < 3`** dispara o evento **"A Indústria da Seca"** com 2 escolhas: *Combater o desvio* (`-` aprovação `ig_landowners`, `+4` em `parlamento_tensao_bar`, eficácia integral) ou *Tolerar os coronéis* (`+2` aprovação `ig_landowners`, sem tensão política, mas eficiência fiscal/mortalidade atenuadas temporariamente).
* **Exército ([design_exercito_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_exercito_brasil.md)):** concluir a reforma empurra **`-6`** em `brz_mil_politico_target` (*Profissional*); falhar empurra **`+12`** (*Interventor*).
* **Orinoco / Guianas ([plano_bacia_do_prata.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/plano_bacia_do_prata.md) — Fase 2):** concluir a reforma estatal (`brz_estado_burocratico_m`) melhora a **aceitação diplomática das potências europeias** nas negociações de compra das Guianas.
* **Urbanização & Cultura ([design_urbanizacao_cultura_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_urbanizacao_cultura_brasil.md)):** o Marco 3 (**Pré-Modernismo**, Lima Barreto) mantém **apenas narrativa reativa** caso `brz_patrimonialismo_je` ainda esteja aberta (sem efeito mecânico adicional).
* **Saúde ([design_saude_brasil.md](file:///c:/Users/Plusb/Documents/Paradox%20Interactive/Victoria%203/mod/pdx_106198/design_saude_brasil.md)):** como os botões e dilemas sanitários cobram pequenos custos temporários em `country_bureaucracy_mult`, avançar na escada burocrática evita cair em déficit prolongado e acionar a condição de falha (empilhamento **intencional** de custos, amortecido pelo contador de 24 meses).

---

## 9. Ordem de Implementação Prevista

1. `common/scripted_progress_bars/brz_patrimonialismo_bars.txt` (`brz_modernizacao_estatal_bar`, `0–6`).
2. `common/static_modifiers/brz_patrimonialismo_modifiers.txt` (`brz_patrimonialismo_m`, `brz_patrimonialismo_elite_satisfeita_m`, agravantes Bacharelistas, os 6 modificadores de reforma + custos temporários, `brz_estado_burocratico_m` e `brz_estado_capturado_m`).
3. `common/scripted_buttons/brz_patrimonialismo_buttons.txt` (6 botões de reforma).
4. `common/journal_entries/brz_patrimonialismo_je.txt` (`brz_patrimonialismo_je` com `scaling_modifiers_while_active`, contador mensal de falha e `on_complete` / `on_fail`).
5. `events/brz_patrimonialismo_events.txt` (6 eventos curtos de reforma + evento de conclusão + evento de falha/captura do Estado).
6. Remoção das entradas antigas (`caixa`, `diario_oficial`, `tribunal_contas`, `codigo_civil_je`).
7. Localização em `localization/braz_por/brz_patrimonialismo_l_braz_por.yml` e `localization/english/brz_patrimonialismo_l_english.yml`.

# Ideias do `brazil_expanded` para adaptar no `pdx_106198`

Este documento detalha as mecânicas, cadeias de eventos, triggers, escolhas, modificadores e pontos de atenção encontrados no mod `brazil_expanded` para quatro frentes específicas:

1. **Guerra do Paraguai / Crise da Bacia do Prata**
2. **Compra do Acre (e Tratado de Bogotá)**
3. **Aberdeen Act e Lei Eusébio de Queirós**
4. **Eventos culturais (e derivados de engenharia/ciência)**

---

## 1. Guerra do Paraguai / Crise da Bacia do Prata

**Arquivos de referência no `brazil_expanded`:**
* `common/journal_entries/je_30_la_plata_crysis.txt`
* `events/brazil_expanded_paraguay_war.txt`
* `events/brazil_expanded_paraguay_war_alternative.txt`

### Ideia central
Em vez de deixar a Guerra do Paraguai depender do acaso da IA, o mod cria uma **escalada progressiva de 3 Journal Entries (JEs)** e **6 eventos encadeados**, culminando na Tríplice Aliança — ou em uma **rota alternativa** de aliança paraguaia contra a Argentina.

### Como a cadeia funciona

| Etapa | Trigger / Mecânica | O que acontece |
| :--- | :--- | :--- |
| **`paraguay_war.1`** *(A Cruzada Libertadora)* | A partir de `1860.1.1`, Brasil em paz (pulso mensal aleatório). | Prepara o Paraguai para ser um desafio real (veja "Truque de balanceamento" abaixo) e abre `je_la_plata_crysis.1`. |
| **`je_la_plata_crysis.1`** | Barra de progresso de 12 meses. | Dispara `paraguay_war.2`. |
| **`paraguay_war.2`** *(Conflitos na fronteira)* | Escolha do jogador. | **A)** Adiciona devastação `30` no Rio Grande do Sul, aplica `uru_support_mod` (-5.000 de despesa/semana), reduz relações ARG–PRG em `-20` e abre `je_la_plata_crysis.2`.<br>**B)** Recuar → dispara `par_war_alternative.1` em 30 dias. |
| **`je_la_plata_crysis.2`** | Barra de progresso de 6 meses. | Dispara `paraguay_war.3`. |
| **`paraguay_war.3`** *(Indenização e Missão Saraiva)* | Escolha do jogador. | **A)** Exigir indenização → abre `je_la_plata_crysis.3`.<br>**B)** Reconsiderar → remove `uru_support_mod` e dispara `par_war_alternative.1` em 30 dias. |
| **`je_la_plata_crysis.3`** *(Negociações no Uruguai)* | Barra de progresso de 6 meses que **só avança se o Brasil mantiver `bankroll` no Uruguai**. | Dispara `paraguay_war.4`. |
| **`paraguay_war.4`** *(Tratado BR–ARG vs. Oferta do Paraguai)* | Escolha estratégica. | **A)** Enviar ultimato ao Uruguai e rejeitar mediação paraguaia → `paraguay_war.5` em 30 dias.<br>**B)** Considerar oferta do Paraguai → abre rota alternativa `par_war_alternative.2` em 7 dias. |
| **`paraguay_war.5`** *(Uruguai recusa o ultimato)* | Escolha final antes da guerra. | **A)** Inicia guerra `dp_regime_change` contra o Uruguai, aplica `br_conscription_bad` (-25% recrutamento por 13 meses) e agenda `paraguay_war.6` em 70 dias.<br>**B)** Recuar → `par_war_alternative.1` em 60 dias. |
| **`paraguay_war.6`** *(A Guerra da Tríplice Aliança)* | Disparo automático pós-ultimato. | Cria pactos defensivos BR–ARG–URU, transfere Corrientes para o Paraguai (simulando a invasão inicial), troca generais paraguaios por **Francisco Resquín** e **Bernardino Caballero**, aplica `br_par_army_def` (+15% defesa ao PRG por 13 meses) e inicia a guerra com war goals históricos (BRZ busca Mato Grosso; ARG busca retorno de Corrientes; PRG quer RS, Uruguai e Santa Fé). |

### Rota alternativa (`brazil_expanded_paraguay_war_alternative.txt`)
* **`par_war_alternative.1` (Falha diplomática):** O Paraguai transforma o Uruguai em *puppet* e declara guerra à Argentina (querendo Corrientes, Chaco e Santa Fé). O Brasil recebe `br_failed_diplo` (-5% prestígio por 25 meses).
* **`par_war_alternative.2` (Aliança Paraguaia):**
  * **A)** Aceitar aliança com o Paraguai: Brasil ganha o Uruguai como *puppet*, aliança com o PRG, `+100` de relações com o PRG e entra na guerra do PRG contra a Argentina.
  * **B)** Recusar: cai em `par_war_alternative.1` em 7 dias.

### Truque de balanceamento interessante
No `paraguay_war.1`, o mod nivela o Paraguai artificialmente para evitar que a guerra acabe em semanas:
* Cria quartel (`building_barracks`) nível `34` em `STATE_BAJO_PARAGUAY` com métodos de produção padronizados.
* Dá `prg_support_mod` (+5.000 de receita por 13 meses) para o PRG não falir imediatamente.
* Copia progresso nas tecnologias militares que o Brasil já pesquisou (`shell_gun`, `percussion_cap`, `rifling`, `breech_loading_artillery`, `repeaters`, `general_staff`) e, no `paraguay_war.6`, até `handcranked_machine_gun` caso o Brasil já esteja avançado.

### Ideias de melhoria ao adaptar para o `pdx_106198`
* Integrar com o **Parlamento** e os pontos de **Pedro II** que você já tem (ex.: vitória dá pontos, recuar fortalece oposição).
* Garantir um evento de encerramento (`paraguay_war.7` ficou inacabado no `brazil_expanded`), concedendo bônus/penalidades pós-guerra e desbloqueando a decisão de Cisplatina já existente no seu mod.

---

## 2. Compra do Acre (e Tratado de Bogotá)

**Arquivos de referência no `brazil_expanded`:**
* `common/decisions/brazil_expanded_decisions.txt` (`acre` e `acre.1`)
* `common/journal_entries/je_diplo_negotiation.txt` (`je_diplo_negotiation.1` e `.2`)
* `events/brazil_expanded_acre.txt` (`acre.2`, `acre.4`, `acre.5`, `acre.6`)

### Ideia central
Substituir a conquista militar direta por um **fluxo diplomático de 3 passos** (Decisão → Evento inicial → Journal Entry de melhoria de relações → Evento de compra).

### Como funciona
1. **Compra do Acre (Bolívia):**
   * **Decisão `acre`:** disponível se o Brasil não tiver empréstimos, não estiver em guerra, tiver `GDP > 50M` e rank `>= major_power`.
   * **`acre.4`:** apresenta o contexto do ciclo da borracha e da disputa fronteiriça do Barão do Rio Branco.
     * **A)** Abre `je_diplo_negotiation.2` tendo a Bolívia como `target`.
     * **B)** Adia (remove a variável para poder tentar depois).
   * **`je_diplo_negotiation.2`:** barra de progresso que mede `scope:target.relations:root` até o próximo *threshold* diplomático (ex.: `cold` → `poor` → `cordial` → `amicable` → `friendly`). Só avança se o Brasil estiver usando a ação diplomática `increase_relations`.
   * **`acre.2` (Conclusão):**
     * **A)** Paga o custo temporário `acre_brz_big_money` (`country_expenses_add = 10000` por 7 meses), transfere `STATE_ACRE` (e `STATE_AMAZONAS` boliviano) para o Brasil, dá `+10` de relações com a Bolívia e bônus `rubber_production_modifier` no Amazonas por 25 meses.
     * **B)** Cancelar → penalidade `br_failed_diplo` (-5% prestígio por 25 meses).

2. **Tratado de Bogotá / "Cabeça do Cachorro" (Colômbia):**
   * **Decisão `acre.1`:** só aparece após a decisão `acre`, exigindo `GDP > 70M`, sem empréstimos, sem guerra e `major_power`.
   * Mesmo ciclo: `acre.5` → `je_diplo_negotiation.1` (melhorar relações com a Colômbia) → `acre.6` (paga `acre_brz_big_money` por 13 meses e recebe a porção colombiana de `STATE_AMAZONAS` + bônus de borracha).

### Pontos de atenção ao adaptar
* Verificar se os estados (`STATE_ACRE`, `STATE_AMAZONAS`) pertencem de fato à Bolívia/Colômbia no `pdx_106198` (e na versão 1.15 do jogo) antes de chamar `set_state_owner`.
* Se quiser mais profundidade, dá para condicionar o custo à **produção global/nacional de borracha** ou criar uma alternativa militar caso a negociação falhe (Revolução Acreana).

---

## 3. Aberdeen Act e Lei Eusébio de Queirós

**Arquivos de referência no `brazil_expanded`:**
* `common/decisions/brazil_expanded_decisions.txt` (`alberdeen_act`)
* `common/journal_entries/je_slavery_debate.txt` (`je_slavery_debate.1` e `.2`)
* `events/brazil_expanded_aberdeen_act.txt` (`alberdeen_act.1` a `.6`)
* `events/eusebio.txt` (`eusebio_law.1`)

### Ideia central
Um **cabo de guerra político e diplomático** contra a pressão naval britânica, representado por **duas Journal Entries simultâneas** e um sistema de **ticks** (`slavery_ban_var`, meta = `5`).

### Como funciona
1. **Gatilho (`alberdeen_act`):** decisão da **Grã-Bretanha** (IA, `ai_chance = 1000`) disponível a partir de `1840.1.1` se o Brasil ainda tiver `law_slave_trade`.
2. **Abertura (`alberdeen_act.1`):**
   * Inicia `je_slavery_debate.1` (Pressão Britânica — ciclo de 12 meses) e `je_slavery_debate.2` (Lei Eusébio de Queirós — meta de `5` ticks).
   * Aplica `br_last_slave_country` (`-10%` de influência), `+5%` radicais entre escravos, `-20` de relações com GBR e deixa a Intelligentsia irritada (`ig_group_angry`).
3. **Ciclo da Pressão Britânica (`je_slavery_debate.1`):**
   * A cada **12 meses**, dispara `alberdeen_act.2` e reinicia o contador, **escalando** a variável `alberdeen_act_malus` em `+0.5`.
   * **A) Ignorar pressão:** ganha dinheiro do tráfico (`br_slavery_mod`), mas sofre ataques navais (`br_english_raiding`: `-10%` comboios, multiplicado pelo escalonamento), perde `-1` tick na Lei Eusébio, `-20` relações com GBR, radicais escravos e bônus de aprovação para Latifundiários.
   * **B) Fazer concessões:** remove `br_slavery_mod`, ganha `+1` tick, `+20` relações com GBR, lealistas escravos e agrada um IG abolicionista (irritando os Latifundiários).
4. **Eventos anuais aleatórios (`on_yearly_pulse` da JE):**
   * **`alberdeen_act.3` (Remessa de escravos interceptada):** indenizar fazendeiros (agrada Latifundiários/aristocratas, aplica `br_lack_of_slaves` `-10%` agro/pecuária/plantação no estado, `-1` tick) vs. protestar contra a Inglaterra (`+1` tick, `-20` relações GBR, `+10%` radicais).
   * **`alberdeen_act.4` (Navio britânico ataca forte costeiro):** apoiar a Marinha (cria base naval nível 5, devastação `10`, bônus naval, agrada Forças Armadas, `-1` tick) vs. importar mão de obra livre (cria 5.000 trabalhadores livres, radicais oficiais, devastação `10`, `+1` tick).
   * **`alberdeen_act.5` (Estado Livre de X):** um estado vira refúgio de abolicionistas. Permitir (`+1` tick, `br_free_state` com `+10%` agro/pecuária/plantação e +75% lealistas de SoL, +3.000 trabalhadores livres, irrita Latifundiários) vs. reprimir (`-1` tick, devastação `10`, +2.000 escravos, agrada Latifundiários).
   * **`alberdeen_act.6` (Punição de escravo por líder pró-escravidão):** confirmar autoridade (`-1` tick, agrada pró-escravidão, irrita abolicionistas) vs. ignorar demanda (`+1` tick, efeito inverso).
5. **Desfecho (`eusebio_law.1` ao atingir 5 ticks):**
   * **A) Acabar com o tráfico:** remove `br_last_slave_country`, `br_slavery_mod` e `br_english_raiding`; ativa `law_legacy_slavery`; `+30` relações com GBR; transforma o líder de um IG relevante em `ideology_anti_slavery`; dá `brazil_diplomatic_reward` (+20% influência e +25% velocidade de relações por 25 meses).
   * **B) "Lei para Inglês ver":** remove os modificadores de ataque/tráfico, agrada Latifundiários e aristocratas, mas perde `-30` relações com GBR e gera `+25%` radicais escravos em um estado.

### Bugs/cuidados no código original para não copiar
* `has_global_variable = name = eusebio_enacted` está com sintaxe inválida (o correto é `has_global_variable = eusebio_enacted`).
* `alberdeen_act_malus` usa `integer = yes` com `value = 0.5` (deveria ser `value = 1` ou remover `integer = yes`).
* `pop_type = labours` está escrito errado (no Victoria 3 é `laborers`).

### Como conectar com o `pdx_106198`
Essa mecânica encaixa perfeitamente no seu **Parlamento**: cada tick da Lei Eusébio pode deslocar a barra de poder em direção aos **Liberais**, enquanto a opção "para inglês ver" e os recuos favorecem os **Conservadores**.

---

## 4. Eventos Culturais (e derivados)

**Arquivos de referência no `brazil_expanded`:**
* `events/brazil_expanded_Ilguarani.txt`
* `events/brazil_expanded_reboucas.txt`
* `events/santos_dumont.txt` (`santos_dumont.2`)
* `events/brazil_expanded_bondinho.txt` *(você já tem como decisão)*
* `events/brazil_expanded_modern_week.txt` *(você já tem JE/evento)*

### A) Ópera *Il Guarany* (`guarani.1`) — **Novo**
* **Trigger:** a partir de `1870.1.1`, tecnologia `realism` pesquisada e pelo menos uma Academia de Artes (`building_arts_academy`).
* **Mecânica:** sorteia uma grande potência europeia (`guarany_play`) como palco de estreia.
* **Escolhas:**
  * **A) Reconhecimento internacional:** `opera_br_mod` (`+10%` prestígio e `+25%` velocidade de melhorar relações por 25 meses) + `+20` de relações com a potência europeia sorteada.
  * **B) Ópera Nacional:** `br_art_production_mod` no estado da academia (`+50%` throughput de arte e `+75%` lealistas por aumento de SoL por 25 meses).

### B) Os Irmãos Rebouças (`reboucas_brothers.1`) — **Novo**
* **Trigger:** possuir ferrovia (`building_railway`) nível `>= 3`.
* **Foco:** celebra André Rebouças e seus irmãos engenheiros na construção da ferrovia Curitiba–Antonina.
* **Escolhas:**
  * **A) Beneficiar o Paraná:** no estado do Paraná, `brazil_rail_mod` (`+100%` throughput ferroviário e `+50%` construção por 13 meses) + `coop_migration_modifier` (atração de imigrantes por 13 meses).
  * **B) Impulsionar engenharia:** `+4000` de progresso na tecnologia `reinforced_concrete` (se puder pesquisar).

### C) Relógio de pulso de Santos Dumont e Cartier (`santos_dumont.2`) — **Novo**
* Como você já tem o evento do voo de Santos Dumont, este funciona como um **follow-up leve e muito criativo**.
* **Trigger:** após o evento do 14-bis, com `zeppelins`, `defense_in_depth` e `radio` pesquisados.
* **Escolhas:**
  * **A) Boom industrial:** `br_watch_production_mod` (`+100%` throughput em `building_electrics_industry` em um estado por 24 meses).
  * **B) Alta sociedade (*Bon Vivant*):** `br_sol_increased_modifier` para `strata = rich` (`+75%` lealistas por aumento de SoL por 25 meses).

### D) O que você já tem no `pdx_106198`, mas vale notar a diferença de formato
* **Bondinho do Pão de Açúcar (`bondinho.1`):** no `brazil_expanded` é um evento narrativo (gatilho: `arc_welding`) com imagem própria e escolha entre `+5%` prestígio (`bondinho_mod`) ou `+15%` atração de imigrantes (`brazil_migration_mod`). No seu mod, já existe como decisão simples.
* **Semana de Arte Moderna (`je_modern_art_week` + `modern_week.1`):** no `brazil_expanded` exige `radio` e Academia de Artes nível 5 com `pm_photographic_art`, e dá 3 opções com efeito oposto entre `academics` e `officers` (custo de tech social vs. militar vs. prestígio).

---

## Resumo de prioridade sugerida para implementar no `pdx_106198`

1. **Aberdeen Act + Lei Eusébio de Queirós** — maior impacto político/sistêmico e sinergia direta com a barra de Parlamento.
2. **Crise da Bacia do Prata / Guerra do Paraguai** — preenche um dos marcos mais importantes do período 1836–1936, com bônus de rejogabilidade pela rota alternativa.
3. **Compra do Acre e Tratado de Bogotá** — ótimo uso de Journal Entries diplomáticas baseadas em melhoria de relações.
4. **Eventos culturais rápidos (*Il Guarany*, Irmãos Rebouças e relógio Cartier)** — baixo esforço de implementação e alto ganho de imersão histórica.

# Brainstorm de Mecânicas — `pdx_106198`

Este documento consolida **11 correntes de desenvolvimento** para o mod do Brasil no Victoria 3, fora das frentes já em andamento em outras conversas (**escravidão**, **poder moderador / parlamentarismo às avessas** e **Guerra do Paraguai**).

O objetivo é servir de ponto de partida para destrinchar cada sistema em chats dedicados, saindo do formato de "decisão/evento solto por data" para **mecânicas sistêmicas com custo, escolha, risco e progressão**.

---

## Visão geral rápida

| # | Corrente | Formato sugerido | Arquivos atuais que podem ser absorvidos/conectados |
| :--- | :--- | :--- | :--- |
| 1 | Educação: Elites × Técnica | JE com barra de pêndulo + botões | `colegio_pedro_segundo`, `gabinete_portugues_leitura_*`, `ufop`, `ufmg`, `usp`, `arquivos_museu_nacional`, `academia_letras_je` |
| 2 | Investimentos: Estatal × Agroexportador | JE com escolha estrutural + barra de integração | `ministerio_obras`, `central_brasil`, `central_bh`, `estacao_luz`, `estrada_real` |
| 3 | Saúde e Vacinação | JE de crise/erradicação com 2 caminhos | `oswaldo_cruz_je`, `carlos_chagas_je`, `revolta_vacina_je`, `ministerio_edu_saude`, `febre_amarela_m` (ocioso) |
| 4 | Patrimonialismo × Eficiência Estatal | JE de reforma institucional (reduz penalidade) | `caixa`, `diario_oficial`, `tribunal_contas`, `codigo_civil` |
| 5 | Urbanização e Belle Époque Tropical | JE encadeada (Rio → Cidades Planejadas) | `bondinho`, `building_brasilia`, `semana_arte_moderna_je` *(+ Cristo Redentor e BH/Palmas)* |
| 6 | Economia: Cairuano × Mauasiano | JE com barra de pêndulo econômico | `alvez_branco_je`, `maua_je`, `ideology_maua`, `encilhamento_je`, `bovespa_je` |
| 7 | Questão Christie | Evento-ponte (não JE própria) | `questao_christie_je` |
| 8 | Questão Militar | JE de evolução ideológica das Forças Armadas | `duque_caxias_je`, `coluna_prestes_je`, `questao_religiosa_je` |
| 9 | Declínio do Nordeste | JE regional com recuperação progressiva | `grande_seca_m` (ocioso), `state_trait_sertao`, `cafe_com_leite_je` |
| 10 | Revoltas Regenciais | JE de crise inicial (modelo "Espanha") | `regencia_feijo_je`, `araujo_lima_je`, `revoltas_liberais_je` |
| 11 | Questão Religiosa | JE de embate Igreja × Maçons/Estado | `questao_religiosa_je` |

---

## 1. Dualidade Educacional: Elites (Bacharéis) × Técnica

**Ideia central:** Em vez de clicar em universidades para ganhar `+2%` de acesso à educação de graça, o jogador define o **perfil de formação intelectual** do Brasil.

### Como tirar da temática e virar mecânica
* **Estrutura:** JE com uma **barra de pêndulo** (`0` = Bacharelista/Elites, `50` = Equilibrado, `100` = Técnico-Científico) ou **dois botões mutuamente exclusivos de diretriz educacional** (com *cooldown* para trocar).
* **Como a barra se move:**
  * Construir/expandir `building_art_academy` e `building_government_administration`, ou promulgar leis elitistas/escolas religiosas → empurra para **Elites**.
  * Construir/expandir `building_university` (níveis altos), `building_construction_sector`, indústria pesada ou `law_public_schools` → empurra para **Técnica**.
  * Botões/decisões temáticas (ex.: *Gabinetes de Leitura*, *Colégio Pedro II*, *ABL* vs. *UFOP*, *UFMG*, *USP*, *Museu Nacional*) funcionam como **marcos que exigem um lado da barra** (ou fortalecem um lado enquanto geram atrito com o outro).
* **Efeitos reais (trade-off):**
  * **Lado Elites (Bacharéis):** `+` obras de arte (*throughput* de `fine_art`), `+` burocracia / eficiência administrativa, `+` velocidade de pesquisa **social**, `+` prestígio e aprovação da Intelectualidade/Elite tradicional. **Custo:** menor crescimento de qualificações industriais e de pesquisa de produção.
  * **Lado Técnica:** `+` *throughput* industrial/minerador (principalmente quando combinado com UFOP/UFMG/USP), `+` velocidade de pesquisa de **produção**, `+` qualificações para operários/engenheiros. **Custo:** orçamento mais alto / menor ganho imediato de prestígio e burocracia, e possível desaprovação inicial de grupos conservadores.
* **Perguntas abertas para o chat de implementação:**
  * Vale deixar o jogador ficar em um "meio-termo" estável ou premiar mais quem se compromete com um dos extremos?
  * As decisões antigas (`colegio_pedro_segundo`, `ufop`, etc.) somem e viram botões dentro da JE, ou continuam como decisões destravadas pela JE?

---

## 2. Dualidade de Investimentos: Desenvolvimentismo Estatal × Agroexportador

**Ideia central:** Representar como o Brasil financia sua infraestrutura e modernização (especialmente ferrovias) — **integrando o mercado interno às custas do Tesouro** ou **escoando commodities com menor custo imediato, porém com dependência financeira**.

### Como tirar da temática e virar mecânica
* **Estrutura:** JE **Plano de Infraestrutura** com escolha de modelo (2 ou 3 estágios/botões de política de investimento) que se reflete em um **modificador nacional ativo** e no desbloqueio das grandes estações (`Central do Brasil`, `Central de BH`, `Estação da Luz`, `Estrada Real`).
* **Mecânica sugerida:**
  * **Desenvolvimentismo Estatal:** o jogador banca um custo recorrente no orçamento (ou aceita maior déficit) e precisa construir ferrovias ligando estados-chave. Em troca, ganha `+` infraestrutura, `+` *Market Access Price Impact* (`MAPI`), bônus de construção em `building_railway` e destrava a cadeia da *Estrada Real*. **Risco:** dívida pública sobe rápido; entrar em *default* ou cancelar o programa dispara crise de confiança.
  * **Modelo Agroexportador:** custo fiscal baixo e expansão rápida das plantações/exportação (café, açúcar, algodão) usando concessões externas. **Custo:** aumenta a **taxa de juros da dívida** (`country_loan_interest_rate_mult`), cria dependência de capital estrangeiro e pode aplicar penalidade de fragmentação interna (metáfora das **bitolas ferroviárias despadronizadas**).
* **Conexão com outras frentes:** dialoga diretamente com a **Dualidade Econômica (#6)** (Mauá × Cairu) e pode reforçar ou suavizar o **Declínio do Nordeste (#9)** conforme os eixos ferroviários escolhidos.
* **Perguntas abertas:**
  * A penalidade de "juros maiores" no modelo agroexportador deve ser fixa enquanto o modelo durar ou escalar conforme o nível de empréstimo/investimento externo?
  * Os estados-alvo da malha serão fixos (RJ–MG–SP) ou dinâmicos (ex.: exigir ferrovias em pelo menos 1 estado do Nordeste e 1 do Sul)?

---

## 3. Sistema de Saúde e Vacinação

**Ideia central:** Um arco **sem dualidade ideológica fixa**, mas com **um objetivo claro (erradicar surtos e vacinar a população)** alcançável por **duas estratégias** com perfis de risco diferentes.

### Como tirar da temática e virar mecânica
* **Estrutura:** JE **A Guerra Sanitária** com **barra de progresso de erradicação (`0–100`)**.
* **Estado inicial / pressão real:**
  * Portos e estados muito urbanizados (RJ, SP/Santos, BA, PE) ficam sujeitos a surtos periódicos usando o modificador ocioso `febre_amarela_m` (maior mortalidade, menor *throughput* portuário e queda na atração de imigrantes).
* **Gatilho de ativação:** pesquisa de medicina/saneamento + nível mínimo da instituição `institution_health_system` (ou chegada da era de **Oswaldo Cruz / Carlos Chagas**).
* **Dois caminhos de execução (botões dentro da JE):**
  * **Vacinação Obrigatória / "Bota-Abaixo" (rápido e arriscado):** a barra de erradicação avança muito mais rápido, mas aumenta *Turmoil*/radicais no Rio e pode disparar a **Revolta da Vacina** como crise concreta (com opção de reprimir ou recuar).
  * **Campanha Gradual / Voluntária (lento e seguro):** quase sem risco de revolta e menor atrito político, mas o país passa mais anos sofrendo mortalidade, surtos nos portos e perda de imigrantes.
* **Marcos/Eventos no meio do caminho:**
  * *Oswaldo Cruz* (acelera a campanha e reduz mortalidade na capital).
  * *Carlos Chagas* (bônus de pesquisa social e saúde no interior/Minas).
* **Conclusão (`100%`):** remove definitivamente os surtos de febre amarela, dá um bônus duradouro de atração migratória (conectando com `je_brz_post_abolition_immigration`) e libera o marco do **Ministério da Educação e da Saúde**.
* **Perguntas abertas:**
  * A barra deve avançar automaticamente conforme o nível da instituição de saúde + botões, ou depender exclusivamente dos botões?

---

## 4. Patrimonialismo × Eficiência Estatal

**Ideia central:** O Brasil começa com um Estado administrativamente caro/ineficiente (herança colonial/regencial), e a reforma institucional transforma essa estrutura em um Estado fiscalmente saudável.

### Como tirar da temática e virar mecânica
* **Estrutura:** JE **A Reforma do Estado Brasileiro** com um **modificador inicial de desvantagem** (ex.: `estado_patrimonialista_m` em estágios — Nível 3 → 2 → 1 → 0).
* **Lógica do trade-off (pode ser dualidade real ou progressão com custo):**
  * **Patrimonialismo (como o país começa / manter status quo):** menor custo burocrático direto ou maior satisfação/poder político das elites tradicionais (que se beneficiam do aparelho frouxo), **porém** com desperdício de impostos (*tax waste*), juros mais altos e menor eficiência de decretos.
  * **Eficiência Estatal (modernização):** ao cumprir requisitos reais e ativar as reformas — **Diário Oficial** (`central_archives`), **Caixa** (`investment_banks`), **Tribunal de Contas** (`central_planning` / superávit de burocracia), **Ministério Público** e **Código Civil** — o país paga um custo político/burocrático temporário (ex.: irrita elites/oligarquias, exige manter burocracia positiva), mas reduz juros, *tax waste* e radicais políticos.
* **Alternativa de "barra":** se quiser um sistema mais vivo do que um *checklist* de 4 marcos, a barra pode oscilar conforme:
  * *Sobe (Eficiência):* `law_elected_bureaucrats` ou `law_appointed_bureaucrats`, instituições acima de certo nível, orçamento equilibrado.
  * *Cai (Patrimonialismo):* `law_hereditary_bureaucrats`, déficit burocrático, corrupção/baixo nível de *legitimacy*, ou manter voto de cabresto.
* **Perguntas abertas:**
  * Quer tratar como uma **barra dinâmica** (que pode piorar se o jogador descuidar) ou uma **escada de reformas** (que uma vez conquistada não regride)?

---

## 5. Urbanização: Belle Époque Tropical & Cidades Planejadas

**Ideia central:** Atrelar as grandes reformas urbanas do Rio de Janeiro (e depois a tradição brasileira de construir capitais planejadas) em uma única JE de transformação urbana e cultural.

### Como destrinchar
* **Fase 1 — A Reforma do Rio de Janeiro (*Belle Époque Tropical*):**
  * **Gatilho:** urbanização do `STATE_RIO_DE_JANEIRO` + tecnologias de fim de século (`steel_frame_buildings`, `electrical_generation`, etc.).
  * **Botões / Etapas dentro da JE:**
    * *Grandes Avenidas / "Bota-Abaixo"* (Av. Central): custo em construção/dinheiro, aumenta infraestrutura e atração migratória, gera radicais temporários no estrato baixo (se quiser, conversa direto com a **Revolta da Vacina #3**!).
    * *Bondinho do Pão de Açúcar*: absorve a decisão `bondinho` atual — bônus de prestígio e migração.
    * *Cristo Redentor*: marco/monumento ou grande etapa final de prestígio e lealistas no Rio.
  * **Conexão cultural:** pode dialogar com `semana_arte_moderna_je` como contraponto artístico paulista ao estilo parisiense carioca.
* **Fase 2 — Cidades Planejadas (expansão opcional):**
  * Após concluir a urbanização do Rio (ou no século XX), abre uma nova aba/etapa de **Interiorização Urbana**:
    * **Belo Horizonte** (`STATE_MINAS_GERAIS`): substitui o foco só em Ouro Preto, bônus industrial/construção.
    * **Brasília** (`STATE_GOIAS`): integra o monumento `building_brasilia` já existente no mod, com opção de mudar a capital para o Planalto Central (efeito forte em infraestrutura do interior e burocracia).
    * **Palmas** (opcional/tardio, se houver recorte/estado ou como flavor de *late-game* para Tocantins/Goiás).
* **Perguntas abertas:**
  * O Cristo Redentor deve virar um monumento 3D/edifício (`bg_monuments`) como Brasília e Teatro Amazonas, ou apenas um evento/modificador dentro da JE?

---

## 6. Dualidade Econômica: Liberalismo Cairuano × Protecionismo Mauasiano

**Ideia central:** O grande debate econômico brasileiro do século XIX — **vocação agrário-exportadora de livre-cambismo** (*Visconde de Cairu* / tratados de 1810) contra **industrialização protegida pelo Estado** (*Tarifa Alves Branco* / *Visconde de Mauá*).

### Como destrinchar
* **Estrutura:** JE **O Destino da Indústria Nacional** com barra de pêndulo (`-100` Cairuano / `+100` Mauasiano).
* **Marco inicial (1844 — Fim do Tratado de 1810):**
  * Substitui o evento isolado `alvez_branco_je`:
    * **Renovar abertura / Cairuano:** facilita comércio exterior, melhora relações com Grã-Bretanha e outras Great Powers, barateia bens manufaturados para o povo e agrada Latifundiários.
    * **Tarifa Alves Branco / Mauasiano:** piora relações com a Grã-Bretanha, encarece importados no curto prazo, mas aumenta receita alfandegária e empurra a barra para o protecionismo.
* **Arco de Mauá (1850–1875):**
  * Se a barra estiver **Mauasiana** + jogador desenvolver ferrovias/indústria pesada → **Mauá prospera**: fortalece Industrialistas (`ideology_maua`), dá *throughput* industrial e acelera a transição urbana.
  * Se a barra voltar ao **Cairuano** (ou ceder à pressão britânica/fazendeira) → **Quebra de Mauá**: falência simbólica, enfraquece Industrialistas e consolida o domínio agrário.
* **Clímax republicano (1890s):**
  * `encilhamento_je` e `bovespa_je` deixam de ser pop-ups avulsos e reagem ao lado da barra:
    * Com base industrial sólida → *Bovespa* e expansão de crédito rendem crescimento real.
    * Em país ainda puramente agrário → tentativa forçada de crédito gera a **bolha do Encilhamento** (penalidade pesada).
* **Perguntas abertas:**
  * A política comercial do Vic 3 (`law_free_trade`, `law_protectionism`, `law_mercantilism`) deve empurrar a barra continuamente para cada lado?

---

## 7. Questão Christie

**Ideia central:** Conforme definido no brainstorm, **não vale criar uma JE própria**. Ela funciona muito melhor como um **evento-ponte** que mexe com sistemas maiores.

### Como destrinchar
* **Gatilho:** relações baixas/tensas com a Grã-Bretanha em meados do século XIX (ex.: `1860–1870`), em vez de depender só da janela fixa de 1 mês de `1862`.
* **Impactos nas outras mecânicas:**
  * **Na Dualidade Econômica (#6):** romper com os britânicos empurra a barra para **Mauasiano** (protecionismo / nacionalismo econômico); ceder empurra para **Cairuano**.
  * **Na Escravidão (outra conversa):** pode alterar a pressão diplomática britânica / barra de abolição ou gerar aprovação/raiva dos grupos pró e contra tráfico.
  * **No Parlamento / Prestígio:** reforça o orgulho nacional (se resistir) ou humilha o governo (se ceder).

---

## 8. Questão Militar

**Ideia central:** Dar uma **identidade própria às Forças Armadas (`ig_armed_forces`)** ao longo da campanha, refletindo o papel tutelar que os militares tiveram no Brasil — mas permitindo **5 destinos bem diferentes**.

### Como destrinchar
* **Gatilho / Escalonamento:** começa a esquentar após o fortalecimento do Exército (ex.: após uma grande guerra — como a do Paraguai —, ou com pesquisas militares/sociais e insatisfação salarial/política).
* **Os 5 caminhos possíveis (ideologias/traços para `ig_armed_forces`):**
  1. **Reacionárias:** aliança com elites agrárias/conservadoras; defende ordem hierárquica e autoritarismo tradicional.
  2. **Positivistas ("Ordem e Progresso"):** *Escola da Praia Vermelha* / Benjamin Constant — apoia república, ciência, laicidade e modernização, mas é tecnocrática e intervencionista ("Exército como poder moderador de farda").
  3. **Revolucionárias (Tenentismo / Coluna Prestes):** absorve `coluna_prestes_je` — se a oligarquia rural dominar e o Exército ficar descontente, a jovem oficialidade vira força radical de reforma (podendo se alinhar a trabalhadores/`ideology_manifesto_mundo`).
  4. **Democráticas / Populares (Revolta da Chibata):** inspirada em João Cândido e nas praças de baixa patente — foco contra castigos corporais, desigualdade racial/militar e em defesa de direitos civis e reforma política.
  5. **Apolíticas / Profissionais (Doutrina Caxias):** absorve `duque_caxias_je` — exige manter soldos, prestígio e orçamento militar altos; em troca, reduz o poder político do IG (`pol_str`) e evita golpes/intervenções.
* **Perguntas abertas:**
  * Quer que o jogador escolha ativamente o caminho por eventos/botões, ou que os caminhos **democrático** e **revolucionário** surjam principalmente como resposta a negligência/crise?

---

## 9. Declínio do Nordeste

**Ideia central:** Fazer o jogador sentir a perda de peso econômico do açúcar/algodão no Norte/Nordeste — e oferecer um projeto de **ressignificação econômica e urbanização regional** para reverter ou mitigar o quadro.

### Como destrinchar
* **Como a crise começa:**
  * **Choque inicial:** `state_traits` punitivos (como o Sertão) somados a um modificador regional desencadeado pelo **fim do tráfico / Lei Eusébio de Queirós** (encarece mão de obra nos engenhos tradicionais) e pela **Grande Seca de 1877** (reaproveitando `grande_seca_m`).
  * **Efeito:** menor *throughput* agrário, queda de *SoL*, aumento de radicais e forte **emigração interna** para o Sudeste e para a Amazônia (borracha).
* **Como o jogador responde (etapas de recuperação dentro da JE):**
  * **Rota histórica (deixar acontecer):** economiza caixa, acelera a transferência de população e capital para o Sudeste (fortalecendo `cafe_com_leite_je`).
  * **Rota de ressignificação (investimento):** série de metas/botões nos estados nordestinos (BA, PE, CE, MA etc.) para **trocar a matriz econômica**:
    * *Obras Contra as Secas* (reduz/remove a severidade de `grande_seca_m`).
    * *Polos Urbanos e Industriais* (ex.: nível mínimo de manufaturas, têxteis, infraestrutura e urbanização em PE/BA/CE).
    * *Integração Portuária/Ferroviária* (conecta com o #2).
* **Recompensa:** substitui gradualmente os debuffs iniciais por bônus regionais urbanos/industriais e equilibra o peso político do país contra a hegemonia de SP/MG.

---

## 10. Revoltas Regenciais (Modelo "Espanha")

**Ideia central:** Preencher o vazio do início da campanha (`1836–1840`), antes do Golpe da Maioridade, usando a lógica da **mecânica de pequenas guerras civis da Espanha** no início do Victoria 3 caso o descontentamento saia do controle.

### Como destrinchar
* **Estrutura:** JE **A Regência em Chamas** ativa desde 1836 (até o Golpe da Maioridade / estabilização).
* **Barra de Descontentamento Regional:**
  * Representa o desgaste das províncias com a regência central (dialogando com `regencia_feijo_je`, `araujo_lima_je` e posteriormente `revoltas_liberais_je` de 1842).
  * **Enquanto o descontentamento estiver sob controle:** o jogador usa botões e escolhas de eventos (concessão regional vs. repressão) para conter focos como **Cabanagem** (Grão-Pará), **Sabinada** (Bahia) e **Balaiada** (Maranhão/Piauí).
  * **Se o descontentamento estourar o limite:** dispara uma **pequena guerra civil / secessão localizada** no estado correspondente (sem precisar derrubar o império inteiro de uma vez), dando peso real ao risco de fragmentação do Brasil.
* **Desfecho:** conter as revoltas (por paz/concessão ou pelas armas com **Duque de Caxias**) consolida a unidade territorial e abre caminho mais estável para o Segundo Reinado.
* **Perguntas abertas:**
  * Pesquisar no `game/` como o jogo base (v1.15) implementa exatamente essa mecânica das pequenas guerras civis da Espanha antes de codar, para copiar a estrutura nativa limpa.

---

## 11. Questão Religiosa

**Ideia central:** O embate entre os **maçons dentro do governo imperial** e a **Igreja Católica** (bispos ultramontanos obedientes a Roma) decide o papel político e cultural da religião no Brasil moderno.

### Como destrinchar
* **Estrutura:** JE **A Questão Religiosa** (evolução do arquivo `questao_religiosa_je.txt`).
* **Gatilho:** a partir de ~`1870` (ou pesquisa de `empiricism` / `philosophical_pragmatism` + conflito de aprovação com `ig_devout`).
* **3 destinos distintos para o país e para `ig_devout`:**
  1. **Secularismo / Vitória Maçônica-Estatal:** empurra o país para `law_total_separation` (ou *Freedom of Conscience*), enfraquece o poder político de `ig_devout`, agrada Intelectualidade e militares **Positivistas (#8)**.
  2. **Igreja Conservadora / Reacionária (Ultramontana):** o Estado recua e aceita a autoridade papal; `ig_devout` ganha poder político e traço mais reacionário/monarquista tradicional, fortalecendo aliança com setores agrários.
  3. **Igreja Social / Progressista (precursora da Teologia da Libertação):** caminho alternativo focado em reforma social e conciliação com as classes baixas — transforma a ideologia de `ig_devout` em uma versão mais voltada a bem-estar social, direitos trabalhistas e crítica à oligarquia.
* **Perguntas abertas:**
  * A rota "Teologia da Libertação" deve ser acessível já na década de 1870–1890 (como precursora histórica) ou desbloquear um segundo evento mais tarde (1900–1930) se o movimento trabalhista estiver forte?

---

## Mapa rápido de sinergias entre as 11 correntes

* **Questão Christie (#7)** → empurra **Economia (#6)** e dialoga com a **Escravidão**.
* **Saúde (#3)** ↔ **Urbanização do Rio (#5)**: o "Bota-Abaixo" liga diretamente os dois, e vencer as epidemias impulsiona a **Imigração pós-abolição**.
* **Investimentos (#2)** ↔ **Declínio do Nordeste (#9)**: escolher para onde vão as ferrovias define se o Nordeste se recupera ou se esvazia.
* **Questão Religiosa (#11)** ↔ **Questão Militar (#8)**: militares positivistas tendem a empurrar para o secularismo; uma Igreja reacionária gera atrito forte com eles.
* **Economia (#6)** ↔ **Educação (#1)**: foco *Mauasiano* + *Técnico* gera sinergia industrial pesada; foco *Cairuano* + *Elites* maximiza o modelo agrário-exportador.
* **Revoltas Regenciais (#10)** → introduz **Duque de Caxias** e já prepara o terreno da **Questão Militar (#8)**.

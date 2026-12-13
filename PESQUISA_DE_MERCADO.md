# Pesquisa de mercado — jogos incrementais, cartas e expedições

**Data da pesquisa:** 13 de dezembro de 2026  
**Projeto:** jogo web com possibilidade de expansão para Android  
**Etapa:** 1 — pesquisa de mercado e definição da oportunidade  
**Status:** análise exploratória; a direção sugerida ainda precisa ser validada em protótipo.

## 1. Resumo executivo

A pesquisa encontrou evidências de que há espaço para experiências com progressão incremental, gerenciamento de recursos e decisões estratégicas. Porém, os casos de sucesso não apontam para uma fórmula única: os jogos mais relevantes resolvem problemas diferentes.

A oportunidade que merece ser testada primeiro é um **jogo de expedições estratégicas apoiadas por cartas, com uma base que progride enquanto o jogador está ausente**.

A proposta combina:
- **Progressão passiva:** a base produz recursos e as expedições continuam avançando ou retornam com recompensas.
- **Decisões ativas:** o jogador escolhe cartas, prepara equipes, define rotas e toma decisões em encontros importantes.
- **Progressão de longo prazo:** novas regiões, cartas, melhorias e opções estratégicas são desbloqueadas gradualmente.

A recomendação não é construir três jogos dentro de um só. A expedição deve ser o centro da experiência. A base serve à expedição e as cartas dão significado às escolhas.

## 2. Escopo e método

Foram analisados jogos incrementais, RPGs ociosos, jogos de gerenciamento, jogos de cartas estratégicos e híbridos de combate automático. A pesquisa usou:
- Comunicados e páginas oficiais de desenvolvedores e publicadoras.
- Páginas oficiais de jogos na Steam, incluindo avaliações e descrições.
- Relatórios públicos de comportamento e retenção de jogadores.
- Estudos e estimativas independentes de mercado, identificados como estimativas quando não são dados oficiais.

**Limitações importantes:**
1. A Valve não publica vendas completas nem receita individual de cada jogo. Quantidade de avaliações na Steam é um sinal de alcance e satisfação entre quem avaliou, não é número de compradores ou jogadores ativos.
2. Números de downloads e usuários divulgados por empresas são declarações dos próprios responsáveis e podem usar definições diferentes.
3. O estudo da Poki é encomendado pela própria empresa e foi aplicado a jogadores frequentes de jogos de navegador dos Estados Unidos e Reino Unido. É um indício de oportunidade, não uma representação de todos os jogadores.
4. Os indicadores de retenção da GameAnalytics são referências gerais de jogos móveis. Não são metas garantidas para este projeto.
5. A análise não dispõe de dados privados de receita, custo de aquisição, conversão ou retenção de cada concorrente.

## 3. Evidências de mercado

### 3.1 Jogos incrementais podem sustentar progressão e comunidades duradouras

**Cookie Clicker**
- Começou na web em 2013 e recebeu versão oficial na Steam em 2021.
- A página da Steam registra mais de 55 mil avaliações em inglês, com avaliação extremamente positiva no momento da consulta.
- O jogo demonstra como uma ação muito simples pode se transformar em um sistema de automação, multiplicadores, melhorias e metas sucessivas.
- Aprendizado: o jogador precisa enxergar sempre uma próxima melhoria significativa. A quantidade de números, sozinha, não substitui objetivos e descobertas.

**Melvor Idle**
- A Jagex anunciou mais de um milhão de jogadores somando Steam, App Store e Google Play em novembro de 2021.
- O jogo foi criado por um desenvolvedor independente e recebeu apoio de publicação da Jagex.
- Sua progressão combina oito habilidades de combate e quinze habilidades fora de combate, além de masmorras, chefes e conteúdo de fim de jogo.
- Aprendizado: progressão profunda pode nascer de sistemas que se complementam — habilidades, equipamentos, produção e combate — sem exigir ação em tempo real constante.

**NGU Idle**
- A página da Steam mostra mais de 10 mil avaliações em inglês e aprovação muito alta.
- A descrição destaca centenas de horas de conteúdo e grande quantidade de melhorias.
- Aprendizado: existe público para progressão longa, humor próprio e sistemas densos. Risco: uma interface excessivamente carregada pode afastar jogadores que não são entusiastas do gênero.

**Realm Grinder**
- A página da Steam mostra mais de 4 mil avaliações em inglês, com aprovação muito alta.
- O jogo combina produção de recursos, construções, facções com estilos distintos, pesquisas, magias e reinícios de progressão.
- Aprendizado: a progressão fica mais interessante quando o jogador escolhe uma estratégia, e não apenas compra sempre a melhoria mais barata.

### 3.2 Gerenciamento e produção são especialmente compatíveis com o progresso ocioso

**Idle Miner Tycoon**
- A Kolibri Games anunciou que o jogo ultrapassou 150 milhões de downloads somando Google Play e App Store em setembro de 2022.
- A empresa destacou o ciclo central de produção e uma operação contínua com atualizações semanais e minas de evento.
- Aprendizado: produção automatizada, expansão por etapas e eventos recorrentes podem sustentar um produto de longa duração.
- Risco para nosso projeto: uma sequência de edifícios e multiplicadores pode virar uma planilha sem decisões interessantes se não houver escolhas com consequências perceptíveis.

### 3.3 Combinar atividade e progresso offline pode funcionar, mas muda o custo de produção

**Idle Slayer**
- A página da Steam descreve progressão ativa e offline, melhorias, equipamentos, exploração de dimensões e chefes.
- A página registra mais de 4 mil avaliações em inglês; a aprovação é inferior à observada em alguns dos exemplos anteriores.
- Aprendizado: é possível alternar entre atividade direta e ganhos enquanto o jogador está ausente.
- Risco: quando a ação depende de reflexos, movimentação e animações, o escopo visual e técnico cresce e pode deixar de combinar com uma primeira versão focada em navegador e interface.

**IdleOn**
- A página da Steam descreve heróis que continuam lutando enquanto o jogador está ausente, junto de habilidades como agricultura, navegação e construção.
- A página registra mais de 22 mil avaliações em inglês, com avaliação geral majoritariamente positiva.
- Aprendizado: personagens paralelos, várias habilidades e objetivos simultâneos criam profundidade e muitas metas.
- Risco: o formato MMO, a economia compartilhada e a quantidade de sistemas elevam bastante o custo de desenvolvimento, manutenção e balanceamento. Não é uma referência de escopo para nosso primeiro protótipo.

### 3.4 Cartas e combinações estratégicas têm forte apelo, mas não são o mesmo que um jogo idle

**Slay the Spire**
- A descrição oficial define a proposta como uma combinação de jogo de cartas e roguelike, com construção de baralho, criaturas, relíquias e escolhas durante a jornada.
- A página da Steam registra mais de 77 mil avaliações em inglês, com aprovação extremamente alta.
- Um relato de 2019 sobre a apresentação dos desenvolvedores na GDC registrou o marco de 1,5 milhão de cópias vendidas no PC naquele momento.
- Aprendizado: cartas funcionam quando cada escolha altera a estratégia, cria sinergias ou muda a forma de enfrentar o próximo desafio.
- Risco: o jogo exige decisões ativas frequentes. Se copiarmos esse ritmo integralmente, deixaremos de atender à promessa de progresso ocioso.

**Backpack Battles**
- Os próprios desenvolvedores anunciaram 100 mil cópias vendidas em menos de dois dias e 500 mil em menos de duas semanas, em março de 2024.
- A proposta se destaca pela organização de itens em uma mochila e pelas sinergias que determinam o resultado de batalhas automáticas.
- Aprendizado: uma regra central visual, fácil de explicar e com muitas combinações pode gerar decisões estratégicas sem exigir combate manual complexo.
- Risco: a popularidade desse caso não prova que qualquer jogo de combinações terá o mesmo resultado. A clareza da proposta e a qualidade do balanceamento são fundamentais.

## 4. O que os dados de retenção sugerem

O relatório de 2025 da GameAnalytics, atualizado em agosto de 2026, analisa uma amostra de 11.600 jogos móveis, distribuídos por nove regiões, iOS e Android, e dezesseis gêneros. Os dados se referem ao ano de 2024.

Principais observações:
- A retenção mediana no sétimo dia ficou aproximadamente entre 3,4% e 3,9%.
- Três quartos dos jogos analisados não ultrapassaram 3% de retenção no vigésimo oitavo dia.
- Na comparação por gênero, cartas, tabuleiro e quebra-cabeças aparecem entre os grupos com melhor retenção curta e longa.
- A retenção mediana no vigésimo oitavo dia para jogos de cartas ficou perto de 2,9%; para estratégia, perto de 0,7%; e para RPG, perto de 0,4%.

**Interpretação para o projeto:** cartas podem ser uma boa interface para decisões frequentes e recompensadoras. Isso não prova que inserir cartas em um jogo ocioso aumentará a retenção automaticamente. A hipótese precisa ser testada no nosso próprio ciclo de jogo.

O dado mais importante é o alerta: progressão longa não garante retenção. O jogador precisa voltar porque há algo novo para decidir, desbloquear ou experimentar, e não apenas porque um contador acumulou recursos.

## 5. A oportunidade do navegador

O relatório *The 2026 State of Web Gaming*, publicado pela Poki em 25 de junho de 2026, apresenta duas pesquisas conduzidas pela Atomik Research:
- 400 desenvolvedores de jogos dos Estados Unidos e Reino Unido.
- 2.000 jogadores desses países que já jogam jogos de navegador pelo menos uma vez por semana.
- A pesquisa com consumidores foi realizada entre 11 e 19 de maio de 2026.

Entre os participantes:
- 37% disseram jogar jogos de navegador várias vezes ao dia.
- 90% disseram fazer outra atividade enquanto jogam, como ouvir música, conversar ou assistir a transmissões.
- 62% já baixaram ou compraram um jogo depois de conhecê-lo na versão de navegador.
- 46% dos desenvolvedores consideraram a descoberta de jogos um dos principais benefícios do navegador.
- 36% citaram receita insuficiente e outros 36% citaram audiência insuficiente como grandes barreiras.

**Interpretação:** navegador pode reduzir a barreira de entrada e servir como canal de descoberta. É coerente com um jogo que possa ser aberto rapidamente, jogado em sessões curtas e retomado mais tarde.

**Cuidado:** a pesquisa foi encomendada pela Poki e entrevistou jogadores que já usam jogos de navegador. Ela não garante que nosso jogo encontrará audiência, nem que o navegador será um canal de monetização suficiente.

## 6. Concorrência, dificuldade e risco comercial

O mercado oferece exemplos de sucesso, mas também é muito competitivo. Uma análise independente de lançamentos da Steam estima que, entre os jogos lançados de 2020 a 2023, 76,5% tenham gerado menos de US$ 5 mil em receita bruta durante a vida útil, e apenas 5,6% tenham ultrapassado US$ 200 mil. Esses números vêm de modelos de estimativa de terceiros, não de dados oficiais da Valve.

A conclusão prática não é desistir. É evitar construir um jogo genérico. Precisamos de uma proposta que seja entendida em poucos segundos e de uma experiência inicial que prove sua diversão antes de investir em dezenas de sistemas e conteúdos.

## 7. Comparação das direções possíveis

As notas abaixo são uma avaliação estratégica inicial do projeto, não estatísticas do mercado. Escala de 1 a 5. Os critérios considerados são compatibilidade com progresso ocioso, qualidade das decisões ativas, integração com cartas, adequação a navegador/celular e controle de escopo.

| Direção | Progresso ocioso | Decisões ativas | Cartas | Navegador/celular | Controle de escopo | Leitura |
|---|---:|---:|---:|---:|---:|---|
| Combate automático/RPG idle | 5 | 3 | 4 | 4 | 3 | Boa base, mas pode virar apenas esperar e melhorar atributos. |
| Exploração e expedições | 5 | 5 | 5 | 5 | 4 | Melhor equilíbrio entre espera, escolhas e progressão. |
| Construção e gerenciamento | 5 | 3 | 4 | 5 | 5 | Muito viável tecnicamente, mas precisa de uma camada ativa forte. |
| Fábrica e automação | 5 | 4 | 3 | 3 | 3 | Profundo, mas tem risco de excesso de regras e cálculos. |
| Montagem de baralho e combate estratégico | 2 | 5 | 5 | 4 | 4 | Excelente para decisões, mas pouco ocioso por natureza. |

### Direção recomendada para prototipagem

**Expedições estratégicas por cartas, com uma base de apoio simples.**

O ciclo hipotético:
1. O jogador prepara uma equipe ou conjunto de cartas.
2. Escolhe uma região ou rota de expedição.
3. A expedição avança e pode continuar gerando progresso durante a ausência.
4. Ao retornar, o jogador recebe recursos, cartas ou descobertas.
5. Em encontros importantes, faz escolhas táticas que alteram os riscos e as recompensas.
6. Usa o que ganhou para melhorar a equipe, as cartas ou a base.
7. Desbloqueia uma nova região com desafios e combinações diferentes.

O combate inicial não deve ser em tempo real. Pode ser resolvido automaticamente a partir das cartas escolhidas, com decisões pontuais durante eventos ou encontros. Isso permite testar a estratégia sem assumir desde o início o custo de um jogo de ação.

A base não deve competir com a expedição como atividade principal. Seu papel é produzir recursos, habilitar melhorias e abrir novas possibilidades de preparação.

## 8. O que não devemos construir agora

Para proteger o escopo do primeiro protótipo, ficam adiados:
- Multijogador, clãs, PvP e economia compartilhada.
- Combate em tempo real ou controles de plataforma.
- Centenas de cartas, raridades e abertura de pacotes.
- Monetização, loja e anúncios.
- Várias regiões, campanhas longas e eventos ao vivo.
- Sistemas complexos de fabricação, mercado ou comércio entre jogadores.

## 9. Hipóteses que o protótipo precisa validar

1. **As cartas fazem diferença real:** trocar uma carta ou combinação muda uma decisão ou o resultado esperado, em vez de apenas aumentar números.
2. **A expedição cria expectativa:** enviar uma equipe e voltar para descobrir o resultado é satisfatório.
3. **O progresso offline complementa a atividade:** a espera dá contexto e recompensa, mas não substitui as decisões do jogador.
4. **A base tem utilidade clara:** suas melhorias abrem escolhas e não viram uma lista de cliques repetitivos.
5. **A experiência funciona em sessões curtas:** o jogador consegue entender o estado do jogo e fazer algo significativo em poucos minutos.

## 10. Plano de validação

Antes de expandir, criar duas provas simples:
- **Protótipo A:** expedição por cartas, com rota, encontro e recompensa.
- **Protótipo B:** gerenciamento de uma base por cartas, com produção e combinações de melhorias.

Testar os dois com um pequeno grupo de pessoas, observando:
- Se entendem o objetivo sem explicação longa.
- Se conseguem tomar uma decisão significativa na primeira sessão.
- Se conseguem explicar por que escolheram uma carta ou rota.
- Se querem iniciar outra rodada ou expedição.
- Qual das duas versões gera mais vontade de voltar.

Uma rodada com poucas pessoas serve para encontrar problemas de compreensão e diversão; não é uma pesquisa estatística representativa do mercado.

## 11. Conclusão da Etapa 1

A pesquisa sustenta três aprendizados:
1. Progressão incremental e produção automatizada são modelos comprovados por jogos longevos.
2. Cartas e combinações oferecem uma forma forte de criar decisões estratégicas e repetibilidade.
3. O navegador pode ser um canal de entrada e descoberta, mas retenção, audiência e receita continuam sendo desafios relevantes.

**Recomendação:** avançar para a Etapa 2 com a hipótese de um jogo de expedições estratégicas por cartas, apoiado por uma base que progride enquanto o jogador está ausente. Não definir ainda a quantidade final de cartas, o modelo de combate, a monetização ou a tecnologia gráfica. Essas decisões dependem do conceito detalhado e dos protótipos.

## 12. Fontes consultadas

### Fontes oficiais e páginas dos jogos
- Jagex — Melvor Idle, lançamento e marco de mais de um milhão de jogadores: https://www.jagex.com/news/melvor-idle-version-1-0-launches-on-pc-and-mobile
- Jagex — parceria de publicação de Melvor Idle: https://www.jagex.com/news/jagex-announces-partnership-to-publish-melvor-idle
- Ubisoft — Idle Miner Tycoon e histórico de atualizações: https://www.ubisoft.com/en-us/company/about-us/our-brands/idle-miner-tycoon
- Kolibri Games — Idle Miner Tycoon ultrapassa 150 milhões de downloads: https://kolibrigames.com/press/kolibri-games-hit-title-idle-miner-tycoon-surpasses-150-million-downloads/
- Steam — Cookie Clicker: https://store.steampowered.com/app/1454400/Cookie_Clicker/
- Steam — NGU Idle: https://store.steampowered.com/app/1147690/NGU_IDLE/
- Steam — Realm Grinder: https://store.steampowered.com/app/610080/Realm_Grinder/
- Steam — Idle Slayer: https://store.steampowered.com/app/1353300/Idle_Slayer/
- Steam — IdleOn: https://store.steampowered.com/app/1476970/Legends_of_Idleon_MMO/
- Steam — Slay the Spire: https://store.steampowered.com/app/646570/Slay_the_Spire/
- Steam — anúncio dos desenvolvedores de Backpack Battles sobre 500 mil cópias: https://store.steampowered.com/news/app/2427700/view/4150702828796072634

### Relatórios e fontes independentes
- Poki — *The 2026 State of Web Gaming*: https://poki.com/blog/state-of-web-gaming-report-2026
- GameAnalytics — *2025 Mobile Gaming Benchmarks*: https://www.gameanalytics.com/reports/2025-mobile-gaming-benchmarks
- GamesBeat — relato sobre o marco de vendas de Slay the Spire em 2019: https://gamesbeat.com/slay-the-spire-passes-1-5-million-copies-sold/
- GamaCharts — estimativas de receita de jogos na Steam e metodologia: https://gamacharts.com/reports/indie-revenue

---

**Decisão pendente:** validar a direção de expedições estratégicas por cartas na Etapa 2; esta pesquisa não autoriza, sozinha, iniciar a implementação completa.

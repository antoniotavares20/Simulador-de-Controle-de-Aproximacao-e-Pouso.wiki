# Simulador de controle de aproximação e pouso: Uma  abordagem simplificada ao problema do gargalo em sistemas aeroportuários

**Antônio Tavares Pereira¹ e Vinicius Amorim da Silva²**

Coordenação de Graduação – Universidade Federal de Goiás (UFG)
Caixa Postal S/N – – Goiânia, GO – Brasil

{¹antoniotavarespereira, amorimm.vinicius }@gmail.com

**Abstract**.

_The present work proposes a model for landing simulation for different types of aircraft aiming to attack the problem in the bottleneck for landing and approach control. In real environments, the logistics are complex and with many variables, which makes the scenario conducive to the formation of bottlenecks that causes queues to lose time. the model proposed in the paper aims to limit the scope to some variables simplifying the environment. _

**Resumo**.

_O presente trabalho propõe um modelo para simulação de pouso para diferentes tipos de aeronaves visando atacar o problema no gargalo para pouso e controle de aproximação. Em ambientes reais, a logística é complexa e com muitas variáveis, o que torna o cenário propício a formação de gargalos que ocasiona filas e perda de tempo. O modelo proposto no trabalho visa limitar o escopo para algumas variáveis simplificando o ambiente._

## 1.Introdução

O congestionamento das aeronaves, principalmente nas fases de aproximação e pouso impacta na organização e nas principais atividades dos complexos sistemas aeroportuários. Esta situação deve ser levada em consideração devido aos constantes congestionamentos e atrasos que podem ocorrer pela falta de capacidade destes ambientes de atender essa demanda (Piera, A Miquel, 2011).

O ambiente onde ocorrem os procedimentos de pouso são representados por modelos que devem verificar inúmeras possibilidades de riscos inerentes.  Congestionamentos, atrasos, consumo de combustível, a segurança  dos agentes envolvidos são aspectos que influenciam nas decisões acerca do controle do tráfego aéreo (ANAC, RBAC nº 153, Em. nº 01,  2015).

Modelos de treinamentos e as atividades da gestão de voo são complexas, dentro de um ambiente que deve incluir o controle de aproximação e pouso de várias aeronaves  (ICAO, 2016). Modelos simplificados podem colaborar para um entendimento inicial das atividades que existem em um sistema aeroportuário, sem levar em conta o excesso de regras e regulamentos que envolve a gestão de pouso.

A partir disso, o objetivo deste trabalho é propor um modelo simplificado para ajudar as pessoas a entenderem a dinâmica de aproximação e pouso por meio de simulação. 

O trabalho está estruturado da seguinte maneira: A seção 2 apresenta trabalhos relacionados, a seção 3 metodologia, definição dos agentes e do ambiente, a seção 4 o controle de aproximação e pouso, a seção 5 avaliação dos resultados e em seguida, na seção 6, a conclusão e sugestões para estudos futuros.

## Trabalhos Relacionados

Piera, A Miquel (2013) apresenta uma análise de mecanismos e causas que ajudam o reduzir as ineficiências do transporte, além de aspectos econômicos e sustentáveis de sistemas aéreos. As causas se referem a problemas futuros que possam afetar dramaticamente a capacidade de diferentes aeroportos, e que podem encontradas com a utilização de ferramentas e ajudar a melhorar as operações do gerenciamento de tráfego aéreo.

Herrera, Alfonso (2011) sugere o uso de estratégias para atender os procedimentos de pouso de aeronaves que entram em congestionamento, com a finalidade de ordenar e melhorar as operações do ambiente a partir de um algoritmo criado em base em heurísticas, e que descreve uma possível solução com regras e políticas a serem aplicadas em sistemas aeroportuários. 

Chen (2010) apresenta um algoritmo, baseado em agente inteligente para apoiar nas atividades de taxiamento, que otimiza as rotas das aeronaves. O sistema de agentes é projetado para pesquisar as janelas do tempo livre, de modo a descobrir as melhores rotas de rodagem para as aeronaves. Os resultados da simulação mostram que o tempo médio de rodagem de aeronaves é significativamente reduzido comparando-se com o fixo pré-selecionado algoritmo de trajeto de rodagem, e o tempo de rodagem pode ser salvo até 19,6% no máximo. O Presente trabalho visa empregar práticas e regras que ajudem a reduzir o gargalo.

Bennel e Mohammad (2013) sugerem ferramentas para agendamento de pouso  e aterrissagem de aeronaves em uma determinada pista. Desta forma, são sugeridas restrições ao pouso de aeronaves, propondo então um algoritmo que ajude a organizar um sistema aeroportuario.

Pamplona e Oliveira (2015) citam os prejuízos, tanto para empresas quanto para passageiros, causados por atrasos em vôos, citam algumas de suas possíveis causas, e sugerem que fatores como, dentre outros, falta de planejamento operacional, podem acarretar prejuízos de bilhões de dólares para as empresas envolvidas neste tipo de operação.

Weigang Et al (2010) faz uma análise do gerenciamento do fluxo do tráfego aéreo como componente estratégico do gerenciamento do tráfego aéreo. Traz análises sobre o gerenciamento deste ambiente no cenário americano, comparam com o cenário atual brasileiro e sugerem caminhos, práticas e estratégias a serem adotadas para aperfeiçoar o sistema nacional.
O presente trabalho visa sugerir um sistema simplificado para pousos de aeronaves e também de aproximação de forma reativa, demonstrando de forma simplificada as operações que ocorrem em um ambiente aeroportuário a partir de um simulador que agregue heurísticas importantes e de fácil entendimento.  

## 3. Metodologia

A pesquisa sugere um simulador construído a partir do framework JADE, que se trata de uma biblioteca de alto nível que facilita o desenvolvimento de aplicações de sistemas multi-agentes (Telicom Italia SpA, 2017). Desta forma, a construção do SMA consistiu no levantamento de informações de gestão de vôo para controle de aproximação e pouso, com fontes que fornecessem conteúdos didáticos para a construção de um simulador a partir de uma modelagem simplificada para definição dos agentes e do ambiente de tarefa.

## 3.1 Modelo do SMA

A atividade de gerência de controle de aproximação consiste em monitorar e garantir a separação das aeronaves no aeródromo evitando colisão durante os procedimentos de pouso, empregar procedimentos que ordenem e/ou priorizem a entrada de aeronaves, a partir do início da aerovia, para o controle de aproximação em que o controle de pouso é responsável e até o pouso das aeronave. Além disso, também atua no procedimento de aproximação da cabeceira da pista, para que tal aproximação seja feita de maneira segura, a partir da orientação de uma navegação segura do aeródromo e aerovia.

O Monitoramento de atividades de controle e orientação da aeronave, a partir dos recursos necessários (por exemplo: Combustível, autonomia e posicionamento) e para garantir o pouso da aeronave de forma correta, também são importantes para definir prioridades ou precedências nos pousos.

## 3.2 Ambiente de Tarefa

As Regras para modelagem e definição do ambiente seguem recomendações da (ANAC, RBAC nº 153, Em. nº 01,  2015) conforme estipulado no Regulamento Brasileiro da Aviação Civil. Sendo aplicado o seguinte cenário, hipotético, para atuação do SMA. As ações dependem de uma sequência de fatores, tais como mostrado abaixo. Como todos os agentes deliberam, coordenam, e desempenham ações cenário, o ambiente é dinâmico.

## 4. Controle de aproximação e pouso

No modelo sugerido, assim que a aeronave adentrar no perímetro do controle de aproximação do aeroporto, o agente controlador de vôo verificará os parâmetros que têm precedência de acordo com as variáveis definidas para os agentes aeronaves, sendo a prioridade para aeronaves com pouca autonomia e com problemas técnicos como pane mecânica, em seguida na fila de prioridades é verificado o tipo e modelo da aeronave (ICAO, 2016).

informações são usadas para a formação da fila de pouso de forma a otimizar o processo, em casos em que as aeronaves venham a subir na fila de prioridade, seu sucessor deverá fazer uma espiral dentro do raio de controle de aproximação e novamente receber instruções do agente controlador para adentrar na fila (Piera, A Miquel, 2013).

Esse processo visa reduzir a formação de gargalos, situação em que várias aeronaves solicitam pouso simultaneamente, inviabilizando o taxiamento na pista, o que afeta diretamente a segurança das aeronaves, já que a maior ocorrência de acidentes em aeroportos envolve o taxiamento na pista.  

## 5. Avaliação e Resultados

O ganho da curva de aprendizagem por controladores de vôos em  controle de aproximação e pouso fica evidente quando comparada à execução em um ambiente realístico, para a implementação de tal simulação em um ambiente virtual  é necessário menor esforço e empenho. Implementar tal modelo em um aeroporto seria complexo em termos de treinamento de pessoal e logística para as aeronaves. Já no modelo de simulação, embora haja uma abstração de um modelo intricado, o ganho no treinamento de pessoal é exponencial. 

O controlador consegue a partir da simulação aprender aspectos dinâmicos da gestão de pouso por meio de informações básicas como: velocidade, autonomia, posição e estratégias básicas que ajudam a ordenar evitar gargalos e garantir um pouso seguro.

## 6. Conclusão e trabalhos futuros

Como trabalhos futuros sugere-se a construção de um modelo simplificado com suporte de interface gráfica com a finalidade de apresentar as participações de agentes envolvidos na gestão de vôo. Aplicar métricas e medidas de desempenho que permitam aferir o grau de aprendizagem por meio de um simulador de controle de aproximação e pouso.

Diante dos argumentos apresentados, verifica-se a aplicabilidade e eficiência de um sistema de simulação para aprendizagem sobre controle de aproximação e pouso, sendo  possível refletir sobre como se comportam os elementos e atividades inerentes ao modelo apresentado. Contudo, conhecer as fases ou etapas de um sistema aeroportuário motiva a formação de novos controladores de voo e simplifica o entendimento ao público leigo. Junto a isso, soma-se a segurança e logística empregada para a diminuição de gargalos proporcionando vantagens econômicas e eficiência nos sistemas aeroportuários.

## 7. Bibliografia
Miquel A Piera, Juan José Ramos, Romualdo Moreno, and Mercedes Narciso. (2017, Novembro) Causal simulation models for facing third millennium air transport sustainability. http://journals.sagepub.com/doi/pdf/10.1177/0037549712469247. [Online]. http://journals.sagepub.com/doi/pdf/10.1177/0037549712469247 <br/>
Agência Nascional de Aviação Civil. (2017, Novembro) Aeródromos: Operação, Manutenção e Resposta à Emergência. Regulamento Brasileiro da Aviação Civil (RBAC nº 153, EMENDA nº 01 ). [Online]. http://www.anac.gov.br/assuntos/legislacao/legislacao-1/rbha-e-rbac/rbac/rbac-153-emd-01/@@display-file/arquivo_norma/RBAC153EMD01.pdf
<br/>
International Civil Aviation Organization. (2017, Novembro) Global Air Traffic Management Operational Concept. https://www.icao.int/Meetings/anconf12/Document%20Archive/9854_cons_en[1].pdf.
International Civil Aviation Organization. (2017, Novembro) Global Air Traffic Management Operational Concept. https://www.icao.int/Meetings/anconf12/Document%20Archive/9854_cons_en[1].pdf.
<br/>
Alfonso Herrera García1 and Eric Moreno Quintero. (2011, Novembro) Strategy for Attending Takeoffs and Landings to Reduce the Aircraft Operating Costs and the. [Online]. https://d1rkab7tlqy5f1.cloudfront.net/TBM/Over%20faculteit/Afdelingen/Engineering%20Systems%20and%20Services/EJTIR/Back%20issues/11.2/2011_02_05%20Strategy%20for%20Attending%20Takeoffs.pdf
<br/>
TELICOM ITALIA SPA. JADE. Disponivel em: <http://jade.tilab.com/documentation/tutorials-guides/introduction-to-jade/>. Acesso em: 2017 Dezembro 10
BENNELL, J. A.; MOHAMMAD ,. Airport runway scheduling, 10 fev. 2013. Disponivel em: <https://link.springer.com/content/pdf/10.1007%2Fs10479-012-1268-1.pdf>
<br/>
PAMPLONA, DANIEL A., and OLIVEIRA, ALESSANDRO V. M. DE (2015, Maio) O Congestionamento aéreo: uma visão geral. https://s3.amazonaws.com/academia.edu.documents/45327991/5744-19292-1-PB.pdf?AWSAccessKeyId=AKIAIWOWYYGZ2Y53UL3A&Expires=1513655551&Signature=K55%2B2F4QVTBEdikrNedATSuLHYw%3D&response-content-disposition=inline%3B%20filename%3DO_congestionamento_aereo_uma_visao_geral.pdf <br/>
WEIGANG, LI Et al (2010, Junho) PANORAMA DO GERENCIAMENTO DO FLUXO E DA CAPACIDADE DE TRÁFEGO AÉREO: APERFEIÇOAMENTO DO SISTEMA BRASILEIRO. https://www.researchgate.net/profile/Li_Weigang/publication/268178670_PANORAMA_DO_GERENCIAMENTO_DO_FLUXO_E_DA_CAPACIDADE_DE_TRAFEGO_AEREO_APERFEICOAMENTO_DO_SISTEMA_BRASILEIRO/links/54dcb36a0cf25b09b912ac75/PANORAMA-DO-GERENCIAMENTO-DO-FLUXO-E-DA-CAPACIDADE-DE-TRAFEGO-AEREO-APERFEICOAMENTO-DO-SISTEMA-BRASILEIRO.pdf <br/>



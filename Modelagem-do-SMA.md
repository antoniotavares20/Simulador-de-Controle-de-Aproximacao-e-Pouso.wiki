**Modelagem SMA**

![TMA](https://github.com/antoniotavares20/Simulador-de-Controle-de-Aproximacao-e-Pouso/blob/master/img/IMG-20171014-WA0090.jpg)

**Variáveis**

A Torre e funções importantes
http://controleaereobr.blogspot.com.br/p/controle-de-torre-twr.html

Aspectos de tráfego aéreo importantes para pouso
http://www.decea.gov.br/

Aspectos dinâmicos
Ex. Categorização de velocidades. 
Velocidade de cruzamento max e min da cabeceira 
(Ref: AIC- N)

**Ambiente**: 
	*O limite de nivel de voo está relacionado a altura máxima que uma aeronave pode atingir no espaço aéreo controlado.
	*O limite inferior está relacionado a altura do nível do solo até o nível determinado conforme regras do DECEA  de limite inferior
	*A dimensão superior esta relacionada a altura a partir do limite inferior. 
As Regras para modelagem e definição do ambiente seguem recomendação da ANAC, conforme estipulado no Regulamento de Brasileiro da Aviação Civil. Sendo aplicado o seguinte cenário hipotético para atuação do SMA:


**Zona de aeródromo**

<p>
PISTA DE AERÓDROMO PARALELA (ESQUERDA E DIREITA): <br/> 
DIMENSIONAMENTO DE COMPRIMENTO DA PISTA: <br/>
FAIXA DA PISTA: 20 m  <br/>
ACOSTAMENTO: 60 m <br/>
ÁREA DE SEGURANÇA DE FINAL DA PISTA :  250 m <br/> 
FAIXA DA PISTA: 60 m <br/>
DISTANCIA ENTRE EIXOS: 150 m <br/>
COMPRIMENTO MÁXIMO : 760 m  <br/>
CABECEIRA(COMPRIMENTO DA FAIXA) =  300º, Alinhada ao norte magnético<br/>
DIMENSÃO LATERAL : 2 NM <br/>
DIMENSÃO DO LIMITE DO NÍVEL DE VOO: <br/>
FAIXA DE TAXI: 10,5 m <br/>
</p>


**Definição das Métricas do ambiente do design**

![Metricas](https://github.com/antoniotavares20/Simulador-de-Controle-de-Aproximacao-e-Pouso/blob/master/img/METRICAS.png)
<p>
As Regras para modelagem e definição do ambiente seguem recomendações da (ANAC) CORRIGIR REFERENCIA, conforme estipulado no Regulamento de Brasileiro da Aviação Civil. Sendo aplicado o seguinte cenário, hipotético, para atuação do SMA.
No Projeto a definição do ambiente ao qual os agentes situados, para definir a maneira de atuar e de perceber as alterações do meio ambiente, foi classificado da seguinte forma: Acessível: haja vista que todos as percepções(por meio de sensores) do agente ajudam a verificar aspectos relevantes para as escolhas eficientes das ações. O ambiente não é determinístico, haja vista, as características do ambiente serem modificadas constantemente, como condições temporais, direção de vento entre outros. Se caracteriza também como não-episódico, haja vista que as condições  do ambiente, dos agentes, e as mudanças que ocorrem no cenário e o esforço para um agente se adaptar, dessa forma, as ações depende de uma sequencia de fatores .Como todos agentes, deliberam, coordenam ,e desempenham ações ou recomendação no cenário o ambiente é dinâmico. Como todas as ações tem que ser definidas, trata ta se de um ambiente a agente pode desempenhar e perceber funções dinâmicas.
<p/>

![Objetivos SMA](https://github.com/antoniotavares20/Simulador-de-Controle-de-Aproximacao-e-Pouso/blob/master/img/OBETIVOS.png)

<p>
A partir da identificação dos sub-objetivos é possível verificar a necessidade dos seguintes agentes para o cumprimento da missão principal.<br/>
Como as aeronaves já se encontrão no espaço aéreo controlado espera-se que:<br/>
1 – A aeronave já tenha um agente controlador responsáveis por suas atividades no ambiente de tarefa.<br/>
2 – O plano de voo, já é uma condição esperada pelo agente do aeródromo, no entanto aeronaves em casos especiais (como por exemplo: em pane, com problemas de combustível, entre outros) devem ser tratados pela gestão de voo.<br/> 
<p/>

![Responsabilidades ](https://github.com/antoniotavares20/Simulador-de-Controle-de-Aproximacao-e-Pouso/blob/master/img/RESPONSABILIDADES-SINGLETON.png)



![responsabilidades ](https://github.com/antoniotavares20/Simulador-de-Controle-de-Aproximacao-e-Pouso/blob/master/img/RESPONSABILIDADES.png)

**Referencias**: 

REGULAMENTO BRASILEIRO  DA AVIAÇÃO CIVIL
http://www.anac.gov.br/participacao-social/audiencias-e-consultas-publicas/audiencias/2009/a
ud17/minuta-rbac-154.pdf acessado em 27 de outubro de 2017.

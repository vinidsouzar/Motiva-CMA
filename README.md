
<div align="center">

<img src="assets/Motiva_logo_1280x640.webp" alt="Motiva" width="1100">
  
<h1>MOTIVA CMA</h1>

<p>
  <strong>Centro Inteligente de Monitoramento de Ativos Rodoviários</strong>
</p>

<p>
  <sub>FIAP · 2026.2</sub>
</p>

</div>

---

### Identificação da Equipe

<table width="100%" style="width:100%; min-width:100%;">
  <thead>
    <tr>
      <th align="left">Integrante</th>
      <th align="center">RM</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Clara Mei Curvelo</td><td align="center">575975</td></tr>
    <tr><td>Daniel Turatti</td><td align="center">574215</td></tr>
    <tr><td>Vinicius de Souza Ramos</td><td align="center">575185</td></tr>
    <tr><td>Gustavo Mathias</td><td align="center">575347</td></tr>
  </tbody>
</table>

---

## 01. Apresentação

O **Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)** é uma proposta de solução digital voltada ao acompanhamento das condições operacionais de equipamentos eletroeletrônicos presentes na infraestrutura rodoviária.

A iniciativa tem como propósito transformar informações técnicas, registros de ocorrências e históricos de manutenção em indicadores capazes de apoiar a identificação de anomalias, a avaliação da saúde dos ativos e a priorização de intervenções de manutenção.


### Equipamentos contemplados

A proposta abrange cinco categorias de equipamentos de Sistemas Inteligentes de Transporte (ITS), responsáveis por diferentes funções de monitoramento, comunicação e apoio à operação rodoviária.

| Equipamento | Sigla | Função operacional |
|:---|:---:|:---|
| Circuito Fechado de Televisão | **CFTV** | Monitoramento visual da rodovia por câmeras, permitindo acompanhar ocorrências e apoiar a segurança viária. |
| Painel de Mensagens Variáveis | **PMV** | Exibição de informações e orientações aos usuários, como alertas de trânsito, neblina e condições da via. |
| Sistema de Análise de Tráfego | **SAT** | Coleta de dados de tráfego, incluindo volume, velocidade e classificação de veículos. |
| Sistema de Controle Ambiental | **SCA** | Monitoramento das condições meteorológicas por meio de sensores e estações automatizadas. |
| Terminal de Emergência (Callbox) | **CALLBOX** | Comunicação direta entre usuários da rodovia e o Centro de Controle Operacional (CCO), permitindo solicitar assistência. |

Para aprofundar o desenvolvimento e demonstrar a aplicação dos conceitos propostos, o **PMV será adotado como equipamento piloto**, sem limitar a arquitetura e os critérios gerais de monitoramento às demais categorias.

---

## 02. Contexto e problema

### 2.1. Contexto operacional

Os equipamentos de Sistemas Inteligentes de Transporte (ITS) desempenham um papel fundamental na operação das rodovias, contribuindo para o monitoramento do tráfego, a comunicação com os usuários e a segurança viária.

Entre esses equipamentos estão câmeras de monitoramento, painéis de mensagens variáveis, sensores de tráfego, estações meteorológicas e terminais de emergência. Distribuídos ao longo da malha rodoviária, esses ativos fornecem informações e serviços essenciais para o funcionamento da infraestrutura.

### 2.2. Problema identificado

Devido à sua distribuição geográfica e à necessidade de operação contínua, esses equipamentos estão sujeitos a falhas técnicas, degradação de componentes e interrupções de comunicação. Quando não identificadas ou tratadas adequadamente, essas ocorrências podem comprometer a disponibilidade dos serviços e impactar a operação da rodovia.

Um dos principais desafios identificados no contexto apresentado pela Motiva é a dispersão das informações operacionais em diferentes sistemas, relatórios e planilhas.

Nesse cenário, um alarme técnico isolado nem sempre representa a real prioridade de atendimento, pois a gravidade de uma ocorrência também depende da função do equipamento, de sua localização e do impacto que uma eventual falha pode causar.

### 2.3. Necessidade da solução

Diante desse cenário, torna-se necessário centralizar as informações dos ativos em uma estrutura capaz de acompanhar seu histórico operacional, identificar comportamentos anormais e avaliar suas condições ao longo do tempo.

O CMA propõe transformar dados técnicos e operacionais em informações úteis para a tomada de decisão, permitindo identificar quais equipamentos necessitam de atenção, compreender os riscos associados às ocorrências e apoiar o planejamento das intervenções de manutenção.

Dessa forma, a proposta busca evoluir de um modelo de acompanhamento baseado apenas em alarmes e ocorrências isoladas para uma abordagem orientada à condição, à criticidade e ao risco operacional dos ativos.

---

<h2>03. Pesquisa e fundamentação</h2>

</div>

<p align="justify">
Esta seção apresenta os resultados das três frentes de pesquisa utilizadas para fundamentar a proposta do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA), relacionando os conhecimentos levantados às decisões adotadas no desenvolvimento da solução.
</p>

### 3.1. Referencial regulatório e equipamentos ITS

<p align="justify">
A pesquisa analisou as funções operacionais dos equipamentos ITS e as referências regulatórias relacionadas ao seu monitoramento no contexto das concessões rodoviárias.
</p>

**Principais resultados:**

- **Funções dos equipamentos:** a pesquisa identificou que as categorias ITS desempenham funções complementares na operação rodoviária: o CFTV permite o acompanhamento visual, o PMV transmite mensagens aos usuários, o SAT coleta informações do tráfego, o SCA monitora condições ambientais e meteorológicas e o Callbox permite a comunicação de emergência com o CCO.

- **Referência regulatória:** a Resolução ANTT nº 6.000/2022, especialmente os artigos 179 a 186, apresenta disposições sobre monitoramento do tráfego, sensoriamento veicular, PMVs, sensoriamento meteorológico e CFTV.

- **Requisitos aplicáveis:** os requisitos específicos devem considerar o contrato de concessão e o Programa de Exploração da Rodovia (PER), pois podem variar conforme a concessão. Para o Callbox, também foi considerada a documentação institucional da Motiva.

- **Contribuição para o CMA:** os resultados permitiram identificar os aspectos operacionais que deverão ser acompanhados em cada categoria ITS e orientar a definição dos parâmetros de monitoramento.

**Opções de aprofundamento escolhidas:**

- **PMV como equipamento piloto:** aprofundar o estudo dos parâmetros técnicos, da disponibilidade, da comunicação, das ocorrências e das condições de funcionamento do painel.

- **Adaptação às demais categorias:** utilizar a estrutura desenvolvida para o PMV como referência para os outros equipamentos, respeitando suas particularidades técnicas e operacionais.

### 3.2. Monitoramento de condição e indicadores

<p align="justify">
A pesquisa abordou métodos de monitoramento de condição, avaliação da saúde dos ativos, definição de indicadores operacionais e controle da qualidade dos dados utilizados no acompanhamento dos equipamentos.
</p>

**Principais resultados:**

- **Monitoramento de condição:** a ISO 17359:2018 apresenta diretrizes para estruturar programas de monitoramento, selecionar parâmetros e acompanhar alterações no comportamento dos equipamentos.

- **Processamento e apresentação dos dados:** a ISO 13374-1:2003 orienta a organização do processamento, da comunicação e da apresentação das informações utilizadas em sistemas de monitoramento e diagnóstico.

- **Indicadores de condição:** a pesquisa identificou a importância de combinar informações de disponibilidade, desempenho técnico, ocorrências e histórico de manutenção para avaliar a condição dos ativos.

- **Qualidade das informações:** dados ausentes, inconsistentes ou desatualizados precisam ser identificados antes de serem utilizados nos cálculos e diagnósticos.

- **Contribuição para o CMA:** esses resultados fundamentaram a proposta de um índice de saúde, indicadores operacionais e mecanismos de validação e acompanhamento histórico dos equipamentos.

**Opções de aprofundamento escolhidas:**

- **Modelo de avaliação da saúde:** desenvolver um índice de saúde de 0 a 100, consolidando diferentes indicadores para representar a condição estimada dos equipamentos.

- **Acompanhamento histórico:** utilizar séries de leituras e uma janela de análise de 30 dias para identificar tendências e alterações no comportamento dos ativos.

- **Qualidade dos dados:** considerar atualidade, consistência e integridade das informações para evitar diagnósticos baseados em registros inadequados.

### 3.3. Arquitetura computacional, diagnóstico e manutenção

<p align="justify">
A pesquisa investigou arquiteturas computacionais aplicadas ao monitoramento de ativos, métodos de interpretação de dados e critérios para apoiar o diagnóstico de falhas e o planejamento das intervenções de manutenção.
</p>

**Principais resultados:**

- **Interpretação e diagnóstico:** a ISO 13379-1:2025 apresenta diretrizes para interpretar dados de monitoramento e apoiar a identificação de condições anormais nos equipamentos.

- **Organização do processamento:** a arquitetura de monitoramento pode ser estruturada em etapas de aquisição, tratamento, modelagem, diagnóstico e apoio à decisão.

- **Identificação de anomalias:** a análise de tendências, recorrência de falhas, duração das indisponibilidades e histórico de manutenção contribui para identificar alterações no comportamento dos ativos.

- **Priorização da manutenção:** a condição técnica do equipamento deve ser analisada em conjunto com sua função operacional, localização, impacto de uma falha e qualidade dos dados disponíveis.

- **Contribuição para o CMA:** esses resultados fundamentaram uma proposta de diagnóstico explicável, com regras técnicas, classificação de condição e recomendações justificadas para apoiar as decisões de manutenção.

**Opções de aprofundamento escolhidas:**

- **Arquitetura em camadas:** estruturar o CMA em cinco camadas, separando aquisição, tratamento, modelagem, diagnóstico e decisão.

- **Diagnóstico baseado em regras:** utilizar critérios técnicos e indicadores para classificar a condição dos equipamentos e identificar comportamentos fora do padrão.

- **Priorização orientada ao risco:** combinar saúde do ativo, criticidade operacional e impacto potencial da falha para organizar as prioridades de manutenção.

- **Evolução da análise computacional:** considerar técnicas de aprendizado de máquina em etapas futuras, condicionadas à disponibilidade de dados históricos reais, suficientes e confiáveis para treinamento e validação.

### 3.4. Síntese da pesquisa e direcionamento do projeto

<p align="justify">
Os resultados das três frentes de pesquisa fundamentaram as principais decisões técnicas do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA). A análise do referencial regulatório permitiu identificar as funções operacionais dos equipamentos ITS e os aspectos relevantes para seu acompanhamento. Os estudos sobre monitoramento de condição contribuíram para definir a utilização de indicadores, séries históricas e mecanismos de validação dos dados. Já a pesquisa sobre arquitetura computacional e diagnóstico orientou a organização do processamento e a aplicação de critérios técnicos para apoiar as decisões de manutenção.
</p>

**Decisões técnicas resultantes da pesquisa:**

- **Escopo dos ativos:** o CMA contemplará cinco categorias de equipamentos ITS: CFTV, Painéis de Mensagens Variáveis (PMV), Sistemas de Análise de Tráfego (SAT), Sistemas de Controle Ambiental (SCA) e Callboxes.

- **Equipamento piloto:** os PMVs foram definidos como piloto para aprofundar a modelagem dos dados, os indicadores, as regras de diagnóstico e os cenários de manutenção. A estrutura desenvolvida poderá servir de referência para as demais categorias.

- **Monitoramento de condição:** a avaliação dos ativos será baseada na combinação de disponibilidade, desempenho técnico, ocorrências, histórico de manutenção e qualidade das informações.

- **Índice de saúde:** foi proposta uma escala de 0 a 100 para representar a condição estimada dos equipamentos. O índice utiliza uma média geométrica ponderada de cinco dimensões: disponibilidade (30%), qualidade técnica (25%), alarmes (20%), manutenção (15%) e idade (10%).

- **Análise histórica:** será utilizada uma janela de 30 dias para acompanhar tendências e identificar alterações no comportamento dos ativos, considerando também a atualidade e a consistência das leituras.

- **Diagnóstico e priorização:** a classificação da condição será combinada com a criticidade operacional e o impacto potencial de uma falha. Essa abordagem permite diferenciar equipamentos que apresentam condições técnicas semelhantes, mas possuem consequências distintas em caso de indisponibilidade.

- **Arquitetura computacional:** a solução será organizada em cinco camadas: aquisição, tratamento, modelagem, diagnóstico e decisão, separando as etapas de processamento e tornando os resultados rastreáveis.

- **Abordagem de inteligência artificial:** a primeira versão utilizará regras técnicas e critérios explicáveis. Técnicas de aprendizado de máquina poderão ser incorporadas futuramente, desde que existam dados históricos reais, suficientes e confiáveis para treinamento e validação.

- **Base de demonstração:** serão utilizados dados simulados, conforme as possibilidades estabelecidas nas orientações do desafio, permitindo representar diferentes condições operacionais e demonstrar o funcionamento dos indicadores e mecanismos de diagnóstico.

<p align="justify">
Essas decisões estabelecem a base metodológica do CMA: transformar dados técnicos e operacionais em informações estruturadas sobre a condição dos ativos, identificar comportamentos anormais, avaliar riscos e apoiar o planejamento das intervenções de manutenção. Os critérios, as referências e os resultados detalhados de cada frente de pesquisa estão documentados em <a href="docs/pesquisa-fundamentacao.md">docs/pesquisa-fundamentacao.md</a>.
</p>
---

## 04. Dados e indicadores

Esta seção apresenta os dados necessários para acompanhar as condições operacionais dos equipamentos, identificar alterações de comportamento e gerar indicadores para apoiar as decisões de manutenção.

### 4.1. Estrutura comum de dados

Os cinco equipamentos compartilham a mesma estrutura de dados. Mudam apenas as medidas de qualidade técnica, que dependem do componente monitorado de cada um (seção 4.2).

| Grupo de informações | Dados previstos |
|:---|:---|
| Identificação | Código do ativo, tipo de equipamento e componente monitorado. |
| Instalação | Data de instalação, usada para calcular a idade. |
| Localização | Rodovia, quilômetro, sentido, trecho e coordenadas geográficas (latitude e longitude). |
| Criticidade | Função de segurança, volume de tráfego, local de risco e redundância. |
| Monitoramento | Leituras diárias de disponibilidade, qualidade técnica, alarmes leves e graves e temperatura. |
| Histórico | Ocorrências (períodos de inatividade ou sem dados) e manutenções preventivas e corretivas. |
| Resultados do CMA | Índice de saúde, classe, criticidade, risco, tendência, ação recomendada, regra aplicada e motivo. |
| Qualidade dos dados | Origem e qualidade de cada leitura, a incluir no cadastro na Sprint 02. Dias sem leitura são identificados a partir da série de leituras. |

Dados de fabricante e modelo, quando a Motiva os disponibilizar, podem ser acrescentados ao cadastro sem alterar o restante da estrutura.

### 4.2. Dados específicos por equipamento

Cada tipo tem **um componente principal monitorado**. A lista de medidas é uma proposta da equipe, e a Motiva precisa confirmar quais delas existem de fato.

| Equipamento | Componente monitorado | Dados e variáveis monitoradas |
|:---|:---|:---|
| CFTV | Câmera PTZ | Status, qualidade da imagem, comandos de movimentação atendidos e imagem chegando ao centro de controle. |
| PMV | Painel de LED e controlador | Status, parte do painel funcionando, mensagem exibida igual à enviada, temperatura, alarmes e comunicação com o controlador. |
| SAT | Sensores e radares de tráfego | Leituras válidas, consistência dos dados e falhas de coleta. |
| SCA | Sensores da estação meteorológica | Leituras dentro de uma faixa plausível, sensor travado em valor fixo e envio das medições. |
| CALLBOX | Terminal de emergência e módulo de comunicação | Terminal operante, teste de chamada, disponibilidade e comunicação. |

### 4.3. Detalhamento do equipamento piloto: PMV

O PMV é o equipamento piloto. Cenários, indicadores, regras e demonstração são detalhados nele, e os outros quatro usam o mesmo modelo.

- **Componente monitorado:** painel de LED e seu controlador.
- **Falhas possíveis:** módulos de LED apagados, mensagem ilegível ou diferente da enviada, controlador sem resposta e perda de comunicação.
- **Como identificar:** status, parte do painel funcionando, mensagem exibida, temperatura e alarmes.
- **Impacto de uma indisponibilidade:** condutores sem aviso de neblina, acidente ou obra.
- **Dados simulados:** 12 dos 23 equipamentos simulados são PMV. Os exemplos de cálculo usam o PMV-003 (normal), o PMV-004 (em atenção) e o PMV-006 (crítico).

### 4.4. Indicadores de acompanhamento

| Indicador | Finalidade | Metodologia |
|:---|:---|:---|
| Índice de saúde | Representar a condição operacional do ativo. | Nota de 0 a 100, calculada por média geométrica ponderada de cinco notas: disponibilidade (30%), qualidade técnica (25%), alarmes (20%), manutenção (15%) e idade (10%). |
| Tendência de degradação | Acompanhar a evolução da condição ao longo do tempo. | Regressão linear do índice nos últimos 30 dias. Gera a inclinação, o R² e os dias até o equipamento ficar crítico. |
| Criticidade | Representar a importância operacional do equipamento. | Nota de 1 a 5, por média ponderada de função de segurança (35%), tráfego (25%), local de risco (25%) e redundância (15%). |
| Risco operacional | Avaliar a possibilidade e o impacto de uma falha. | `risco = (100 − índice de saúde) × criticidade`. |
| Confiança dos dados | Representar a qualidade e a confiabilidade das informações. | Registro da origem e da qualidade de cada leitura, previsto para a Sprint 02. A fórmula será definida com a equipe. |
| Disponibilidade de comunicação | Acompanhar a continuidade do envio de informações. | Média da disponibilidade diária dos últimos 30 dias, em que o dia sem leitura conta como zero. Dois dias sem leitura tornam o equipamento inativo. |

Os pesos, as curvas e os limites são hipóteses da equipe. Foram definidos para demonstrar o método e serão calibrados com dados reais da Motiva.

### 4.5. Histórico e qualidade das informações

- Cada equipamento tem uma **leitura por dia**, e essa série alimenta o índice e a tendência.
- A **janela de análise** é de 30 dias. Após uma manutenção, o histórico anterior do equipamento é preservado para garantir a rastreabilidade. As leituras anteriores e posteriores à intervenção são analisadas em suas respectivas janelas, permitindo avaliar a evolução da condição do ativo e os efeitos da manutenção.
- **Dia sem leitura** conta como zero na disponibilidade. Com dois dias seguidos sem leitura, o equipamento é tratado como **inativo**, mesmo sem alarme. É a chamada falha silenciosa.
- Antes do cálculo, o CMA valida formato, faixas de valor, duplicados e campos ausentes. Registros inválidos voltam para correção.
- Nenhum dado é sobrescrito. A tabela de resultados guarda cada decisão com a regra e o motivo.

### 4.6. Dados simulados

A equipe adotou o uso de dados simulados, seguindo as possibilidades estabelecidas nas orientações do desafio. Essa escolha permite construir cenários controlados de funcionamento dos equipamentos, representar diferentes condições operacionais e demonstrar a aplicação dos indicadores, das regras de diagnóstico e dos critérios de priorização de manutenção. A base foi desenvolvida de forma coerente com as características dos ativos monitorados, sem representar registros reais da Motiva:

- uma rodovia **fictícia**, a SIM-101 (km 0 a 120);
- **23 equipamentos**: 12 PMV, 4 CFTV, 3 Callbox, 2 SAT e 2 SCA;
- **90 dias** de leituras (01/09 a 29/11/2026), com **2.065 leituras**;
- perfis diferentes (normal, degradação lenta, crítico, falha súbita e silencioso) para testar o índice em situações distintas.

Todos os números apresentados neste documento vêm dessa simulação. Eles mostram o comportamento do método e não representam o desempenho de nenhum equipamento real.

**Documento complementar:** [`docs/dados-indicadores.md`](docs/dados-indicadores.md).

---

## 05. Arquitetura do CMA

Esta seção apresenta a organização dos componentes da solução e o fluxo de informações desde a aquisição dos dados até a geração de diagnósticos e recomendações de manutenção.

### 5.1. Visão geral da arquitetura

![Arquitetura geral do CMA](diagramas/arquitetura.png)

O CMA foi estruturado em cinco camadas, definidas pela equipe para organizar o fluxo de dados, processamento, diagnóstico e tomada de decisão. Cada camada recebe o resultado da anterior, e o painel apresenta as informações e decisões geradas pela última:

| Camada | Responsabilidade |
|:---|:---|
| 1. Aquisição | Recebe os dados dos equipamentos, dos sistemas da operação (cadastro, alarmes, ocorrências e ordens de serviço) e, se a Motiva disponibilizar, dados externos como clima e tráfego. |
| 2. Tratamento | Valida formato, faixas e campos ausentes, identifica duplicidades e valores atípicos, registra origem e qualidade do dado e guarda o histórico. |
| 3. Modelagem | Calcula os cinco indicadores, converte cada um em nota por curvas, estima a tendência e detecta, por regra, o equipamento que parou de reportar. |
| 4. Diagnóstico | Calcula o índice de saúde de 0 a 100, classifica o equipamento e estima o risco pela condição e pela tendência. |
| 5. Decisão | Combina condição, tendência e criticidade em regras, monta a fila priorizada, explica cada decisão e organiza o plano de trabalho. |

Há ainda um ciclo de **aprendizagem com o resultado das visitas**, em que ajustes nas regras só valem com aprovação de uma pessoa, e uma linha de **evolução com inteligência artificial** para sprints futuras.

### 5.2. Modelo de dados

![Modelo de dados do CMA](diagramas/modelo_dados.png)

Os dados ficam em seis tabelas ligadas pelo identificador do equipamento:

- `ativos`: um registro por equipamento, com tipo, localização, instalação e criticidade;
- `parametros`: um registro por tipo, com vida útil, intervalo de manutenção, função de segurança, pesos e curvas;
- `leituras`: uma por equipamento por dia;
- `ocorrencias`: períodos de inatividade ou sem dados;
- `manutencoes`: histórico de intervenções;
- `resultados`: registros calculados pelo CMA, com índice, classe, risco, tendência, ação, regra e motivo.

Como os cinco tipos usam a mesma estrutura, um novo equipamento entra pelo mesmo cadastro, mudando apenas o tipo e as medidas de qualidade.

### 5.3. Fluxo de processamento e decisão

Para cada equipamento, o CMA segue estas etapas:

1. **Aquisição:** lê o cadastro e as leituras dos últimos 30 dias.
2. **Tratamento:** confere se os dados são válidos. Se não forem, registra o erro e pede correção.
3. **Observação:** se houve manutenção recente e há poucas leituras novas, o equipamento fica em observação.
4. **Modelagem:** verifica se há dois dias ou mais sem leitura e calcula as cinco notas.
5. **Diagnóstico:** calcula o índice de saúde, limita a 39 se o equipamento estiver inativo e classifica.
6. **Decisão:** calcula a tendência e a criticidade, aplica as regras e gera a ação com a justificativa.
7. **Apresentação:** o painel mostra o resultado, e o plano de trabalho agrupa as visitas.

O fluxo completo da classificação está na seção 6.3.

### 5.4. Componentes e tecnologias

Para a Sprint 02, a equipe propõe a escolha inicial abaixo. Ela pode mudar conforme o enunciado da sprint e o ritmo do grupo.

| Componente | Tecnologia proposta | Justificativa |
|:---|:---|:---|
| Cálculo, regras e tendência | Python | Linguagem adequada para cálculo e análise de dados. |
| Banco de dados | SQLite | Não precisa de servidor e atende o volume simulado de 2.065 leituras. |
| Painel | Python com biblioteca de gráficos, ou aplicação web | Atende as três visões pedidas. A escolha depende do tempo da sprint. |
| Mapa georreferenciado | Biblioteca de mapas | Usa a latitude e a longitude do cadastro. |
| Anomalias (futuro) | scikit-learn | Biblioteca de aprendizado de máquina para evolução posterior. |

**Documento complementar:** [`docs/arquitetura-decisao.md`](docs/arquitetura-decisao.md).

---

## 06. Diagnóstico, classificação e priorização de manutenção

Esta seção descreve os critérios utilizados pelo CMA para avaliar a condição dos equipamentos, identificar anomalias e recomendar ações de manutenção.

### 6.1. Índice de saúde dos ativos

O índice de saúde vai de 0 a 100. Cada indicador medido vira uma **nota de 0 a 100** por uma curva, e as cinco notas são combinadas por **média geométrica ponderada**:

```
HI = nota_disp^0,30 × nota_qual^0,25 × nota_alarmes^0,20 × nota_manut^0,15 × nota_idade^0,10
```

Na média comum, uma nota muito ruim é compensada pelas boas. Na geométrica, as notas se multiplicam, e uma nota baixa puxa o resultado para baixo de verdade. Isso evita que um equipamento com um problema sério pareça saudável. No PMV-004, por exemplo, a manutenção atrasada (nota 36,3) fica escondida na média comum (68,5, quase normal) e aparece na geométrica (65,1, em atenção).

![Curvas de pontuação](diagramas/curvas_pontuacao.png)

Trata-se de uma proposta metodológica do projeto. Os pontos das curvas, a vida útil e o intervalo de manutenção por tipo são hipóteses a calibrar com dados reais.

### 6.2. Regras de diagnóstico

O CMA identifica três situações principais:

- **Degradação gradual:** o índice cai ao longo dos dias. É detectada pela regressão linear dos últimos 30 dias, que só é usada com R² de pelo menos 0,5 e com no mínimo 7 pontos.
- **Falha silenciosa:** o equipamento para de reportar e não gera alarme. Com dois dias sem leitura, ele é considerado inativo e o índice é limitado a 39.
- **Condição crítica:** índice abaixo de 40, mesmo que a tendência seja estável.

A regressão descreve degradação gradual. **Falhas súbitas não são previstas**, e o CMA busca apenas reduzir o tempo de reparo.

### 6.3. Classificação e criticidade

| Índice de saúde | Classe |
|:---|:---|
| 70 ou mais | Normal |
| 40 a 69 | Atenção |
| Abaixo de 40 | Crítica |

![Fluxograma de classificação](diagramas/fluxograma_classificacao.png)

A **criticidade** vai de 1 a 5 e mede o quanto importa se o equipamento falhar:

| Aspecto | Peso | Origem do dado |
|:---|:---|:---|
| Função de segurança | 35% | Tipo do equipamento |
| Tráfego do trecho | 25% | Cadastro |
| Local de risco | 25% | Cadastro (serra, ponte, neblina) |
| Redundância | 15% | Cadastro (existe outro equipamento que cobre?) |

Níveis: **alta** a partir de 3,8, **média** a partir de 3,0 e **baixa** abaixo disso. Os pesos e os limites são hipóteses da equipe.

### 6.4. Matriz de decisão

O **risco** combina condição e consequência: `risco = (100 − índice de saúde) × criticidade`. As regras abaixo usam a condição, a criticidade e a tendência. **A primeira regra verdadeira vence.**

![Matriz de decisão](diagramas/matriz_decisao.png)

| Condição identificada | Regra | Ação recomendada |
|:---|:---|:---|
| Normal e estável | R9 | Monitorar. |
| Manutenção recente e poucas leituras novas | R0 | Monitorar (em observação). |
| Atenção, ou normal com queda acentuada e confiável | R7, R8 | Inspecionar. |
| Atenção e criticidade alta; atenção que deve ficar crítica em até 30 dias; crítica e criticidade baixa | R5, R6, R4 | Programar manutenção. |
| Inativo e criticidade alta; crítica e criticidade média ou alta; inoperância próxima do limite do contrato | R1, R3, R2 | Priorizar atendimento. |

O limite de inoperância da R2 (80% do limite contratual, ilustrado com 5 dias) e a queda acentuada da R8 (−0,5 ponto por dia, com R² ≥ 0,5) são valores da equipe, configuráveis.

### 6.5. Justificativa das recomendações

Cada ação é registrada com a **regra** que a gerou e o **motivo**, o que garante rastreabilidade. Exemplos do dia 90 da simulação (dados fictícios):

| Equipamento | Índice | Criticidade | Ação | Regra | Por quê |
|:---|:---|:---|:---|:---|:---|
| PMV-003 | 94,9 (normal) | Alta | Monitorar | R9 | Normal e estável |
| PMV-004 | 65,1 (atenção) | Alta | Programar manutenção | R5 | Em atenção e criticidade alta |
| PMV-006 | 30,7 (crítica) | Alta | Priorizar atendimento | R3 | Condição crítica e criticidade média ou alta |
| CALLBOX-002 | 21,2 (crítica) | Alta | Priorizar atendimento | R1 | Inativo e criticidade alta |
| PMV-012 | 39,0 (crítica) | Média | Priorizar atendimento | R2 | Parou de reportar, perto do limite de inoperância |

### 6.6. Planejamento das intervenções

Uma lista ordenada por risco ainda não é uma decisão, porque a equipe de campo faz poucas viagens por semana. Por isso o CMA propõe transformar a fila de prioridades em um **plano de trabalho semanal**:

- o item mais importante define o destino, e equipamentos do mesmo trecho (por exemplo, num raio de 10 km) aproveitam a mesma viagem;
- o que não couber na semana fica adiado, com o **custo de esperar**: pela tendência, em quantos dias o equipamento deve ficar crítico (no PMV-004, cerca de 31 dias);
- equipamentos que deixam de reportar entram na fila pela regra de inatividade;
- cada ordem de serviço guarda histórico e contexto.

O raio de agrupamento e o número de viagens por semana dependem da logística real e serão calibrados.

**Documentos complementares:** [`docs/dados-indicadores.md`](docs/dados-indicadores.md) e [`docs/arquitetura-decisao.md`](docs/arquitetura-decisao.md).

---

## 07. Funcionalidades e visualizações do painel operacional

Esta seção apresenta as funcionalidades e visualizações previstas para o painel do CMA, destinado a consolidar informações sobre os ativos e apoiar o acompanhamento da operação e das atividades de manutenção.

### 7.1. Visão geral dos ativos

No topo do painel ficam os indicadores gerais: total de equipamentos, quantos estão normais, em atenção e críticos, e o índice médio. No exemplo simulado do dia 90: 23 equipamentos, 16 normais, 3 em atenção e 4 críticos. Abaixo, a **fila de prioridades** mostra, para cada equipamento, a ação recomendada e a regra que decidiu.

### 7.2. Visualização de tendências

O gráfico mostra a evolução do índice de saúde de equipamentos selecionados, com as linhas dos limites 70 e 40 e a reta de projeção. Permite ver quem está caindo e quando deve cruzar o limite. A imagem mostra três cenários simulados: PMV-003 (estável), PMV-004 (degradação lenta) e PMV-006 (crítico).

![Gráfico de cenários](diagramas/grafico_cenarios.png)

### 7.3. Comparação dos índices de saúde

Barras com o índice de todos os equipamentos, com os limites 70 e 40 e a ação recomendada. Servem para comparar os equipamentos e decidir onde agir primeiro.

![Gráfico de comparação](diagramas/grafico_comparacao.png)

### 7.4. Mapa georreferenciado

O mapa mostra a posição de cada equipamento, com cor e rótulo pela classe, forma pelo tipo e tamanho pela criticidade. O esboço abaixo é um **mapa linear por quilômetro**, porque os dados simulados não têm coordenadas. A versão final deve usar a **latitude e a longitude** do cadastro. A informação nunca depende só da cor: cada classe tem também rótulo.

![Mapa linear por quilômetro](diagramas/mapa_linear_km.png)

### 7.5. Protótipo do painel operacional

![Protótipo do painel operacional](diagramas/painel_prototipo.png)

Esboço com dados simulados da rodovia fictícia SIM-101. Reúne os indicadores gerais, a tendência, os equipamentos de maior risco, o mapa linear e a fila de prioridades. Não é o produto final.

### 7.6. Integração das visualizações

As três visualizações respondem a perguntas diferentes e se completam. A **comparação** mostra onde agir primeiro. A **tendência** mostra para onde cada equipamento está indo e em quanto tempo cruza o limite. O **mapa** mostra onde os problemas se concentram, e isso permite agrupar as visitas. A fila de prioridades liga as três à ação recomendada.

---

## 08. Análise computacional e inteligência artificial

Esta seção apresenta o papel do processamento computacional, das regras de diagnóstico e das técnicas de inteligência artificial na proposta do CMA. O princípio adotado é **não usar IA apenas para parecer inovador**: cada técnica entra onde resolve um problema que uma regra simples não resolve.

### 8.1. Processamento e análise dos dados

As leituras passam por validação (formato, faixas, duplicados e ausentes) e são organizadas por equipamento em ordem de tempo. Sobre elas, o CMA calcula indicadores, notas, índice de saúde e tendência. Os algoritmos usam estruturas simples: dicionários indexados pelo identificador, listas ordenadas por dia e por quilômetro, busca binária para achar equipamentos de um trecho e ordenação por risco para montar a fila.

### 8.2. Diagnóstico baseado em regras

Índice de saúde, classificação e ação recomendada usam média geométrica e as regras R0 a R9. São simples, explicáveis e auditáveis: cada decisão mostra a regra e o motivo. O equipamento que para de reportar é detectado por contagem de dias sem leitura, sem necessidade de IA.

### 8.3. Detecção de comportamentos fora do padrão

Na versão atual, a degradação é detectada por regressão linear e a falha silenciosa por contagem de dias sem leitura. Em sprints futuras, a detecção estatística de anomalias (começando por z-score e, depois, Isolation Forest) pode complementar as regras onde elas não enxergam.

### 8.4. Aplicação de Machine Learning

A utilização de modelos de Machine Learning dependerá da disponibilidade de dados reais, representativos e confiáveis, especialmente registros de falhas e intervenções que permitam o treinamento e a validação dos modelos.

Até que exista uma base adequada, a proposta utilizará regras técnicas e métodos de análise de comportamento, sem apresentar modelos de aprendizado de máquina como funcionalidades já implementadas.

Possibilidades futuras, com os dados que exigem:

| Aplicação | Dados necessários |
|:---|:---|
| Previsão de falhas | Histórico real de falhas rotulado, fornecido pela Motiva |
| Detecção de anomalias | Séries longas de leituras reais |
| Calibração das regras | Resultado das visitas (problema confirmado ou alarme falso) |
| Qualidade da imagem das câmeras | Métricas de imagem (as imagens não são guardadas, por causa da LGPD) |
| Assistente de consulta | Histórico de ocorrências; resume e explica, sem decidir |

### 8.5. Participação humana na tomada de decisão

O CMA recomenda, e uma pessoa decide. O resultado de cada visita (o problema se confirmou ou foi alarme falso) retorna ao sistema e mede a precisão de cada regra. O sistema pode sugerir ajustes, mas **só uma pessoa os aprova**. O assistente de consulta, se for implementado, resume e explica ocorrências sem tomar decisões.

---

## 09. Planejamento da Sprint 2

Esta seção apresenta o planejamento da próxima sprint, considerando a evolução da pesquisa e documentação para o desenvolvimento progressivo dos componentes do CMA.

### 9.1. Objetivos da sprint

Transformar a proposta em um protótipo funcional: carregar e validar os dados dos cinco equipamentos, calcular índice, classe, criticidade e tendência, aplicar as regras de decisão com justificativa e apresentar o resultado no painel operacional.

### 9.2. Funcionalidades previstas

| Funcionalidade | Descrição | Prioridade |
|:---|:---|:---|
| Estrutura de dados | Banco com as seis tabelas, carga dos dados simulados e validação de formato, faixas, duplicados e ausentes. | Alta |
| Cadastro de ativos | Cadastro comum com os campos decididos: componente monitorado, trecho, latitude e longitude, criticidade, data de instalação e origem do dado. | Alta |
| Processamento de indicadores | Indicadores, índice de saúde, classe, criticidade e tendência, com testes. | Alta |
| Diagnóstico baseado em regras | Regras R0 a R9 com justificativa e registro de cada decisão. | Alta |
| Painel operacional | Tendência, comparação dos índices, mapa, fila de prioridades e plano da semana. | Alta |
| Visualização geográfica | Mapa com a posição real dos equipamentos, por latitude e longitude. | Média |

### 9.3. Sequência de desenvolvimento

1. **Validar as hipóteses:** revisar pesos, curvas, limites, vida útil e raio de agrupamento.
2. **Estrutura e carga dos dados:** banco, cadastro e validação.
3. **Núcleo de cálculo e regras:** indicadores, índice de saúde, tendência, criticidade e regras R0 a R9.
4. **Painel e plano de trabalho:** visões de tendência, comparação e mapa, fila de prioridades e plano da semana, com integração e validação dos componentes.
5. **Demonstração:** preparação com os cenários do PMV e dos demais equipamentos. Se houver tempo, entram o registro do resultado da visita e o ciclo de aprendizagem.

### 9.4. Tecnologias selecionadas

| Tecnologia | Aplicação no CMA | Justificativa |
|:---|:---|:---|
| Python | Cálculo, regras, tendência e testes | Adequada para cálculo e análise de dados. |
| SQLite | Banco de dados | Sem servidor, suficiente para o volume simulado. |
| Biblioteca de gráficos ou aplicação web | Painel operacional | Atende as três visões pedidas. |
| Biblioteca de mapas | Mapa georreferenciado | Usa latitude e longitude. |

A escolha é inicial e pode mudar conforme o enunciado da Sprint 2.

### 9.5. Entregas esperadas

Ao final da Sprint 2: dados carregados e validados, índice de saúde e tendência calculados para os cinco equipamentos, ações recomendadas com regra e justificativa, painel com as três visões e plano da semana. Ficam para depois: análise de qualidade de imagem, assistente de consulta, aprendizado de máquina (só com histórico real de falhas) e integração direta com os sistemas da Motiva.

**Riscos:** não haver dados reais (seguir com dados simulados, sempre declarados), hipóteses erradas (deixar tudo configurável), escopo grande para o tempo (cortar do fim da lista) e imagens de CFTV (não guardar nem exibir imagens, por causa da LGPD).

---

## Referências

As fontes abaixo foram consultadas durante a pesquisa. O detalhamento de cada uma está em [`docs/pesquisa-fundamentacao.md`](docs/pesquisa-fundamentacao.md).

### Regulamentação brasileira

**1. AGÊNCIA NACIONAL DE TRANSPORTES TERRESTRES (ANTT).** Resolução nº 6.000, de 1º de dezembro de 2022. Aprova a segunda norma do Regulamento das Concessões Rodoviárias (RCR 2), relativa a bens, obras e serviços. Brasília, DF, 2022.

Documento utilizado como referência regulatória para os sistemas de controle e monitoramento de tráfego, especialmente os artigos 179 a 186, que abordam monitoramento de tráfego, sensoriamento veicular, PMVs, sensoriamento meteorológico e CFTV.

**Fonte oficial — texto integral:**
https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&cod_menu=7796&cod_modulo=161&link=S&numeroAto=00006000&orgao=DG%2FANTT%2FMI&seqAto=000&tipo=RES&valorAno=2022

**Página institucional do RCR 2:**
https://www.gov.br/antt/pt-br/assuntos/rodovias/normativos-de-rodovias/regulamentos-de-concessoes-rodoviarias/regulamento-de-concessoes-rodoviarias-rcr-2

**2. DEPARTAMENTO NACIONAL DE INFRAESTRUTURA DE TRANSPORTES (DNIT).** Resolução nº 6, de 15 de outubro de 2025. Dispõe sobre a utilização do Índice de Condição da Manutenção das rodovias pavimentadas e não pavimentadas sob jurisdição do DNIT. Brasília, DF, 2025.

Documento utilizado como referência brasileira para avaliação sistemática da condição de manutenção. Sua metodologia é direcionada à infraestrutura rodoviária, sendo utilizada no CMA apenas como referência conceitual para a organização de indicadores.

**Fonte oficial — texto da resolução:**
https://www.gov.br/dnit/pt-br/central-de-conteudos/atos-normativos/tipo/resolucoes/resolucao-no-6-2025

**3. DEPARTAMENTO NACIONAL DE INFRAESTRUTURA DE TRANSPORTES (DNIT).** Índice de Condição da Manutenção (ICM). Brasília, DF.

Página institucional utilizada para compreender a finalidade do indicador, sua aplicação e as categorias de classificação da condição de manutenção.

**Fonte oficial:**
https://www.gov.br/dnit/pt-br/assuntos/infraestrutura-rodoviaria/icm

### Documentação institucional da Motiva

**4. MOTIVA RODOVIAS.** Serviços e atendimento ao usuário — CCR SPVias.

Página institucional consultada para compreender a aplicação dos telefones de emergência (Callbox), o registro de informações como quilômetro de origem e horário da ligação e a atuação do Centro de Controle Operacional (CCO).

**Fonte oficial:**
https://rodovias.motiva.com.br/spvias/servicos/servicos-ccr/

### Normas técnicas internacionais

**5. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION (ISO).** ISO 17359:2018 — *Condition monitoring and diagnostics of machines — General guidelines*. Genebra, 2018.

Norma utilizada como referência para a estruturação de programas de monitoramento de condição, seleção de parâmetros e acompanhamento do comportamento dos equipamentos.

**Página oficial da norma:**
https://www.iso.org/standard/71194.html

**6. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION (ISO).** ISO 13374-1:2003 — *Condition monitoring and diagnostics of machines — Data processing, communication and presentation — Part 1: General guidelines*. Genebra, 2003.

Norma utilizada como referência para organização do processamento, comunicação e apresentação de informações em sistemas de monitoramento e diagnóstico.

**Página oficial da norma:**
https://www.iso.org/standard/21832.html

**7. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION (ISO).** ISO 13379-1:2025 — *Condition monitoring and diagnostics of machine systems — Data interpretation and diagnostics techniques — Part 1: General guidelines*. Genebra, 2025.

Norma utilizada como referência para interpretação de dados, diagnóstico de sistemas monitorados e seleção de abordagens de diagnóstico.

**Página oficial da norma:**
https://www.iso.org/standard/88027.html

### Documentação acadêmica do desafio

**8. MOTIVA.** Material institucional e documentação do desafio apresentados à equipe durante o kick-off do FIAP Enterprise Challenge 2026.2. Material fornecido no contexto acadêmico do projeto.

Documento utilizado para contextualização do desafio, identificação das categorias de equipamentos ITS e compreensão das necessidades operacionais apresentadas à equipe.

---

<div align="center">

**MOTIVA CMA**

<sub>Centro Inteligente de Monitoramento de Ativos Rodoviários</sub>

</div>
### Documentos complementares

- [Pesquisa e fundamentação](docs/pesquisa-fundamentacao.md)
- [Contexto e problema](docs/contexto-problema.md)
- [Dados e indicadores](docs/dados-indicadores.md)
- [Arquitetura e decisão](docs/arquitetura-decisao.md)
- [Plano da Sprint 02](docs/plano-sprint-02.md)


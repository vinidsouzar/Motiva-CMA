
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

<div align="center">

<strong>MOTIVA CMA</strong>

<br>

<sub>Centro Inteligente de Monitoramento de Ativos Rodoviários</sub>

</div>

---

<div align="center">

<h2>03. Pesquisa e fundamentação</h2>

</div>

<p align="justify">
Esta seção apresenta os resultados das três frentes de pesquisa utilizadas para fundamentar a proposta do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA), relacionando os conhecimentos levantados às decisões adotadas no desenvolvimento da solução.
</p>

### 3.1. Referencial regulatório e equipamentos ITS

<p align="justify">
Apresentar os resultados da pesquisa sobre os equipamentos ITS, suas funções operacionais e as referências regulatórias aplicáveis ao contexto rodoviário.
</p>

**Principais resultados:**

- [Inserir resultado da pesquisa.]
- [Inserir referência ou requisito identificado.]
- [Explicar a contribuição para o CMA.]

**Opções de aprofundamento escolhidas:**

<p align="justify">
Descrever as opções selecionadas e justificar sua relevância para o projeto.
</p>

### 3.2. Monitoramento de condição e indicadores

<p align="justify">
Apresentar os resultados da pesquisa sobre monitoramento de condição, avaliação da saúde dos ativos, indicadores operacionais e qualidade dos dados.
</p>

**Principais resultados:**

- [Inserir resultado da pesquisa.]
- [Inserir conceito ou método identificado.]
- [Explicar como será aplicado ao CMA.]

**Opções de aprofundamento escolhidas:**

<p align="justify">
Descrever as opções selecionadas e justificar sua aplicação.
</p>

### 3.3. Arquitetura computacional, diagnóstico e manutenção

<p align="justify">
Apresentar os resultados da pesquisa sobre arquitetura de sistemas, processamento de dados, diagnóstico de falhas e estratégias de manutenção.
</p>

**Principais resultados:**

- [Inserir resultado da pesquisa.]
- [Inserir técnica ou abordagem identificada.]
- [Explicar sua contribuição para a solução.]

**Opções de aprofundamento escolhidas:**

<p align="justify">
Descrever as opções selecionadas e justificar sua aplicação.
</p>

### 3.4. Síntese da pesquisa

<p align="justify">
Relacionar os resultados das três frentes e apresentar como eles orientaram as decisões técnicas e funcionais do CMA.
</p>

**Documento complementar:** [`docs/pesquisa-fundamentacao.md`](docs/pesquisa-fundamentacao.md).

---

<div align="center">

<h2>04. Dados e indicadores</h2>

</div>

<p align="justify">
Esta seção apresenta os dados necessários para acompanhar as condições operacionais dos equipamentos, identificar alterações de comportamento e gerar indicadores para apoiar as decisões de manutenção.
</p>

### 4.1. Estrutura comum de dados

<p align="justify">
Descrever a estrutura de dados compartilhada pelas cinco categorias de equipamentos.
</p>

| Grupo de informações | Dados previstos |
|:---|:---|
| Identificação | Código do ativo, categoria, fabricante e modelo. |
| Instalação | Data de instalação e informações de identificação. |
| Localização | Rodovia, trecho, quilômetro e coordenadas geográficas. |
| Criticidade | Função de segurança, volume de tráfego, local de risco e redundância. |
| Monitoramento | Leituras técnicas, estado operacional, alarmes e disponibilidade. |
| Histórico | Ocorrências, falhas, intervenções e registros de manutenção. |
| Qualidade dos dados | Última comunicação, completude e índice de confiança das informações. |

### 4.2. Dados específicos por equipamento

<p align="justify">
Apresentar os dados e as variáveis específicas utilizados no monitoramento de cada categoria.
</p>

| Equipamento | Dados e variáveis monitoradas |
|:---|:---|
| CFTV | [Preencher.] |
| PMV | [Preencher.] |
| SAT | [Preencher.] |
| SCA | [Preencher.] |
| CALLBOX | [Preencher.] |

### 4.3. Detalhamento do equipamento piloto — PMV

<p align="justify">
Apresentar o modelo de dados específico do PMV, incluindo suas variáveis técnicas, informações de comunicação, condições operacionais e histórico de ocorrências.
</p>

### 4.4. Indicadores de acompanhamento

<p align="justify">
Apresentar os indicadores utilizados para avaliar a condição dos equipamentos e apoiar as decisões do CMA.
</p>

| Indicador | Finalidade | Metodologia |
|:---|:---|:---|
| Índice de saúde | Representar a condição operacional do ativo. | [Preencher.] |
| Tendência de degradação | Acompanhar a evolução da condição ao longo do tempo. | [Preencher.] |
| Criticidade | Representar a importância operacional do equipamento. | [Preencher.] |
| Risco operacional | Avaliar a possibilidade e o impacto de uma falha. | [Preencher.] |
| Confiança dos dados | Representar a qualidade e a confiabilidade das informações. | [Preencher.] |
| Disponibilidade de comunicação | Acompanhar a continuidade do envio de informações. | [Preencher.] |

### 4.5. Histórico e qualidade das informações

<p align="justify">
Descrever como serão armazenadas as leituras ao longo do tempo, identificadas interrupções de comunicação e avaliadas a atualidade, a completude e a confiabilidade dos dados.
</p>

### 4.6. Dados simulados

<p align="justify">
Para a demonstração da proposta, serão utilizados dados simulados, identificados como tais e elaborados dentro dos limites estabelecidos pelo desafio.
</p>

**Documento complementar:** [`docs/dados-indicadores.md`](docs/dados-indicadores.md).

---

<div align="center">

<h2>05. Arquitetura do CMA</h2>

</div>

<p align="justify">
Esta seção apresenta a organização dos componentes da solução e o fluxo de informações desde a aquisição dos dados até a geração de diagnósticos e recomendações de manutenção.
</p>

### 5.1. Visão geral da arquitetura

![Arquitetura geral do CMA](diagramas/arquitetura.png)

<p align="justify">
Descrever as camadas da arquitetura, suas responsabilidades e a comunicação entre os componentes.
</p>

### 5.2. Modelo de dados

![Modelo de dados do CMA](diagramas/modelo_dados.png)

<p align="justify">
Explicar como os dados dos cinco equipamentos serão organizados, relacionados e armazenados.
</p>

### 5.3. Fluxo de processamento e decisão

<p align="justify">
Descrever as etapas de aquisição, tratamento, validação, análise, diagnóstico e apresentação das informações.
</p>

### 5.4. Componentes e tecnologias

<p align="justify">
Apresentar os componentes computacionais previstos, suas funções e as tecnologias selecionadas, justificando as escolhas.
</p>

**Documento complementar:** [`docs/arquitetura-decisao.md`](docs/arquitetura-decisao.md).

---

<div align="center">

<h2>06. Diagnóstico, classificação e priorização de manutenção</h2>

</div>

<p align="justify">
Esta seção descreve os critérios utilizados pelo CMA para avaliar a condição dos equipamentos, identificar anomalias e recomendar ações de manutenção.
</p>

### 6.1. Índice de saúde dos ativos

<p align="justify">
O CMA propõe um índice de saúde de 0 a 100 para representar a condição operacional dos equipamentos. A metodologia de cálculo, os indicadores considerados, os pesos e as faixas de classificação deverão ser detalhados nesta seção. Trata-se de uma proposta metodológica do projeto.
</p>

![Curvas de pontuação](diagramas/curvas_pontuação.png)

### 6.2. Regras de diagnóstico

<p align="justify">
Apresentar as regras técnicas utilizadas para identificar falhas, degradação, comportamentos anormais e interrupções de comunicação.
</p>

### 6.3. Classificação e criticidade

<p align="justify">
Descrever os critérios de classificação dos ativos, considerando sua função operacional, o tráfego do trecho, a localização, os pontos de risco e a existência de redundância.
</p>

![Fluxograma de classificação](diagramas/fluxograma_classificação.png)

### 6.4. Matriz de decisão

<p align="justify">
Apresentar como os indicadores de saúde, criticidade e risco serão combinados para orientar as recomendações de manutenção.
</p>

![Matriz de decisão](diagramas/matriz_decisão.png)

| Condição identificada | Ação recomendada |
|:---|:---|
| [Condição definida pelas regras.] | Monitorar. |
| [Condição definida pelas regras.] | Inspecionar. |
| [Condição definida pelas regras.] | Programar manutenção. |
| [Condição definida pelas regras.] | Priorizar atendimento. |

### 6.5. Justificativa das recomendações

<p align="justify">
Explicar como cada recomendação será acompanhada de uma justificativa, apresentando os indicadores, as condições identificadas e os critérios que influenciaram a decisão.
</p>

### 6.6. Planejamento das intervenções

<p align="justify">
Descrever o planejamento semanal das atividades de manutenção, o agrupamento de equipamentos localizados no mesmo trecho e a organização das visitas técnicas.
</p>

<p align="justify">
Apresentar como serão considerados o custo de esperar, os equipamentos que deixam de reportar informações e o histórico e contexto das ordens de serviço.
</p>

---

<div align="center">

<h2>07. Funcionalidades e visualizações do painel operacional</h2>

</div>

<p align="justify">
Esta seção apresenta as funcionalidades e visualizações previstas para o painel do CMA, destinado a consolidar informações sobre os ativos e apoiar o acompanhamento da operação e das atividades de manutenção.
</p>

### 7.1. Visão geral dos ativos

<p align="justify">
Descrever os indicadores gerais, a situação dos equipamentos monitorados, os alertas e as informações de acompanhamento.
</p>

### 7.2. Visualização de tendências

<p align="justify">
Explicar como o painel apresentará a evolução dos índices de saúde e a tendência de degradação dos equipamentos.
</p>

![Gráfico de cenários](diagramas/gráfico_cenários.png)

### 7.3. Comparação dos índices de saúde

<p align="justify">
Descrever como será realizada a comparação das condições dos equipamentos e como serão identificados os ativos que demandam maior atenção.
</p>

![Gráfico de comparação](diagramas/gráfico_comparação.png)

### 7.4. Mapa georreferenciado

<p align="justify">
Explicar como os equipamentos serão representados geograficamente, considerando rodovia, trecho e quilômetro, permitindo identificar ativos críticos e apoiar o planejamento das intervenções.
</p>

![Mapa linear por quilômetro](diagramas/mapa_linear_%20km.png)

### 7.5. Protótipo do painel operacional

![Protótipo do painel operacional](diagramas/painel_protótipo.png)

<p align="justify">
Descrever os elementos visuais, as funcionalidades e as informações que estarão disponíveis ao usuário.
</p>

### 7.6. Integração das visualizações

<p align="justify">
Explicar como as três visualizações principais — tendência, comparação dos índices e mapa — se complementam para apoiar a tomada de decisão.
</p>

---

<div align="center">

<h2>08. Análise computacional e inteligência artificial</h2>

</div>

<p align="justify">
Esta seção apresenta o papel do processamento computacional, das regras de diagnóstico e das técnicas de inteligência artificial na proposta do CMA.
</p>

### 8.1. Processamento e análise dos dados

<p align="justify">
Descrever como as informações recebidas serão validadas, tratadas, organizadas e analisadas.
</p>

### 8.2. Diagnóstico baseado em regras

<p align="justify">
Apresentar como as regras técnicas serão utilizadas para identificar condições anormais, classificar os equipamentos e gerar recomendações justificadas.
</p>

### 8.3. Detecção de comportamentos fora do padrão

<p align="justify">
Descrever como serão identificadas alterações relevantes nas leituras, tendências de degradação e interrupções de comunicação.
</p>

### 8.4. Aplicação de Machine Learning

<p align="justify">
A utilização de modelos de Machine Learning dependerá da disponibilidade de dados reais, representativos e confiáveis, especialmente registros de falhas e intervenções que permitam o treinamento e a validação dos modelos.
</p>

<p align="justify">
Até que exista uma base adequada, a proposta utilizará regras técnicas e métodos de análise de comportamento, sem apresentar modelos de aprendizado de máquina como funcionalidades já implementadas.
</p>

<p align="justify">
Descrever as possibilidades futuras de aplicação, os dados necessários e as condições para adoção dessas técnicas.
</p>

### 8.5. Participação humana na tomada de decisão

<p align="justify">
Explicar como as recomendações serão apresentadas aos responsáveis pela manutenção e como a validação humana será considerada nas decisões operacionais.
</p>

---

<div align="center">

<h2>09. Planejamento da Sprint 2</h2>

</div>

<p align="justify">
Esta seção apresenta o planejamento da próxima sprint, considerando a evolução da pesquisa e documentação para o desenvolvimento progressivo dos componentes do CMA.
</p>

### 9.1. Objetivos da sprint

<p align="justify">
Descrever os objetivos técnicos e funcionais definidos para a próxima etapa.
</p>

### 9.2. Funcionalidades previstas

| Funcionalidade | Descrição | Prioridade |
|:---|:---|:---|
| Estrutura de dados | [Preencher.] | [Definir.] |
| Cadastro de ativos | [Preencher.] | [Definir.] |
| Processamento de indicadores | [Preencher.] | [Definir.] |
| Diagnóstico baseado em regras | [Preencher.] | [Definir.] |
| Painel operacional | [Preencher.] | [Definir.] |
| Visualização geográfica | [Preencher.] | [Definir.] |

### 9.3. Sequência de desenvolvimento

1. [Descrever a primeira etapa.]
2. [Descrever a segunda etapa.]
3. [Descrever a terceira etapa.]
4. [Descrever a integração e validação dos componentes.]
5. [Descrever a preparação da demonstração.]

### 9.4. Tecnologias selecionadas

| Tecnologia | Aplicação no CMA | Justificativa |
|:---|:---|:---|
| [Tecnologia.] | [Aplicação.] | [Justificativa.] |
| [Tecnologia.] | [Aplicação.] | [Justificativa.] |
| [Tecnologia.] | [Aplicação.] | [Justificativa.] |

### 9.5. Entregas esperadas

<p align="justify">
Descrever os resultados, componentes e funcionalidades esperados ao final da Sprint 2.
</p>

---

<div align="center">

<h2>Referências</h2>

</div>

<p align="justify">
Inserir as referências efetivamente consultadas durante o desenvolvimento do projeto, incluindo documentos regulatórios, normas técnicas, materiais institucionais e referências acadêmicas.
</p>

### Documentos complementares

- [Pesquisa e fundamentação](docs/pesquisa-fundamentacao.md)
- [Dados e indicadores](docs/dados-indicadores.md)
- [Arquitetura e decisão](docs/arquitetura-decisao.md)
- [Contexto e problema](docs/contexto-problema.md)

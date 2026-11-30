
<div align="center">

<!-- ESPAÇO RESERVADO PARA A IMAGEM INSTITUCIONAL DA MOTIVA -->

<p>
  <sub>FIAP · 2026.2</sub>
</p>

<h1>MOTIVA CMA</h1>

<h3>CENTRO INTELIGENTE DE MONITORAMENTO<br>DE ATIVOS RODOVIÁRIOS</h3>

<p>
  <em>Manutenção preditiva orientada por dados para uma infraestrutura rodoviária mais segura e eficiente.</em>
</p>

</div>

---

<div align="center">

<h2>SUMÁRIO</h2>

<sub>DOCUMENTAÇÃO TÉCNICA · SPRINT 01</sub>

</div>

<ol>
  <li>
    <a href="#01-equipe"><strong>Equipe</strong></a>
    <br>
    <sub>Identificação da equipe e dos integrantes.</sub>
  </li>
  <li>
    <a href="#02-contexto-e-problema"><strong>Contexto e problema</strong></a>
    <br>
    <sub>Desafio da Motiva, cenário operacional e problema identificado.</sub>
  </li>
  <li>
    <a href="#03-pesquisa-e-fundamentacao"><strong>Pesquisa e fundamentação</strong></a>
    <br>
    <sub>Resultados das três frentes de pesquisa e aprofundamentos escolhidos.</sub>
  </li>
  <li>
    <a href="#04-dados-e-indicadores"><strong>Dados e indicadores</strong></a>
    <br>
    <sub>Dados utilizados e indicadores para acompanhamento da condição dos ativos.</sub>
  </li>
  <li>
    <a href="#05-arquitetura-da-solucao"><strong>Arquitetura da solução</strong></a>
    <br>
    <sub>Estrutura do CMA, componentes e diagramas de arquitetura.</sub>
  </li>
  <li>
    <a href="#06-diagnostico-e-priorizacao"><strong>Diagnóstico e priorização</strong></a>
    <br>
    <sub>Regras de diagnóstico, classificação de risco e priorização da manutenção.</sub>
  </li>
  <li>
    <a href="#07-painel-operacional"><strong>Painel operacional</strong></a>
    <br>
    <sub>Funcionalidades e visualizações para acompanhamento dos ativos.</sub>
  </li>
  <li>
    <a href="#08-analise-computacional-e-inteligencia-artificial"><strong>Análise computacional e inteligência artificial</strong></a>
    <br>
    <sub>Análise de dados, identificação de anomalias e aplicação de IA.</sub>
  </li>
  <li>
    <a href="#09-planejamento-da-sprint-02"><strong>Planejamento da Sprint 02</strong></a>
    <br>
    <sub>Funcionalidades, etapas de implementação e tecnologias previstas.</sub>
  </li>
</ol>

---

<h2 id="01-equipe">01 / EQUIPE</h2>

<!-- Inserir os nomes e RMs dos integrantes após a confirmação dos dados. -->

---

<h2 id="02-contexto-e-problema">02 / CONTEXTO E PROBLEMA</h2>

### 2.1 / Contexto operacional

Os equipamentos de Sistemas Inteligentes de Transporte (ITS) desempenham um papel fundamental na operação das rodovias, contribuindo para o monitoramento do tráfego, a comunicação com os usuários e a segurança viária.

Entre esses equipamentos estão câmeras de monitoramento, painéis de mensagens variáveis, sensores de tráfego, estações meteorológicas e terminais de emergência. Distribuídos ao longo da malha rodoviária, esses ativos fornecem informações e serviços essenciais para o funcionamento da infraestrutura.

### 2.2 / Problema identificado

Devido à sua distribuição geográfica e à necessidade de operação contínua, esses equipamentos estão sujeitos a falhas técnicas, degradação de componentes e interrupções de comunicação. Quando não identificadas ou tratadas adequadamente, essas ocorrências podem comprometer a disponibilidade dos serviços e impactar a operação da rodovia.

Um dos principais desafios identificados no contexto apresentado pela Motiva é a dispersão das informações operacionais em diferentes sistemas, relatórios e planilhas.

Nesse cenário, um alarme técnico isolado nem sempre representa a real prioridade de atendimento, pois a gravidade de uma ocorrência também depende da função do equipamento, de sua localização e do impacto que uma eventual falha pode causar.

### 2.3 / Necessidade da solução

Diante desse cenário, torna-se necessário centralizar as informações dos ativos em uma estrutura capaz de acompanhar seu histórico operacional, identificar comportamentos anormais e avaliar suas condições ao longo do tempo.

O CMA propõe transformar dados técnicos e operacionais em informações úteis para a tomada de decisão, permitindo identificar quais equipamentos necessitam de atenção, compreender os riscos associados às ocorrências e apoiar o planejamento das intervenções de manutenção.

Dessa forma, a proposta busca evoluir de um modelo de acompanhamento baseado apenas em alarmes e ocorrências isoladas para uma abordagem orientada à condição, à criticidade e ao risco operacional dos ativos.

### 2.4 / Equipamentos contemplados

A proposta abrange cinco categorias de equipamentos de Sistemas Inteligentes de Transporte (ITS):

| EQUIPAMENTO | SIGLA |
|:---|:---:|
| Circuito Fechado de Televisão | **CFTV** |
| Painéis de Mensagens Variáveis | **PMV** |
| Sistemas de Análise de Tráfego | **SAT** |
| Sistemas de Controle Ambiental | **SCA** |
| Terminais de emergência (Callboxes) | **CALLBOX** |

Para aprofundar o desenvolvimento e demonstrar a aplicação dos conceitos propostos, o **PMV será adotado como equipamento piloto**, sem limitar a arquitetura e os critérios gerais de monitoramento às demais categorias.

---

<h2 id="03-pesquisa-e-fundamentacao">03 / PESQUISA E FUNDAMENTAÇÃO</h2>

> Seção destinada à apresentação dos resultados das três frentes de pesquisa, incluindo os temas selecionados para aprofundamento e sua relação com a proposta do CMA.

---

<h2 id="04-dados-e-indicadores">04 / DADOS E INDICADORES</h2>

> Seção destinada à definição dos dados utilizados pelo CMA e dos indicadores responsáveis por acompanhar a condição, a disponibilidade e o desempenho operacional dos equipamentos.

---

<h2 id="05-arquitetura-da-solucao">05 / ARQUITETURA DA SOLUÇÃO</h2>

> Seção destinada à apresentação da arquitetura do Centro Inteligente de Monitoramento de Ativos, seus componentes, fluxos de dados e diagramas.

---

<h2 id="06-diagnostico-e-priorizacao">06 / DIAGNÓSTICO E PRIORIZAÇÃO</h2>

> Seção destinada à descrição das regras de diagnóstico, classificação de condições, avaliação de criticidade e priorização das intervenções de manutenção.

---

<h2 id="07-painel-operacional">07 / PAINEL OPERACIONAL</h2>

> Seção destinada à proposta das funcionalidades e visualizações do painel operacional, incluindo o acompanhamento da saúde dos ativos, ocorrências e prioridades de manutenção.

---

<h2 id="08-analise-computacional-e-inteligencia-artificial">08 / ANÁLISE COMPUTACIONAL E INTELIGÊNCIA ARTIFICIAL</h2>

> Seção destinada à explicação do papel da análise computacional e da inteligência artificial no processamento dos dados, identificação de anomalias e apoio à tomada de decisão.

---

<h2 id="09-planejamento-da-sprint-02">09 / PLANEJAMENTO DA SPRINT 02</h2>

> Seção destinada ao planejamento das funcionalidades a desenvolver, sequência de implementação e tecnologias selecionadas para a próxima etapa do projeto.

---

<div align="center">

<strong>MOTIVA CMA</strong>

<p>
  <sub>MONITORAMENTO INTELIGENTE · MANUTENÇÃO ORIENTADA POR DADOS</sub>
</p>

</div>

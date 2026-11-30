
<div align="center">

  <p>
    <strong>FIAP · SPRINT CHALLENGE 2026.2</strong>
  </p>

  <h1>MOTIVA CMA</h1>

  <h3>CENTRO INTELIGENTE DE MONITORAMENTO DE ATIVOS RODOVIÁRIOS</h3>

  <p>
    Inteligência operacional para uma infraestrutura rodoviária
    mais eficiente, segura e orientada por dados.
  </p>

  <br>

  <p>
    <strong>DOCUMENTAÇÃO TÉCNICA DO PROJETO</strong>
  </p>

</div>

---

<div align="center">

## DOCUMENTAÇÃO DO PROJETO

<p>
  <sub>NAVEGAÇÃO · ESTRUTURA · CONTEÚDO TÉCNICO</sub>
</p>

</div>

<table>
  <tr>
    <td width="50%" valign="top">

      <h3>01 · VISÃO GERAL</h3>

      <a href="#01-apresentação-do-projeto">Apresentação do projeto</a>

      <p>Objetivo, proposta e escopo do CMA.</p>

    </td>
    <td width="50%" valign="top">

      <h3>02 · CONTEXTO</h3>

      <a href="#02-contexto-e-problema">Contexto e problema</a>

      <p>Cenário operacional e desafios identificados.</p>

    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">

      <h3>03 · EQUIPAMENTOS</h3>

      <a href="#03-equipamentos-contemplados">Equipamentos contemplados</a>

      <p>Categorias ITS abrangidas pela proposta.</p>

    </td>
    <td width="50%" valign="top">

      <h3>04 · DOCUMENTAÇÃO</h3>

      <a href="#04-documentação-técnica">Documentação técnica</a>

      <p>Acesso aos documentos complementares.</p>

    </td>
  </tr>
</table>

<details>
  <summary><strong>Índice detalhado</strong></summary>

  <ol>
    <li><a href="#01-apresentação-do-projeto">Apresentação do projeto</a></li>
    <li><a href="#02-contexto-e-problema">Contexto e problema</a>
      <ul>
        <li><a href="#21-contexto-operacional">Contexto operacional</a></li>
        <li><a href="#22-problema-identificado">Problema identificado</a></li>
        <li><a href="#23-necessidade-da-solução">Necessidade da solução</a></li>
      </ul>
    </li>
    <li><a href="#03-equipamentos-contemplados">Equipamentos contemplados</a>
      <ul>
        <li><a href="#31-categorias-de-equipamentos-its">Categorias de equipamentos ITS</a></li>
        <li><a href="#32-equipamento-piloto">Equipamento piloto</a></li>
      </ul>
    </li>
    <li><a href="#04-documentação-técnica">Documentação técnica</a></li>
  </ol>

</details>

---

# 01. Apresentação do projeto

O **Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)** é uma proposta de solução digital voltada ao acompanhamento das condições operacionais de equipamentos eletroeletrônicos presentes na infraestrutura rodoviária.

A iniciativa tem como propósito transformar informações técnicas, registros de ocorrências e históricos de manutenção em indicadores capazes de apoiar a identificação de anomalias, a avaliação da saúde dos ativos e a priorização de intervenções de manutenção.

Por meio da centralização e análise dessas informações, o CMA busca oferecer uma visão integrada dos equipamentos monitorados, contribuindo para uma gestão mais eficiente e orientada por dados.

### Objetivos da proposta

- Centralizar informações técnicas e operacionais dos ativos.
- Acompanhar a condição e a disponibilidade dos equipamentos.
- Identificar comportamentos anormais e possíveis sinais de degradação.
- Avaliar a saúde e a criticidade dos ativos.
- Apoiar a priorização de intervenções de manutenção.
- Fornecer informações para auxiliar a tomada de decisão operacional.

---

# 02. Contexto e problema

## 2.1. Contexto operacional

Os equipamentos de Sistemas Inteligentes de Transporte (ITS) desempenham um papel fundamental na operação das rodovias, contribuindo para o monitoramento do tráfego, a comunicação com os usuários e a segurança viária.

Entre esses equipamentos estão câmeras de monitoramento, painéis de mensagens variáveis, sensores de tráfego, estações meteorológicas e terminais de emergência.

Distribuídos ao longo da malha rodoviária, esses ativos fornecem informações e serviços essenciais para o funcionamento da infraestrutura e para o suporte às atividades dos Centros de Controle Operacional (CCO).

## 2.2. Problema identificado

Devido à sua distribuição geográfica e à necessidade de operação contínua, esses equipamentos estão sujeitos a falhas técnicas, degradação de componentes e interrupções de comunicação.

Quando não identificadas ou tratadas adequadamente, essas ocorrências podem comprometer a disponibilidade dos serviços e impactar a operação da rodovia.

Um dos principais desafios apresentados no contexto da Motiva é a dispersão das informações operacionais em diferentes sistemas, relatórios e planilhas.

Nesse cenário, um alarme técnico isolado nem sempre representa a real prioridade de atendimento, pois a gravidade de uma ocorrência também depende de fatores como:

- Função operacional do equipamento.
- Localização e características do trecho rodoviário.
- Volume e intensidade do tráfego.
- Impacto de uma eventual indisponibilidade.
- Existência de equipamentos redundantes.
- Histórico de falhas e intervenções.

Assim, torna-se necessário considerar não apenas a ocorrência técnica, mas também o contexto operacional em que o ativo está inserido.

## 2.3. Necessidade da solução

Diante desse cenário, torna-se necessário centralizar as informações dos ativos em uma estrutura capaz de acompanhar seu histórico operacional, identificar comportamentos anormais e avaliar suas condições ao longo do tempo.

O CMA propõe transformar dados técnicos e operacionais em informações úteis para a tomada de decisão, permitindo:

- Identificar equipamentos que necessitam de atenção.
- Compreender os riscos associados às ocorrências.
- Acompanhar alterações na condição operacional.
- Estabelecer critérios de criticidade e prioridade.
- Apoiar o planejamento das intervenções de manutenção.

Dessa forma, a proposta busca evoluir de um modelo de acompanhamento baseado apenas em alarmes e ocorrências isoladas para uma abordagem orientada à condição, à criticidade e ao risco operacional dos ativos.

---

# 03. Equipamentos contemplados

A proposta do CMA abrange cinco categorias de equipamentos de Sistemas Inteligentes de Transporte (ITS), considerando suas características operacionais e suas respectivas funções na infraestrutura rodoviária.

## 3.1. Categorias de equipamentos ITS

<table>
  <thead>
    <tr>
      <th align="left">Equipamento</th>
      <th align="center">Sigla</th>
      <th align="left">Função operacional</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Circuito Fechado de Televisão</td>
      <td align="center"><strong>CFTV</strong></td>
      <td>Monitoramento visual e acompanhamento das condições da rodovia.</td>
    </tr>
    <tr>
      <td>Painéis de Mensagens Variáveis</td>
      <td align="center"><strong>PMV</strong></td>
      <td>Exibição de informações e orientações aos usuários da rodovia.</td>
    </tr>
    <tr>
      <td>Sistemas de Análise de Tráfego</td>
      <td align="center"><strong>SAT</strong></td>
      <td>Coleta de dados sobre volume, velocidade e classificação de veículos.</td>
    </tr>
    <tr>
      <td>Sistemas de Controle Ambiental</td>
      <td align="center"><strong>SCA</strong></td>
      <td>Monitoramento de condições meteorológicas e ambientais.</td>
    </tr>
    <tr>
      <td>Terminais de emergência (Callboxes)</td>
      <td align="center"><strong>CALLBOX</strong></td>
      <td>Comunicação direta entre usuários e o Centro de Controle Operacional.</td>
    </tr>
  </tbody>
</table>

Cada categoria possui características técnicas próprias. Por esse motivo, a proposta considera uma estrutura comum de identificação, armazenamento e análise dos dados, com indicadores e critérios de diagnóstico adaptados às particularidades de cada equipamento.

## 3.2. Equipamento piloto

Para aprofundar o desenvolvimento e demonstrar a aplicação dos conceitos propostos, o **Painel de Mensagens Variáveis (PMV)** será adotado como equipamento piloto.

O PMV possui papel importante na comunicação com os usuários da rodovia, permitindo a exibição de informações relevantes sobre condições de tráfego, ocorrências, restrições e orientações operacionais.

O detalhamento desse equipamento permitirá desenvolver e validar a estrutura inicial de dados, indicadores de saúde, critérios de diagnóstico e mecanismos de priorização de manutenção.

A escolha do PMV como piloto não limita a arquitetura e os critérios gerais de monitoramento às demais categorias de equipamentos contempladas pelo CMA.

---

# 04. Documentação técnica

A documentação complementar apresenta o aprofundamento das três frentes de desenvolvimento da Sprint 01, mantendo a organização do conteúdo e permitindo a evolução independente de cada área do projeto.

<table>
  <thead>
    <tr>
      <th align="left">Documento</th>
      <th align="left">Conteúdo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="docs/contexto-problema.md"><strong>Contexto e problema</strong></a></td>
      <td>Pesquisa dos equipamentos, características operacionais, falhas, impactos e necessidades de manutenção.</td>
    </tr>
    <tr>
      <td><a href="docs/dados-indicadores.md"><strong>Dados e indicadores</strong></a></td>
      <td>Estrutura de dados, informações dos ativos, indicadores de condição e acompanhamento operacional.</td>
    </tr>
    <tr>
      <td><a href="docs/arquitetura-decisao.md"><strong>Arquitetura e inteligência de decisão</strong></a></td>
      <td>Arquitetura do CMA, regras de diagnóstico, classificação, priorização e funcionalidades do painel.</td>
    </tr>
    <tr>
      <td><a href="diagramas/README.md"><strong>Diagramas</strong></a></td>
      <td>Representações visuais da arquitetura e dos processos propostos.</td>
    </tr>
  </tbody>
</table>

---

<div align="center">

  <h2>MOTIVA CMA</h2>

  <p>
    <strong>Monitoramento inteligente. Manutenção orientada por dados.</strong>
  </p>

  <sub>
    FIAP · CHALLENGE MOTIVA 2026.2
  </sub>

</div>

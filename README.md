
<div align="center">

# 🛣️ MOTIVA CMA

### Centro Inteligente de Monitoramento de Ativos Rodoviários

**Sprint Challenge FIAP | Motiva | 2026**

*Transformando dados operacionais em decisões inteligentes para a manutenção rodoviária.*

<br>

![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-2ea44f?style=for-the-badge)
![FIAP](https://img.shields.io/badge/Projeto-FIAP-00599C?style=for-the-badge)
![Tema](https://img.shields.io/badge/Tema-Manuten%C3%A7%C3%A3o%20Preditiva-6C63FF?style=for-the-badge)

</div>

---

## 📑 Sobre esta documentação

Este repositório apresenta a proposta de desenvolvimento do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA), elaborada no contexto do Sprint Challenge FIAP em parceria com a Motiva.

---

## 💡 1. Apresentação

O Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA) é uma proposta de solução digital voltada ao acompanhamento das condições operacionais de equipamentos eletroeletrônicos presentes na infraestrutura rodoviária.

A iniciativa tem como propósito transformar informações técnicas, registros de ocorrências e históricos de manutenção em indicadores capazes de apoiar a identificação de anomalias, a avaliação da saúde dos ativos e a priorização de intervenções de manutenção.

A proposta contempla cinco categorias de equipamentos:

| Equipamento | Sigla |
|:---|:---:|
| Circuito Fechado de Televisão | CFTV |
| Painéis de Mensagens Variáveis | PMV |
| Sistemas de Análise de Tráfego | SAT |
| Sistemas de Controle Ambiental | SCA |
| Terminais de emergência (Callboxes) | CALLBOX |

<details>
<summary>🔎 Entenda o equipamento piloto</summary>

Para aprofundar o desenvolvimento e demonstrar a aplicação dos conceitos propostos, o PMV será adotado como equipamento piloto, sem limitar a arquitetura e os critérios gerais de monitoramento às demais categorias.

</details>

---

## 🚧 2. Contexto e problema

### 🌐 2.1 Contexto operacional

Os equipamentos de Sistemas Inteligentes de Transporte (ITS) desempenham um papel fundamental na operação das rodovias, contribuindo para o monitoramento do tráfego, a comunicação com os usuários e a segurança viária.

Entre esses equipamentos estão câmeras de monitoramento, painéis de mensagens variáveis, sensores de tráfego, estações meteorológicas e terminais de emergência. Distribuídos ao longo da malha rodoviária, esses ativos fornecem informações e serviços essenciais para o funcionamento da infraestrutura.

### ⚠️ 2.2 Problema identificado

Devido à sua distribuição geográfica e à necessidade de operação contínua, esses equipamentos estão sujeitos a falhas técnicas, degradação de componentes e interrupções de comunicação. Quando não identificadas ou tratadas adequadamente, essas ocorrências podem comprometer a disponibilidade dos serviços e impactar a operação da rodovia.

Um dos principais desafios identificados no contexto apresentado pela Motiva é a dispersão das informações operacionais em diferentes sistemas, relatórios e planilhas.

Nesse cenário, um alarme técnico isolado nem sempre representa a real prioridade de atendimento, pois a gravidade de uma ocorrência também depende da função do equipamento, de sua localização e do impacto que uma eventual falha pode causar.

### 🎯 2.3 Necessidade da solução

Diante desse cenário, torna-se necessário centralizar as informações dos ativos em uma estrutura capaz de acompanhar seu histórico operacional, identificar comportamentos anormais e avaliar suas condições ao longo do tempo.

O CMA propõe transformar dados técnicos e operacionais em informações úteis para a tomada de decisão, permitindo identificar quais equipamentos necessitam de atenção, compreender os riscos associados às ocorrências e apoiar o planejamento das intervenções de manutenção.

Dessa forma, a proposta busca evoluir de um modelo de acompanhamento baseado apenas em alarmes e ocorrências isoladas para uma abordagem orientada à condição, à criticidade e ao risco operacional dos ativos.

---

<div align="center">

**MOTIVA CMA**  
*Inteligência operacional a serviço da mobilidade.*

</div>

# Pesquisa e fundamentação

Documento destinado à apresentação das frentes de pesquisa, dos conhecimentos técnicos levantados e das decisões de aprofundamento que fundamentam o desenvolvimento do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA).

---

## 01. Equipamentos ITS e manutenção preditiva

A primeira frente de pesquisa concentra-se nos equipamentos de Sistemas Inteligentes de Transporte (ITS) presentes na infraestrutura rodoviária da Motiva e em sua importância para a continuidade operacional, a segurança viária e a prestação de serviços aos usuários.

O estudo considera cinco categorias de equipamentos:

| Equipamento | Sigla | Aspecto de monitoramento |
|:---|:---:|:---|
| Circuito Fechado de Televisão | CFTV | Funcionamento das câmeras, qualidade de imagem, movimentação e comunicação. |
| Painel de Mensagens Variáveis | PMV | Funcionamento do painel, qualidade de exibição e comunicação com o controlador. |
| Sistema de Análise de Tráfego | SAT | Coleta e consistência dos dados de volume, velocidade e classificação de veículos. |
| Sistema de Controle Ambiental | SCA | Funcionamento dos sensores e confiabilidade das medições meteorológicas. |
| Terminal de Emergência | Callbox | Disponibilidade do terminal e funcionamento da comunicação com o CCO. |

A pesquisa considera a necessidade de acompanhar continuamente as condições dos ativos, observando sinais de falha, degradação, indisponibilidade e interrupções de comunicação.

### Aprofundamento escolhido

Adotar o PMV como equipamento piloto para detalhar os critérios de monitoramento, identificação de anomalias, avaliação de saúde e recomendação de manutenção. A estrutura proposta deverá permitir a expansão para as demais categorias ITS.

---

## 02. Dados operacionais e indicadores de condição

A segunda frente de pesquisa aborda os dados necessários para acompanhar o comportamento dos equipamentos e transformar informações técnicas em indicadores que apoiem a tomada de decisão.

Entre os dados considerados estão:

- Identificação e categoria do equipamento.
- Localização e trecho rodoviário.
- Estado operacional e disponibilidade.
- Registros de comunicação e ocorrências.
- Histórico de falhas e intervenções.
- Registros temporais de funcionamento e desempenho.

A organização dessas informações deverá considerar processos de validação, tratamento de inconsistências e identificação de dados ausentes ou desatualizados.

### Indicadores considerados

| Indicador | Finalidade |
|:---|:---|
| Índice de saúde | Representar a condição geral do equipamento em uma escala de 0 a 100. |
| Disponibilidade | Acompanhar o tempo em que o ativo permanece operacional. |
| Frequência de falhas | Identificar a recorrência de ocorrências técnicas. |
| Tempo de indisponibilidade | Medir o período em que o equipamento permanece fora de operação. |
| Criticidade operacional | Considerar a importância do ativo e o impacto de uma possível falha. |
| Confiabilidade dos dados | Avaliar a qualidade e a atualidade das informações utilizadas no diagnóstico. |

### Aprofundamento escolhido

Estruturar um modelo de acompanhamento baseado em indicadores de condição, histórico operacional, localização e criticidade, permitindo identificar alterações no comportamento dos equipamentos e apoiar a priorização das intervenções.

---

## 03. Arquitetura computacional e inteligência de decisão

A terceira frente de pesquisa concentra-se na estrutura computacional necessária para integrar informações dos ativos, identificar comportamentos anormais e transformar os resultados da análise em recomendações de manutenção.

A arquitetura proposta está organizada em cinco camadas:

1. **Aquisição de dados:** recebimento de informações provenientes dos equipamentos e das fontes de monitoramento.
2. **Tratamento:** validação, limpeza, padronização e organização dos dados.
3. **Modelagem:** consolidação das informações e cálculo dos indicadores de condição.
4. **Diagnóstico:** identificação de anomalias, avaliação da saúde e classificação dos ativos.
5. **Decisão:** priorização de atendimentos e recomendação de ações de manutenção.

A análise computacional deverá permitir o processamento sistemático dos dados, enquanto mecanismos de regras e detecção de anomalias apoiarão a identificação de comportamentos fora dos padrões esperados.

A priorização das intervenções deverá considerar a condição técnica do equipamento, sua função operacional, localização, impacto de uma possível falha e criticidade para a segurança e continuidade dos serviços.

### Aprofundamento escolhido

Desenvolver uma estrutura de monitoramento capaz de consolidar informações, apresentar diagnósticos justificáveis e recomendar ações de manutenção considerando a condição e o risco operacional dos ativos.

---

## 04. Direcionamento da solução

As três frentes de pesquisa orientam o desenvolvimento do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA), estabelecendo a base técnica para a integração dos dados, o acompanhamento da condição dos equipamentos e o apoio à tomada de decisão.

A proposta busca evoluir de um acompanhamento baseado em ocorrências isoladas para uma abordagem orientada à condição, ao histórico e à criticidade dos ativos.

Para a demonstração acadêmica, serão utilizados dados simulados, devidamente identificados, sem pressupor acesso aos sistemas internos ou às bases operacionais reais da Motiva.

---

## 05. Referências e fontes consultadas

*Seção destinada ao registro das fontes efetivamente utilizadas na pesquisa e na fundamentação técnica da solução.*

---

<div align="center">

**MOTIVA CMA**

<sub>Centro Inteligente de Monitoramento de Ativos Rodoviários</sub>

</div>
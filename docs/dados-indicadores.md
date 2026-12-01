
# Dados e Indicadores

## 1. Objetivo da documentação

Este documento apresenta a estrutura de dados prevista para o Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA), detalhando as informações utilizadas no acompanhamento das condições operacionais dos equipamentos, na identificação de alterações de comportamento e na geração de indicadores de apoio à manutenção.

A organização dos dados busca estabelecer uma base comum de monitoramento para os cinco tipos de equipamentos contemplados na solução: CFTV, PMV, SAT, SCA e Callbox.

Embora cada equipamento possua características técnicas próprias, a proposta utiliza uma estrutura padronizada de informações, permitindo comparar condições operacionais, acompanhar históricos e aplicar critérios de diagnóstico e priorização.

## 2. Estrutura e organização dos dados

### 2.1. Estrutura comum dos ativos

Os cinco equipamentos compartilham uma estrutura comum de cadastro e monitoramento. As diferenças estão principalmente nas variáveis de qualidade técnica, que dependem do componente monitorado em cada tipo de ativo.

| Grupo de informações | Dados previstos | Aplicação no CMA |
|:---|:---|:---|
| Identificação | Código do ativo, tipo de equipamento e componente monitorado. | Permitir identificar e classificar cada equipamento. |
| Instalação | Data de instalação. | Apoiar o cálculo da idade do ativo. |
| Localização | Rodovia, quilômetro, sentido, trecho e coordenadas geográficas. | Relacionar o equipamento à sua posição na infraestrutura rodoviária. |
| Criticidade | Função de segurança, volume de tráfego, local de risco e redundância. | Representar a importância operacional do equipamento. |
| Monitoramento | Leituras diárias de disponibilidade, qualidade técnica, alarmes leves e graves e temperatura. | Acompanhar o comportamento operacional. |
| Histórico | Ocorrências, períodos de inatividade e manutenções preventivas e corretivas. | Preservar o histórico de eventos e intervenções. |
| Resultados do CMA | Índice de saúde, classe, criticidade, risco, tendência, ação recomendada, regra aplicada e motivo. | Registrar os resultados das análises e apoiar decisões. |
| Qualidade dos dados | Origem e qualidade de cada leitura. | Identificar a confiabilidade das informações utilizadas. |

Dados de fabricante e modelo poderão ser incorporados ao cadastro quando disponibilizados pela Motiva, sem exigir alterações na estrutura principal.

### 2.2. Dados específicos por equipamento

Cada tipo de equipamento possui um componente principal monitorado. As variáveis apresentadas a seguir representam uma proposta da equipe e dependem de confirmação quanto à disponibilidade e à existência dessas informações nos sistemas da Motiva.

| Equipamento | Componente monitorado | Dados e variáveis monitoradas |
|:---|:---|:---|
| CFTV | Câmera PTZ | Status, qualidade da imagem, comandos de movimentação atendidos e imagem chegando ao centro de controle. |
| PMV | Painel de LED e controlador | Status, parte do painel funcionando, mensagem exibida igual à enviada, temperatura, alarmes e comunicação com o controlador. |
| SAT | Sensores e radares de tráfego | Leituras válidas, consistência dos dados e falhas de coleta. |
| SCA | Sensores da estação meteorológica | Leituras dentro de uma faixa plausível, sensor travado em valor fixo e envio das medições. |
| Callbox | Terminal de emergência e módulo de comunicação | Terminal operante, teste de chamada, disponibilidade e comunicação. |

A padronização permite que os equipamentos sejam acompanhados por uma estrutura comum, enquanto as variáveis específicas preservam as particularidades técnicas de cada componente.

## 3. Equipamento piloto: Painel de Mensagens Variáveis (PMV)

O PMV foi definido como equipamento piloto para o aprofundamento dos cenários de monitoramento, dos indicadores, das regras de diagnóstico e da demonstração da solução.

O modelo desenvolvido para esse equipamento serve como referência para a aplicação da metodologia aos demais tipos de ativos.

### 3.1. Componente monitorado

O componente principal considerado é o painel de LED e seu respectivo controlador.

### 3.2. Condições operacionais acompanhadas

As principais situações consideradas na proposta são:

| Condição observada | Informação utilizada | Possível interpretação |
|:---|:---|:---|
| Módulos de LED apagados | Parte do painel funcionando. | Perda parcial de capacidade de exibição. |
| Mensagem diferente da enviada | Comparação entre mensagem enviada e exibida. | Inconsistência na apresentação da informação. |
| Controlador sem resposta | Status e comunicação com o controlador. | Possível falha de controle. |
| Perda de comunicação | Disponibilidade de comunicação. | Interrupção do envio ou recebimento de informações. |
| Temperatura elevada | Temperatura registrada. | Possível condição anormal de funcionamento. |

A indisponibilidade de um PMV pode comprometer a comunicação de informações importantes aos condutores, como avisos de neblina, acidentes e obras.

### 3.3. Aplicação nos dados simulados

Na base de demonstração, 12 dos 23 equipamentos simulados são PMV.

Os exemplos utilizados para demonstrar o comportamento dos indicadores são:

- **PMV-003:** condição normal.
- **PMV-004:** condição de atenção.
- **PMV-006:** condição crítica.

Esses equipamentos permitem demonstrar diferentes condições operacionais dentro da metodologia proposta, sem representar ativos reais da concessionária.

## 4. Indicadores de acompanhamento

Os indicadores transformam as informações coletadas em resultados que permitem acompanhar a condição operacional, identificar alterações de comportamento e apoiar a priorização de manutenção.

### 4.1. Índice de saúde do ativo

O Índice de Saúde representa a condição operacional do equipamento por meio de uma nota de 0 a 100.

Sua composição utiliza uma média geométrica ponderada de cinco dimensões:

| Dimensão | Peso | Finalidade |
|:---|---:|:---|
| Disponibilidade | 30% | Representar a continuidade operacional do equipamento. |
| Qualidade técnica | 25% | Avaliar o desempenho do componente monitorado. |
| Alarmes | 20% | Considerar a ocorrência de alertas leves e graves. |
| Manutenção | 15% | Considerar o histórico de intervenções. |
| Idade | 10% | Considerar o tempo de utilização do ativo. |
| **Total** | **100%** | |

A média geométrica ponderada permite combinar diferentes dimensões da condição operacional, mantendo a contribuição de cada uma de acordo com seu peso.

O resultado é utilizado para classificar a condição do equipamento e alimentar as demais análises do CMA.

### 4.2. Tendência de degradação

A tendência acompanha a evolução do Índice de Saúde ao longo do tempo.

A metodologia proposta utiliza regressão linear sobre os resultados dos últimos 30 dias, produzindo:

- Inclinação da tendência, indicando a direção e a velocidade de alteração do índice.
- Coeficiente de determinação (R²), utilizado para avaliar o ajuste da regressão aos dados observados.
- Estimativa de dias até o equipamento atingir a condição crítica, considerando a continuidade da tendência calculada.

Essa análise permite diferenciar um equipamento com condição estável de outro que apresenta redução progressiva do índice.

### 4.3. Criticidade operacional

A criticidade representa a importância do equipamento para a operação rodoviária. Sua pontuação varia de 1 a 5 e considera quatro dimensões:

| Dimensão | Peso |
|:---|---:|
| Função de segurança | 35% |
| Volume de tráfego | 25% |
| Local de risco | 25% |
| Redundância | 15% |
| **Total** | **100%** |

Dessa forma, equipamentos com maior participação em atividades relacionadas à segurança ou instalados em locais de maior risco podem receber maior criticidade.

### 4.4. Risco operacional

O risco operacional combina a condição do equipamento com sua criticidade.

A fórmula proposta é:

`Risco = (100 - Índice de Saúde) × Criticidade`

O resultado permite diferenciar equipamentos que apresentam condições semelhantes, mas possuem impactos operacionais distintos em caso de falha.

Um equipamento com índice de saúde reduzido e criticidade elevada tende a representar uma prioridade maior de avaliação.

### 4.5. Confiança dos dados

A confiança dos dados busca representar a qualidade e a confiabilidade das informações utilizadas nas análises.

Na proposta atual, são considerados o registro da origem e da qualidade de cada leitura. A inclusão dessas informações no cadastro está prevista para a Sprint 02.

A fórmula de cálculo ainda será definida pela equipe, portanto, não existe uma pontuação consolidada de confiança nesta etapa.

### 4.6. Disponibilidade de comunicação

Esse indicador acompanha a continuidade do envio de informações pelo equipamento.

A metodologia utiliza a média da disponibilidade diária dos últimos 30 dias. Dias sem leitura são considerados como zero.

Quando o equipamento permanece dois dias consecutivos sem leitura, ele passa a ser tratado como inativo, mesmo que não exista um alarme registrado.

Esse critério permite identificar situações de falha silenciosa, nas quais a ausência de informações também representa uma condição que exige atenção.

## 5. Histórico e qualidade das informações

A confiabilidade dos resultados depende da consistência das informações utilizadas no processamento.

Por isso, a proposta estabelece critérios para organização, validação e preservação do histórico.

### 5.1. Frequência e janela de análise

- Cada equipamento possui uma leitura por dia na base de demonstração.
- A janela de análise considerada para os indicadores é de 30 dias.
- As leituras alimentam o cálculo do índice de saúde e da tendência de degradação.
- Após uma manutenção, a série utilizada na avaliação da condição passa a considerar as novas leituras, preservando o histórico anterior.

### 5.2. Tratamento de dados ausentes

A ausência de leitura não deve ser interpretada como uma condição normal de funcionamento.

Para a metodologia proposta:

- O dia sem leitura conta como zero no cálculo da disponibilidade.
- Dois dias consecutivos sem leitura caracterizam a condição de equipamento inativo.
- A ausência de comunicação pode representar uma falha silenciosa, mesmo sem registro de alarme.

### 5.3. Validação das informações

Antes da utilização nos cálculos, os registros devem passar por verificações de consistência.

| Verificação | Objetivo |
|:---|:---|
| Formato dos registros | Identificar informações em formatos incompatíveis. |
| Faixas de valores | Verificar valores fora dos limites esperados. |
| Registros duplicados | Evitar que a mesma leitura seja considerada mais de uma vez. |
| Campos ausentes | Identificar informações necessárias que não foram preenchidas. |

Registros inválidos devem retornar para correção, evitando que informações inconsistentes comprometam os indicadores.

### 5.4. Preservação do histórico

Os dados originais não devem ser sobrescritos.

A tabela de resultados do CMA mantém o registro das decisões produzidas, incluindo a regra aplicada e o motivo que levou à classificação ou recomendação.

Essa abordagem permite consultar decisões anteriores e acompanhar a evolução da condição operacional dos equipamentos.

## 6. Base de demonstração e dados simulados


A equipe adotou o uso de dados simulados, seguindo as possibilidades estabelecidas nas orientações do desafio. Essa escolha permite construir cenários controlados de funcionamento dos equipamentos, representar diferentes condições operacionais e demonstrar a aplicação dos indicadores, das regras de diagnóstico e dos critérios de priorização de manutenção. A base foi desenvolvida de forma coerente com as características dos ativos monitorados, sem representar registros reais da Motiva.

A simulação considera:

| Característica | Quantidade ou descrição |
|:---|:---|
| Rodovia | SIM-101, fictícia, do km 0 ao km 120. |
| Total de equipamentos | 23 ativos. |
| PMV | 12 equipamentos. |
| CFTV | 4 equipamentos. |
| Callbox | 3 equipamentos. |
| SAT | 2 equipamentos. |
| SCA | 2 equipamentos. |
| Período | 90 dias, de 01/09 a 29/11/2026. |
| Total de leituras | 2.065 registros. |

Foram definidos diferentes perfis de comportamento para testar o método:

- Normal.
- Degradação lenta.
- Condição crítica.
- Falha súbita.
- Falha silenciosa.

A diversidade de cenários permite observar como os indicadores se comportam diante de diferentes condições operacionais.

Todos os números e resultados apresentados nesta base são simulados. Eles servem exclusivamente para demonstrar a proposta do CMA e não representam o desempenho de equipamentos reais da Motiva.

## 7. Considerações metodológicas

Os pesos, as curvas de pontuação e os limites utilizados nos indicadores representam hipóteses metodológicas desenvolvidas pela equipe para demonstrar o funcionamento da solução.

Esses parâmetros deverão ser avaliados e calibrados quando houver disponibilidade de dados reais e informações técnicas dos equipamentos.

A estrutura proposta busca manter uma base de monitoramento padronizada, permitindo que os resultados sejam utilizados nas etapas de diagnóstico, classificação e priorização de manutenção.

Dessa forma, os dados deixam de ser considerados apenas registros isolados de funcionamento e passam a contribuir para uma visão integrada da condição operacional dos ativos rodoviários.

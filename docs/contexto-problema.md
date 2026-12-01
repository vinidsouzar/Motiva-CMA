# Contexto e Problema

O contexto operacional e o problema geral estão no [README principal](../README.md). Este documento aprofunda a **Frente 1** com as opções A e C.

## 1. Opção A — Equipamentos rodoviários

Pesquisamos os **cinco** equipamentos do enunciado (o mínimo pedido é três). As funções seguem a apresentação de kickoff da Motiva (agosto de 2026), e o componente principal que o CMA acompanha em cada um foi definido pela equipe.

O kickoff apresenta também os sistemas de arrecadação (pedágio e free flow) e a pesagem em movimento (HS WIM). Eles ficam fora desta proposta, que se concentra nos cinco sistemas de monitoramento e informação (ITS) pedidos no desafio.

A função, as falhas e os impactos abaixo são análise da equipe a partir do que cada equipamento faz, e serão confrontados com a operação real da Motiva.

| Equipamento | Função | Componente que o CMA acompanha |
|---|---|---|
| **CFTV** (câmeras de monitoramento) | Permite ao centro de controle ver a via e detectar ocorrências | Câmera PTZ |
| **PMV** (painel de mensagens variáveis) | Mostra aos condutores avisos de neblina, acidente, obra e desvio | Painel de LED e seu controlador |
| **SAT** (sistema de análise de tráfego) | Coleta dados de tráfego, como contagem e velocidade | Sensores e radares de tráfego |
| **SCA** (estação meteorológica) | Mede condições do tempo na via | Sensores da estação |
| **Callbox** (comunicação de emergência) | Permite ao usuário pedir socorro | Terminal de emergência e módulo de comunicação |

### 1.1 Como cada um contribui para segurança e continuidade

| Equipamento | Contribuição |
|---|---|
| CFTV | Detecção rápida de incidentes e acompanhamento da via; apoia o despacho de socorro |
| PMV | Alerta o condutor antes do problema, o que reduz o risco de acidente |
| SAT | Dá base para entender o fluxo e tomar decisões operacionais |
| SCA | Alimenta alertas sobre condições do tempo (como chuva e neblina) |
| Callbox | Último recurso de comunicação, importante onde o celular não funciona |

### 1.2 Falhas possíveis, como identificá-las e impactos

| Equipamento | Falhas possíveis | Informações que permitem identificar | Impacto de uma indisponibilidade |
|---|---|---|---|
| CFTV (PTZ) | Câmera fora do ar; imagem degradada; movimentação travada; perda de comunicação | Status; qualidade da imagem; comandos de movimento atendidos; imagem chegando | Centro de controle sem visão da via; atraso na detecção de ocorrências |
| PMV | Módulos de LED apagados; mensagem ilegível ou diferente da enviada; controlador sem resposta; perda de comunicação | Status; parte do painel funcionando; mensagem exibida; temperatura; alarmes | Condutores sem aviso de neblina, acidente ou obra |
| SAT | Sensor sem coleta; contagens inconsistentes ou travadas | Leituras válidas; consistência dos dados; falhas de coleta | Informação de tráfego errada ou ausente, com decisões mal fundamentadas |
| SCA | Sensor fora de faixa ou "travado" em um valor; falta de envio | Leituras plausíveis; variação ao longo do tempo; envio das medições | Sem dados do tempo para alertar sobre condições adversas |
| Callbox | Terminal sem comunicação ou sem energia; módulo de comunicação com falha | Teste de chamada; disponibilidade; comunicação | Usuário em emergência sem como pedir ajuda |

**Falha silenciosa.** Um tipo de problema merece atenção especial: o equipamento que **para de reportar** e ninguém percebe. Como não gera alarme, pode ficar dias sem ser notado. O CMA trata isso como caso próprio ([Dados e Indicadores, seção 7](dados-indicadores.md)).

## 2. Manutenção corretiva, preventiva e preditiva

| Tipo | Como funciona | Vantagem | Limite |
|---|---|---|---|
| **Corretiva** | Conserta depois que quebra | Não gasta com o que ainda funciona | A falha chega sem aviso; o equipamento fica indisponível até o reparo |
| **Preventiva** | Intervém em intervalos fixos, por calendário | Reduz falhas previsíveis | Pode visitar equipamento saudável e perder um que se degrada antes do prazo |
| **Preditiva** | Acompanha a condição e intervém quando os dados indicam degradação | Atende quem precisa, quando precisa; usa melhor a equipe | Exige dados de qualidade e um critério claro de decisão |

**Benefícios de acompanhar continuamente os ativos:** perceber a degradação antes da falha, priorizar pelo risco e não pelo volume de alarmes, usar a equipe onde ela é mais necessária e guardar histórico para decidir melhor no futuro.

**Onde o CMA se encaixa.** O CMA apoia a manutenção **preditiva**: mede a condição, projeta a tendência e recomenda a ação. Ele não substitui a preventiva nem a corretiva, e sim indica qual delas faz sentido em cada caso.

## 3. Opção C — Três cenários operacionais

Três PMVs da rodovia fictícia SIM-101, no dia 90 de um período simulado (29/11/2026). Os dados foram gerados pela equipe, coerentes com o funcionamento do equipamento, para exemplificar indicadores e regras.

| | **Normal** (PMV-003) | **Atenção** (PMV-004) | **Crítico** (PMV-006) |
|---|---|---|---|
| Disponibilidade média (30 dias) | 99,7% | 99,0% | 90,1% |
| Alarmes por dia (leve = 1, grave = 3) | 0,27 | 1,73 | 3,33 |
| Qualidade técnica média | 96,8% | 91,1% | 77,6% |
| Dias desde a última manutenção | 51 | 163 | 191 |
| Idade | 6,5 anos | 14,5 anos | 18,5 anos |
| **Índice de saúde (0–100)** | **94,9** | **65,1** | **30,7** |
| Classe | Normal | Atenção | Crítica |
| Tendência do índice | estável | cai ~0,8 ponto por dia | cai ~1,5 ponto por dia |
| Dias até ficar crítico | — | cerca de 31 | já está crítico |
| Criticidade | 3,85 (alta) | 3,85 (alta) | 3,85 (alta) |
| **Ação recomendada** | **Monitorar** | **Programar manutenção** | **Priorizar atendimento** |
| Regra e motivo | R9: normal e estável | R5: em atenção e criticidade alta | R3: condição crítica e criticidade média/alta |

![Três cenários](../diagramas/grafico_cenarios.png)

**Riscos de cada cenário:**
- **PMV-003:** baixo risco de falha no curto prazo; o cuidado é manter a rotina de acompanhamento.
- **PMV-004:** parece funcionar bem (disponibilidade de 99%), mas a manutenção está atrasada, com mais de 1,8 vez o intervalo. É o caso do equipamento "aparentemente estável" do enunciado. Se nada for feito, deve cruzar o limite crítico em cerca de um mês.
- **PMV-006:** disponibilidade e qualidade já comprometidas, com muitos alarmes, equipamento antigo e manutenção muito atrasada. Em um painel de criticidade alta, a falha significa condutores sem aviso na via.

## 4. Opção B (pesquisa de soluções existentes): não escolhida nesta entrega

O enunciado exige ao menos uma opção por frente. Escolhemos **A e C**. A opção B pede a comparação de três soluções de mercado com funcionalidades, indicadores, vantagens e limitações, e isso exige fontes oficiais verificadas. Preferimos não citar o que não conferimos. **A pesquisa de soluções (por exemplo, sistemas de gestão de ativos e de monitoramento) fica registrada como tarefa da equipe, caso haja tempo antes da entrega.**

## 5. Contexto regulatório e legal

- **Regulação federal.** A Resolução ANTT nº 6.000/2022 (RCR 2) trata, nos artigos 179 a 186, dos sistemas de monitoramento de tráfego, PMV, sensoriamento meteorológico e CFTV. Os requisitos exatos dependem do contrato de concessão e do Programa de Exploração da Rodovia (PER). Detalhes em [Pesquisa e fundamentação](pesquisa-fundamentacao.md).
- **Imagens de CFTV são dado pessoal.** A Lei Geral de Proteção de Dados (Lei 13.709/2018) se aplica. O CMA não armazena nem exibe imagens, apenas métricas de qualidade.

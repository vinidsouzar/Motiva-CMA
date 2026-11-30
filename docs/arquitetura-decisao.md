# Arquitetura e Inteligência de Decisão

> Etiquetas: **[DECISÃO]** decidido pela equipe · **[PROPOSTA]** ideia a validar · **[HIPÓTESE]** valor assumido, a calibrar na Sprint 02 · **[SIMULADO]** dado gerado pela equipe, não real · **[A VERIFICAR]** depende de fonte ainda não conferida.

Nesta frente a equipe fez **as três opções**: A (regras de diagnóstico e priorização), B (tendência por regressão linear) e C (arquitetura da solução).

## 1. Opção C — Arquitetura do CMA

![Arquitetura do CMA](../diagramas/arquitetura.png)

O CMA tem seis camadas. Cada uma recebe o resultado da anterior:

| Camada | O que faz | Entra | Sai |
|---|---|---|---|
| 1. Fontes de dados | Origem das informações | Telemetria dos equipamentos (PMV, CFTV, SAT, SCA, Callbox), sistemas da operação (cadastro, ocorrências, ordens de serviço) e dados externos | Registros brutos |
| 2. Aquisição e validação | Recebe os dados e confere formato, faixas de valor, duplicados e ausentes | Registros brutos | Registros válidos, e erros sinalizados para correção |
| 3. Organização dos dados | Guarda cadastro, leituras, ocorrências e manutenções, mais os parâmetros configuráveis (pesos, curvas e limites) | Registros válidos | Histórico consultável, sem sobrescrever nada (trilha de auditoria) |
| 4. Processamento e diagnóstico | Calcula os indicadores, o índice de saúde, a tendência e detecta equipamento que parou de reportar | Histórico | Índice, classe e tendência de cada equipamento |
| 5. Decisão | Combina condição, tendência e criticidade em uma regra, explica a decisão e monta o plano de trabalho | Resultados do diagnóstico e criticidade | Ação recomendada com justificativa e plano da semana |
| 6. Apresentação e ação | Painel, plano da semana com ordens de serviço e relatórios | Decisões | Informação para o gestor e a equipe de campo |

Há ainda dois blocos laterais:
- **Aprendizagem com feedback:** o resultado de cada visita (confirmou o problema ou foi alarme falso) retorna ao CMA. O sistema pode sugerir ajustes nas regras, mas **só uma pessoa os aprova**.
- **Evolução com IA (Sprints futuras):** detecção de comportamento fora do padrão e um assistente de consulta que resume e explica, sem decidir.

**Como os dados entram [PROPOSTA].** Na Sprint 02, por arquivos CSV (carga e validação). Em uma versão futura, por integração direta com os sistemas da Motiva, em formato a descobrir com a empresa. **[A VERIFICAR]** Quais dados externos (como clima e tráfego) a Motiva disponibiliza.

## 2. Como o CMA combina condição, risco e criticidade

O CMA parte de três informações sobre cada equipamento:

| Informação | Pergunta que responde | Como é calculada |
|---|---|---|
| **Condição** | Em que estado ele está? | Índice de saúde (0–100), da Frente 2 |
| **Criticidade** | O quanto importa se ele falhar? | Média ponderada de quatro aspectos (seção 3.1) |
| **Tendência** | Para onde ele está indo? | Regressão linear (seção 4) |

O **risco** combina condição e consequência:

```
risco = (100 − índice de saúde) × criticidade
```

Um equipamento ruim, mas de pouca importância, pode ter risco menor que outro apenas "em atenção" em um ponto crítico. A **recomendação** vem das regras da seção 3, que usam as três informações juntas.

## 3. Opção A — Regras de diagnóstico e priorização

### 3.1 Criticidade (1 a 5)

| Aspecto | Peso | Origem do dado |
|---|---|---|
| Função de segurança | 35% | Tipo do equipamento |
| Tráfego do trecho | 25% | Cadastro |
| Local de risco | 25% | Cadastro (por exemplo, serra, ponte, neblina) |
| Redundância | 15% | Cadastro (existe outro equipamento que cobre?) |

Níveis: **ALTA** ≥ 3,8 · **MÉDIA** ≥ 3,0 · **BAIXA** abaixo disso. **[HIPÓTESE]** pesos e limites a calibrar. O método de aspectos ponderados segue a ideia de criticidade por consequência de material técnico da Austroads **[A VERIFICAR — LINK]**.

### 3.2 Regras, em ordem de prioridade

**A primeira regra verdadeira vence.** Cada resultado mostra a regra e o motivo, e isso garante a rastreabilidade.

| Regra | Condição | Ação |
|---|---|---|
| R0 | Manutenção recente e poucas leituras novas | Monitorar (em observação) |
| R1 | Inativo e criticidade alta | **Priorizar atendimento** |
| R2 | Dias seguidos inoperante ≥ 80% do limite contratual | **Priorizar atendimento** |
| R3 | Condição crítica e criticidade média ou alta | **Priorizar atendimento** |
| R4 | Condição crítica e criticidade baixa | **Programar manutenção** |
| R5 | Atenção e criticidade alta | **Programar manutenção** |
| R6 | Atenção e deve ficar crítico em até 30 dias | **Programar manutenção** |
| R7 | Atenção | **Inspecionar** |
| R8 | Normal, mas com queda acentuada e confiável do índice | **Inspecionar** |
| R9 | Demais casos | **Monitorar** |

As quatro ações do enunciado (monitorar, inspecionar, programar manutenção e priorizar atendimento) estão todas cobertas.

![Matriz de decisão](../diagramas/matriz_decisao.png)

**[HIPÓTESE]** O limite de inoperância usado na R2 é **ilustrativo** (5 dias) e configurável. O valor real depende do contrato. A queda acentuada da R8 é de −0,5 ponto por dia, com R² ≥ 0,5. Esses números são da equipe.

### 3.3 Exemplos de aplicação

**[SIMULADO]** Dia 90 da simulação:

| Equipamento | Índice | Criticidade | Ação | Regra | Por quê |
|---|---|---|---|---|---|
| PMV-003 | 94,9 (normal) | Alta | Monitorar | R9 | Normal e estável |
| PMV-004 | 65,1 (atenção) | Alta | Programar manutenção | R5 | Em atenção e criticidade alta |
| PMV-006 | 30,7 (crítica) | Alta | Priorizar atendimento | R3 | Condição crítica e criticidade média/alta |
| CALLBOX-002 | 21,2 (crítica) | Alta | Priorizar atendimento | R1 | Inativo e criticidade alta |
| PMV-012 | 39,0 (crítica) | Média | Priorizar atendimento | R2 | Parou de reportar; perto do limite de inoperância |

**Caso do equipamento que "some" (PMV-012).** Deixou de enviar leituras. Pela média comum o índice ainda pareceria 68,8 (quase normal). O CMA o considera **inativo** após 2 dias sem leitura, aplica o limite de 39 no índice e dispara a R2.

## 4. Opção B — Análise de tendência por regressão linear simples

**Em palavras simples.** A regressão linear ajusta uma **reta** que passa o mais perto possível dos pontos de uma série. A inclinação da reta diz se o índice está subindo, estável ou caindo, e quão depressa.

**Variáveis**

| Variável | Papel |
|---|---|
| x = dia | Variável independente (tempo) |
| y = índice de saúde | Variável dependente (o que queremos acompanhar) |
| Janela | Últimos 30 dias |
| Inclinação (b) | Pontos de índice perdidos por dia |
| R² | Quanto a reta explica os dados (0 a 1) |

**Reta:** `y = a + b · x`. **Dias até ficar crítico:** `(índice atual − 40) ÷ |b|`, calculado quando b é negativo.

**Exemplo com dados simulados (PMV-004).** Inclinação −0,80 por dia, R² ≈ 1,00, índice atual 65,1: `(65,1 − 40) ÷ 0,80 ≈ 31 dias`. O resultado é o **custo de esperar**: "se adiar a manutenção, o equipamento deve ficar crítico em cerca de um mês".

**Como ajuda a identificar degradação.** Um equipamento pode parecer normal hoje e já estar caindo. A tendência o revela cedo (regra R8) e permite programar a manutenção antes da falha.

**Cuidados**
- A tendência só é usada quando o **R² é de pelo menos 0,5**; se a reta explica pouco, ela não é confiável.
- Com menos de 7 pontos (por exemplo, logo depois de uma manutenção), a tendência é considerada insuficiente.
- A regressão descreve degradação **gradual**. **Falha súbita não é prevista**: o CMA não promete antecipá-la, apenas reduzir o tempo de reparo.
- Extrapolar para muito longe é arriscado; por isso o resultado é tratado como estimativa.

## 5. Painel operacional

**[PROPOSTA]** O painel atende as três visualizações pedidas e acrescenta dois elementos de decisão.

| Visualização | O que mostra | Para que serve ao gestor |
|---|---|---|
| **Tendência** | Evolução do índice de saúde de equipamentos selecionados, com as linhas dos limites 70 e 40 | Ver quem está caindo e quando cruza o limite |
| **Comparação dos índices** | Barras com o índice de saúde de todos os equipamentos, com os limites 70 e 40 e a ação recomendada | Comparar os equipamentos e decidir onde agir primeiro |
| **Localização dos ativos** | Mapa com a posição de cada equipamento, cor e rótulo por classe e forma por tipo | Ver a distribuição dos problemas na rodovia |
| Fila de prioridades | Ação e regra que decidiu para cada equipamento | Explicar o porquê de cada decisão |
| Indicadores gerais | Total de ativos, quantos normais, em atenção e críticos, e índice médio | Visão rápida da saúde da rede |

![Painel operacional](../diagramas/painel_prototipo.png)

*Esboço do painel com dados simulados. Não é o produto final.*

**Comparação dos índices de saúde (dados simulados):**

![Comparação dos índices](../diagramas/grafico_comparacao.png)

**Sobre o mapa.** O esboço mostra um **mapa linear por quilômetro** porque os dados simulados não têm coordenadas. A versão final deve usar **latitude e longitude** do cadastro para o mapa georreferenciado **[PROPOSTA]**. A informação nunca depende só da cor: cada status tem rótulo e forma ou textura.

![Mapa linear](../diagramas/mapa_linear_km.png)

## 6. Do ranking ao plano de trabalho

**[PROPOSTA]** Uma lista de equipamentos ordenada por risco ainda não é uma decisão: a equipe de campo faz poucas viagens por semana. Por isso o CMA deve, na Sprint 02, transformar a fila de prioridades em um plano de trabalho: o item mais importante define o destino e os equipamentos próximos (por exemplo, num raio de 10 km) aproveitam a mesma viagem. O que não couber fica adiado de forma explícita, com o **custo de esperar** ao lado (calculado pela tendência da seção 4), e o sistema avisa quando falta capacidade de equipe.

**[HIPÓTESE]** O raio de agrupamento e o número de viagens por semana dependem da logística real e serão calibrados.

## 7. Papel da análise computacional e da inteligência artificial

**Princípio:** não usar IA apenas para parecer inovador. Cada técnica entra onde resolve um problema que uma regra simples não resolve.

| Necessidade | Solução | É IA? | Justificativa |
|---|---|---|---|
| Índice de saúde, classificação e regras | Média geométrica e regras R0–R9 | Não | Simples, explicável e auditável |
| Tendência | Regressão linear | Estatística | Basta para degradação gradual |
| Equipamento que para de reportar | Contagem de dias sem leitura | Não | Determinístico |
| Plano da semana | Agrupamento por trecho e capacidade | Não | Simples e explicável |
| Calibrar regras com o resultado das visitas | Precisão por regra e validação em dados novos | Estatística supervisionada | Aprende com o feedback, com **aprovação humana** |
| Comportamento fora do padrão | Detecção de anomalias (z-score, depois Isolation Forest) | **Sprint futura** | Onde regras fixas não enxergam |
| Qualidade da imagem do CFTV | Análise de imagem | **Sprint futura** | **[HIPÓTESE]** viável, a testar |
| Resumir e explicar ocorrências | Assistente de linguagem com limites | **Sprint futura** | Resume e explica; **não decide** |
| Prever falhas por aprendizado de máquina | — | **Não agora** | Exige histórico real de falhas rotulado; não temos dados reais |

**[HIPÓTESE] Como isso ajuda as pessoas, a validar com usuários:** a reunião passa a partir de um plano com prioridades e motivos, não de uma lista; a explicação das regras ensina a pensar em risco como condição e consequência; o registro do resultado de cada visita vira memória da operação.

## 8. Limites desta proposta

- Todos os números vêm de **dados simulados** e mostram o comportamento do método, não a eficácia em campo.
- Pesos, curvas, limites, vida útil e capacidade de campo são **hipóteses** a calibrar.
- Falhas súbitas não são previstas.
- A integração com os sistemas reais da Motiva e a existência de dados reais ainda precisam ser esclarecidas com a empresa.
---

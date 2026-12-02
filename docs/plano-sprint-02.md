# Plano da Sprint 02

> O enunciado pede funcionalidades, sequência de implementação e tecnologias. As tecnologias abaixo são a escolha inicial da equipe e podem mudar conforme o enunciado da Sprint 02 e o ritmo do grupo. A equipe espera que a próxima Sprint envolva implementação de software, banco de dados, modelagem de sistemas e machine learning; o plano foi pensado para isso.

## Funcionalidades, em ordem de implementação

A ordem segue as cinco camadas da arquitetura (aquisição, tratamento, modelagem, diagnóstico e decisão), seguidas do painel e do aprendizado.

| Ordem | Funcionalidade | O que entrega | Tecnologia proposta |
|---|---|---|---|
| 1 | **Validar as hipóteses** | Pesos, curvas, limites, vida útil e raio de agrupamento revisados pela equipe (e, se possível, com a Motiva) | Reunião e documento |
| 2 | **Carga e validação dos dados** | Dados dos cinco equipamentos em um banco, com conferência de formato, faixas, duplicados e ausentes, e o registro da origem e da qualidade de cada dado | Python e SQLite |
| 3 | **Núcleo de cálculo** | Indicadores, índice de saúde, classe, criticidade e tendência, com testes automatizados | Python |
| 4 | **Regras de decisão** | Regras R0–R9 com justificativa e trilha de auditoria | Python |
| 5 | **Planejador e custo de esperar** | Plano da semana, alerta de capacidade e ordens de serviço com histórico e contexto | Python |
| 6 | **Painel operacional** | As três visões pedidas no desafio (tendência com alertas, índice de saúde comparativo e mapa), mais fila de prioridades e plano da semana | Python com biblioteca de gráficos, ou aplicação web |
| 7 | **Mapa georreferenciado** | Posição real dos equipamentos, com latitude e longitude | Biblioteca de mapas |
| 8 | **Registro do resultado da visita** | Tela em que o técnico informa se o problema se confirmou; alimenta o aprendizado | A definir |
| 9 | **Ciclo de aprendizagem** | Precisão por regra e ajustes sugeridos, sempre com aprovação humana | Python e estatística |
| 10 | **Detecção de comportamento fora do padrão** | Primeira versão com regras estatísticas (z-score), depois um modelo de anomalias | Python e scikit-learn |

## Estrutura comum e ampliações do cadastro

Antes de implementar, o cadastro recebe os campos decididos: componente monitorado, trecho, latitude e longitude, e os dados de criticidade (tráfego, local de risco e redundância) e de idade (data de instalação). As leituras passam a registrar também a origem do dado.

## O que fica para depois da Sprint 02

- Análise da qualidade de imagem das câmeras e assistente de consulta (sem decidir pelo usuário).
- Machine learning de previsão de falha, **somente** se a Motiva fornecer histórico real de falhas rotulado.
- Integração direta com os sistemas da Motiva, caso a empresa disponibilize o formato.

## Riscos e como tratá-los

| Risco | Tratamento |
|---|---|
| Não haver dados reais | Seguir com dados simulados, sempre declarados como tal |
| Hipóteses erradas (pesos, curvas, limites) | Deixar tudo configurável e calibrar com a equipe e a Motiva |
| Escopo grande para o tempo | Seguir a ordem acima e cortar do fim, não do começo |
| Imagens de CFTV (LGPD) | Não guardar nem exibir imagens; só métricas de qualidade |

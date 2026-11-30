# Pesquisa e fundamentação técnica

Este documento reúne as referências regulatórias, institucionais e técnicas que orientam o desenvolvimento do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA).

A pesquisa está organizada em três frentes: requisitos dos equipamentos de Sistemas Inteligentes de Transporte (ITS), monitoramento da condição e qualidade dos dados, e arquitetura computacional para diagnóstico e apoio à manutenção.

O objetivo é estabelecer uma base técnica para as decisões do projeto, considerando as características dos equipamentos, o contexto das concessões rodoviárias brasileiras e as diretrizes aplicáveis ao monitoramento de ativos.

---

## 01. Referencial regulatório e equipamentos ITS

A primeira frente da pesquisa concentra-se nos requisitos relacionados aos sistemas de monitoramento e operação rodoviária.

Como referência regulatória, é considerada a **Resolução ANTT nº 6.000/2022**, que institui o segundo regulamento das concessões rodoviárias (RCR 2) e apresenta disposições sobre bens, obras, serviços e sistemas de controle e monitoramento de tráfego.

Na Seção III, especialmente nos artigos 179 a 186, são estabelecidas disposições relacionadas ao monitoramento do tráfego, sensoriamento veicular, painéis de mensagens variáveis, sensoriamento meteorológico e circuito fechado de televisão.

A aplicação dessas disposições deverá respeitar o contrato de concessão e o Programa de Exploração da Rodovia (PER) correspondente, considerando que os requisitos podem variar entre concessões.

### 1.1. Requisitos e aspectos de monitoramento

| Equipamento | Referência | Aspectos considerados no CMA |
|:---|:---|:---|
| CFTV | Resolução ANTT nº 6.000/2022, art. 184 | Disponibilidade das câmeras, transmissão de vídeo, qualidade de imagem e funcionamento dos controles de movimentação. |
| PMV | Resolução ANTT nº 6.000/2022, art. 182 | Disponibilidade do painel, comunicação com o sistema operacional e funcionamento da exibição de mensagens. |
| SAT | Resolução ANTT nº 6.000/2022, art. 181 | Coleta e consistência dos dados de contagem, velocidade, classificação, intervalo, comprimento e densidade de tráfego. |
| SCA | Resolução ANTT nº 6.000/2022, art. 183 | Disponibilidade dos sensores, consistência das medições meteorológicas e transmissão das informações. |
| Callbox | Documentação institucional da Motiva e requisitos do contrato/PER aplicável | Disponibilidade do terminal, comunicação com o CCO, identificação do ponto de origem e registro das chamadas. |

**Observação regulatória:** o artigo 180 enumera os sistemas de sensoriamento de tráfego veicular, painéis de mensagens variáveis, sensoriamento meteorológico, CFTV e detecção de altura. O Callbox é contemplado no escopo do projeto e possui aplicação operacional documentada pela Motiva, mas seus requisitos específicos devem ser confirmados no contrato e no PER da concessão correspondente.

### 1.2. Diretrizes regulatórias relevantes

Além dos requisitos específicos de cada sistema, a Resolução nº 6.000/2022 estabelece diretrizes que influenciam a arquitetura do CMA:

- **Integração:** o artigo 180 prevê o uso do protocolo NTCIP como padrão para integração dos sistemas de controle e monitoramento de tráfego, ou outro que venha a substituí-lo.
- **Vida útil e atualização:** o artigo 180 estabelece critérios de vida útil e reposição dos equipamentos quando sua funcionalidade ou atualidade estiver comprometida.
- **Monitoramento do tráfego:** o artigo 179 determina o monitoramento permanente do tráfego no sistema rodoviário.
- **Integração com a ANTT:** o artigo 186 estabelece a interface dos equipamentos listados na seção com os sistemas da Agência.
- **Operação meteorológica:** o artigo 183 prevê transmissão de dados meteorológicos ao Centro de Controle Operacional em tempo real.

Essas diretrizes serão consideradas na definição dos dados, dos requisitos de integração e dos critérios de acompanhamento dos ativos.

### 1.3. Aprofundamento escolhido

Adotar o PMV como equipamento piloto para detalhar os parâmetros de monitoramento, os registros operacionais, os sinais de anomalia e os critérios de avaliação de condição.

Os requisitos gerais serão organizados de forma que possam ser adaptados às demais categorias ITS, respeitando as particularidades técnicas e regulatórias de cada equipamento.

---

## 02. Monitoramento de condição, qualidade dos dados e indicadores

A segunda frente aborda os métodos necessários para acompanhar a condição dos equipamentos e transformar registros operacionais em informações confiáveis.

A norma **ISO 17359:2018 — Condition monitoring and diagnostics of machines — General guidelines** apresenta diretrizes para estruturar programas de monitoramento de condição, incluindo a seleção de parâmetros, acompanhamento de tendências e identificação de alterações no comportamento dos equipamentos.

Como complemento, a **ISO 13374-1:2003 — Condition monitoring and diagnostics of machines — Data processing, communication and presentation** estabelece diretrizes para o processamento, a comunicação e a apresentação de informações utilizadas em sistemas de monitoramento e diagnóstico.

No contexto brasileiro, o Departamento Nacional de Infraestrutura de Transportes (DNIT) utiliza o Índice de Condição da Manutenção (ICM) para acompanhar a condição de conservação de segmentos rodoviários. Essa metodologia demonstra a aplicação de indicadores para acompanhamento sistemático, embora seja direcionada à infraestrutura da rodovia e não diretamente aos equipamentos ITS.

### 2.1. Dados necessários ao monitoramento

Para permitir o acompanhamento dos ativos, o CMA deverá organizar informações como:

| Grupo de dados | Informações consideradas |
|:---|:---|
| Identificação | Código do ativo, categoria e características do equipamento. |
| Localização | Rodovia, trecho, quilômetro e referência geográfica. |
| Funcionamento | Estado operacional, disponibilidade e registros de comunicação. |
| Desempenho | Parâmetros técnicos específicos de cada categoria ITS. |
| Ocorrências | Alarmes, falhas, interrupções e registros de anormalidades. |
| Histórico | Intervenções realizadas, períodos de indisponibilidade e recorrência de falhas. |
| Qualidade dos dados | Atualidade, consistência, integridade e disponibilidade das informações. |

A utilização desses dados deverá considerar a origem, a frequência de atualização e a confiabilidade dos registros. Informações ausentes, inconsistentes ou desatualizadas deverão ser identificadas antes de serem utilizadas no diagnóstico.

### 2.2. Indicadores propostos

Os indicadores abaixo constituem uma proposta metodológica do CMA. Seus critérios de cálculo, limites e pesos serão definidos nas próximas etapas do projeto.

| Indicador | Objetivo |
|:---|:---|
| Índice de saúde | Representar a condição estimada do equipamento em uma escala de 0 a 100. |
| Disponibilidade | Acompanhar a proporção do período em que o ativo permanece operacional. |
| Frequência de falhas | Identificar a recorrência de ocorrências técnicas. |
| Tempo de indisponibilidade | Quantificar o período em que o equipamento permanece fora de operação. |
| Criticidade operacional | Considerar a função do ativo e o impacto potencial de sua falha. |
| Confiabilidade dos dados | Avaliar a qualidade e a atualidade das informações utilizadas no diagnóstico. |

Os indicadores deverão ser interpretados em conjunto. Uma ocorrência isolada não deve determinar automaticamente a prioridade de manutenção. A avaliação também deverá considerar o histórico do equipamento, a duração da ocorrência, sua localização e o impacto potencial sobre a operação rodoviária.

### 2.3. Aprofundamento escolhido

Estruturar um modelo padronizado de acompanhamento da condição dos ativos, utilizando dados técnicos, registros históricos e indicadores operacionais.

O índice de saúde será uma representação consolidada da condição estimada do equipamento, sem substituir a análise individual dos indicadores e dos registros que justificam o resultado.

---

## 03. Arquitetura computacional, diagnóstico e manutenção

A terceira frente investiga como organizar o processamento dos dados e transformar informações operacionais em diagnósticos e recomendações de manutenção.

A **ISO 13379-1:2025 — Condition monitoring and diagnostics of machine systems — Data interpretation and diagnostics techniques** apresenta diretrizes para interpretação de dados, diagnóstico de sistemas monitorados e seleção de abordagens adequadas para cada aplicação.

Em conjunto com a ISO 13374-1, essa referência fundamenta a organização de uma arquitetura capaz de receber informações, processá-las, identificar alterações de comportamento e apresentar resultados que apoiem a tomada de decisão.

### 3.1. Arquitetura proposta

O CMA será organizado em cinco camadas funcionais:

1. **Aquisição de dados:** recebimento de informações dos equipamentos e das fontes de monitoramento.
2. **Tratamento:** validação, limpeza, padronização e identificação de inconsistências.
3. **Modelagem:** consolidação das informações e cálculo dos indicadores de condição.
4. **Diagnóstico:** identificação de anomalias, avaliação da saúde e classificação dos ativos.
5. **Decisão:** priorização de atendimentos e recomendação de ações de manutenção.

Essa organização busca manter o fluxo de informações rastreável, desde a coleta até a apresentação de uma recomendação operacional.

### 3.2. Critérios de diagnóstico e priorização

O diagnóstico deverá considerar a condição técnica do equipamento e o contexto operacional em que está instalado.

Entre os critérios propostos estão:

- Estado de funcionamento e disponibilidade.
- Recorrência e duração das falhas.
- Alterações no comportamento dos parâmetros monitorados.
- Histórico de ocorrências e intervenções.
- Função operacional e localização do ativo.
- Impacto potencial sobre a segurança e a continuidade dos serviços.
- Confiabilidade das informações disponíveis.

A classificação deverá apoiar diferentes ações, como monitoramento, inspeção, programação de manutenção e atendimento prioritário.

As recomendações deverão apresentar os fatores que influenciaram a classificação, permitindo compreender por que determinado equipamento recebeu prioridade.

### 3.3. Análise computacional e inteligência artificial

Na primeira versão do CMA, a análise será baseada em regras técnicas, limites definidos e identificação de comportamentos fora dos padrões esperados.

A aplicação de técnicas de aprendizado de máquina poderá ser considerada futuramente, desde que existam dados históricos reais, suficientes e confiáveis para treinamento e validação.

Dessa forma, a proposta não depende de modelos de inteligência artificial sem fundamentação em dados. A evolução tecnológica deverá ocorrer conforme a disponibilidade e a qualidade das informações.

### 3.4. Aprofundamento escolhido

Desenvolver uma estrutura de diagnóstico explicável, capaz de consolidar informações dos equipamentos, identificar anomalias e apresentar recomendações de manutenção justificadas pela condição e pela criticidade dos ativos.

---

## 04. Direcionamento da solução

As três frentes de pesquisa estabelecem a fundamentação para o desenvolvimento do CMA:

- **Requisitos regulatórios e ITS:** orientam os aspectos de funcionamento e monitoramento de cada categoria de equipamento.
- **Condição e qualidade dos dados:** fundamentam a organização das informações e a construção dos indicadores.
- **Arquitetura e diagnóstico:** orientam o processamento dos dados e a transformação dos resultados em recomendações de manutenção.

O PMV será utilizado como equipamento piloto para aprofundamento técnico, enquanto a estrutura geral deverá contemplar CFTV, SAT, SCA e Callbox.

Para a demonstração acadêmica, serão utilizados dados simulados, devidamente identificados. A proposta não pressupõe acesso aos sistemas internos ou às bases operacionais reais da Motiva.

---

## 05. Referências e fontes consultadas

As informações utilizadas na fundamentação do CMA foram obtidas em documentos regulatórios, publicações institucionais e normas técnicas. Foram priorizadas fontes oficiais brasileiras relacionadas às concessões rodoviárias e ao funcionamento dos sistemas ITS, complementadas por normas internacionais de monitoramento de condição e diagnóstico.

### 5.1. Regulamentação brasileira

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

### 5.2. Documentação institucional da Motiva

**4. MOTIVA RODOVIAS.** Serviços e atendimento ao usuário — CCR SPVias.

Página institucional consultada para compreender a aplicação dos telefones de emergência (Callbox), o registro de informações como quilômetro de origem e horário da ligação e a atuação do Centro de Controle Operacional (CCO).

**Fonte oficial:**
https://rodovias.motiva.com.br/spvias/servicos/servicos-ccr/

### 5.3. Normas técnicas internacionais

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

### 5.4. Documentação acadêmica do desafio

**8. MOTIVA.** Material institucional e documentação do desafio apresentados à equipe durante o kick-off do FIAP Enterprise Challenge 2026.2. Material fornecido no contexto acadêmico do projeto.

Documento utilizado para contextualização do desafio, identificação das categorias de equipamentos ITS e compreensão das necessidades operacionais apresentadas à equipe.

---

<div align="center">

**MOTIVA CMA**

<sub>Centro Inteligente de Monitoramento de Ativos Rodoviários</sub>

</div>
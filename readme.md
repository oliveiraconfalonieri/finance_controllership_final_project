# Projeto Final do Curso de MBA em Finanças e Controladoria pela USP/ESALQ

O presente projeto trata-se do TCC do MBA em Finanças e Controladoria.

## Objetivo

Stress Testing de Carteiras de Crédito PJ (MPEs) Frente a Ciclos Macroeconômicos.

## Tecnologias

- Python
- Pandas
- Matplotlib
- etc...

## Fonte dos dados

Múltiplas fontes de dados. Inicialmente, a ideia é ter como fontes: 
- Portal de Dados Abertos do BCB ou Sistema Gerenciador de Séries Temporais (SGS) permite extrair séries históricas mensais do volume de operações de crédito contratadas por Micro, Pequenas e Médias Empresas (segmentadas por atividade econômica CNAE se desejado) e, crucialmente, o volume de operações com parcelas vencidas em atraso (separadas por faixa de atraso, ex: 15-90 dias e acima de 90 dias, que define o default de mercado).
- Bases Macroeconômicas (SGS - Banco Central do Brasil) permite, por meio da API do SGS do Bacen (com a biblioteca python-bcb) extrair a taxa SELIC acumulada ao mês, IPCA (Inflação Oficial), Taxa de Desemprego (PNAD Contínua/IBGE) e o IBC-Br (Índice de Atividade Econômica do Banco Central, atuando como proxy do PIB).
- Base de Expectativas de Mercado (Relatório Focus) permite ter acesso às expectativas de Mercado do Banco Central, como projeções medianas do mercado para SELIC, IPCA e PIB para os próximos 12 a 24 meses (essencial para balizar os cenários preditivos).


## Principais descobertas

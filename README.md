# Alura Store — Análise de 4 Lojas (Case)

## Objetivo
Analisar o desempenho de quatro lojas e recomendar qual deve ser vendida com base em KPIs e evidências.

## Metodologia
- Ingestão e padronização de colunas
- Limpeza e criação de features
- Consolidação de KPIs por loja
- Visualizações e análises complementares
- Score de eficiência (0–1) para recomendação

## KPIs
- Faturamento
- Pedidos e itens
- Avaliação média
- Frete médio

## Recomendação

**Recomendação:** vender a **Loja 4**.

**Racional (dados):**
- Score de eficiência mais baixo (composto por faturamento, avaliação, pedidos e frete).
- Fatores críticos: menor faturamento total, menor volume de pedidos.
- Direcionar capital para lojas com melhor retorno esperado.


## Análise complementar: Preço vs Avaliação
A relação preço × avaliação foi avaliada com correlação (Pearson/Spearman), faixas de preço (boxplot e média por faixa) e hist2d.

Resultados (loja analisada: Loja 4): Pearson=-0.0197, Spearman=-0.0227.

## Como executar
Execute o notebook do início ao fim. As imagens são salvas em `figs/` e o relatório em `relatorio_alura_store.md`.

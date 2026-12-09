# Análise e Previsão do IPCA: TimesFM 3.0 vs. SARIMA/SARIMAX

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iminthedetails/analise-ipca-colab/blob/main/analise_ipca.ipynb)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)

Estudo empírico e 100% reproduzível de previsão de séries temporais da inflação oficial brasileira (**IPCA mensal**), comparando um *foundation model* em modo *zero-shot* (**TimesFM 3.0**, Google Research), modelos estatísticos clássicos (**SARIMA/SARIMAX**) e um **Baseline Sazonal** com dados públicos do Banco Central do Brasil.

---

## Objetivo

Avaliar na prática, sem upload manual de arquivos locais:

1. **Coleta automatizada:** consumo direto da API pública do SGS/Banco Central:
   - Série `433`: IPCA mensal (% a.m.).
   - Série `4390`: Taxa Selic acumulada no mês (% a.m.), usada como variável exógena (*covariate*).
2. **Impacto do tamanho do contexto:** comparação do desempenho do TimesFM 3.0 com janela curta (5 anos: `2020–2025`) versus janela longa (20 anos: `2005–2025`).
3. **Benchmark rigoroso:** validação fora da amostra (*backtesting*) com corte estritamente cronológico nos últimos 12 meses reais.

---

## Metodologia de Backtesting

Para evitar vazamento de dados (*data leakage*), o conjunto de teste é fixo nos **últimos 12 meses reais** da série (`2025`), mantidos ocultos durante o treino/contexto:

- **Baseline Sazonal:** repete os valores registrados exatamente 12 meses antes do corte.
- **SARIMA / SARIMAX:** especificação `(1, 0, 1) x (1, 1, 1, 12)` via `statsmodels` (`d=0` por ser
- ![Benchmark IPCA 20 anos](benchmark_ipca_20anos.png)

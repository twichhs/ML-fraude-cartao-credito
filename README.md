# Detecção de Fraude em Cartão de Crédito

Modelo para identificar transações fraudulentas numa base de 20 mil transações, das quais só 1,7% são fraude (339 casos).

## Processo

1. **Métrica.** Um modelo que sempre responde "não é fraude" já acerta 98,3%, então acurácia não serve. Avaliei com PR-AUC, precision e recall.
2. **Divisão.** Treino, validação e teste (60/20/20), estratificados para manter a proporção de fraude.
3. **Modelos.** Regressão Logística, Decision Tree, KNN e Random Forest, comparados por validação cruzada estratificada (5 folds) com `class_weight='balanced'`. A Regressão Logística teve a maior PR-AUC (0,36).
4. **Threshold.** Com o corte padrão (0,5), KNN e Random Forest não marcaram nenhuma fraude. Escolhi o threshold que maximiza o F1 **na validação** e só depois avaliei no teste.

## Resultado (teste)

| PR-AUC | ROC-AUC | Precision | Recall |
|:-:|:-:|:-:|:-:|
| 0,35 | 0,94 | 0,55 | 0,24 |

Pouco mais da metade dos alertas são fraudes reais, mas o modelo deixa passar 3 de cada 4 fraudes. As variáveis com mais peso foram `merchant_risk_score`, `velocity_score`, `cvv_retry_count`, ausência de autenticação e `ip_country_mismatch`.

## Limitações

- Dataset sintético.
- O teste tem só 68 fraudes, então as métricas variam bastante.

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Dados: [Kaggle · Credit Card Fraud Detection 2026](https://www.kaggle.com/datasets/uditjain13/credit-card-fraud-detection-2026)

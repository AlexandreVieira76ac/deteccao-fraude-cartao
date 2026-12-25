# Detecção de fraude em cartão de crédito

## O problema
Só 0,17% das transações são fraude. Um modelo que sempre responde "normal" tem acurácia acima de 99% e não encontra nenhuma fraude. Por isso, a avaliação usa recall, precisão, F1 e a curva de precisão e recall da classe de fraude.

Base de dados (lida por link, não está no repositório):
https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

## Preparação dos dados
- Remoção de 1.081 linhas duplicadas (a base original tem 284.807 transações).
- Log do valor da transação com `np.log1p`.
- Separação em treino (80%) e teste (20%) com `stratify`.
- Padronização com `StandardScaler` dentro do `Pipeline`.

## Comparação entre os modelos
Validação cruzada no treino, métricas da classe de fraude:

| Modelo | Limiar | Recall | Precisão | F1 | PR AUC |
|---|---|---|---|---|---|
| Regressão logística | 0,5 | 0,910 | 0,058 | 0,108 | 0,741 |
| Regressão logística | 0,3 | 0,931 | 0,028 | 0,054 | 0,741 |
| Random Forest | 0,5 | 0,746 | 0,943 | 0,833 | 0,826 |
| Random Forest | 0,3 | 0,804 | 0,907 | 0,853 | 0,826 |
| XGBoost | 0,5 | 0,836 | 0,829 | 0,833 | 0,834 |
| XGBoost | 0,3 | 0,841 | 0,768 | 0,803 | 0,834 |

O `GridSearchCV` foi aplicado à regressão logística, escolhendo pelo recall.

## Limiar escolhido e resultado no teste
Escolhi o Random Forest com limiar 0,3, o maior F1 na validação. Em relação a 0,5, o recall subiu de 0,746 para 0,804 e a precisão caiu de 0,943 para 0,907.

No teste, o modelo teve recall de 0,747, precisão de 0,947 e F1 de 0,835 na classe de fraude: encontrou cerca de 3 em cada 4 das 95 fraudes. A precisão média (AP) foi de 0,79 e a AUC da curva ROC, 0,91. O recall ficou abaixo do obtido na validação (0,804).

## O que o SHAP mostrou
Na primeira transação do teste marcada como fraude (pontuação 0,84), as variáveis que mais aumentaram a pontuação foram V14 (+0,15), V17 (+0,09), V10, V16 e V12 (+0,07 cada). Como são componentes de PCA, não é possível dizer o que representam.

## O que mudei em relação à Expert
- Removi as linhas duplicadas.
- Escolhi o limiar pela validação no treino, sem olhar o teste.

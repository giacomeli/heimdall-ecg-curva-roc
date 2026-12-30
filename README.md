# Heimdall ECG: dados da curva ROC

Dados usados para desenhar a curva ROC do Heimdall ECG, versão 1, na detecção de oclusão coronariana aguda (OCA) pelo eletrocardiograma de 12 derivações.

São os 1.871 pacientes do conjunto de teste, um ECG por paciente, feito até 24 horas antes do cateterismo. Os escores vêm da avaliação de 23-12-2026, com o modelo e os limiares já fixados.

![Curva ROC do Heimdall ECG no conjunto de teste, com AUROC de 0,883, os limiares de exclusão e de confirmação, os critérios de ST e o diagnóstico de IAMCSST na alta](curva-roc.png)

A linha azul é a curva real, sem suavização, e a faixa é o intervalo de confiança de 95%, ponto a ponto. Os quadrados azuis mostram o modelo com a mesma especificidade de cada comparador: 57,3% de sensibilidade contra os critérios de ST e 49,7% contra o diagnóstico de infarto com supradesnivelamento do segmento ST (IAMCSST) na alta. O diagnóstico de alta usa mais informação do que o ECG.

## Arquivo

`curva-roc-teste.csv`: uma linha por paciente, em ordem decrescente de escore. Não traz número de exame nem identificação de paciente.

| Coluna | Significado |
| --- | --- |
| `oca` | 1 = oclusão coronariana aguda no cateterismo (fluxo TIMI 0 ou 1); 0 = sem oclusão aguda |
| `escore` | Nota do modelo, de 0 a 1. Serve para ordenar os pacientes; não é a probabilidade de oclusão |
| `criterio_st` | 1 = critérios de ST positivos, medidos por programa no mesmo ECG |
| `iamcsst_alta` | 1 = alta com diagnóstico de infarto com supradesnivelamento do segmento ST |

## Conferência

| Item | Valor |
| --- | --- |
| Pacientes | 1.871 |
| Com OCA | 185 (9,9%) |
| AUROC (IC 95%) | 0,883 (0,860 a 0,905) |
| Abaixo do limiar de exclusão | 811, sendo 5 com OCA |
| No limiar de confirmação ou acima | 187, sendo 90 com OCA |

| Ponto da figura | Sensibilidade | Especificidade |
| --- | --- | --- |
| Limiar de exclusão | 97,3% | 47,8% |
| Limiar de confirmação | 48,6% | 94,2% |
| Critérios de ST | 24,3% | 91,7% |
| Diagnóstico de IAMCSST na alta | 62,7% | 93,9% |

Use os limiares exatos: exclusão abaixo de `0.01154940556975174` e confirmação a partir de `0.6033501777399348`. Com valores arredondados, as contagens podem mudar.

O intervalo de confiança vem de 2.000 reamostragens. Refeito com outro sorteio, pode variar na terceira casa.

## Exemplo

```python
import pandas as pd
from sklearn.metrics import roc_auc_score, roc_curve

dados = pd.read_csv("curva-roc-teste.csv")
fpr, tpr, _ = roc_curve(dados["oca"], dados["escore"])
print(round(roc_auc_score(dados["oca"], dados["escore"]), 3))  # 0.883
```

## Origem

Os ECGs, o resultado do cateterismo e o diagnóstico de alta são da base pública de Du et al. (2026), distribuída sob a licença CC0:

> DU, Xinyue *et al.* A large-scale 12-lead electrocardiogram dataset for acute coronary syndrome prediction containing 19,955 ECGs. **Scientific Data**, London, v. 13, n. 1, 1009, 2026. Disponível em: https://doi.org/10.1038/s41597-026-07278-0.

Os escores e a medida automática dos critérios de ST foram produzidos neste estudo.

## Limites

- Os dados vêm de um só hospital, na China, e só de pacientes que fizeram cateterismo.
- O modelo é de pesquisa. O escore não deve orientar a conduta de nenhum paciente.

## Licença

[CC BY 4.0](LICENSE): você pode copiar, usar e adaptar estes dados, inclusive para fins comerciais, desde que cite a fonte.

> HEIMDALL ECG. **Dados da curva ROC**. 2026. Disponível em: https://github.com/giacomeli/heimdall-ecg-curva-roc.

A base original de Du et al. (2026) continua sob CC0.

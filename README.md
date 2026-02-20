# Detecção Robusta de Fraudes em Dados Financeiros Altamente Desbalanceados

**Autor:** Silas Manoel Freitas da Silva  
**Instituição:** Universidade Federal de Pernambuco — Centro de Informática  
**Projeto:** Liga Acadêmica de Inteligência Artificial  
**Local/Data:** Recife — 2026

---

## 1. Introdução

Problemas de detecção de fraude apresentam severo desbalanceamento de classes. Assim, métricas tradicionais como acurácia tornam-se insuficientes.

Objetivos:

- Estratégias de reponderação  
- Métricas sensíveis à classe rara  
- Trade-off viés-variância  
- Interpretabilidade  

---

## 2. Fundamentação Matemática

### Naive Bayes

``
P(y|x) = P(x|y)P(y) / P(x)
``

Hipótese de independência condicional reduz variância e introduz viés estrutural.

---

### Support Vector Machine

`
min 1/2 ||w||² + C Σ ξ
`

Regularização controla complexidade, podendo reduzir recall.

---

### MLP

`
a(l) = σ(W(l)a(l−1) + b(l))
`

Baixo viés e maior variância sob escassez de fraudes.

---

### Gradient Boosting

Modelo aditivo:

`
ŷ = Σ f_t(x)
`

Cada etapa ajusta o gradiente negativo da perda.

---

### LightGBM

Ganho de divisão:

`
Gain = G_L²/(H_L+λ) + G_R²/(H_R+λ) − (G_L+G_R)²/(H_L+H_R+λ)
`

---

## 3. Análise Viés-Variância

`
Erro = Viés² + Variância + Ruído
`

| Modelo | Viés | Variância |
|------|------|------|
| Naive Bayes | Alto | Baixa |
| SVM | Moderado | Baixa |
| MLP | Baixo | Alta |
| Boosting | Baixo | Controlada |

---

## 4. EDA

- 227.845 amostras  
- 32 variáveis  
- Forte desbalanceamento  
- Sem valores nulos  

Insights orientaram engenharia de atributos.

---

## 5. Desbalanceamento e Reponderação

### SMOTE

`
x_new = xi + λ(x_nn − xi)
`

Reduz variância da classe minoritária.

---

### Reponderação

`
w1 = Nneg / Npos
`

Equilibra gradientes da função de perda.

---

## 6. Métricas

### Precision

`
Precision = TP/(TP+FP)
`

### Recall

`
Recall = TP/(TP+FN)
`

### F1

`
F1 = 2*(Precision*Recall)/(Precision+Recall)
`

### ROC-AUC

`
AUC = P(score(x+) > score(x−))
`

### PR-AUC

Mais sensível ao desbalanceamento.

### Intervalo de confiança

`
IC = AUC ± z * sqrt(Var(AUC))
`

---

## 7. Comparação dos Modelos

| Modelo | Precision | Recall | F1 | PR-AUC |
|------|------|------|------|------|
| Naive Bayes | 0.06 | 0.82 | 0.11 | 0.087 |
| SVM | 0.33 | 0.72 | 0.45 | 0.508 |
| MLP | 0.79 | 0.75 | 0.77 | 0.752 |
| XGBoost | 0.58 | 0.81 | 0.67 | 0.798 |
| LightGBM | 0.87 | 0.79 | 0.83 | 0.818 |

Boosting apresentou melhor desempenho.

---

## 8. Interpretabilidade

Valores de Shapley:

`
φ_i = Σ_S |S|!(|F|-|S|-1)!/|F|! * (f(S∪{i}) − f(S))
`

Resultados:

- XGBoost concentra importância  
- LightGBM distribui relevância  
- Variáveis V14 e V4 são centrais  
- Explicações locais aumentam auditabilidade  

---

## 9. Conclusão

- Boosting melhor compromisso viés-variância  
- PR-AUC mais informativa  
- Interpretabilidade essencial  
- LightGBM melhor desempenho global  

---

## Referências

- Bishop — Pattern Recognition and Machine Learning  
- Hastie et al. — ESL  
- Chen & Guestrin — XGBoost  
- Ke et al. — LightGBM  
- Lundberg & Lee — SHAP  
- DeLong — ROC AUC

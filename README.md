# Modelo Interno de Severidad de Pérdida (SP)

## Descripción

Este proyecto desarrolla un Modelo Interno para la estimación de la Severidad de la Pérdida (SP) dentro del marco de Riesgo de Crédito.

La Severidad de la Pérdida representa el porcentaje de exposición que finalmente no será recuperado una vez ocurrido un evento de incumplimiento.

El objetivo principal consiste en construir un modelo predictivo capaz de estimar la SP utilizando información histórica de créditos, garantías, saldos, comportamiento de mora y características del producto.

---

# Objetivo de Negocio

La Severidad de la Pérdida es uno de los componentes fundamentales de la Pérdida Esperada:

PE = PD × SP × EAD

donde:

- PD: Probabilidad de Incumplimiento
- SP: Severidad de la Pérdida
- EAD: Exposición al Momento del Incumplimiento

La correcta estimación de la SP permite:

- Mejorar la medición del riesgo de crédito.
- Calcular pérdidas esperadas de forma más precisa.
- Apoyar procesos de reservas y provisiones.
- Segmentar cartera por niveles de severidad esperada.
- Fortalecer metodologías de modelos internos.

---

# Estructura del Proyecto

## 1. Análisis Exploratorio de Datos

Notebook:

```text
01_EDA_SP.ipynb
```

Actividades realizadas:

- Revisión de calidad de información.
- Análisis de valores faltantes.
- Identificación de variables constantes.
- Análisis univariado.
- Análisis bivariado.
- Análisis multivariado.
- Evaluación de correlaciones.
- Evaluación de multicolinealidad (VIF).
- Construcción de variables derivadas.

---

## 2. Ingeniería de Variables

Se construyeron variables relacionadas con:

### Antigüedad

- edad_meses
- antiguedad_linea_meses

### Horizonte remanente

- meses_remanentes_cap
- meses_remanentes_linea_cap

### Mora

- DiasMora
- log_dias_mora

### Garantías

- ratio_garantia_rep_importe_cap
- ratio_garantia_rep_stot
- flag_tiene_garantia_rep

### Exposición

- ratio_saldo_importe_cap
- ratio_sven_stot_cap

### Producto

- segmento
- subsegmento

---

# División Temporal

Para evitar fuga de información se realizó una división temporal:

| Conjunto | Observaciones |
|-----------|-----------|
| Train | Desarrollo |
| Validation | Selección de hiperparámetros |
| Test OOT | Validación fuera de tiempo |

La muestra OOT no fue utilizada durante el entrenamiento ni durante la optimización de hiperparámetros.

---

# Modelos Evaluados

Se evaluaron distintas metodologías:

## Modelos Lineales Generalizados

- Regresión Beta
- Regresión Transformada

## Redes Neuronales

- Arquitecturas Feed Forward
- Regularización
- Early Stopping

## Gradient Boosting

- XGBoost Base
- XGBoost Randomized Search
- XGBoost Bayesian Optimization (Optuna)

---

# Modelo Seleccionado

Modelo final:

```text
XGBoost_Final_Sin_Flags
```

Razones de selección:

- Mejor desempeño fuera de tiempo.
- Mayor estabilidad temporal.
- Menor complejidad operativa.
- Mejor capacidad de discriminación.
- Menor dependencia de variables de calidad de información.

---

# Hiperparámetros Finales

```python
{
 'colsample_bytree': 0.7668,
 'gamma': 0.0004,
 'learning_rate': 0.0304,
 'max_depth': 2,
 'min_child_weight': 6,
 'n_estimators': 643,
 'reg_alpha': 0.8159,
 'reg_lambda': 2.0590,
 'subsample': 0.7136
}
```

---

# Resultados

## Desempeño Global

### Desarrollo + Validación

| Métrica | Valor |
|----------|----------|
| MAE | 0.2559 |
| RMSE | 0.3305 |
| R² | 0.4150 |

### Test OOT

| Métrica | Valor |
|----------|----------|
| MAE | 0.2493 |
| RMSE | 0.3212 |
| R² | 0.3735 |

---

# Interpretación

El modelo explica aproximadamente el 37% de la variabilidad observada de la Severidad de la Pérdida.

Aunque el R² es moderado, el comportamiento es consistente con la naturaleza de la SP, debido a que factores relevantes como procesos de cobranza, recuperación, litigios y condiciones económicas futuras no se encuentran completamente observados en la base de datos.

---

# Capacidad de Discriminación

Se evaluó la capacidad de ordenamiento mediante análisis por deciles.

El modelo mostró una relación creciente entre la SP predicha y la SP observada.

Esto indica que el modelo es capaz de distinguir correctamente entre créditos de baja y alta severidad esperada.

---

# Variables Más Relevantes

Las variables con mayor contribución al modelo fueron:

- Segmento del crédito.
- Antigüedad.
- Indicador revolvente.
- Días de mora.
- Relación saldo / importe.
- Proximidad de pagos.
- Cobertura de garantías.

Estas variables son consistentes con la teoría financiera y con los factores tradicionalmente asociados a recuperación y pérdida crediticia.

---

# Archivos Generados

## Modelo

```text
models/modelo_final_sp_xgboost_sin_flags.pkl
```

## Resultados

```text
outputs/resultados_modelo_final_sp.csv
```

## Deciles

```text
outputs/deciles_modelo_final_sp.csv
```

## Importancias

```text
outputs/importancia_modelo_final_sp.csv
```

## Metadata

```text
outputs/metadata_modelo_final_sp.json
```

---

# Conclusiones

- El modelo presenta estabilidad temporal adecuada.
- Mantiene desempeño consistente fuera de tiempo.
- Muestra una ligera sobreestimación conservadora de aproximadamente 4 puntos porcentuales.
- Tiene buena capacidad de discriminación entre niveles de severidad.
- Constituye una herramienta robusta para la estimación de la Severidad de la Pérdida dentro de un esquema de Modelo Interno de Riesgo de Crédito.

---

# Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- Optuna
- Matplotlib
- Seaborn

---

# Autores 

- Aguilar Martínez Erick Yair 
- Morales Flores Luis Enrique
- Saenz De Buruaga Imanol Mendoza
- Vilallon Pineda Luis Enrique  
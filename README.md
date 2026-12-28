# Proyecto 8 · Experimento A/B en Landing Page

Análisis estadístico de un experimento A/B sobre dos versiones de una landing page (A y B), con el objetivo de determinar qué versión genera mejor desempeño en conversión y gasto promedio, y si el resultado depende del canal de tráfico o del tipo de usuario.

---

## Objetivo

Evaluar si la versión B de la landing page supera a la versión A en:

- **Tasa de conversión** (proporción de usuarios que convierten)
- **Gasto promedio** por usuario convertido
- **Asociación** de la conversión con la fuente de tráfico y el tipo de usuario

---

## Dataset

Archivo: `landing_experiment_synthetic.csv`

| Variable | Tipo | Descripción |
|---|---|---|
| `user_id` | Identificador | Usuario único (una fila por usuario) |
| `landing` | Categórica | Versión de la página: `A` o `B` |
| `region` | Categórica | Región del usuario |
| `traffic_source` | Categórica | Canal de tráfico: Organic, Ads, Email, Referral |
| `user_type` | Categórica | Nuevo o Recurrente |
| `gasto` | Numérica | Gasto del usuario (0 si no convirtió) |
| `converted` | Binaria | 1 si convirtió, 0 si no |

**Tamaño:** 40,000 usuarios, repartidos en partes iguales entre A y B (~20,000 por página).

---

## Metodología

### 1. Validación de datos
- Revisión de nulos, duplicados y categorías esperadas (`landing` solo A y B).
- Verificación de tipos y rangos de las variables.

### 2. Gasto promedio por usuario convertido (A vs B)
- **Hipótesis:** H₀: μ_A = μ_B · H₁: μ_A ≠ μ_B (bilateral, α = 0.05)
- **Supuestos:** Shapiro-Wilk (normalidad, submuestra de 500) y Levene (homocedasticidad).
- **Prueba principal:** t de Welch (`ttest_ind`, `equal_var=False`).
- **Robustez:** Mann-Whitney U.
- **Tamaño del efecto:** d de Cohen.

### 3. Tasa de conversión (A vs B)
- **Hipótesis:** H₀: p_A = p_B · H₁: p_A ≠ p_B (bilateral, α = 0.05)
- **Prueba:** Z de dos proporciones (`proportions_ztest`).
- **Intervalo de confianza al 95%** para la diferencia B − A (`confint_proportions_2indep`).

### 4. Conversión vs fuente de tráfico
- **Hipótesis:** H₀: conversión independiente del canal · H₁: depende del canal.
- **Prueba:** chi-cuadrado de independencia (`chi2_contingency`).
- **Tamaño del efecto:** V de Cramér.
- Verificación de frecuencia esperada mínima ≥ 5.

### 5. Conversión vs tipo de usuario
- **Hipótesis:** H₀: conversión independiente del tipo de usuario · H₁: depende del tipo.
- **Prueba:** chi-cuadrado de independencia.
- **Tamaño del efecto:** V de Cramér.

### 6. Visualizaciones
- Variables categóricas en **volumen absoluto** y en **proporción** (barras agrupadas y apiladas).
- Etiquetas de tasa dentro del segmento de conversión y leyendas fuera del área de datos.

### 7. Insight ejecutivo
- Traducción de los hallazgos a conclusiones accionables para stakeholders.

---

## Resultados principales

### Gasto promedio por usuario convertido
- **Media A:** 61.09 · **Media B:** 68.75
- t de Welch = **-9.48**, p < 0.001 → se rechaza H₀.
- d de Cohen = **0.25** (efecto pequeño).
- **Lectura:** los compradores de B gastan un poco más por compra. El signo negativo del t refleja el orden A − B.

### Tasa de conversión
- **A:** 12.57% · **B:** 15.96%
- Diferencia B − A = **+3.38 pp** (mejora relativa ~27%)
- Z = **-9.68**, p = 3.76e-22 → se rechaza H₀.
- IC 95% de la diferencia: **[2.70, 4.07] pp** (no incluye el cero).
- **Lectura:** B convierte significativamente más. Por cada 10,000 usuarios, ~339 conversiones adicionales.

### Fuente de tráfico
- Tasas: Email 14.99%, Ads 14.74%, Referral 13.88%, Organic 13.79%.
- χ² = 8.66, p = 0.034 · V de Cramér = 0.0147 (asociación despreciable).
- **Lectura:** no hay evidencia de que un canal convierta mejor que otro. Organic y Ads aportan más conversiones por volumen de tráfico, no por eficiencia.

### Tipo de usuario
- Nuevo 14.36% vs Recurrente 14.09%.
- χ² = 0.51, p = 0.474 · V de Cramér = 0.0036.
- **Lectura:** no hay evidencia de asociación entre el tipo de usuario y la conversión.

---

## Conclusiones

1. **La página B es la ganadora del experimento:** convierte ~27% más y su ticket promedio es ligeramente superior. Ambos efectos apuntan en la misma dirección.
2. **El canal de tráfico no diferencia la conversión:** las diferencias son estadísticamente significativas pero despreciables en magnitud.
3. **El tipo de usuario no muestra asociación con la conversión:** no se justifica personalizar por nuevo/recurrente.

---

## Recomendaciones

- **Implementar la página B** como versión principal.
- **Cuantificar el efecto combinado:** calcular el ingreso por usuario expuesto (gasto total / usuarios) en cada página.
- **No segmentar por canal ni por tipo de usuario** para la decisión de la página.
- **Priorizar canales por volumen y costo:** Organic y Ads mueven el volumen; Email tiene la tasa más alta y podría escalarse si su costo lo permite.
- **Próximos pasos:** analizar el comportamiento por región y dispositivo, y validar si el ticket más alto de B se explica por un mix de productos distinto.

---

## Limitaciones

- Los datos son **sintéticos**, por lo que los resultados ilustran la metodología y no un caso real de negocio.
- El gasto promedio solo se evalúa entre **usuarios convertidos**; no mide el ingreso total por usuario expuesto.
- Las pruebas de normalidad se aplicaron sobre una submuestra de 500 por la sensibilidad de Shapiro-Wilk a tamaños grandes.
- El análisis es observacional dentro del experimento: no se controlan variables externas (estacionalidad, campañas simultáneas, etc.).
- Las asociaciones con canal y tipo de usuario son débiles; no se exploraron interacciones entre variables.

---

## Estructura del notebook

1. Carga y validación de datos
2. Prueba de hipótesis · Gasto promedio (convertidos)
3. Prueba de hipótesis · Tasa de conversión
4. Asociación · Fuente de tráfico vs conversión
5. Asociación · Tipo de usuario vs conversión
6. Visualizaciones de variables categóricas
7. Insight ejecutivo para stakeholders

---

## Requisitos

```bash
pip install pandas numpy scipy statsmodels matplotlib

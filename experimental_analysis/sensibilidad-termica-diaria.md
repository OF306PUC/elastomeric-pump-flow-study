# Sensibilidad térmica diaria del caudal

Nota de análisis: cómo estimar cuánto cambia el caudal de la bomba con la temperatura
ambiente, separando el ciclo diario de la caída lenta del caudal a lo largo de la
infusión. **Estado: definido, sin implementar.**

## Afirmación que se quiere respaldar

> The flow followed the daily temperature cycle (20.2–26.3 °C). To separate this effect
> from the slow decline of the infusor flow, a centered 24 h moving average was
> subtracted from each flow and temperature sample, leaving only the daily variation.
> The flow then increased by 3.4% per degree above the daily mean, comparable to the
> manufacturer's 2.3%/°C.

## Qué se mide

Series por minuto de una corrida: caudal $q[k]$, ya corregido por offset, y temperatura
ambiente $T[k]$ del SHT31, ambas en la misma base de tiempo UTC.

**1. Tendencia lenta.** Se calcula una media móvil centrada de 24 h, igual para el caudal
y para la temperatura:

$$
\bar x_{24}[k] = \frac{1}{N+1}\sum_{j=-N/2}^{N/2} x[k+j], \qquad x \in \{q, T\},\quad N = 1440 .
$$

**2. Variación diaria.** Es lo que queda al restar la tendencia. Para el caudal se expresa
como fracción de la tendencia:

$$
\delta q[k] = \frac{q[k] - \bar q_{24}[k]}{\bar q_{24}[k]}, \qquad
\delta T[k] = T[k] - \bar T_{24}[k] .
$$

**3. Sensibilidad.** Es la pendiente de la variación de caudal contra la variación de
temperatura, ajustada por mínimos cuadrados:

$$
\delta q[k] = s\,\delta T[k] + \varepsilon[k], \qquad
\hat s = \frac{\sum_k \delta T[k]\,\delta q[k]}{\sum_k \delta T[k]^2} .
$$

El resultado es $\hat s$ en %/°C (≈ 3,4 %/°C en la afirmación), que se compara con el
$\alpha = 2{,}3$ %/°C declarado por Baxter.

## Lo que hay que fijar antes de reportar

1. **Normalización.** Indicar respecto de qué se expresa el porcentaje. Esta nota supone
   $\bar q_{24}$, que es lo que sugiere "above the daily mean". Normalizar por
   $q_\mathrm{ref}$ o por $q_\mathrm{nom}$ da otro número.
2. **Método e incertidumbre.** Usar regresión sobre todas las muestras, no amplitudes pico a
   pico del ciclo, que dan valores distintos. Reportar el intervalo de confianza de
   $\hat s$ y cuántas corridas y días entran. Las muestras consecutivas están
   autocorrelacionadas, así que el error estándar ingenuo de mínimos cuadrados
   subestima la incertidumbre. Usar un error estándar robusto a la autocorrelación
   (Newey–West) o agrupar por día.
3. **Desfase.** La regresión usa la temperatura del aire, pero el fabricante se refiere a la
   del restrictor. Si el restrictor sigue al aire con retraso, conviene estimar ese desfase
   con la correlación cruzada de $\delta q$ y $\delta T$ y ajustar con
   $\delta T[k-\ell]$. `stats.cross_correlate_q_T` ya calcula un desfase, pero sobre las
   series sin quitarles la tendencia; ahí la caída lenta del caudal domina la correlación.
   Hay que aplicarla a $\delta q$ y $\delta T$. Un desfase no corregido suele *reducir* la
   pendiente aparente, así que no explica un valor mayor que 2,3.
4. **Extremos y curvatura.** La media centrada de 24 h no existe en las primeras y últimas
   12 h de cada corrida, y esas horas se excluyen. Además, este filtro elimina exactamente
   una tendencia lineal, pero la curvatura de la caída (por ejemplo, el final de la
   descarga) se cuela en $\delta q$. Excluir el tramo final o verificar que $\hat s$ no
   cambia al recortarlo.

## Cómo interpretar el resultado

- **3,4 no es "comparable" a 2,3**: es ~50 % más. Si el intervalo de confianza de $\hat s$
  no incluye 2,3 %/°C, reportarlo como una sensibilidad mayor que la declarada.
- **Qué explica el 2,3 %/°C del fabricante.** La viscosidad del agua cae ≈ 2,3 %/°C cerca de
  23 °C (0,93 → 0,91 mPa·s entre 23 y 24 °C), y en un restrictor laminar el caudal es
  proporcional a $1/\mu$. El valor declarado coincide con ese efecto de viscosidad.
- **Un exceso sobre 2,3 apunta a otro mecanismo.** Hipótesis por verificar: que la presión
  del elastómero dependa de la temperatura, o que la temperatura del fluido difiera de la del
  aire.
- **El propio sensor no lo explica.** Su coeficiente térmico (0,2 % por °C fuera de 23 °C,
  según Sensirion) se suma a $\hat s$, pero es demasiado pequeño para dar cuenta de la
  diferencia de 1,1 %/°C.

## Inconsistencia a revisar

`config.T_OP_DECLARED_C = 22.0`, mientras que el paper y la metodología usan 23 °C como
temperatura de operación del banco. Esto afecta $q_\mathrm{corr}$ en
`stats.temperature_report`, no a $\hat s$.

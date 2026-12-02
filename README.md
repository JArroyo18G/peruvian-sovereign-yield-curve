# Modelación de la Curva Soberana Peruana (Nelson-Siegel) y Riesgo de Tasa

Implementación en **Python** del modelo paramétrico de **Nelson-Siegel (1987)** para la estimación continua de la estructura temporal de tasas de interés en soles (PEN), valorización flujo por flujo de Bonos Soberanos y pruebas de estrés ante desplazamientos paralelos y no paralelos de la curva.

![Curva Soberana Nelson-Siegel y Factores](curva_soberana_ns.png)

## Metodología Cuantitativa

1. **Calibración Paramétrica (`scipy.optimize`):**
   - Estimación de los factores latentes de **Nivel ($\beta_0$)**, **Pendiente ($\beta_1$)**, **Curvatura ($\beta_2$)** y **Decaimiento ($\tau$)** mediante minimización de errores cuadráticos con restricciones de dominio (`L-BFGS-B`), alcanzando un ajuste de **RMSE = 0.76 bps**.
2. **Valorización y Métricas de Riesgo:**
   - Descuento de flujos semestrales de un Bono Soberano a 10 años utilizando tasas cupón cero específicas por vencimiento.
   - Cálculo numérico por diferencias finitas de **Duración Efectiva ($7.07\text{ años}$)** y **Convexidad Efectiva ($66.02$)**.
3. **Stress Testing por Factores:**
   - Evaluación de impacto en precio limpio ante un choque paralelo de $+100\text{ bps}$ ($-6.75\%$) y un escenario de *Bear Steepening* ($\Delta \beta_0 = +50\text{ bps}, \Delta \beta_1 = -40\text{ bps}$, $-2.90\%$).

## Tecnologías Utilizadas

`Python` · `NumPy` · `SciPy (Optimize)` · `Pandas` · `Matplotlib`

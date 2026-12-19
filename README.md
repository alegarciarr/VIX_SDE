<h1 align="center">VIX · Modelos de volatilidad con ecuaciones diferenciales estocásticas</h1>

<p align="center">
  <b>Cómo se mueve el "índice del miedo" de Wall Street y qué modelo lo describe mejor</b><br>
  Cuatro modelos estocásticos estimados en R sobre 22 años de cierres diarios del VIX (2004-2025)
</p>

<p align="center"><a href="https://alegarciarr.github.io/VIX_SDE/VIX_SDE.html"><b>Ver el informe completo, con el código</b></a></p>

<table>
<tr>
<td width="50%"><img src="figures/01_vix_evolucion.png"></td>
<td width="50%"><img src="figures/02_drift_difusion.png"></td>
</tr>
<tr>
<td align="center"><sub>El VIX entre 2004 y 2021: picos en la crisis de 2008 y en la pandemia de 2020</sub></td>
<td align="center"><sub>Izquierda: el índice tiende a volver a su nivel habitual. Derecha: cuanto más alto está, más fluctúa</sub></td>
</tr>
</table>

## El proyecto

El **VIX** mide cuánta volatilidad espera el mercado en el S&P 500 durante los próximos 30 días, a partir de los precios de sus opciones. Sube con fuerza en las crisis y baja en los periodos de calma.

Este proyecto estudia si su evolución puede describirse con una **ecuación diferencial estocástica**: una regla que combina una tendencia a volver a un nivel de equilibrio con un componente aleatorio. Se comparan cuatro modelos clásicos de finanzas cuantitativas y se evalúan de tres formas:

- **Ajuste a los datos históricos**, con estimación por quasi-máxima verosimilitud y diagnóstico de residuos.
- **Simulación**: si el modelo genera trayectorias que se parezcan al VIX real durante 18 años.
- **Predicción con datos nuevos** (2022-2025), que no se usaron para estimar.

| | |
|:--|--:|
| Nivel al que tiende a volver el VIX, en puntos del índice | **≈ 19** |
| Tiempo que tarda en reducirse a la mitad la distancia esperada a ese nivel (casi dos meses) | **≈ 38 sesiones** |
| Lo que se multiplica la variabilidad diaria cuando el VIX se duplica, por ejemplo de 15 a 30 | **×2,63** |
| Error de predicción a 60 días frente a suponer que el VIX no cambia | **−18 %** |

## Hallazgos principales

### 1. El VIX vuelve a su nivel habitual, pero fluctúa más cuanto más alto está

Al agrupar los días según el nivel de partida, los incrementos medios son positivos cuando el VIX está bajo y negativos cuando está alto: el índice **revierte a la media**. Además, su variabilidad diaria pasa de 0,7 puntos en los periodos más tranquilos a 4,3 puntos en los más agitados. Un buen modelo necesita recoger las dos cosas.

### 2. La variabilidad crece más que proporcionalmente con el nivel

<table>
<tr>
<td width="50%"><img src="figures/03_dispersion_residual.png"></td>
<td width="50%"><img src="figures/04_perfil_gamma.png"></td>
</tr>
<tr>
<td align="center"><sub>Si un modelo acierta con la variabilidad, sus puntos quedan cerca de la línea en 1</sub></td>
<td align="center"><sub>Calidad del ajuste según el exponente de la difusión: el máximo está en 1,39</sub></td>
</tr>
</table>

Los cuatro modelos comparten la tendencia a volver al equilibrio y se diferencian en cómo crece la variabilidad con el nivel (el exponente γ):

| Modelo | Variabilidad | γ | Criterio de ajuste (AIC) |
|:--|:--|:--:|--:|
| Vasicek | Constante | 0 | 18.629 |
| CIR | Crece con la raíz del nivel | 0,5 | 16.665 |
| Proporcional | Crece como el nivel | 1 | 15.741 |
| **CKLS** | **Exponente estimado** | **1,39** | **15.554** |

<sub>Un AIC menor indica mejor equilibrio entre ajuste y número de parámetros.</sub>

- **Vasicek** exagera las fluctuaciones cuando el VIX está tranquilo y las subestima en las crisis. Además, puede generar valores negativos, imposibles en un índice de volatilidad.
- **CKLS** es el único que mantiene la variabilidad bien calibrada en todos los niveles.
- **Contraste formal.** Un contraste de Wald con errores robustos a la dependencia temporal (Newey-West) rechaza que el exponente sea 1. Intervalo de confianza del 95 %: **de 1,22 a 1,56**.

### 3. Ajustar bien no basta: el mejor modelo genera crisis exageradas

<table>
<tr>
<td width="55%"><img src="figures/05_trayectorias_simuladas.png"></td>
<td width="45%">

| Modelo | Trayectorias que superan el máximo histórico (82,7) |
|:--|:--:|
| Vasicek | 0 de 100 |
| CIR | 0 de 100 |
| Proporcional | 13 de 100 |
| CKLS | **65 de 100** |

</td>
</tr>
</table>

Al simular 18 años con cada modelo, CKLS reproduce mejor la mediana y los percentiles habituales del VIX. Sin embargo, 65 de sus 100 trayectorias superan el máximo histórico, y algunas alcanzan valores difíciles de creer. El motivo es que su variabilidad crece tan deprisa que, cuando el índice ya está alto, un solo día puede llevarlo mucho más arriba.

La conclusión práctica es que **el modelo que mejor ajusta el día a día no es necesariamente el adecuado para simular escenarios extremos**, como los que se usan en gestión de riesgos.

### 4. Predecir el VIX de mañana es difícil; a varios meses vista, menos

| Horizonte | Mejora del error frente a "el VIX no cambia" |
|:--|:--:|
| 1 día | 0,7 % |
| 5 días | 3,4 % |
| 20 días | 10,3 % |
| 60 días | **18,2 %** |

<sub>Modelo CKLS, evaluado en 2022-2025 sin volver a estimar los parámetros.</sub>

- **A un día**, ningún modelo mejora apenas la predicción ingenua: el VIX de mañana se parece mucho al de hoy.
- **A 60 días**, la tendencia a volver al equilibrio sí aporta: el error cae un 18 %.
- **La incertidumbre.** La mejora principal de CKLS no está en el valor previsto, sino en cómo describe la incertidumbre de la predicción: obtiene la mejor puntuación de las distribuciones predictivas (log-score de 1,74 frente a 1,98 de Vasicek), y sus intervalos del 95 % contienen el 96,3 % de los valores reales.

<p align="center"><img src="figures/07_prediccion_diaria_ckls.png" width="85%"></p>
<p align="center"><sub>Primeros meses del periodo de validación (2022): el VIX observado se mantiene casi siempre dentro del intervalo predictivo del 95 % de CKLS</sub></p>

## Enfoque

```mermaid
flowchart LR
    A["Datos FRED<br>VIX diario 2004-2025"] --> B["Estimación 2004-2021<br>Validación 2022-2025"]
    B --> C["Análisis exploratorio<br>por niveles"]
    C --> D["4 modelos<br>quasi-máxima verosimilitud"]
    D --> E["Diagnóstico de residuos<br>y contraste de Wald"]
    E --> F["Simulación<br>de trayectorias"]
    E --> G["Predicción<br>fuera de muestra"]
```

Algunas decisiones que marcan la diferencia:

- **Datos nuevos de verdad.** Los años 2022-2025 se apartan antes de estimar y solo se usan al final.
- **Errores robustos.** Los residuos tienen colas pesadas y los errores grandes se agrupan en el tiempo, así que el contraste del exponente usa errores estándar de Newey-West y se comprueba con 0, 20 y 60 retardos.
- **Estimación comprobada.** Cada modelo se reestima desde distintos puntos de partida para confirmar que el resultado no depende del optimizador.
- **Simulación precisa.** Vasicek y CIR se simulan con su distribución exacta. Para los otros dos se usa el esquema de Milstein con 8 subpasos por día.

<details>
<summary><b>Técnicas utilizadas, en una línea cada una</b></summary>

<br>

| Técnica | Para qué sirve |
|:--|:--|
| Ecuación diferencial estocástica | Describir un proceso que combina una tendencia y un componente aleatorio |
| Esquema de Euler-Maruyama | Aproximar el modelo entre dos días consecutivos para poder estimarlo |
| Quasi-máxima verosimilitud | Estimar los parámetros cuando no se conoce la distribución exacta |
| Criterio AIC | Comparar modelos penalizando los que tienen más parámetros |
| Residuos estandarizados, QQ-plot y ACF | Comprobar si el modelo deja sin explicar algún patrón |
| Contraste de Wald con errores HAC | Contrastar el valor del exponente teniendo en cuenta la dependencia temporal |
| Esquema de Milstein | Simular trayectorias con más precisión que Euler |
| Log-score y cobertura | Evaluar la distribución predictiva, no solo el valor previsto |

</details>

## Código y datos

```
VIX_SDE/
├── VIX_SDE.html    informe completo, con todo el código en R (botón "Code")
└── figures/        gráficos del informe
```

- El código completo está en el informe: cada bloque se despliega con el botón **Show**.
- Los datos (serie `VIXCLS`) se descargan directamente de [FRED](https://fred.stlouisfed.org/series/VIXCLS) desde el propio código, así que no se incluyen en el repositorio.
- Las semillas aleatorias están fijadas.

**Herramientas:** `yuima` · `quantmod` · `zoo` · `knitr` · R base

## Limitaciones

- **Parámetros constantes.** Se supone que la dinámica del VIX es la misma en 2004 que en 2021.
- **Movimientos extremos.** Subidas como la de marzo de 2020 las desencadenan noticias externas, como la pandemia, que ningún modelo basado solo en la historia del VIX puede anticipar. Estos modelos tienen trayectorias continuas y no pueden reproducir saltos bruscos; es probable que el exponente alto de CKLS sea en parte su forma de compensarlo, lo que también explicaría sus picos exagerados en las simulaciones. Los residuos sugieren añadir saltos o una volatilidad que dependa de otros factores.
- **Reloj simplificado.** Se toma la misma distancia temporal entre dos cierres consecutivos, aunque haya fines de semana o festivos de por medio.
- **Mejor modelo, no modelo verdadero.** El contraste indica qué exponente ajusta mejor dentro de CKLS, no que esta ecuación sea el proceso real del VIX.

<details>
<summary><b>Glosario para lectores no técnicos</b></summary>

<br>

| Término | Significado |
|:--|:--|
| Volatilidad | Cuánto fluctúa un precio. El VIX mide la volatilidad que el mercado espera |
| Reversión a la media | Tendencia a volver a un nivel habitual después de alejarse de él |
| Difusión | La parte aleatoria del modelo: cuánto puede moverse el índice en un día |
| Exponente γ | Cuánto aumenta esa variabilidad cuando sube el nivel del VIX |
| Residuo | La parte del movimiento diario que el modelo no explica |
| Colas pesadas | Movimientos extremos más frecuentes de lo que predice una distribución normal |
| Fuera de muestra | Datos que el modelo no ha visto al estimarse |
| Persistencia | Predicción ingenua: mañana el VIX valdrá lo mismo que hoy |

</details>

---

<sub>Trabajo en equipo de la asignatura Modelos Estadísticos en Finanzas · Grado en Matemáticas y Ciencia de Datos · Universidad Complutense de Madrid<br>
Autores: Alejandro García Arredondo, Pablo Almenar Cánovas, Jorge Xuan Zhou Ye y Noé Fuentes Pérez</sub>

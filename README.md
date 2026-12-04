# USD/MXN y fundamentos cuantitativos con Python

Proyecto de aprendizaje en finanzas cuantitativas. Analiza el tipo de cambio USD/MXN con datos públicos de mercado (Yahoo Finance) y practica los fundamentos de probabilidad, estadística, álgebra lineal, cálculo, regresión, series de tiempo, modelos de volatilidad, control de pruebas múltiples, validación hacia adelante, optimización de portafolios, construcción de señales y riesgo de mercado (VaR) que hay detrás.

Cada clase es un notebook de Python (Google Colab). Este README es un resumen; el detalle de cada bloque (qué aprendí, resultados y limitaciones) está en la carpeta `docs/`.

## Cómo está organizado

| Bloque | Clases | Temas | Detalle |
|---|---|---|---|
| 1 | 1 a 5 | Rendimientos, volatilidad, colas gordas y cruce de promedios | [docs/01_volatilidad_y_estrategias.md](docs/01_volatilidad_y_estrategias.md) |
| 2 | 6 a 10 | Probabilidad, Bayes, distribuciones, pruebas de hipótesis y problemas de entrevista | [docs/02_probabilidad_e_inferencia.md](docs/02_probabilidad_e_inferencia.md) |
| 3 | 11 a 16 | Álgebra lineal, PCA, cálculo, regresión y series de tiempo | [docs/03_algebra_calculo_regresion_series.md](docs/03_algebra_calculo_regresion_series.md) |
| 4 | 17 a 19 | EWMA y GARCH, pruebas múltiples y validación hacia adelante | [docs/04_volatilidad_y_validacion.md](docs/04_volatilidad_y_validacion.md) |
| 5 | 20 a 22 | Portafolios de mínima varianza, máximo Sharpe, shrinkage y posiciones largas y cortas con volatilidad objetivo | [docs/05_portafolios_y_optimizacion.md](docs/05_portafolios_y_optimizacion.md) |
| 6 | 23 a 30 | Señales sistemáticas: momentum, fuga de información, combinación de señales, carry en divisas, gestión de su riesgo, validación hacia adelante de sus reglas, valor (tipo de cambio real), un estudio de valor para USD/MXN con 31 años y el análisis de cuándo falla esa regla | [docs/06_senales_sistematicas_fx.md](docs/06_senales_sistematicas_fx.md) |
| 7 | 31 en adelante | Riesgo de mercado: VaR histórico, paramétrico y Monte Carlo de una posición de USD/MXN, expected shortfall, riesgo de una cartera de dos posiciones, backtesting del VaR y pruebas de estrés | [docs/07_riesgo_de_mercado.md](docs/07_riesgo_de_mercado.md) |

## Notebooks

| Clase | Notebook | Tema |
|---|---|---|
| 1 | `clase1_usdmxn_volatilidad.ipynb` | Rendimientos, volatilidad y anualización |
| 2 | `clase2_funciones_ciclos.ipynb` | Funciones, ciclos y tasa libre de riesgo |
| 3 | `clase3_graficas_distribucion.ipynb` | Gráficas, volatilidad móvil y dimensionamiento por volatilidad |
| 4 | `clase4_normal_colas_gordas.ipynb` | Normal, curtosis y colas gordas |
| 5 | `clase5_cruce_promedios.ipynb` | Cruce de promedios móviles con costos |
| 6 | `clase6_esperanza_varianza.ipynb` | Esperanza y varianza (didáctica) |
| 7 | `clase7_condicional_bayes.ipynb` | Probabilidad condicional y Bayes (didáctica) |
| 8 | `clase8_distribuciones_tcl.ipynb` | Binomial, ley de los grandes números y TCL (didáctica) |
| 9 | `clase9_hipotesis_confianza.ipynb` | Pruebas de hipótesis e intervalos de confianza |
| 10 | `clase10_probabilidad_entrevistas.ipynb` | Problemas de probabilidad de entrevista (didáctica) |
| 11 | `clase11_algebra_lineal.ipynb` | Portafolios con álgebra lineal |
| 12 | `clase12_valores_propios_pca.ipynb` | Valores propios y PCA |
| 13 | `clase13_calculo_optimizacion.ipynb` | Derivadas, varianza mínima y gradiente descendente |
| 14 | `clase14_regresion_lineal.ipynb` | Regresión lineal y errores robustos |
| 15 | `clase15_regresion_multiple_regularizacion.ipynb` | Regresión múltiple, ridge y lasso |
| 16 | `clase16_series_de_tiempo.ipynb` | Estacionariedad, ACF, PACF y ARMA |
| 17 | `clase17_ewma_garch.ipynb` | EWMA, GARCH y GJR |
| 18 | `clase18_pruebas_multiples.ipynb` | Pruebas múltiples y falsos positivos |
| 19 | `clase19_walk_forward.ipynb` | Validación hacia adelante (walk forward) |
| 20 | `clase20_portafolios_esquina.ipynb` | Portafolios de mínima varianza con restricciones |
| 21 | `clase21_markowitz_shrinkage.ipynb` | Máximo Sharpe, error de estimación y shrinkage |
| 22 | `clase22_largo_corto_vol_objetivo.ipynb` | Posiciones largas y cortas con volatilidad objetivo |
| 23 | `clase23_momentum_fx.ipynb` | Momentum en divisas con costos |
| 24 | `clase24_fuga_y_combinar_senales.ipynb` | Fuga de información y combinación de señales |
| 25 | `clase25_carry_fx.ipynb` | Carry en divisas: diferencial de tasas |
| 26 | `clase26_gestion_riesgo_carry.ipynb` | Gestión de riesgo del carry: volatilidad objetivo y reducción tras caídas |
| 27 | `clase27_validacion_reglas_riesgo.ipynb` | Validación hacia adelante de las reglas de riesgo del carry |
| 28 | `clase28_valor_tipo_cambio_real.ipynb` | Valor en divisas: tipo de cambio real contra su promedio de 5 años |
| 29 | `clase29_valor_usdmxn.ipynb` | Valor en USD/MXN con inflación completa: tipo de cambio real, vida media, regresión a 12 meses y regla de valor |
| 30 | `clase30_cuando_falla_valor.ipynb` | Cuándo falla la regla de valor de USD/MXN: caídas, zona neutral, tamaño por volatilidad, validación hacia adelante y costos |
| 31 | `clase31_var_usdmxn.ipynb` | VaR y expected shortfall de una posición de 500 mil USD: histórico, paramétrico con EWMA y Monte Carlo con t de Student |
| 32 | `clase32_expected_shortfall.ipynb` | Expected shortfall a fondo: subaditividad, ES normal, t e histórico, error de estimación y riesgo de una cartera de USD/MXN y USD/BRL |
| 33 | `clase33_backtesting_estres.ipynb` | Backtesting del VaR (Kupiec, independencia de Christoffersen y semáforo de Basilea) de cuatro métodos y pruebas de estrés históricas, hipotéticas e inversas de una posición de 500 mil USD |

## Lo más importante que encontré

* Los rendimientos de USD/MXN tienen colas gordas: 16 días a más de 3 desviaciones contra 3.4 esperados si fuera normal (curtosis en exceso de 3.81).
* Más de la mitad del movimiento conjunto de USD/MXN, USD/JPY y USD/EUR es un solo factor dólar (56.9% en el primer componente del PCA).
* La volatilidad se agrupa en rachas y un GARCH(1,1) con t de Student las captura: los residuos estandarizados al cuadrado ya no muestran autocorrelación (Ljung Box, p de 0.55). Fuera de muestra, GARCH tuvo el mejor QLIKE, aunque su ventaja sobre EWMA es pequeña.
* No encontré una estrategia de cruce de promedios con ventaja demostrable. Con una familia de 30 cruces, ninguna pasó el 5% ni siquiera sin corregir por pruebas múltiples.
* En la validación hacia adelante, elegir con el Sharpe pasado no le ganó al promedio de la familia: con 12 pliegues, la elegida pasó de un Sharpe de 1.15 dentro de muestra a menos 0.06 fuera, contra 0.19 del promedio de las 30.
* Con seis pares de divisas contra el dólar, un portafolio de mínima varianza tuvo volatilidad realizada fuera de muestra de 5.4%, contra 6.1% de pesos iguales, pero concentró casi la mitad en USD/CAD, y al prohibir las ventas en corto 2 de 6 pesos quedaron en cero (solución de esquina). Es una sola partición, así que la diferencia es una pista y no una prueba.
* Un optimizador de máximo Sharpe sin encoger los rendimientos puso 93.5% en USD/JPY y pasó de un Sharpe de 1.03 dentro de muestra a 0.01 fuera. Los rendimientos esperados se estiman con mucho más error que la covarianza, y en una simulación ningún método ganó siempre.
* Con posiciones largas y cortas y una volatilidad objetivo de 8%, la volatilidad objetivo se cumplió dentro de muestra y fuera quedó entre 7.3% y 7.6%. El Sharpe fuera de muestra de las cuatro carteras fue de menos 0.61 a 0.08, con un error estándar de 0.73, así que no hay evidencia de que una supere a otra, y el largo y corto usó 2.3 veces de exposición bruta.
* Una señal de momentum de precio (ventanas de 21 a 252 días, escalada por volatilidad) en los seis pares no mostró evidencia de ventaja entre 2021 y 2026: los Sharpe antes de costos fueron de menos 0.33 a 0.21 con un error estándar de 0.44, y los costos supuestos de 1 a 10 puntos base lo empeoraron. La referencia de siempre largo dólar tuvo un Sharpe de 0.50, también sin significancia. Con cinco años y seis pares, el experimento solo detecta ventajas grandes.
* Una fuga de información (usar la señal del mismo día) infla un resultado hasta volverlo irreconocible: con una señal de 5 días, el Sharpe pasó de menos 0.03 a 10.90, y una prueba de control con datos remuestreados dio 2.14 con trampa contra menos 0.02 con rezago. Combinar tres señales de precio (momentum de 126 días, reversión de 5 días y reversión de 504 días) redujo la volatilidad, pero no creó ventaja: ninguna señal fue significativa (error estándar del Sharpe de 0.49) y la combinada tuvo un Sharpe de menos 0.24.
* Al sumar el diferencial de tasas (carry) a los seis pares contra el dólar, una señal de carry (largo la moneda con tasa más alta) tuvo un Sharpe de 0.94 entre 2022 y 2026 (t de 1.93, p de 0.054 y 0.163 con Bonferroni), casi todo por intereses (3.74% anual contra 0.63% del precio). Fue la señal con mejor resultado del bloque, pero no alcanza significancia al corregir por pruebas múltiples, y tiene asimetría negativa (menos 0.77): muchos meses chicos a favor y pocos meses grandes en contra. Combinarla con el momentum la empeoró (Sharpe de 0.13), porque el momentum tuvo un Sharpe de menos 0.60.
* Dos reglas de riesgo sobre el carry redujeron las pérdidas grandes: apalancar según la volatilidad reciente de la cartera (objetivo de 4.5%) subió el Sharpe de 0.94 a 1.11 y llevó la asimetría de menos 0.77 a menos 0.27, y reducir a la mitad la exposición tras una caída de 3% bajó la caída máxima de menos 7.43% a menos 5.49% a cambio de rendimiento. La mejora del Sharpe de la primera no se distingue de cero (diferencia de 0.17, intervalo de 95% de menos 0.04 a 0.35), aunque un control con el apalancamiento mezclado al azar sí favorece el momento en que reduce el riesgo (1% del azar iguala el Sharpe real).
* Con una familia de 19 reglas de riesgo sobre el carry, las de volatilidad objetivo con reacción más rápida (lambda de 0.90) tuvieron el mejor Sharpe (1.18 contra 0.94 sin regla), pero con Bonferroni de 19 pruebas el p de la mejor es 0.295, y el mejor Sharpe de 19 estrategias sin ventaja ya promedia 0.89 por azar. En validación hacia adelante, elegir con el pasado escogió siempre la misma regla y obtuvo un Sharpe fuera de muestra de 1.09 contra 0.93 sin regla, una diferencia menor que el error estándar (0.56).
* Una señal de valor (tipo de cambio real contra su promedio de 60 meses: largo dólar si está barato y corto si está caro) no mostró ventaja entre 2022 y 2026: Sharpe de menos 0.27 (t de menos 0.49, p de 0.62, error estándar de 0.49), y en un control con las señales repartidas al azar entre pares el 98% de los repartos tuvo un Sharpe igual o mayor (promedio de 0.54). Solo con precio (sin intereses) el Sharpe es 0.13, porque la señal quedó larga en dólares contra MXN y BRL, que pagan carry negativo. Su correlación con el carry es de menos 0.55: combinados, la volatilidad baja de 4.67% a 2.28% y la caída máxima de menos 7.43% a menos 3.33%, pero el Sharpe baja de 0.94 a 0.47. Solo la inflación de Estados Unidos y la zona euro está completa: para MXN, JPY, GBP, CAD y BRL se prolongó entre 18 y 64 meses, así que el resultado, y en particular el de USD/JPY, es poco confiable.
* Con inflación completa de México (INPC del INEGI) y Estados Unidos (CPI) de 1995 a 2026, el tipo de cambio real de USD/MXN estaba en octubre de 2026 a menos 2.6% de su promedio de 5 años (más 3.9% en logaritmos, unos 4.0% como porcentaje simple, con el cierre del 30 de noviembre), dentro de lo normal (la mitad central de los meses va de menos 4.9% a más 6.7%). Su vida media es de 2.1 años. La desviación explica poco el cambio de los 12 meses siguientes (pendiente de menos 0.24, t de menos 1.85, R2 de 5.6%) y la relación se debilitó desde 2010 (t de menos 0.96). Cuando el dólar estaba barato, el USD/MXN subió 6.5% en 12 meses y 72% de las veces, contra 55% del total. Una regla de valor (comprar dólares si está barato y venderlos si está caro) tuvo un Sharpe de 0.46 (t de 2.40, p de 0.017, error estándar de 0.19) contra 0.28 de siempre largo dólar y ninguno de 2,000 giros al azar la igualó, pero con 5 ventanas y Bonferroni el p de la ventana de 60 meses es 0.085, y la caída máxima fue de menos 33.9%. Con la inflación completa, la desviación de menos 9.0% de la clase 28 resultó ser un efecto de la inflación prolongada.
* La regla de valor de USD/MXN (comprar dólares si están baratos y venderlos si están caros) tuvo una caída máxima de menos 33.9% que duró 70 meses (de noviembre de 2014 a octubre de 2020), una segunda de menos 18.8% (julio de 2022 a noviembre de 2024) y una tercera de menos 12.5% que sigue sin recuperarse (desde mayo de 2025). Sus 5 peores meses fueron todos vendiendo dólares justo antes de que el USD/MXN subiera entre 6.4% y 9.1%. Ninguna mejora ayudó: la zona neutral baja el Sharpe de 0.46 a 0.35 (umbral de 2.5%) y 0.23 (5%) con casi la misma caída máxima, y escalar la posición por volatilidad lo baja a 0.39 y empeora la caída a menos 41.0%. Entre 2010 y 2026 la regla base tiene Sharpe de 0.44 (p de 0.074) contra 0.24 de siempre largo dólar, y escoger el umbral cada año con el pasado da 0.39. Los costos casi no importan (Sharpe de 0.463 con 5 puntos base).
* Para una posición de 500 mil dólares (9.85 millones de pesos de exposición con el USD/MXN en 19.69) y datos diarios de 2000 a 2026, el VaR histórico al 99% a 1 día es de 171 mil pesos si estás largo en dólares y 195 mil si estás corto, y el expected shortfall de 232 mil y 295 mil. A 4 días (96 horas) el VaR al 99% es de 317 mil y 402 mil. La curtosis en exceso es de 10.9 y la asimetría de 0.84, así que el corto pierde más. El VaR normal con volatilidad EWMA (0.79% diaria hoy contra 0.59% de los últimos 2 años) da 181 mil, parecido al histórico, pero su expected shortfall (207 mil) queda por debajo del histórico. En una prueba día por día desde 2005 (5,717 días, 57 excepciones esperadas al 99%), la posición larga tuvo 1.00% de excepciones con el normal, 1.29% con el histórico de 500 días y 0.45% con una t de Student, y la corta 2.22%, 1.22% y 1.57%. Incluir 1995 (crisis del peso) lleva la curtosis a 33, y por eso se excluyó de la muestra principal.
* El expected shortfall (ES) promedia la cola y es coherente (el riesgo de una cartera no supera la suma de los riesgos individuales), mientras que el VaR puede romper esa regla: con dos bonos independientes que pierden 100 con probabilidad de 4%, el VaR al 95% de cada uno es 0 y el de la cartera es 100, y el ES pasa de 80 por bono a 103.2 de la cartera (menos que los 160 de la suma). En USD/MXN de 2000 a 2026 (500 mil USD), la razón ES entre VaR al 99% es de 1.15 con una normal, 1.42 con una t de Student (3.74 grados de libertad), 1.35 con el histórico largo y 1.51 con el corto, así que el ES normal (190 mil pesos) subestima el histórico (232 mil largo y 295 mil corto). El ES se estima con más error que el VaR: con un bootstrap el intervalo de 95% del ES al 99% de la posición corta mide 27% de la estimación contra 13% del VaR, y con los últimos 2 años (5 días en la cola) ambos son de 38% o más. En una cartera de 500 mil USD en USD/MXN y 500 mil USD en USD/BRL (2025 a 2026, correlación diaria de 0.48), estar largo en los dos diversifica poco (11% del ES al 95%) y estar largo en uno y corto en el otro diversifica 39%, aunque el 26 de octubre de 2026 (USD/BRL de más 8.4% en un día, sin comprobar con otra fuente) pone 85% del ES de esa cartera.
* El VaR al 99% a 1 día de USD/MXN, probado día por día desde 2005 (5,717 días, 57.2 fallas esperadas), solo pasó las pruebas de Kupiec, independencia y cobertura condicional en tres de ocho casos. El histórico de 500 días rechazó la independencia (la probabilidad de falla tras una falla fue de 6.8% en largo y 7.1% en corto, contra 1% esperado) y la cobertura en largo (1.29%, p de 0.032). El normal con EWMA pasó en largo (1.00%) y falló en corto (2.22%, p menor a 0.001). La t de Student con EWMA fue demasiado conservadora en largo (0.45%) y corta en corto (1.57%). La simulación histórica filtrada (rendimientos divididos entre la volatilidad EWMA de cada día y reescalados con la de hoy) pasó en las dos puntas, con 1.19% de fallas y p de Kupiec de 0.162. En el semáforo de Basilea (años calendario) el histórico tuvo años rojos en 2008 y 2016 (largo) y 2008 (corto), el normal corto uno en 2008, y la simulación filtrada ninguno. En pruebas de estrés con 500 mil USD en corto, el mayor alza de 20 días hábiles costó 3.23 millones de pesos en 1995, 2.76 millones en 2008 y 3.24 millones en 2020 (14 a 17 veces el VaR de 1 día de 195 mil pesos); un alza instantánea de 10% costaría 985 mil (5 veces el VaR), y un límite de 500 mil pesos se alcanza con un alza de 5.1% (USD/MXN en 20.69), que ocurrió en 5.65% de las ventanas de 20 días de 2000 a 2026.

## Cómo correr los notebooks

1. Abre el notebook en Google Colab.
2. Si usa `arch` (clase 17), agrega `!pip install arch` en la primera celda.
3. Usa "Reiniciar sesión y ejecutar todo" para evitar celdas fuera de orden.
4. Los datos se descargan de Yahoo Finance con `yfinance`, así que los números pueden cambiar un poco si Yahoo corrige datos históricos.
5. Las clases 28 a 33 no descargan datos: piden subir a Colab sus archivos CSV (por ejemplo `usdmxn_diario.csv` en las clases 31 a 33, y `pares_2025_2026.csv` en la 32).

## Limitaciones generales

* No hay una estrategia con ventaja demostrada. Los resultados son de aprendizaje.
* Las pruebas fuera de muestra son de una sola partición o de pocas ventanas, y los periodos de prueba son cortos, así que el Sharpe y las volatilidades tienen un margen de error grande.
* Casi todas las pruebas de las primeras clases no están corregidas por pruebas múltiples.
* Los rendimientos de las carteras de las clases 20 a 23 son solo de precio, sin carry (diferencial de tasas), que en divisas es una parte grande del rendimiento, y los costos de la clase 23 son un supuesto.
* Las clases 6, 7, 8 y 10 son ejercicios didácticos sin datos de mercado.
* Las limitaciones detalladas de cada clase están en los documentos de `docs/`.
* Los rendimientos de las carteras de las clases 20 a 24 son solo de precio, sin carry, y el carry de las clases 25 y 26 se aproxima con tasas de corto plazo mensuales de distintas fuentes (no con puntos forward). Los costos de las clases 23 a 26 son un supuesto.
* La señal de valor de la clase 28 usa inflación prolongada artificialmente para cinco de seis monedas (de 18 a 64 meses), con lo que sus resultados por par, sobre todo el del yen, no son confiables.
* El estudio de la clase 29 usa un solo par (USD/MXN) con 25 periodos de 12 meses sin traslape, el carry se aproxima con Cetes a 28 días y T-bill a 3 meses (distintas bases) y no hay costos de operación.
* En la clase 30 la ventaja de la regla de valor entre 2010 y 2026 no pasa 5% (p de 0.074), las mejoras se probaron con pocos umbrales definidos antes de ver resultados y los costos son supuestos.
* La clase 31 supone una posición fija de 500 mil dólares sin cobertura ni límites intradía, usa rendimientos diarios de cierre (no de 96 horas reales), sus rendimientos de 4 días se traslapan, el Monte Carlo usa una t simétrica con días independientes y la prueba de excepciones es un adelanto sin prueba estadística formal (formalizada en la clase 33).
* La clase 32 mide la cartera de dos posiciones solo con 492 días (de 2025 a 2026) y al 95%, el bootstrap supone días independientes (el intervalo real es más ancho), las pérdidas se miden en dólares con una aproximación y el día de más 8.4% del USD/BRL (26 de octubre de 2026) no se comprobó con otra fuente.
* La clase 33 prueba el VaR solo a 1 día y al 99%, con una sola serie de USD/MXN, y la prueba de independencia solo mira fallas en días consecutivos; los episodios de estrés son seis ventanas elegidas por mí (no un conjunto completo de crisis), el día de menos 14.3% de marzo de 1995 no se comprobó con otra fuente y la simulación filtrada usa la misma ventana de 500 días y el mismo lambda de 0.94 en todo el periodo, sin optimizarlos.

## Próximos pasos

Probar el VaR a 4 días y con otros niveles, medir el carry con puntos forward reales, usar el tipo de cambio real efectivo (contra una canasta), repetir el estudio de valor en un panel de monedas emergentes con inflación completa, buscar una forma de cubrir el riesgo de la regla cuando está vendiendo dólares caros y elegir el parámetro de encogimiento con validación hacia adelante.

## Aviso

Proyecto educativo con datos públicos. No es recomendación de inversión.

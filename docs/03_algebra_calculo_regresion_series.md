# Bloque 3: Álgebra, cálculo, regresión y series de tiempo (clases 11 a 16, 35 a 44)

[Volver al README](../README.md)

## Qué hace

* Calcula rendimientos y varianza de portafolios con producto punto, matrices y la matriz de covarianza, y mide la diversificación de un portafolio de tres pares de divisas.
* Aplica valores propios y análisis de componentes principales (PCA) a la correlación de tres pares de divisas para encontrar los factores que mueven a los tres a la vez, comprueba la lectura de cada componente contra combinaciones sencillas de los pares y revisa los días más extremos del segundo componente.
* Calcula derivadas por acercamientos, encuentra el portafolio de varianza mínima de dos activos, ajusta una línea por mínimos cuadrados (pendiente y constante) y aplica gradiente descendente a una función sencilla.
* Ajusta regresiones lineales con `statsmodels`: valores ajustados, residuos, R cuadrado, errores estándar, estadístico t e intervalos de confianza de la pendiente y la constante. Compara errores estándar clásicos y robustos en una regresión de los rendimientos de USD/MXN contra USD/JPY, revisa los supuestos con los residuos y estima por barajado cuántas veces sale una relación significativa cuando no hay ninguna.
* Ajusta una regresión múltiple de los rendimientos de USD/MXN contra otros cinco pares de divisas, mide la multicolinealidad con el VIF, compara el R cuadrado con el ajustado y evalúa mínimos cuadrados, ridge y lasso entrenando con el pasado y probando con el futuro.
* Analiza la memoria de una serie de tiempo: prueba de estacionariedad (Dickey Fuller aumentada) del precio y de los rendimientos de USD/MXN, autocorrelación (ACF y PACF) con su banda de significancia, prueba de Ljung Box, comparación de modelos ARMA por AIC y BIC, y una prueba de un AR(1) entrenado con el 70% más antiguo de los datos y evaluado en el 30% más reciente.

## Contenido

* `clase11_algebra_lineal.ipynb`: álgebra lineal con `numpy`. Rendimiento de un portafolio como producto punto y matriz por vector, varianza de un portafolio de dos activos con la matriz de covarianza, y un ejemplo con datos reales de tres pares de divisas (USD/MXN, USD/JPY y USD/EUR) que compara la volatilidad del portafolio con el promedio simple de las volatilidades.
* `clase12_valores_propios_pca.ipynb`: valores y vectores propios con ejemplos a mano comprobados en `numpy`, y PCA sobre la matriz de correlación de los rendimientos diarios de USD/MXN, USD/JPY y USD/EUR (octubre de 2020 a octubre de 2026). El primer componente explica 56.9% de la varianza y es un factor dólar (los tres pares con el mismo signo). El segundo explica 28.8% y contrasta al peso (peso 0.78) contra el yen (peso menos 0.63), con el euro casi sin participar. El tercero explica 14.3% y contrasta al euro contra el yen y el peso. También descompone el aporte del peso y del yen en los ocho días más extremos del segundo componente.
* `clase13_calculo_optimizacion.ipynb`: cálculo y optimización con `numpy`. La derivada como pendiente por acercamientos (11, 10.1, 10.01 y 10.001 para x al cuadrado en x igual a 5), portafolio de varianza mínima de dos activos sin correlación con volatilidades de 10% y 20% (80% en el activo tranquilo y volatilidad de 8.94%), mínimos cuadrados con tres puntos de ejemplo (pendiente 1.64 por el origen, y 1.5 con constante 0.33), gradiente descendente que converge a 2 en el mínimo de x al cuadrado menos 4x más 5, y el cálculo de la pendiente y la correlación de los rendimientos diarios de USD/MXN contra USD/JPY.
* `clase14_regresion_lineal.ipynb`: regresión lineal con `statsmodels`. Ejemplo de tres puntos comprobado a mano (constante 0.33, pendiente 1.5, R cuadrado 0.96, estadístico t cercano a 5.2 con p-valor de unos 0.12 e intervalo de 95% de la pendiente de menos 2.17 a 5.17, que incluye el cero porque solo hay un grado de libertad). También incluye la regresión de los rendimientos diarios de USD/MXN contra USD/JPY con errores estándar clásicos y robustos (HAC), la revisión de autocorrelación y curtosis de los residuos, y una prueba de barajado para estimar la tasa de falsos positivos.
* `clase15_regresion_multiple_regularizacion.ipynb`: regresión múltiple, multicolinealidad y regularización con `statsmodels` y `scikit-learn`. Ejemplos a mano (predicción de 1.7 y residuo de menos 0.2 con dos variables; pendientes de ridge de 1.643, 1.533, 1.095 y 0.821 y de lasso de 1.643, 1.143, 0.571 y 0 según la penalización, con tres puntos de ejemplo). Simulación de puro ruido con 20 datos y 15 variables para comparar el R cuadrado con el ajustado, regresión de los rendimientos diarios de USD/MXN contra USD/JPY, USD/EUR, USD/GBP, USD/CAD y USD/BRL con VIF y errores robustos, y comparación de mínimos cuadrados, ridge y lasso con entrenamiento en el 70% más antiguo de los datos y prueba en el 30% más reciente.
* `clase16_series_de_tiempo.ipynb`: series de tiempo con `statsmodels`. Ejemplos a mano (cambios diarios de 0.5, menos 0.2 y 0.6 con promedio 0.3; ACF teórica de un AR(1) con phi de 0.5 de 0.5, 0.25, 0.125 y 0.0625; ACF de un MA(1) con theta de 0.6 de 0.441; AIC de 204 contra 206 entre dos modelos de ejemplo; rango de 17.80 a 19.20 a 10 días con precio supuesto de 18.50 y volatilidad diaria supuesta de 0.6%). Simulación de un AR(1) para ver cómo se ven la ACF y la PACF, prueba de Dickey Fuller aumentada del precio y de los rendimientos de USD/MXN, ACF y PACF de los rendimientos y de sus cuadrados, prueba de Ljung Box, comparación de modelos ARMA con p y q de 0 a 2 por AIC y BIC, y prueba hacia adelante de un AR(1) con entrenamiento en el 70% más antiguo de los datos y prueba en el 30% más reciente.

## Qué aprendí

* El rendimiento de un portafolio es el producto punto de los pesos con los rendimientos, y una matriz por el vector de pesos da la serie completa de rendimientos diarios de una sola vez.
* La varianza de un portafolio depende de las varianzas y de las correlaciones: con correlación 1 no hay diversificación, con correlación 0 la volatilidad de dos activos iguales baja a la raíz de 2 veces menos, y con correlación menos 1 el riesgo puede cancelarse. En forma de matriz es `w @ cov @ w`.
* Con correlaciones menores que 1, la volatilidad de un portafolio resulta menor que el promedio simple de las volatilidades de sus activos.
* Un vector propio es una dirección que una matriz solo estira, y el valor propio es el factor de estiramiento. En una matriz de covarianza o correlación, los vectores propios son combinaciones independientes de activos y los valores propios indican cuánta varianza tiene cada una. Los valores propios de una matriz de correlación suman el número de activos.
* En tres pares de divisas contra el dólar, más de la mitad del movimiento conjunto es un solo factor (56.9%) y dos componentes explican casi 86%, así que agregar más pares contra el dólar diversifica menos de lo que parece.
* PCA da números y no nombres: el nombre de cada componente sale de leer el patrón de sus pesos (mismo signo, signos opuestos, pesos cerca de cero). Comprobar esa lectura contra combinaciones sencillas de los pares confirma que se leyó bien, pero no prueba la explicación económica.
* Un componente que parece un contraste entre dos monedas puede estar dominado por una sola. El segundo componente le da el mayor peso al peso mexicano, así que movimientos grandes del peso por su cuenta también lo activan. Descomponer el aporte de cada par en los días extremos permite distinguir un contraste real de un movimiento de una sola moneda.
* La derivada es la pendiente de una función en un punto, y la delta de una posición es la derivada de su valor respecto al precio. Para encontrar un mínimo se iguala la derivada a cero y se despeja.
* El portafolio de varianza mínima de dos activos sin correlación, con volatilidades de 10% y 20%, pone 80% en el activo tranquilo y tiene una volatilidad de 8.94%, menor que la del activo más tranquilo por sí solo.
* Mínimos cuadrados busca la línea que minimiza la suma de los errores al cuadrado. La pendiente mide cuánto cambia una variable por cada unidad que cambia la otra, y la constante es el valor promedio que queda sin explicar por esa pendiente. La pendiente es la covarianza entre ambas dividida entre la varianza de la variable explicativa, o también la correlación por el cociente de volatilidades. Forzar la línea a pasar por el origen cambia la pendiente.
* El gradiente descendente llega al mínimo caminando en contra de la pendiente. Con una tasa de aprendizaje grande rebota sin llegar, y con una chica avanza muy lento.
* Una pendiente alta entre dos series dice que se mueven juntas, no que una cause a la otra.
* Cada punto deja un residuo (el valor real menos el ajustado). Con constante, los residuos suman cero y la línea de mínimos cuadrados minimiza la suma de sus cuadrados. Como los errores van al cuadrado, un solo dato extremo puede mover mucho la línea.
* El R cuadrado mide qué fracción de los movimientos de la variable explicada queda cubierta por la línea, y con una sola variable explicativa es la correlación al cuadrado. Con rendimientos diarios suele ser bajo, y eso no significa que la relación sea inútil.
* El estadístico t de la pendiente es la pendiente entre su error estándar, la misma lógica de la clase 9. Con pocos datos el valor crítico es mucho mayor que 2 (con tres puntos es 12.7), y significativo no es lo mismo que importante: con muchos datos una pendiente pequeña puede ser significativa y explicar casi nada.
* En series de mercado conviene regresar rendimientos y no precios, para evitar relaciones espurias, y usar errores estándar robustos, porque la volatilidad en rachas y las colas gordas vuelven optimistas los errores clásicos.
* En una regresión múltiple, cada pendiente dice cuánto cambia la variable explicada cuando cambia esa variable y las demás se mantienen fijas, y casi nunca coincide con la pendiente de una regresión sencilla con esa variable sola.
* La multicolinealidad ocurre cuando dos variables explicativas dicen casi lo mismo: las predicciones pueden seguir bien, pero las pendientes individuales se vuelven inestables y los errores estándar se inflan. El VIF la mide (1 entre 1 menos el R cuadrado de regresar esa variable contra las demás), y arriba de 5 o de 10 hay alerta.
* Agregar variables siempre sube el R cuadrado de entrenamiento, aunque sean ruido. Con 20 datos y 15 variables de puro ruido se espera un R cuadrado cercano a 0.79 y un R cuadrado ajustado cercano a cero.
* Ridge y lasso penalizan las pendientes grandes para frenar el sobreajuste: ridge las encoge sin llegar a cero y lasso lleva algunas exactamente a cero. La fuerza de la penalización se elige validando hacia adelante, con el pasado para entrenar y el futuro para probar, y las variables se estandarizan antes de aplicarla.
* La regularización no crea señal: si las variables no sirven, solo hace que el modelo falle de forma más discreta. Un R cuadrado de prueba negativo significa que el modelo predice peor que el promedio, y es un resultado honesto.
* Una serie es estacionaria cuando su promedio, su dispersión y su relación con el pasado no cambian con el tiempo. El precio de USD/MXN se comporta como una caminata aleatoria y no lo es, así que se trabaja con los cambios diarios, que ya se acercan a la estacionariedad. Diferenciar de más mete una autocorrelación negativa falsa.
* La ACF mide la correlación de la serie con su propio pasado, y la PACF hace lo mismo quitando el efecto de los días de en medio. En un AR(1) con phi de 0.5, la ACF decae (0.5, 0.25, 0.125) y la PACF se corta después del primer rezago; en un MA ocurre al revés. Ese patrón sirve para identificar el modelo.
* Un AR pronostica con el pasado de la serie y su efecto se apaga hacia el promedio (con phi de 0.5, un valor de 2 pronostica 1, 0.5 y 0.25 a uno, dos y tres días), mientras que un MA solo recuerda los sustos de los últimos q días. ARIMA aplica un ARMA después de diferenciar, y el AIC y el BIC comparan modelos penalizando los parámetros extra: la mejora en el ajuste tiene que justificar los parámetros adicionales.
* La banda de significancia de la autocorrelación (más o menos 1.96 entre la raíz de n) supone datos independientes, algo que los rendimientos con colas gordas y volatilidad en rachas no cumplen del todo, así que sirve como guía aproximada.
* Para un precio que se comporta como caminata aleatoria, el mejor pronóstico a cualquier plazo es el precio de hoy, y la incertidumbre crece con la raíz del plazo. Ser estacionaria no hace que una serie sea predecible: puede tener muy poca estructura aprovechable.

## Conclusión de la clase 14

La regresión lineal ajusta la línea que minimiza la suma de los errores al cuadrado. La pendiente dice cuánto se mueve y cuando se mueve x, y la constante (el alfa) es lo que queda sin explicar por esa relación. Cada punto deja un residuo, y el R cuadrado mide qué fracción de los movimientos explica la línea, que con rendimientos diarios suele ser baja. Para saber si la pendiente o la constante se distinguen de cero se usa el estadístico t, la misma lógica de la clase 9, pero con pocos datos el corte de 2 no vale, y con series de mercado conviene regresar rendimientos y usar errores robustos, porque la volatilidad en rachas y las colas gordas vuelven optimistas los errores clásicos. Significativo no es lo mismo que importante, y una pendiente alta dice que dos series se mueven juntas, no que una cause a la otra.

## Conclusión de la clase 15

La regresión múltiple explica una variable con varias a la vez, y cada pendiente se lee manteniendo las demás fijas. Cuando dos variables explicativas se parecen demasiado, aparece la multicolinealidad: las predicciones pueden seguir bien, pero las pendientes individuales se vuelven inestables y sus errores estándar crecen, algo que el VIF permite medir. Agregar variables siempre mejora el ajuste dentro de la muestra, aunque sean puro ruido, así que el R cuadrado de entrenamiento engaña y hay que mirar el ajustado y, sobre todo, el desempeño hacia adelante. Ridge y lasso frenan el sobreajuste penalizando las pendientes grandes, con ridge encogiéndolas y lasso llevando algunas a cero, pero no crean señal donde no la hay. Con series de mercado, la penalización se elige entrenando con el pasado y probando con el futuro, y probar muchos modelos para quedarse con el mejor reintroduce el sesgo de selección.

## Conclusión de la clase 16

Las series de tiempo se estudian después de volverlas estacionarias: el precio de USD/MXN deriva como una caminata aleatoria, así que se analizan sus cambios diarios, que ya se acercan a un nivel estable. La autocorrelación (ACF) y la autocorrelación parcial (PACF) miden la memoria de la serie, y el patrón de cuál decae poco a poco y cuál se corta en cierto rezago sugiere si conviene un modelo AR, uno MA o una mezcla. ARIMA combina esos modelos con la diferenciación, y el AIC y el BIC ayudan a elegir entre ellos castigando los parámetros innecesarios. En rendimientos diarios de divisas la memoria suele ser mínima, y estar dentro de una banda de significancia no garantiza que una predicción sirva después de costos, mientras que la dispersión de los rendimientos sí tiene estructura, algo que se modela con GARCH. Probar varios modelos y quedarse con el de mejor ajuste vuelve a introducir el sesgo de selección, y la banda de significancia y las pruebas de residuos son aproximadas cuando hay colas gordas y volatilidad en rachas.

## Resultados de la clase 12

PCA sobre la matriz de correlación de los rendimientos diarios de USD/MXN, USD/JPY y USD/EUR (cotizado como dólares por euro invertido, para que los tres sean unidades de moneda extranjera por dólar), del 7 de octubre de 2020 al 21 de octubre de 2026. El signo global de cada componente es arbitrario.

| Componente | Varianza explicada | Peso EUR | Peso JPY | Peso MXN | Lectura |
|---|---|---|---|---|---|
| 1 | 56.9% | menos 0.67 | menos 0.56 | menos 0.49 | Factor dólar: los tres pares se mueven juntos |
| 2 | 28.8% | menos 0.05 | menos 0.63 | 0.78 | Contraste entre peso y yen, dominado por el peso, con el euro casi fuera |
| 3 | 14.3% | menos 0.74 | 0.54 | 0.39 | Euro contra yen y peso |

El puntaje diario del primer componente tiene una correlación de menos 1.0 (el signo es arbitrario) con el promedio de los tres pares estandarizados, y el del segundo tiene 0.99 con la diferencia entre el peso y el yen. Esto confirma la lectura de los pesos, pero no prueba la explicación económica de los componentes.

Los ocho días con mayor valor absoluto del segundo componente son el 5 de agosto de 2024, el 4 de junio de 2024, el 14 de marzo de 2023, el 7 y 11 de abril de 2025, el 4 de febrero de 2025, el 9 de agosto de 2024 y el 10 de abril de 2025. Las fechas se asociaron con episodios de estrés de mercado a partir de memoria y no se contrastaron con una fuente de noticias. En 7 de los 8 días el peso y el yen se movieron en direcciones opuestas, y en 5 el yen aportó una parte importante del valor. En los otros 3 (4 de junio de 2024, 7 de abril de 2025 y 4 de febrero de 2025) el valor lo explica sobre todo el peso. El componente es por tanto un contraste entre peso y yen dominado por el peso, y la explicación económica (aversión al riesgo) sigue siendo una hipótesis.

## Limitaciones

* En la clase 11, la matriz de covarianza se estima con datos históricos y supone que las correlaciones son estables. En épocas de estrés las correlaciones suelen subir, así que la diversificación observada en periodos tranquilos puede sobrestimar la real. Los tres pares de divisas son un ejemplo didáctico de pocos activos y no un portafolio optimizado.
* En la clase 12, el PCA usa solo tres activos y un periodo específico, así que los componentes pueden cambiar con otros pares o con otras fechas. La comprobación de correlación casi perfecta es parcialmente circular, porque los componentes se construyen con los mismos tres pares. La lectura del segundo componente como aversión al riesgo es una hipótesis: las fechas extremas coinciden con episodios de estrés, pero no se verificaron con fuentes y en 3 de los 8 días el valor lo explica sobre todo el peso. Las fechas de Yahoo Finance pueden desfasarse respecto a la fecha del evento, así que la asociación con eventos es aproximada. El tercer componente explica poco y puede mezclar factores específicos con ruido. Como se usó la matriz de correlación, los porcentajes hablan de movimiento compartido y no de la varianza de un portafolio concreto.
* En la clase 13, los ejemplos de mínimos cuadrados usan tres puntos inventados para ilustrar el método y no dicen nada sobre mercados. El portafolio de varianza mínima usa volatilidades y correlación supuestas, y con datos reales dependería de una matriz de covarianza estimada con error.
* En la clase 14, el ejemplo de tres puntos es inventado y su inferencia tiene un solo grado de libertad. La regresión con datos reales es de una sola variable, supone una relación lineal y estable en el tiempo, y no se corrigió por cambios de régimen. Los errores estándar robustos corrigen en parte la volatilidad en rachas, pero no resuelven todos los problemas de los supuestos. Los resultados numéricos de la regresión de USD/MXN contra USD/JPY todavía no se incluyen en este README. La pendiente mide qué tanto se mueven juntos los dos pares y no causalidad.
* En la clase 15, los ejemplos de ridge y lasso usan tres puntos inventados y una penalización escrita de forma sencilla, y `scikit-learn` escala la penalización de otra manera, así que sus números no coinciden con los del ejemplo a mano. La regresión múltiple con datos reales usa cinco pares de divisas elegidos por conveniencia, sin pruebas formales de variables omitidas ni de estabilidad de las pendientes. La división de 70% y 30% es una sola partición, sin validación en varios periodos, y la elección de la penalización con pocos pliegues temporales es ruidosa. Los resultados numéricos con datos reales todavía no se incluyen en este README.
* En la clase 16, los ejemplos de ACF, PACF, MA, AIC y el rango a 10 días usan datos o parámetros inventados para ilustrar el método. La banda de significancia, la prueba de Ljung Box y la prueba de Dickey Fuller suponen condiciones que los rendimientos con colas gordas y volatilidad en rachas no cumplen del todo, así que sus resultados son aproximados. La comparación de modelos ARMA con p y q de 0 a 2 es una búsqueda entre nueve modelos y elegir el mejor introduce sesgo de selección, y la prueba hacia adelante del AR(1) usa una sola partición de 70% y 30%. Los resultados numéricos con datos reales todavía no se incluyen en este README.

Clase 35: VAR y causalidad de Granger entre USD/MXN, USD/BRL, DXY y oro
Qué hace
Arma una base diaria de cuatro series (USD/MXN, USD/BRL, índice dólar DXY y oro XAU/USD, más EUR/USD para un ejercicio) del 2 de enero de 2025 al 20 de noviembre de 2026, solo con los días en que existen las cinco (489 cierres, 488 rendimientos logarítmicos en %). El DXY y el oro terminan el 20 de noviembre aunque el USD/MXN llegue al 4 de diciembre.
Explica un VAR(1) con un ejemplo a mano de dos variables (matriz de coeficientes, pronóstico a uno y dos pasos, estabilidad por valores propios).
Muestra por qué se usan rendimientos: ADF en niveles y en rendimientos, Granger en niveles y una simulación de 2,000 pares de caminatas aleatorias independientes.
Elige rezagos con AIC, BIC y HQIC, ajusta el VAR(1) y revisa estabilidad, autocorrelación de residuos (Portmanteau con 10 rezagos) y R² de cada ecuación.
Hace las 12 pruebas de Granger entre las cuatro series, cada una condicionada en las otras dos variables, con error clásico y robusto (HC3), y corrige con Holm.
Mide el movimiento del mismo día (correlación de residuos) y calcula funciones de impulso respuesta y descomposición de varianza con Cholesky en dos órdenes distintos.
Simula el tamaño de la prueba (3,000 pares con normales y con GARCH t de 4 grados de libertad) y su poder (2,000 simulaciones con b de 0.05 a 0.20).
Hace una prueba fuera de muestra desde el 22 de diciembre de 2025 (238 días): re estima el VAR(1) cada día con los datos anteriores y compara contra pronosticar cero, la media y un AR(1), con RMSE, Diebold y Mariano (HAC de 5 rezagos), acierto de signo y R² fuera de muestra.
Revisa robustez: sin el 26 de octubre de 2026, con 2 y 5 rezagos y con rendimientos semanales en los 5 puntos de partida posibles.
Repite Granger sobre la volatilidad (log de |rendimiento| más 0.01) y calcula el pronóstico del VAR para el día siguiente al último dato.
Contenido
clase35_var_causalidad_granger.ipynb: usa statsmodels, scipy, numpy, pandas y matplotlib (no necesita instalar nada en Colab), con el archivo mercado_diario_2025_2026.csv (columnas fecha, usdmxn, usdbrl, dxy, eurusd, xauusd). Ejemplo a mano de un VAR(1) con coeficientes inventados (A de hoy igual a 0.30 por A de ayer más 0.40 por B de ayer, y B de hoy igual a 0.10 por A de ayer más 0.20 por B de ayer): con A de ayer en más 1% y B en menos 2% el pronóstico es A de menos 0.50% y B de menos 0.30%. Incluye dos ejercicios, uno guiado (cambiar DXY por EUR/USD) y uno por cuenta propia (plantar una señal con rezago y ver si la prueba la detecta).
Qué aprendí
Los rendimientos diarios no tienen casi estructura temporal entre mercados. El VAR(1) es estable (mayor módulo de los valores propios de 0.188), sus residuos no muestran autocorrelación (Portmanteau, p de 0.187) y el R² de cada ecuación es de 1.4% (USD/MXN), 3.3% (USD/BRL), 1.5% (DXY) y 1.2% (oro). AIC elige 1 rezago y BIC y HQIC eligen 0.
Nada ayuda a pronosticar el USD/MXN del día siguiente: los valores p hacia USD/MXN son 0.192 (DXY), 0.504 (oro) y 0.784 (USD/BRL). Dos de las 12 pruebas pasan 5% sin corregir (USD/MXN hacia DXY, p de 0.023, y USD/MXN hacia oro, p de 0.027; robustos 0.110 y 0.029), y con Holm quedan en 0.277 y 0.297. Por azar se esperaban 0.6 de 12.
Los dos aciertos tienen el sentido contrario a la historia de que el dólar global manda, y una posible explicación (cierres de distintas fuentes no sincronizados) no se pudo comprobar con estos datos. Con EUR/USD en lugar de DXY los dos aciertos cambian de pares (EUR/USD hacia USD/BRL, p de 0.027, y USD/MXN hacia oro, p de 0.037), y USD/MXN hacia EUR/USD da 0.071.
En niveles la prueba de Granger se equivoca: el DXY "ayuda" a pronosticar el USD/MXN con p de 0.043, y con caminatas aleatorias independientes rechaza 17.1% de las veces contra 5% nominal. La ADF no rechaza raíz unitaria en niveles (p de 0.086 a 0.346) y sí en rendimientos.
La relación entre mercados es del mismo día: la correlación de los residuos del VAR con USD/MXN es de 0.49 (USD/BRL), 0.40 (DXY) y menos 0.36 (oro). Con Cholesky, un choque de una desviación estándar del DXY mueve al USD/MXN 0.235% ese mismo día si el DXY va primero, y a 10 días la varianza del USD/MXN se explica 69.5% por sí mismo, 15.9% por el DXY y 14.5% por USD/BRL; con USD/MXN primero el efecto del mismo día es cero por construcción y se explica 99.6% por sí mismo. El orden es un supuesto, no un resultado.
El tamaño de la prueba con un rezago y 488 días es correcto: rechaza 4.8% (clásico) y 4.6% (HC3) con normales independientes, y 5.2% y 4.7% con GARCH t de 4 grados de libertad. El poder es bajo para efectos chicos: con Y(hoy) igual a b por X(ayer), la prueba detecta b de 0.05 (R² de 0.2%) el 22.0% de las veces, b de 0.10 (1%) el 60.6%, b de 0.15 (2.2%) el 87.4% y b de 0.20 (3.8%) el 96.5%. "No encontré nada" no equivale a "no hay nada" para efectos de R² menor a 1%.
Fuera de muestra el VAR no le gana a pronosticar cero: RMSE de 0.5988 contra 0.5909 (cero), 0.5939 (media) y 0.5952 (AR(1)). Diebold y Mariano del VAR contra cero da t de 1.05 (p de 0.292), contra la media p de 0.456 y contra AR(1) p de 0.309. Acierta el signo 119 de 238 días (50.0%, p binomial de 1.00) y su R² fuera de muestra contra la media es menos 1.7%. De la pérdida acumulada contra cero (2.23 en error cuadrático), 2.11 se acumuló entre septiembre y noviembre de 2026.
La robustez es mala para los pocos resultados que parecían algo. Sin el 26 de octubre de 2026 las conclusiones son iguales (USD/BRL hacia USD/MXN p de 0.701, DXY 0.170, oro 0.589). Con 2 rezagos aparece DXY hacia USD/MXN con p de 0.040, que con 5 rezagos pasa a 0.156. En semanal, USD/BRL hacia USD/MXN da p de 0.010 si se empieza a contar en el primer día, y 0.107, 0.260, 0.035 y 0.093 con los otros cuatro puntos de partida.
En volatilidad (log de |rendimiento| más 0.01) pasan 5% sin corregir dos de 12 pruebas (USD/MXN hacia DXY, p de 0.011, y USD/MXN hacia USD/BRL, p de 0.030) y con Holm el menor p queda en 0.127. La autocorrelación de |rendimiento| del USD/MXN en los primeros 5 rezagos es de 0.174, 0.202, 0.245, 0.148 y 0.144.
Con el último dato de las cuatro series (20 de noviembre de 2026, USD/MXN con más 0.405% y oro con menos 2.743%) el VAR pronostica un USD/MXN de menos 0.108% al día siguiente, 0.18 desviaciones del error (0.587%), lo que implicaría 57.3% de probabilidad de que baje, contra 50.0% de acierto de signo fuera de muestra.
Conclusión

Entre USD/MXN, USD/BRL, DXY y oro, en 2025 y 2026 los rendimientos del día anterior casi no ayudan a pronosticar los del día siguiente, y lo que parecía ayudar (USD/MXN hacia DXY y oro) no sobrevive la corrección por pruebas múltiples ni cambios chicos de especificación. La relación entre estos mercados ocurre el mismo día, y repartirla con Cholesky depende del orden elegido. Para la mesa, un VAR de rendimientos diarios no sirve para pronosticar el USD/MXN (no le gana a cero fuera de muestra), y la parte pronosticable de la volatilidad es la propia memoria del USD/MXN, que ya capturan GARCH y EGARCH. Con 488 días solo se descartan efectos de R² de 1% a 2% o más.

Resultados

Criterios de información del VAR (menor es mejor, 487 a 488 observaciones; el mínimo de cada columna con asterisco):

Rezagos	AIC	BIC	HQIC
0	menos 2.995	menos 2.960*	menos 2.981*
1	menos 3.033*	menos 2.859	menos 2.965
2	menos 3.013	menos 2.700	menos 2.890
3	menos 2.975	menos 2.523	menos 2.797

Coeficientes del VAR(1) (fila = variable explicada, columna = rezago de la variable que explica):

Explicada	USD/MXN	USD/BRL	DXY	Oro	R²
USD/MXN	menos 0.123	0.010	0.099	0.013	1.4%
USD/BRL	0.029	menos 0.195	0.171	menos 0.006	3.3%
DXY	0.085	0.003	menos 0.059	menos 0.004	1.5%
Oro	menos 0.320	0.038	0.243	menos 0.003	1.2%

Granger, valor p clásico (fila = explicada, columna = la que ayuda):

Explicada	USD/MXN	USD/BRL	DXY	Oro
USD/MXN	no aplica	0.784	0.192	0.504
USD/BRL	0.715	no aplica	0.117	0.826
DXY	0.023	0.901	no aplica	0.767
Oro	0.027	0.689	0.227	no aplica

Valor p robusto (HC3) de las mismas pruebas: USD/MXN explicada 0.792 (USD/BRL), 0.340 (DXY), 0.529 (oro); USD/BRL explicada 0.710, 0.256, 0.844; DXY explicada 0.110 (USD/MXN), 0.911 (USD/BRL), 0.763 (oro); oro explicada 0.029 (USD/MXN), 0.602 (USD/BRL), 0.281 (DXY). Con Holm sobre las 12 pruebas clásicas: USD/MXN hacia DXY 0.277, USD/MXN hacia oro 0.297 y el resto 1.000.

Impulso respuesta y descomposición de varianza del USD/MXN según el orden de Cholesky:

Orden	Respuesta de USD/MXN a un choque de 1 desv. est. del DXY (días 0, 1, 2)	Varianza de USD/MXN a 10 días explicada por sí mismo, DXY, USD/BRL, oro
DXY, USD/BRL, USD/MXN, oro	0.235%, 0.005%, 0.000%	69.5%, 15.9%, 14.5%, 0.1%
USD/MXN, USD/BRL, DXY, oro	0.000%, 0.031%, menos 0.004%	99.6%, 0.3%, 0.0%, 0.1%

Tamaño y poder de la prueba de Granger (un rezago, 488 días):

Caso	Clásica	Robusta (HC3)
Tamaño, normales independientes (3,000)	4.8%	4.6%
Tamaño, GARCH t independientes (3,000)	5.2%	4.7%
Poder con b de 0.05 (R² de 0.2%, 2,000)	22.0%	no calculado
Poder con b de 0.10 (R² de 1.0%)	60.6%	no calculado
Poder con b de 0.15 (R² de 2.2%)	87.4%	no calculado
Poder con b de 0.20 (R² de 3.8%)	96.5%	no calculado

Fuera de muestra, 238 días del 22 de diciembre de 2025 al 20 de noviembre de 2026:

Pronóstico	RMSE	Diebold y Mariano del VAR contra este (t, valor p)
Cero	0.5909	1.05, 0.292
Media histórica	0.5939	0.75, 0.456
AR(1)	0.5952	1.02, 0.309
VAR(1)	0.5988	no aplica

Robustez (valor p):

Revisión	USD/MXN hacia DXY	USD/MXN hacia oro	DXY hacia USD/MXN
Base (1 rezago)	0.023	0.027	0.192
Sin el 26 de octubre de 2026	0.012	0.045	0.170
2 rezagos	0.070	0.067	0.040
5 rezagos	0.049	0.080	0.156

Rendimientos semanales, USD/BRL hacia USD/MXN según el punto de partida (97 semanas, 96 en el último): 0.010, 0.107, 0.260, 0.035 y 0.093.

Granger sobre log de |rendimiento| más 0.01, valor p (fila = explicada, columna = la que ayuda):

Explicada	USD/MXN	USD/BRL	DXY	Oro
USD/MXN	no aplica	0.972	0.303	0.146
USD/BRL	0.030	no aplica	0.549	0.068
DXY	0.011	0.625	no aplica	0.394
Oro	0.322	0.968	0.187	no aplica
Limitaciones
Solo 488 días de 2025 a 2026, una sola etapa de mercado. No dice nada sobre lo que pasaría en una crisis.
Los cierres de cada serie vienen de descargas distintas y no son del mismo instante. Una relación con un día de retraso puede ser solo falta de sincronía.
Granger mide capacidad de pronóstico lineal y no causalidad económica. Una relación no lineal o que solo aparezca en ciertos regímenes no se vería.
Solo las 12 pruebas principales tienen corrección de Holm. Las pruebas de volatilidad, de otros rezagos, la semanal y las variantes con EUR/USD no están corregidas, y entre todas las que se corrieron en la clase se esperan varios falsos positivos.
El orden de Cholesky es un supuesto. Con dos órdenes distintos la conclusión cambia, y no se probaron los demás.
El poder se simuló con una sola forma de efecto (un rezago, X y ruido independientes con GARCH t), y con otra estructura sería distinto.
El día de más 8.4% del USD/BRL (26 de octubre de 2026) no se comprobó con otra fuente. El WTI no se usó porque su descarga solo tiene 25 días.
El pronóstico del VAR para el día siguiente es con el último dato común de las cuatro series (20 de noviembre de 2026) y no representa el mercado de hoy.

Clase 36: Cointegración, VECM y estrategias de pares
Qué hace
Explica cointegración con un ejemplo a mano (modelo de corrección de error con alfa de menos 0.25, brecha de 3, vida media de 2.41 periodos) y una simulación de 500 periodos que compara una pareja con correa contra dos caminatas independientes.
Prueba si el peso está atado a los precios de México y Estados Unidos (paridad del poder adquisitivo, PPP) con 382 meses (enero de 1995 a octubre de 2026, de usdmxn_mensual.csv): ADF y KPSS de cada serie y del logaritmo del tipo de cambio real, Engle Granger, Johansen (prueba de la traza, 2 rezagos elegidos por BIC y HQIC) y un VECM de rango 1.
Repite las pruebas empezando en 1995, 1999, 2001, 2005 y 2010, con la restricción de la PPP (ADF y KPSS del tipo de cambio real).
Prueba las 10 parejas entre USD/MXN, USD/BRL, DXY, EUR/USD y oro con 489 cierres diarios (2 de enero de 2025 al 20 de noviembre de 2026), con Engle Granger y corrección de Holm.
Simula el tamaño de la prueba (1,000 pares de caminatas independientes con 489 y con 382 datos, Engle Granger bien hecha contra ADF normal sobre los residuos) y su poder (1,000 simulaciones por caso, brecha AR(1) con desviación de 2.5).
Estudia a fondo el par USD/MXN con USD/BRL: relación de largo plazo, brecha, vida media, prueba por mitades y brecha fuera de muestra con la relación de los primeros 250 días.
Corre una estrategia de pares (beta de 120 días, z de 60 días, entra con |z| mayor a 2, sale con |z| menor a 0.5, 5 puntos base por pata, posición al día siguiente) y la compara contra 200 corridas de un mundo sin cointegración y 200 de un mundo con cointegración estable.
Contenido
clase36_cointegracion_vecm_pares.ipynb: usa statsmodels, scipy, numpy, pandas y matplotlib (no hay que instalar nada en Colab) con usdmxn_mensual.csv (clases 29 y 30) y mercado_diario_2025_2026.csv (clase 35); no hay archivos nuevos. Incluye dos ejercicios: uno guiado (Johansen desde 2001 con 1, 2, 3, 4 y 6 rezagos) y uno por cuenta propia (9 combinaciones de umbral y ventana de la estrategia, con la advertencia de corregir por pruebas múltiples).
Qué aprendí
Correlación de niveles no es cointegración. En la simulación, dos caminatas independientes dan correlación de niveles de 0.46 y la pareja con correa 0.99, pero lo que decide es si la brecha es estacionaria. En los datos, DXY con EUR/USD tiene correlación de niveles de menos 0.98 y no está cointegrado (p de 0.351), y USD/MXN con oro tiene menos 0.91 (p de 0.401).
ln USD/MXN, ln INPC y ln CPI de Estados Unidos tienen raíz unitaria en niveles (ADF p de 0.434, 0.718 y 0.991). El ln del tipo de cambio real es un caso dudoso: ADF p de 0.026 (parece estacionario) y KPSS de 1.10 contra 0.46 crítico (parece no estacionario). Su AR(1) tiene coeficiente 0.973 (vida media de 25 meses).
La inflación anual promedio fue de 24.1% en México de 1995 a 1998 (2.2% en Estados Unidos) y de 4.7% de 1999 a 2025 (2.5%), y esa diferencia pesa en los resultados.
Con 382 meses, Engle Granger no encuentra cointegración (estadístico de menos 2.78, crítico al 5% de menos 3.76, p de 0.341) y Johansen sí (traza de 83.4 contra 29.8 para r igual a 0, y 6.9 contra 15.5 para r menor o igual a 1, así que rango 1). El vector de cointegración es (1, menos 3.46, 4.92), no el (1, menos 1, 1) de la PPP. Las velocidades de ajuste son 0.0128 (peso), 0.0056 (INPC) y 0.0018 (CPI), y el ajuste neto (beta por alfa) es más 0.0026 por mes: la desviación de esa relación se amplifica un poco en lugar de corregirse, y el único que corrige es el INPC.
La conclusión depende de la muestra. La traza de Johansen (2 rezagos) cae de 83.4 (desde 1995) a 38.4 (1999), 28.5 (2001), 25.7 (2005) y 25.6 (2010), contra un crítico de 29.8, así que desde 2001 deja de rechazar. Pero con la muestra desde 2001 el resultado cambia con los rezagos: traza de 41.7 con 1 rezago, 28.5 con 2, 31.7 con 3, 29.2 con 4 y 22.7 con 6. Engle Granger rechaza desde 1999 (p de 0.005 a 0.038) con un vector parecido al de la muestra completa (beta de INPC entre menos 3.4 y menos 3.6, y de CPI entre 4.9 y 5.2).
La restricción de la PPP (ln TCR estacionario) no se sostiene en ningún subperiodo desde 1999: ADF p de 0.28 a 0.35 y KPSS de 0.83 a 1.89 (todos arriba de 0.46). Es consistente con el uso de un promedio móvil de 5 años en las clases 29 y 30, y no de un ancla fija.
En 2025 y 2026, de 10 parejas solo USD/MXN con USD/BRL está cointegrada (p de 0.005, con Holm 0.047), y las demás tienen p de 0.351 o más.
Por simulación, Engle Granger bien hecha rechaza 4.9% con caminatas independientes (con 489 y con 382 datos), y correr ADF normal sobre los residuos rechaza 14.0% y 15.1%. El poder con una correa de vida media de 16 días (phi de 0.958) es 70.8% con 489 datos y 21.9% con 244; con vida media de 69 días (phi de 0.99) es 7.7% con 489 datos; con 382 datos y phi de 0.975 (la velocidad del tipo de cambio real) es 20.2%, y con phi de 0.99 es 8.3%. Con otra semilla, el poder con 489 datos y phi de 0.958 salió alrededor de 66%.
El par USD/MXN con USD/BRL: beta de 0.998, R² de 0.81, estadístico de Engle Granger de menos 4.12 (p de 0.0047), brecha con desviación de 2.52 y vida media de 16 días. Por mitades: p de 0.139 y 0.252, beta de 1.048 y 0.455, vida media de 7 y 24 días. Con la relación de los primeros 250 días, la brecha tiene media de 0.00 y desviación de 1.71 dentro de muestra, y media de menos 0.95, desviación de 3.11 y máximo en valor absoluto de 9.33 fuera de muestra (el máximo fue el 23 de octubre de 2026, con 9.33).
El 26 de octubre de 2026 el USD/BRL subió más de 8% (el cierre de la base fue 5.4154 y Reuters reporta 5.4066, con alza de 8.36%) tras la victoria de Lula en la segunda vuelta de Brasil del 25 de octubre. Es un evento real y no un error de datos (se comprobó con Reuters, Trading Economics y otras fuentes). El real se había fortalecido antes, tras la primera vuelta del 4 de octubre.
La estrategia de pares perdió: Sharpe bruto de menos 1.52 y neto de menos 1.62, con resultado neto de menos 14.1% del nocional de una pata, en 5 operaciones y 172 días con posición. Solo la primera ganó (más 1.4%). En el mundo simulado sin cointegración, el Sharpe neto tiene media de 0.05 y un rango del 5% al 95% de menos 1.31 a 1.42, y el observado queda por debajo de 1.5% de las corridas. En el mundo con cointegración estable la media es de 0.99 y el rango de menos 0.16 a 2.06, y el observado queda por debajo de 0.0%. El resultado es incompatible con una cointegración estable.
Conclusión

La PPP no es un ancla estable para el peso en estos datos: la cointegración que aparece con los 382 meses viene de la etapa de 1995 a 1998, el vector estimado no es el de la PPP, el peso no corrige hacia él y el tipo de cambio real no es claramente estacionario en ningún periodo desde 1999. Con 382 meses solo se detectaría una correa lenta 1 de cada 5 veces, así que no se puede afirmar que no exista, pero tampoco apoyarse en ella. En 2025 y 2026, USD/MXN con USD/BRL pasó la prueba de cointegración (Holm de 0.047), pero la relación no fue estable, y una estrategia de pares perdió con un resultado incompatible con una correa estable. Para la mesa: una brecha "histórica" entre dos emergentes puede romperse con un evento de un solo país, y un backtest de 5 operaciones no demuestra nada por sí solo.

Resultados

Johansen del peso con los precios, 2 rezagos (muestra completa):

Hipótesis	Traza	Crítico al 95%	Decisión
rango menor o igual a 0	83.4	29.8	rechaza
rango menor o igual a 1	6.9	15.5	no rechaza
rango menor o igual a 2	0.2	3.8	no rechaza

Subperiodos (2 rezagos):

Desde	Meses	Traza (r = 0)	Crítico	p de Engle Granger	p de ADF del TCR	KPSS del TCR	Beta INPC	Beta CPI	Vida media del TCR (meses)
1995	382	83.4	29.8	0.341	0.026	1.10	menos 3.46	4.92	25
1999	334	38.4	29.8	0.005	0.349	1.87	menos 3.51	5.03	37
2001	310	28.5	29.8	0.009	0.281	1.89	menos 3.47	4.96	34
2005	262	25.7	29.8	0.014	0.313	1.39	menos 3.39	4.90	28
2010	202	25.6	29.8	0.038	0.320	0.83	menos 3.60	5.18	25

Engle Granger de las 10 parejas diarias (2025 y 2026):

Pareja (primera = explicada)	p	Holm	Correlación de niveles
USD/MXN y USD/BRL	0.005	0.047	más 0.90
DXY y EUR/USD	0.351	1.000	menos 0.98
USD/BRL y oro	0.373	1.000	menos 0.84
USD/MXN y oro	0.401	1.000	menos 0.91
EUR/USD y oro	0.424	1.000	más 0.73
DXY y oro	0.467	1.000	menos 0.62
USD/BRL y EUR/USD	0.647	1.000	menos 0.67
USD/BRL y DXY	0.708	1.000	más 0.56
USD/MXN y EUR/USD	0.818	1.000	menos 0.77
USD/MXN y DXY	0.828	1.000	más 0.65

Tamaño y poder de Engle Granger (al 5%):

Caso	Resultado
Tamaño, caminatas independientes, 489 datos (1,000 simulaciones): Engle Granger / ADF normal sobre residuos	4.9% / 14.0%
Tamaño, 382 datos: Engle Granger / ADF normal sobre residuos	4.9% / 15.1%
Poder, 489 datos, phi de 0.958 (vida media de 16)	70.8%
Poder, 244 datos, phi de 0.958	21.9%
Poder, 489 datos, phi de 0.99 (vida media de 69)	7.7%
Poder, 382 datos, phi de 0.975 (vida media de 27)	20.2%
Poder, 382 datos, phi de 0.99	8.3%

Operaciones de la estrategia de pares (posición 1 = largo USD/MXN y corto USD/BRL; resultado neto antes del costo de salida):

Entrada	Salida	Posición	Días	Resultado neto
10 de julio de 2025	30 de julio de 2025	más 1	15	más 1.4%
8 de diciembre de 2025	19 de febrero de 2026	más 1	52	menos 5.4%
6 de marzo de 2026	6 de mayo de 2026	menos 1	44	menos 2.1%
5 de agosto de 2026	14 de septiembre de 2026	más 1	29	menos 1.0%
25 de septiembre de 2026	9 de noviembre de 2026	menos 1	32	menos 6.6%
Limitaciones
Con el tipo de cambio real solo hay 382 meses y el poder para una correa lenta es bajo (20.2%): "no encontré cointegración" no es "no existe".
Los índices de precios son de toda la economía y no de bienes comerciables, el CPI de Estados Unidos de octubre de 2025 está interpolado, y Johansen depende de los rezagos (BIC y HQIC dicen 2, AIC dice 12).
El par USD/MXN con USD/BRL se estudia con 489 días y una estrategia de 5 operaciones, así que el backtest es ilustrativo. Los costos son un supuesto (5 puntos base por pata) y no hay financiamiento ni diferencial de tasas.
Los mundos simulados son dos casos puntuales (caminatas independientes con la volatilidad y correlación diaria observadas, y una brecha AR(1) estable con phi de 0.958 y desviación de 2.5); la realidad puede estar entre los dos. Las simulaciones de poder (1,000 por caso) y del backtest (200 por mundo) tienen error de muestreo.
Las 10 pruebas de parejas están corregidas con Holm, pero las revisiones por mitades, por subperiodos y por rezagos no, y no se probaron otros umbrales ni ventanas de la estrategia.

Clase 37: HMM para regímenes (calma y estrés en el USD/MXN)
Qué hace
Explica un modelo oculto de Markov (HMM) con un ejemplo a mano: dos estados (calma con 0.5% de desviación diaria y tormenta con 1.5%), probabilidad de seguir en el mismo estado de 0.98 y 0.90 (duraciones de 50 y 10 días) y probabilidad de largo plazo de tormenta de 16.7%. Filtra 5 días de rendimientos y muestra que un solo día de menos 1.8% sube la probabilidad de tormenta de 7.9% a 90.0%.
Ajusta un HMM gaussiano de 2 estados (media y varianza propias, MarkovRegression de statsmodels) a 7,024 rendimientos logarítmicos diarios del USD/MXN (3 de enero de 2000 al 4 de diciembre de 2026, de usdmxn_diario.csv) y describe los estados: volatilidad, duración, matriz de transición, probabilidad de largo plazo, sesgo, curtosis y porcentaje de días de estrés por año.
Compara 1, 2 y 3 estados con AIC y BIC.
Simula 100 mundos de 3,000 días con rendimientos independientes de una t de Student de 4 grados (colas gordas, sin regímenes) y les ajusta un HMM de 2 estados, para ver si inventa regímenes y cuánto duran.
Pronostica la varianza de mañana fuera de muestra, con reajuste anual de 2010 a 2026 usando solo datos anteriores al 1 de enero de cada año, y la compara contra la varianza constante de la muestra previa, una ventana de 20 días y el EWMA de 0.94 (métrica QLIKE). Repite el cálculo con la trampa (probabilidad filtrada y suavizada del mismo día) y mide cuánto se adelanta la suavizada a la filtrada.
Prueba una regla de riesgo para una posición larga de USD/MXN: reducir a la mitad cuando la probabilidad de estrés de mañana pasa de 0.3, 0.5 o 0.7, contra no hacer nada y contra volatilidad objetivo de 8% con EWMA, con costo de 1 punto base por unidad de exposición cambiada y bootstrap por bloques de 20 días (1,000 repeticiones) para la diferencia de Sharpe.
Muestra la probabilidad de estrés de los últimos 14 días hábiles y la de mañana.
Contenido
clase37_hmm_regimenes.ipynb: usa statsmodels, scipy, numpy, pandas y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv (de clases anteriores); no hay archivos nuevos. Incluye dos ejercicios: uno guiado (el mismo modelo en 2000 a 2012 y en 2013 a 2026, para ver si los regímenes son estables) y uno por cuenta propia (9 reglas de riesgo, 3 umbrales por 3 recortes, con la advertencia de corregir por pruebas múltiples). Tarda unos 2 minutos en correr completo (la simulación de regímenes falsos son unos 50 segundos).
Qué aprendí
Un HMM separa el USD/MXN en calma (volatilidad de 7.4% anualizada, duración de 40.8 días, probabilidad de 0.9755 de seguir) y estrés (18.4%, 2.5 veces la de calma, duración de 15.3 días, probabilidad de 0.9345 de seguir). La probabilidad de largo plazo del estrés es de 27.2%, y 25.8% de los días tienen probabilidad suavizada de estrés mayor a 0.5.
El estrés coincide con la historia: 64% de los días de 2009, 70% de 2016 y 65% de 2020, y 0% en 2005 y 2007 (29% en 2026). En estrés el dólar tiende a subir (rendimiento medio de más 0.127% al día contra menos 0.030% en calma, y 54.8% de días al alza contra 45.7%), con sesgo de 0.45.
Explica una parte de las colas gordas y no todas: la curtosis en exceso es de 10.85 en total, 0.15 dentro de la calma y 3.90 dentro del estrés.
Con 3 estados el BIC baja de 13,533.9 a 13,504.1, pero el tercer estado dura 1.08 días y tiene media de más 0.872% con la misma volatilidad que la calma: es un comodín para saltos al alza de un día, no un régimen.
El BIC prefiere 2 estados en 100% de las 100 simulaciones sin regímenes (solo colas gordas). Lo que delata el invento es la persistencia: el estado de estrés falso dura una mediana de 1.2 días (percentil 90 de 1.3) y el real 15.3 días. La razón de volatilidades es parecida (2.69 contra 2.51).
El filtro sube de golpe y baja despacio: el 18 de noviembre de 2026 la probabilidad de estrés pasó de 0.04 a 1.00 tras un día de más 2.36%, y bajó a 0.88, 0.66, 0.94, 0.95, 0.88, 0.67, 0.43 y 0.23 el 1 de diciembre. Al 4 de diciembre es de 0.21, y la probabilidad de que mañana sea un día de estrés es de 21.5% (la de largo plazo es de 27.2%), con una volatilidad implícita de 10.7% anualizada.
Los regímenes no son estables: de 2000 a 2012 la calma dura 101.8 días y el estrés tiene 21.8% de volatilidad (20.5 días); de 2013 a 2026 la calma dura 24.8 días y el estrés tiene 16.9% (13.8 días).
Conclusión

Un HMM describe bien los periodos de calma y estrés del USD/MXN, pero no es mejor que un EWMA para pronosticar la volatilidad ni mejora el Sharpe de una regla de riesgo de forma demostrable. Antes de creer en un régimen hay que revisar su persistencia contra un mundo sin regímenes con colas gordas, y nunca se debe usar la probabilidad suavizada ni la filtrada del mismo día para evaluar o operar, porque ya vieron el dato que supuestamente pronostican.

Resultados

HMM de 2 estados, 7,024 días:

Estado	Media diaria	Volatilidad anualizada	Duración (días)	Probabilidad de largo plazo
Calma	menos 0.027%	7.4%	40.8	72.8%
Estrés	más 0.112%	18.4%	15.3	27.2%

Número de estados:

Estados	AIC	BIC
1	15,419.3	15,433.0
2	13,492.7	13,533.9
3	13,421.8	13,504.1

Pronóstico de la varianza de mañana, 2010 a 2026 (QLIKE, menor es mejor):

Modelo	QLIKE	Varianza prevista / realizada	Años en que gana (de 17)
Constante (muestra previa)	0.4549	0.887	1
Ventana de 20 días	0.3193	0.999	0
EWMA 0.94	0.2704	0.999	10
HMM de 2 estados	0.2935	1.075	6
HMM con trampa, filtrada del mismo día	0.0012		
HMM con trampa, suavizada del mismo día	0.0468		

Posición larga de USD/MXN, 2010 a 2026, solo rendimiento de precio, con costos:

Regla	Rendimiento anual	Volatilidad	Sharpe	Peor caída	Diferencia de Sharpe (IC 95%)
Sin régimen	2.37%	12.0%	0.20	menos 35.6%	
HMM, mitad si P mayor a 0.3	2.37%	9.1%	0.26	menos 20.3%	más 0.06 [menos 0.08, más 0.22]
HMM, mitad si P mayor a 0.5	1.65%	9.5%	0.17	menos 22.4%	menos 0.02 [menos 0.16, más 0.12]
HMM, mitad si P mayor a 0.7	1.36%	10.0%	0.14	menos 25.8%	menos 0.06 [menos 0.20, más 0.07]
EWMA, volatilidad objetivo de 8%	2.26%	8.1%	0.28	menos 19.4%	más 0.08 [menos 0.03, más 0.20]

Simulación de 100 mundos sin regímenes (t de 4 grados, 3,000 días):

Medida	Mundos sin regímenes	USD/MXN real
El BIC prefiere 2 estados	100%	sí
Duración del estado de estrés	mediana de 1.2 días (percentil 90: 1.3)	15.3 días
Razón de volatilidades estrés/calma	mediana de 2.69	2.51
Limitaciones
El HMM es gaussiano con 2 estados y solo dos "velocidades" de volatilidad; la curtosis dentro del estrés sigue siendo de 3.90. Un HMM con t de Student o más estados podría ajustar mejor, pero ya vimos que más estados no siempre son regímenes.
La estimación por máxima verosimilitud puede caer en máximos locales y los estados cambian de etiqueta (aquí se ordenan por volatilidad); los resultados con otro punto inicial podrían variar un poco.
Los parámetros no son estables en el tiempo (ejercicio 1) y cada reajuste anual da un modelo distinto; no se probó un reajuste más frecuente.
La prueba de la regla de riesgo usa solo el rendimiento de precio de una posición larga, sin carry ni financiamiento, con un costo supuesto de 1 punto base, y sin corregir por haber probado 3 umbrales (los intervalos cruzan el cero en todos los casos). Como en estrés el dólar tiende a subir, la asimetría haría distinto el resultado para una posición corta.
La simulación de regímenes falsos es un solo caso puntual (t de 4 grados, independiente, 3,000 días, 100 simulaciones); con otros grados de libertad o con volatilidad que cambia lentamente (GARCH), los resultados serían distintos.
El pronóstico de la varianza se evaluó con QLIKE y años calendario; con otras métricas o con horizontes más largos el orden entre el HMM y el EWMA podría cambiar.

Clase 38: Filtro de Kalman (nivel oculto y beta que cambia)
Qué hace
Explica el filtro de Kalman con un ejemplo a mano: nivel oculto del USD/MXN que empieza en 19.50 con incertidumbre de 0.04, choque de nivel de 0.01 y ruido del cierre de 0.04. En el día 1 (cierre de 19.60) la ganancia es 0.5556, el nivel filtrado 19.5556 y la incertidumbre baja de 0.05 a 0.0222. Repite el cálculo 5 días y muestra que la ganancia baja de 0.556 a 0.393.
Calcula la ganancia de estado estable para varias razones Q / R (de 0.095 con Q / R de 0.01 a 0.972 con 34) y comprueba que el Kalman en estado estable es un EWMA con lambda igual a 1 menos la ganancia (diferencia máxima de 0 después del día 100).
Ajusta un modelo de nivel local al logaritmo del USD/MXN (7,025 cierres, de diciembre de 1999 al 4 de diciembre de 2026, de usdmxn_diario.csv) con UnobservedComponents, revisa la autocorrelación de orden 1 que implica y pronostica el cierre de mañana fuera de muestra (2010 a 2026, reajuste cada 1 de enero) contra la caminata aleatoria, con Diebold y Mariano con errores HAC.
Explica con 2 días a mano un Kalman con beta que cambia (rendimiento del USD/MXN contra el del USD/BRL, beta de 0.33, Q de 0.003, R de 0.20) y lo aplica a 488 rendimientos diarios de 2025 y 2026 (mercado_diario_2025_2026.csv), estimando Q y R solo con los primeros 250 días.
Prueba con razón de verosimilitud si la beta es fija, y compara la cobertura fuera de muestra (varianza del rendimiento cubierto, días 251 a 488) de un Kalman con MCO con todo el pasado y MCO de 120 días, con Diebold y Mariano. Incluye tres trampas: MCO con toda la muestra, beta Kalman suavizada y beta Kalman filtrada del mismo día.
Repite la comparación con otros cortes de calibración (150, 250 y 350 días), otros mercados (DXY y oro), otras ventanas de MCO (60, 120 y 250 días), la Q multiplicada por 0.01 a 100 y con y sin el 26 de octubre de 2026 (USD/BRL de más 8.4% en un día).
Muestra la beta de hoy con su intervalo y lo que implicaría para una posición de 500 mil dólares.
Contenido
clase38_kalman.ipynb: usa statsmodels, scipy, numpy, pandas y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv y mercado_diario_2025_2026.csv (de clases anteriores); no hay archivos nuevos. Incluye dos ejercicios: uno guiado (la cobertura con el DXY en lugar del USD/BRL) y uno por cuenta propia (un Kalman en niveles con alfa y beta cambiantes para los pares de la clase 36, y revisar si el spread revierte). Corre completo en unos 15 segundos.
Qué aprendí
El filtro de Kalman es un promedio ponderado entre lo que se creía y lo que se ve, donde la ganancia K es cuánta confianza se tiene en el dato frente a la estimación. En estado estable es un EWMA.
Bajo el cierre del USD/MXN casi no hay ruido que quitar: R de 0.0145 (desviación de 0.121%, unos 2.4 centavos) contra un movimiento diario del nivel de 0.705%, Q / R de 34.2 y ganancia estable de 0.972. La autocorrelación de orden 1 que implica el modelo (menos 0.0277) casi coincide con la observada (menos 0.0270).
El Kalman no pronostica mejor que la caminata aleatoria: error cuadrático medio de 0.5691 contra 0.5686 en 4,416 días (razón de 1.0009, Diebold y Mariano con p de 0.70).
La beta del USD/MXN contra el USD/BRL sí cambia: la filtrada va de 0.10 (marzo de 2025) a 0.05 (diciembre de 2025) y 0.68 (septiembre de 2026), y varía entre menos 0.07 y 0.92. MCO da 0.439 en la primera mitad y 0.262 en la segunda (0.331 con todo), y la razón de verosimilitud rechaza la beta fija (81.4, p de 9e-20).
Seguir la beta con un Kalman no se distingue de una ventana de 120 días: varianza cubierta de 0.2736 (cobertura efectiva de 21.5%) contra 0.2820 (19.1%) y 0.3112 de MCO con todo el pasado (10.7%), contra 0.3485 sin cobertura; Diebold y Mariano da p de 0.86 contra la ventana y 0.62 contra MCO con todo el pasado.
Las trampas casi duplican la cobertura aparente: beta suavizada 44.7% (varianza de 0.1926) y beta filtrada del mismo día 48.0% (0.1812) contra 21.5% sin trampa.
El resultado depende del corte y de un solo día. Con calibración de 350 días el Kalman pierde contra la ventana en USD/BRL (0.3608 contra 0.3483) y en DXY (0.2754 contra 0.2739). Sin el 26 de octubre de 2026 el orden se invierte: MCO con todo el pasado 0.2397, ventana de 120 días 0.2484 y Kalman 0.2670. Ese día la desviación de la beta Kalman pasó de 0.171 a 0.052 y la beta de 0.093 a menos 0.050.
Q importa por órdenes de magnitud: la varianza cubierta es de 0.2759, 0.2711 y 0.2736 con 0.1, 0.3 y 1 veces la Q estimada, pero 0.4110 con 100 veces, peor que no cubrir.
Con el oro la Q estimada es 0 (la beta es fija y el Kalman es igual a MCO). Con el DXY la Q es 0.00074 (cuatro veces menor que la del USD/BRL) y la cobertura efectiva de 25.3%.
El Kalman en niveles con alfa libre no deja nada que revierta: q de alfa de 0.189 (brinca 0.43% al día), autocorrelación de orden 1 del spread de más 0.006 y 8 operaciones con Sharpe de 0.84 y error estándar de alrededor de 1.0.
Conclusión

El filtro de Kalman sirve para seguir un estado que no se ve (una beta, un nivel) y para saber cuánta incertidumbre se tiene, pero no crea ventaja por sí solo. Sobre el precio del USD/MXN no pronostica mejor que la caminata aleatoria, y sobre la beta contra el USD/BRL empata con una regresión de ventana móvil, con un resultado que depende de un día. Se debe usar siempre la beta predicha (la que se conocía antes del día) y nunca la suavizada ni la filtrada del mismo día.

Resultados

Nivel local del USD/MXN, 2000 a 2026:

Medida	Valor
Ruido del cierre R (varianza, en %²)	0.0145 (desviación de 0.121%, unos 2.4 centavos)
Choque del nivel Q (varianza, en %²)	0.4966 (desviación de 0.705% al día)
Q / R	34.2
Ganancia estable K	0.9723 (EWMA con lambda de 0.028)
Autocorrelación de orden 1, teórica y observada	menos 0.0277 y menos 0.0270

Ganancia de estado estable según la razón Q / R:

Q / R	K estable	Lambda del EWMA (1 menos K)	Memoria aproximada (días)
0.01	0.0951	0.9049	10.5
0.1	0.2702	0.7298	3.7
1	0.6180	0.3820	1.6
10	0.9161	0.0839	1.1
34	0.9722	0.0278	1.0

Pronóstico del cierre de mañana, 4,416 días de 2010 a 2026 (error cuadrático medio, menor es mejor):

Modelo	Error cuadrático medio
Caminata aleatoria (cierre de ayer)	0.5686
Kalman de nivel local	0.5691

Cobertura del USD/MXN con USD/BRL, días 251 a 488 de 2025 y 2026:

Beta usada	Varianza cubierta	Cobertura efectiva
Sin cobertura	0.3485	0.0%
MCO con todo el pasado	0.3112	10.7%
MCO de 120 días	0.2820	19.1%
Kalman, beta predicha	0.2736	21.5%
Trampa: MCO con toda la muestra	0.2888	17.1%
Trampa: Kalman suavizada	0.1926	44.7%
Trampa: Kalman filtrada del mismo día	0.1812	48.0%

Varianza cubierta fuera de muestra según el corte de calibración:

Contra	Calibración (días)	Sin cobertura	MCO con todo el pasado	MCO de 120 días	Kalman	Q estimada
USD/BRL	150	0.2853	0.2516	0.2283	0.2222	0.00296
USD/BRL	250	0.3485	0.3112	0.2820	0.2736	0.00316
USD/BRL	350	0.3232	0.4064	0.3483	0.3608	0.00397
DXY	150	0.2853	0.2279	0.2187	0.2154	0.00079
DXY	250	0.3485	0.2777	0.2650	0.2604	0.00074
DXY	350	0.3232	0.2739	0.2739	0.2754	0.00483
Oro	150	0.2853	0.2332	0.2329	0.2332	0
Oro	250	0.3485	0.2792	0.2790	0.2792	0
Oro	350	0.3232	0.2629	0.2624	0.2626	0

Con y sin el 26 de octubre de 2026 (USD/BRL, calibración de 250 días):

Beta usada	Varianza cubierta con el día	Sin el día
Sin cobertura	0.3485	0.3487
MCO con todo el pasado	0.3112	0.2397
MCO de 120 días	0.2820	0.2484
Kalman, beta predicha	0.2736	0.2670

Sensibilidad a Q (USD/BRL, calibración de 250 días) y a la ventana de MCO:

Cambio	Varianza cubierta
Q por 0.01	0.2938
Q por 0.1	0.2759
Q por 0.3	0.2711
Q por 1 (la estimada)	0.2736
Q por 3	0.2892
Q por 10	0.3184
Q por 100	0.4110
MCO de 60 días	0.2823
MCO de 120 días	0.2820
MCO de 250 días	0.3030

Beta de hoy (20 de noviembre de 2026, último dato del archivo):

Beta	Valor	Dólares de USD/BRL a vender por 500 mil USD largos en USD/MXN
Kalman (intervalo de 95%: 0.20 a 0.80)	0.50	251 mil
MCO de 120 días	0.14	69 mil
MCO con toda la muestra	0.33	165 mil
Limitaciones
La cobertura se evalúa con 238 días fuera de muestra (de 2025 y 2026), una sola etapa de mercado, y los cierres de USD/MXN y USD/BRL no son del mismo instante. La diferencia entre el Kalman y la ventana de 120 días no es significativa (p de 0.86), y todo el ranking cambia sin el 26 de octubre de 2026 (día de más 8.4% del USD/BRL, que se comprobó antes con Reuters y Trading Economics).
Q y R se estiman con los primeros 250 días y se congelan; no se reestiman mientras corre el filtro, y los cortes de 150 y 350 días dan resultados distintos (con 350 el Kalman pierde contra la ventana).
Es un modelo de caminata aleatoria para la beta, con ruido constante. No modela que el ruido crezca en días de estrés (clase 37), y las estimaciones por máxima verosimilitud dependen del punto de partida (se usan tres).
La prueba de razón de verosimilitud de beta fija usa toda la muestra y es solo descriptiva; la corrección de mitad de chi cuadrada supone una Q en la frontera, y la beta de un cierre contra otro puede reflejar falta de sincronía.
La cobertura mide solo la varianza del rendimiento cubierto (rendimientos de precio, sin carry ni costos), con una posición larga; no se probó una cobertura con varios mercados a la vez ni con rebalanceo restringido.
El ejemplo del nivel local usa solo el USD/MXN y el ruido que encuentra mezcla varias fuentes (diferencia entre compra y venta, hora del cierre, errores de captura), por lo que no se puede leer como el costo de operar.
El Kalman en niveles del ejercicio 2 deja libre la alfa y por eso no revierte; no se probó con alfa fija ni con otras Q, ni se compara de forma completa contra la estrategia de la clase 36.

Clase 39: Backtesting por eventos (la Fed y el USD/MXN)
Qué hace
Explica un estudio de eventos con un ejemplo a mano: los 5 eventos más recientes de la Fed del archivo (29 de abril, 17 de junio, 29 de julio, 16 de septiembre y 28 de octubre de 2026), con el rendimiento de cada día medido en sigmas (z igual al rendimiento entre la volatilidad EWMA conocida antes de ese día). El cálculo de la sigma del 28 de octubre (v_hoy igual a 0.94 por 0.4574 más 0.06 por 0.3178, igual a 0.4490, sigma de 0.670%) da z de menos 0.31. Los 5 eventos dan z promedio de más 0.88 con t de más 2.12 (4 grados de libertad, valor crítico de 2.78, p de 0.10).
Arma un estudio de eventos con 214 decisiones programadas del FOMC dentro del archivo (215 de 2000 a 2026, del calendario oficial de federalreserve.gov, sin llamadas de emergencia, votos por notación ni la reunión cancelada de marzo de 2020; la del 9 de diciembre de 2026 queda fuera porque usdmxn_diario.csv llega al 4 de diciembre) y 7,024 rendimientos diarios del USD/MXN de 2000 a 2026.
Calcula la media de z, su t y la media de |z| para cada día relativo de menos 5 a más 5, 8 ventanas acumuladas definidas antes de ver los resultados con corrección de Holm, y un placebo de 10,000 repeticiones con 214 días normales de martes a jueves elegidos al azar.
Revisa la estabilidad por época, sin las crisis (2008, 2009 y 2020), por año y con una prueba de descubrir en 2000 a 2012 y confirmar en 2013 a 2026. Mide el tamaño del movimiento (media de |z|) contra los días normales con el mismo placebo.
Aplica la misma maquinaria a los días de choque definidos por los datos (|z| mayor a 3), conservando solo el primero de cada racha de 10 días para evitar ventanas traslapadas.
Construye un backtester por eventos (EvMercado, EvSenal, EvOrden, EvFill, Motor y EstrategiaFed) que procesa una barra a la vez, lo muestra evento por evento con 6 barras reales alrededor del 28 de octubre de 2026, lo corre con las 214 decisiones (regla adaptativa: el signo sale de la media de z de eventos pasados y no opera hasta tener 8 eventos) y lo compara con el cálculo vectorizado de la misma regla.
Mide la estrategia con costos de 0 a 10 puntos base por lado, con un retraso de una barra en la ejecución, contra la trampa vectorizada de operar en la dirección del rendimiento del mismo día, y con un placebo de la estrategia completa (2,000 mundos).
Contenido
clase39_eventos.ipynb: usa numpy, pandas, scipy, statsmodels y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv (de clases anteriores); el calendario de la Fed va escrito dentro del notebook, así que no hay archivos nuevos. Incluye dos ejercicios: uno guiado (reuniones con proyecciones económicas contra las demás) y uno por cuenta propia (un efecto de fin de mes, con ventanas, Holm, placebo y la pregunta de cuántas ventanas se habrían podido probar). Corre completo en unos 10 segundos.
Qué aprendí
El USD/MXN cae en promedio 0.286 sigmas el día de la decisión de la Fed (t de menos 3.49), que son 0.174% de rendimiento bruto (mediana de menos 0.178%), y sube 0.209 sigmas (t de más 2.89) el día siguiente. Los demás días de menos 5 a más 5 no pasan de |t| de 1.2. Los dos días juntos suman menos 0.077 sigmas (p de 0.46): el día +1 revierte casi por completo el día 0.
De 8 ventanas, solo el día 0 (p de 0.0006, Holm de 0.0047) y el día +1 (p de 0.0043, Holm de 0.030) sobreviven a la corrección; la ventana de más 1 a más 5 (p de 0.039) queda en 0.235 con Holm. El placebo da p de 0.0006 para el día 0 y 0.0055 para el día +1; sus días normales promedian más 0.056 sigmas (desviación de 0.069), no cero, porque el USD/MXN ha subido en promedio.
El efecto aguanta: menos 0.344 sigmas (t de menos 3.34) en 2000 a 2012 y menos 0.232 (t de menos 1.83) en 2013 a 2026; menos 0.258 (t de menos 2.97) sin 2008 y 2020; negativo en 22 de 27 años (van al revés 2001, 2011, 2014, 2025 y 2026, con más 0.13, más 0.03, más 0.35, más 0.38 y más 0.97). Descubierto solo con 2000 a 2012 (corto el día de la decisión), en 2013 a 2026 da más 0.172% por evento (t de más 2.04, acierta 57%).
El día de la decisión es más movido: media de |z| de 0.958 contra 0.804 en días normales (razón de 1.19, placebo con p de 0.0006), pero en rendimiento bruto solo 7% más (desviación de 0.785% contra 0.736%).
Los días de choque no dejan nada: de 88 días con |z| mayor a 3 quedan 74 sin traslape (64 alzas del USD/MXN); en los 5 días siguientes el menor p es 0.099 (día +4) y con Holm 0.495.
El motor por eventos reproduce el cálculo vectorizado barra por barra con diferencia máxima de 0. La regla adaptativa eligió siempre corto (206 de 206 eventos con posición): más 0.169% por evento (desviación de 0.795%, acierta 63.6%, t de más 3.06), Sharpe de 0.60 anualizado solo de esos 8 días al año, ganancia anual de 1.35% con exposición de una vez, mejor evento de más 2.60%, peor de menos 3.46% y peor caída de la suma de menos 5.76%.
Los costos casi se comen el efecto: más 0.149% por evento con 1 punto base por lado (t de 2.70), más 0.129% con 2 (2.33), más 0.069% con 5 (t de 1.25, casi un centavo por lado con el USD/MXN en 19.7) y menos 0.031% con 10.
El momento de la ejecución cambia el signo: con una barra de retraso la ganancia por evento pasa de más 0.169% a menos 0.149% (t de menos 2.67). La trampa de operar en la dirección del rendimiento del mismo día da más 0.587% por evento (t de 15.7, acierta 100%, Sharpe de 3.0).
El placebo de la estrategia (misma regla con 214 días normales al azar) da más 0.015% por evento (desviación de 0.055%, máximo de 2,000 mundos de más 0.194%) y el observado (más 0.169%) solo lo igualan 3 de 2,000 (p de 0.0015).
Reuniones con proyecciones (marzo, junio, septiembre y diciembre) contra las demás: menos 0.343 sigmas (n de 104, t de menos 2.59) contra menos 0.232 (n de 110, t de menos 2.34), sin diferencia significativa (Welch con p de 0.50); la media de |z| es 1.064 contra 0.859.
Fin de mes (ejercicio 2, 323 fines de mes): las ventanas de menos 1 a más 1 no dicen nada; la de menos 3 a 0 da más 0.289 sigmas (t de más 2.64, p de 0.009, Holm de 0.043 con 5 ventanas, placebo de 0.032). Con las 66 ventanas posibles la mejor es de menos 4 a menos 2 (t de 4.02, p de 0.012 contra un placebo que también escoge la mejor), con más 0.348 y más 0.351 sigmas en cada mitad, pero escogida con toda la muestra. Escogiendo la mejor ventana solo con 2000 a 2012 sale la de 0 a más 1 (t de menos 3.09) y en 2013 a 2026 da más 0.16 con signo contrario (t de 1.39): no se confirma.
Conclusión

Alrededor de las decisiones de la Fed hay un patrón estable en cierres diarios del USD/MXN: cae el día de la decisión y se recupera al siguiente. Es raro por azar (placebo de 0.0006), no depende de las crisis y se confirma al descubrirlo solo con la primera mitad, pero es pequeño (17 puntos base por evento), los dos últimos años van al revés y a 5 puntos base de costo por lado ya no es significativo. Un motor por eventos reproduce el cálculo vectorizado y obliga a respetar el momento de la información y de la ejecución: un día de retraso cambia el signo del resultado.

Resultados

Media de z alrededor de la decisión de la Fed (214 eventos de 2000 a 2026):

Día relativo	Media de z	t	Media de |z|
menos 5	menos 0.041	menos 0.57	0.843
menos 4	más 0.050	más 0.71	0.804
menos 3	más 0.006	más 0.09	0.743
menos 2	más 0.047	más 0.61	0.840
menos 1	menos 0.035	menos 0.48	0.783
0 (decisión)	menos 0.286	menos 3.49	0.958
más 1	más 0.209	más 2.89	0.839
más 2	menos 0.099	menos 1.19	0.939
más 3	más 0.053	más 0.77	0.744
más 4	más 0.057	más 0.77	0.838
más 5	más 0.087	más 1.06	0.898

Ventanas acumuladas (8 ventanas, Holm):

Ventana	Efecto (sigmas)	t	p	p con Holm
menos 5 a menos 1	más 0.028	más 0.17	0.8681	1.0000
menos 1 a menos 1	menos 0.035	menos 0.48	0.6327	1.0000
0 a 0	menos 0.286	menos 3.49	0.0006	0.0047
más 1 a más 1	más 0.209	más 2.89	0.0043	0.0300
0 a más 1	menos 0.077	menos 0.73	0.4647	1.0000
más 1 a más 5	más 0.307	más 2.07	0.0392	0.2352
0 a más 5	más 0.021	más 0.13	0.8979	1.0000
menos 5 a más 5	más 0.048	más 0.22	0.8251	1.0000

Estabilidad del efecto del día 0:

Muestra	Eventos	Media de z	t	Mediana
Todos	214	menos 0.286	menos 3.49	menos 0.305
2000 a 2012	104	menos 0.344	menos 3.34	menos 0.276
2013 a 2026	110	menos 0.232	menos 1.83	menos 0.338
Sin 2008 y 2020	199	menos 0.258	menos 2.97	menos 0.284
Sin 2008, 2009 y 2020	191	menos 0.257	menos 2.85	menos 0.300

Estrategia (corto USD/MXN al cierre anterior a la decisión, fuera al cierre del día de la decisión), 206 eventos con posición:

Variante	Ganancia media por evento	t
Sin costos	más 0.169%	más 3.06
1 punto base por lado	más 0.149%	más 2.70
2 puntos base por lado	más 0.129%	más 2.33
5 puntos base por lado	más 0.069%	más 1.25
10 puntos base por lado	menos 0.031%	menos 0.56
Ejecución con 1 barra de retraso	menos 0.149%	menos 2.67
Trampa: dirección del rendimiento del mismo día	más 0.587%	más 15.7
Placebo (214 días al azar, 2,000 mundos)	más 0.015% (máximo más 0.194%)	p de 0.0015

Días de choque (74 choques sin traslape), días siguientes:

Día	Media de z	t	p
más 1	menos 0.059	menos 0.45	0.653
más 2	más 0.218	más 1.37	0.174
más 3	menos 0.047	menos 0.32	0.749
más 4	más 0.222	más 1.67	0.099
más 5	más 0.035	más 0.23	0.818
Limitaciones
Las barras son cierres diarios de un proveedor, sin hora de corte conocida: el día +1 devuelve lo que se ganó el día 0, y con cierres diarios no se puede saber si es sobrerreacción del mercado o una convención de corte de las barras. La conclusión de que es operable necesitaría datos intradía y precios ejecutables (compra y venta).
El calendario de la Fed se tomó de las páginas oficiales del FOMC. Se usaron solo las reuniones programadas (se excluyen llamadas de emergencia, votos por notación y la reunión cancelada de marzo de 2020, aunque algunas movieron el mercado), el último día de cada reunión como día de la decisión, y la página de 2003 trae además una entrada de reunión del 15 de septiembre que se descartó en favor del 16. No se separó por decisión (alza, baja o sin cambio) ni por sorpresa contra lo esperado, que es lo que más mueve al mercado.
Las 8 ventanas del estudio se definieron antes de ver los resultados, pero el estudio se encontró y se probó con la misma muestra (solo la confirmación de 2013 a 2026 y el placebo de la estrategia dan algo de protección), los dos últimos años (2025 y 2026) van en sentido contrario, y la regla adaptativa siempre eligió corto, por lo que no prueba que sepa cambiar de signo.
Los costos son supuestos por lado (0 a 10 puntos base) y no incluyen que una orden grande mueva el precio al cierre; el Sharpe de 0.60 mide solo 8 días al año con una exposición de una vez, y la ganancia de 1.35% al año es de un nocional completo sin apalancamiento.
El motor por eventos usa una sola posición, un instrumento y ejecución al cierre de la barra (con retraso de 0 o 1 barra); no modela llenado parcial, libro de órdenes ni rechazos. La volatilidad EWMA inicial usa los primeros 60 rendimientos (un detalle de arranque con efecto despreciable).
Los días de choque son 74 eventos con un umbral de 3 sigmas y 10 días de espera elegidos por mí y no se probaron otros. El placebo de los días normales supone que cualquier día de martes a jueves es comparable a un día de decisión.
El ejercicio 2 (fin de mes) usa los últimos días hábiles de los cierres del archivo y ventanas de menos 5 a más 5; la mejor de 66 ventanas se escoge con la muestra completa y su confirmación limpia (descubrir en 2000 a 2012 y probar en 2013 a 2026) falla.

Clase 40: Caminata aleatoria, Wiener, Markov y martingalas
Qué hace
Construye una caminata aleatoria de pasos de más 1 o menos 1: lista a mano los 16 caminos de 4 pasos (conteos de 1, 4, 6, 4 y 1; esperanza de 0 y varianza de 4) y simula 20,000 caminatas para n de 1 a 1,024 para mostrar que la varianza es n (desviación de raíz de n) y que la distancia típica al origen se parece a raíz de 2n entre pi.
Pasa al proceso de Wiener: escala la caminata (S_n entre raíz de n) para n de 4 a 2,500 y mide cuánto se parece a una normal; comprueba varianza igual al tiempo, incrementos independientes y estacionarios; y compara la variación cuadrática (suma de dW al cuadrado) con la variación total (suma de |dW|) en una trayectoria de 65,536 pasos dividida en 16 a 65,536 tramos.
Plantea tres versiones de "caminata aleatoria" para el USD/MXN (rendimientos iid, independientes con varianza cambiante y solo no correlacionados) con 7,024 rendimientos diarios de 2000 a 2026: autocorrelaciones de r y de r al cuadrado, Ljung Box, y la razón de varianza de Lo y MacKinlay para q de 2, 5, 10, 20 y 60 con el estadístico homocedástico y el robusto a heterocedasticidad, con corrección de Holm.
Mide la regla de la raíz del tiempo con rendimientos sin traslape (q de 1 a 250), la curtosis al agregar, el exponente de Hurst por escalamiento (comparado con 300 mundos de rendimientos barajados) y simula 1,000 mundos GARCH con colas t sin memoria en la media para calibrar el tamaño de las dos pruebas de razón de varianza.
Estima una cadena de Markov de dos estados para la dirección (prueba chi cuadrada, potencias de P y costo de apostar contra el signo de ayer) y una de tres estados para la volatilidad (EWMA de 0.94 conocida antes de cada día, terciles): matriz de transición, duración esperada, distribución estacionaria, P a la 20 y razón de verosimilitud entre orden 1 y orden 2.
Verifica martingalas por simulación (S_n, S_n al cuadrado menos n y la exponencial normalizada) con 200,000 caminatas, incluyendo las esperanzas condicionales; simula el casino de duplicar con 255 unidades de capital y 100 rondas (20,000 sesiones) y lo repite con los signos reales del USD/MXN en 70 sesiones sin traslape de 100 días.
Prueba si el USD/MXN es martingala: regresión de r sobre 5 rezagos con errores HAC y el z del día siguiente tras días con |z| mayor a 2.
Contenido
clase40_caminata.ipynb: usa numpy, pandas, scipy, statsmodels y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv (de clases anteriores), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (la regla de la raíz del tiempo con meses calendario, por mitades) y uno por cuenta propia (el rebote tras un día de caída fuerte del dólar, con declusterizado, Holm, placebo y mitades). Corre completo en pocos segundos.
Qué aprendí
La varianza de la caminata es n: 4.0, 15.9, 64.4, 252 y 1,016 para n de 4, 16, 64, 256 y 1,024. Con n de 2,500 el reescalado ya da una normal (curtosis en exceso de más 0.04, probabilidades de 0.675 y 0.951 dentro de 1 y 2 desviaciones contra 0.683 y 0.954).
En el Wiener la variación cuadrática se estabiliza en 1 (1.093, 1.035 y 1.003 con 256, 4,096 y 65,536 tramos) y la variación total crece como raíz de 2N entre pi (2.6, 13.2, 51.9 y 204.7).
Los rendimientos del USD/MXN tienen media diaria de más 0.0105% y desviación de 0.725% (t de la media de 1.21, p de 0.225) y curtosis en exceso de 10.85. Las autocorrelaciones de r en los rezagos 1 a 5 son de menos 0.027, menos 0.016, más 0.011, menos 0.009 y menos 0.028 (banda de ruido de 0.023, Ljung Box con p de 0.003 y 0.001); las de r al cuadrado son de 0.23, 0.38, 0.22, 0.28 y 0.23 (p cercana a 0).
Razón de varianza: 0.973, 0.943, 0.922, 0.938 y 0.940 para q de 2, 5, 10, 20 y 60. El z homocedástico da menos 2.25, menos 2.16, menos 1.93, menos 1.04 y menos 0.57; el robusto da menos 1.13, menos 1.02, menos 0.93, menos 0.54 y menos 0.35 (p de 0.26 a 0.73, Holm de 1 en todas). En 1,000 mundos sin memoria con volatilidad agrupada y q de 10, la prueba homocedástica rechaza cerca de 25% (debería ser 5%) y la robusta cerca de 5%.
La regla de la raíz del tiempo (cociente de la desviación real entre la desviación diaria por raíz de q) da 0.965, 0.975, 1.053 y 0.906 para 5, 20, 60 y 250 días; la curtosis en exceso baja de 10.85 a 9.17, 6.78, 4.09 y menos 0.61. El exponente de Hurst es 0.488, dentro del ruido de los mundos barajados (0.498 con desviación de 0.015).
Dirección: después de un día a la baja sube 50.8% de las veces y después de un día al alza sube 45.4% (chi cuadrada de 20.7, p menor a 0.001). Con P al cuadrado las filas ya son casi iguales (0.519 y 0.516) y con P a la 5 idénticas. Apostar contra el signo de ayer da más 0.0135% al día bruto (t de 1.56) y más 0.0030% con 1 punto base por lado (t de 0.34), menos 0.0076% con 2.
Volatilidad: la probabilidad de quedarse en el mismo estado es de 95.5% en calma, 91.1% en normal y 95.5% en alta; de calma a alta en un día es 0.04%. Duración esperada de 22.3, 11.2 y 22.3 días. Con P a la 20, desde calma queda 54.0% en calma y desde alta solo 14.2%. Orden 1 contra orden 2: razón de verosimilitud de 197.6 con 12 grados de libertad (p cercana a 0).
Martingalas: E[S_n], E[S_n al cuadrado menos n] y E[exponencial normalizada] se quedan en 0, 0 y 1 (diferencias del orden de 0.01 a 0.1, ruido de simulación). Dado S_10 igual a menos 4, menos 2, 0, 2 y 4, el promedio de S_11 es menos 4.00, menos 2.00, 0.00, 2.00 y 4.00.
Casino de duplicar con moneda justa (20,000 sesiones): ganancia media de más 0.3 unidades (error estándar de 0.75), mediana de más 48, quiebran alrededor de 17% con resultado promedio de menos 233 y asimetría de menos 1.7. Con el USD/MXN real (70 sesiones): quiebran 10% (error estándar de 4.5 puntos) y la ganancia media es de más 16 unidades con error estándar de 10 (t de 1.59).
Martingala del USD/MXN: ningún rezago de r es significativo (t de menos 1.36 a 0.44), prueba conjunta con p de 0.42 y R2 de 0.20%. Tras un día con z menor a menos 2 (n de 139) el z siguiente es de más 0.256 (t de 3.14, Holm de 0.004); tras z mayor a 2 (n de 257) es de menos 0.036 (p de 0.63). La correlación de r con su rezago es de menos 0.027 y la de r al cuadrado de más 0.231.
Ejercicio 1 (323 meses calendario de enero de 2000 a noviembre de 2026, con 21.73 días hábiles por mes): desviación mensual de 3.16% contra 3.38% de la regla (cociente de 0.935); por mitades, 0.908 en 2000 a 2012 (2.96% contra 3.26%) y 0.958 en 2013 a 2026 (3.35% contra 3.49%).
Ejercicio 2 (rebote tras caída fuerte del dólar, declusterizado con 10 días): quedan 178 días con z mayor a 2 y 119 con z menor a menos 2. Al alza los días 1 a 5 no dicen nada (z de menos 0.012 a menos 0.076, Holm de 1). A la baja el día 1 da más 0.276 (t de 3.03, p de 0.003, Holm de 0.030 con 10 pruebas) y los días 2 a 5 nada. Placebo con 119 días normales: promedio de más 0.014 (desviación de 0.094), p de 0.003. Por mitades: más 0.150 (t de 1.21, n de 56) en 2000 a 2012 y más 0.389 (t de 2.96, n de 63) en 2013 a 2026.
Conclusión

Para el USD/MXN, "caminata aleatoria" es verdad en el sentido débil y falsa en el fuerte: la media de mañana no se pronostica con los rendimientos pasados (razón de varianza robusta, regresión con rezagos), pero los rendimientos no son iid porque la volatilidad se agrupa (autocorrelación de r al cuadrado de 0.23 a 0.38 y cadena de Markov de volatilidad con duraciones de 11 a 22 días). Un juego justo, como el casino de duplicar, no cambia su esperanza con ninguna regla, solo cambia la forma de la distribución. El único hallazgo para seguir investigando es el rebote del día siguiente a una caída fuerte del dólar, que sobrevive a Holm y al placebo pero no se confirma limpiamente por mitades y vale unos 0.2% en unos 4 eventos al año.

Resultados

Razón de varianza del USD/MXN (7,024 rendimientos):

q (días)	VR(q)	z homocedástico	z robusto	p robusto	p con Holm
2	0.973	menos 2.25	menos 1.13	0.260	1.0
5	0.943	menos 2.16	menos 1.02	0.309	1.0
10	0.922	menos 1.93	menos 0.93	0.354	1.0
20	0.938	menos 1.04	menos 0.54	0.589	1.0
60	0.940	menos 0.57	menos 0.35	0.726	1.0

Matriz de transición de la volatilidad (EWMA, terciles; filas hoy, columnas mañana):

Hoy	Calma	Normal	Alta
Calma	0.9551	0.0444	0.0004
Normal	0.0444	0.9107	0.0449
Alta	0.0000	0.0449	0.9551

Rebote tras día extremo (declusterizado, z promedio del día siguiente):

Lado	n	Día 1	t	p	p con Holm (10 pruebas)
z mayor a 2	178	menos 0.012	menos 0.14	0.893	1.00
z menor a menos 2	119	más 0.276	más 3.03	0.003	0.030
Limitaciones
Los rendimientos son de cierres diarios de un proveedor sin hora de corte conocida, y el rebote tras una caída fuerte podría depender de esa convención. No se probó con datos intradía ni con precios ejecutables.
El umbral de 2 sigmas, la espera de 10 días y los terciles de la cadena de volatilidad son elecciones mías y no se probaron otros. El hallazgo del rebote se descubrió y se probó con la misma muestra, y solo hay 119 eventos en 27 años; sale en las dos mitades pero solo es significativo en la segunda.
La razón de varianza usa rendimientos traslapados y, con q de 60, el error estándar es grande. El exponente de Hurst por escalamiento y la prueba contra mundos barajados asumen que el barajado conserva la volatilidad no condicional pero destruye su agrupamiento.
La cadena de Markov de volatilidad usa estados que son función de una volatilidad suavizada (EWMA), por lo que la persistencia sale en parte de la propia suavización, y la prueba de orden 1 contra orden 2 supone observaciones independientes dado el estado, que no se cumple del todo.
El casino de duplicar con datos reales solo tiene 70 sesiones sin traslape, así que su error estándar es amplio; las simulaciones con 255 unidades y 100 rondas son supuestos míos.
Ejercicio 1: el rendimiento mensual usa el último cierre de cada mes calendario y deja fuera diciembre de 2026 por estar a medias. La diferencia entre 0.935 y 1 no se probó con una prueba formal en el notebook.

Clase 41: Ecuaciones diferenciales estocásticas, integral y fórmula de Ito
Qué hace
Calcula a mano la integral de Ito de W dW con un camino de 4 tramos (incrementos de 0.60, menos 0.35, 0.80 y menos 0.20: suma de Ito de menos 0.2200, contra más 0.3613 del cálculo normal W_T al cuadrado entre 2) y con un camino fino de 65,536 pasos refinado a 16, 256, 4,096 y 65,536 tramos, comparando la suma de Ito (punto izquierdo) contra (W_T al cuadrado menos T) entre 2 y la del punto medio (Stratonovich) contra W_T al cuadrado entre 2.
Comprueba con 100,000 caminos de 400 tramos que la integral de Ito tiene media cero, cumple la isometría (E[I al cuadrado] igual a T al cuadrado entre 2) y coincide camino por camino con (W_T al cuadrado menos T) entre 2.
Verifica la fórmula de Ito (df igual a f prima dW más un medio f segunda dt) con 20,000 caminos de 2,000 tramos para f igual a exp(W) y f igual a W al cuadrado, con y sin el término extra.
Simula un movimiento browniano geométrico (S_0 de 100, mu de 8%, sigma de 20%, 400,000 caminos) y compara media, mediana, media logarítmica y varianza logarítmica contra sus fórmulas, y tabula el arrastre por volatilidad (sigma al cuadrado entre 2) para sigma de 5% a 50%.
Mide el error fuerte de los esquemas de Euler y de Milstein para el GBM (sigma de 30%, 20,000 caminos, de 4 a 128 pasos, con los mismos dW que la solución exacta) y su orden de convergencia.
Calibra un GBM al USD/MXN con 7,024 rendimientos diarios de 2000 a 2026 y lo compara contra 2,000 historias simuladas en colas, agrupamiento de volatilidad y rendimientos a 250 días.
Simula un proceso de Ornstein Uhlenbeck con discretización exacta (kappa de 2, sigma de 0.5), estima kappa con una regresión y su sesgo con 3 años de datos, y prueba reversión en el log del USD/MXN mensual (383 cierres de mes calendario de 1995 a noviembre de 2026) contra 5,000 caminatas aleatorias.
Contenido
clase41_ito.ipynb: usa numpy, pandas, scipy, statsmodels y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv (de clases anteriores), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (la fórmula de Ito con f(W) igual a W al cubo) y uno por cuenta propia (el arrastre por volatilidad del USD/MXN por año calendario de 2000 a 2025). Corre completo en unos 10 segundos.
Qué aprendí
La integral de Ito de W dW con 4 tramos da menos 0.2200 (la fórmula, menos 0.1387; el cálculo normal, más 0.3613). Con un camino fino el error contra (W_T al cuadrado menos T) entre 2 es de 0.0019, 0.0570, 0.0051 y 0.0001 con 16, 256, 4,096 y 65,536 tramos; la versión del punto medio da exactamente W_T al cuadrado entre 2 (0.1471) con error de 10 a la menos 16 con cualquier número de tramos, porque la suma se telescopea.
Con 100,000 caminos: E[I] de menos 0.0027 (error estándar de 0.0022), E[I al cuadrado] de 0.4920 contra 0.5 de la teoría (la esperanza de la suma de W al cuadrado por dt es 0.4975), error típico camino por camino de 0.0282 contra (W_T al cuadrado menos T) entre 2 y de 0.5001 contra W_T al cuadrado entre 2 (el término T entre 2 que el cálculo normal se pierde).
Con f igual a exp(W) el error típico es de 0.0173 con el término de Ito y de 0.6425 sin él; la media de exp(W_T) es 1.629 (teoría 1.649) y la mediana 0.975 (teoría 1). Con f igual a W al cuadrado el error típico es de 0.0250.
GBM con mu de 8% y sigma de 20%: E[S_T] de 108.40 (teoría 108.33), mediana de 106.25 (teoría 106.18), media logarítmica de 0.0607 (teoría 0.0600), varianza logarítmica de 0.0399 (teoría 0.04) y probabilidad de terminar abajo de S_0 de 38.1% (teoría 38.2%). El arrastre por volatilidad es de 0.13, 0.50, 2.00, 4.50 y 12.50 puntos con sigma de 5%, 10%, 20%, 30% y 50% (con sigma de 50% y mu de 8% el rendimiento logarítmico esperado es de menos 4.5%).
Error fuerte con sigma de 30%: Euler baja de 2.64 a 0.49 de 4 a 128 pasos (razón de 1.38 a 1.42 al duplicar) y Milstein de 0.51 a 0.018; el orden de convergencia es 0.49 para Euler (teoría 0.5) y 0.97 para Milstein (teoría 1.0). Con 128 pasos Milstein es unas 27 veces más preciso.
Calibración del USD/MXN: rendimiento logarítmico medio de 2.64% al año, sigma de 11.51%, deriva del precio mu de 3.31% y arrastre de 0.66 puntos. Contra 2,000 historias del GBM: curtosis en exceso de 10.85 real contra 0.00; 83 días a más de 3 desviaciones contra 19.3; 22 a más de 5 contra 0.000; peor día de 12.1 desviaciones contra 3.9; autocorrelación de r al cuadrado de 0.231 contra 0.001. A 250 días la curtosis real es de menos 0.09 (GBM, menos 0.03) y el percentil 1% de menos 17.13% contra menos 25.24% del GBM (percentil 5%: menos 11.87% contra menos 16.54%; mediana: más 1.00% contra más 2.12%).
Ornstein Uhlenbeck con kappa de 2: vida media de 0.347 años (87 días), varianza estacionaria simulada de 0.0617 (teoría 0.0625) y media a 1 año de 0.138 (teoría 0.135). Estimar kappa con 3 años de datos diarios da una mediana de 2.54 con rango de 5% a 95% de 1.22 a 4.74. En el log del USD/MXN mensual, phi es 0.9888 (kappa de 0.135 por año, vida media de 5.1 años), dentro de la banda de 0.9782 a 1.0026 de 5,000 caminatas aleatorias (promedio de 0.9940, p unilateral de 0.170).
Ejercicio 1: con f igual a W al cubo, el error típico es de alrededor de 0.07 con el término 3 por la integral de W dt y de alrededor de 1.4 sin él; las medias de W_T al cubo y de la integral de W al cuadrado dW son cercanas a cero (del orden de 0.01).
Ejercicio 2 (26 años calendario, 2000 a 2025): rendimiento aritmético promedio de 3.02%, logarítmico de 2.48% y diferencia de 0.54 puntos (sigma al cuadrado entre 2 promedio de 0.67 puntos); la diferencia es de 2.75 puntos en 2008, 2.26 en 2024 y 1.88 en 2016. Regresión de la diferencia contra sigma al cuadrado entre 2: pendiente de 0.85 (error estándar de 0.27), intercepto de menos 0.0003 y R al cuadrado de 0.29; la diferencia de un año individual correlaciona 0.999 con la mitad del cuadrado de su rendimiento logarítmico. Con sigma de 11.5% el arrastre es de 0.66 puntos (2.08 en 2008 con sigma de 20.4% y 1.69 en 2020 con 18.4%); con mu de 3.3% el rendimiento logarítmico esperado es de 2.64% y a 10 años desde 20 pesos el precio esperado es de 27.8 y la mediana de 26.0.
Conclusión

La fórmula de Ito es la regla de la cadena con un término extra de segundo orden que viene de que los pasos del Wiener al cuadrado suman el tiempo; omitirlo produce errores de bulto en la integral, en la solución del GBM y en la simulación (Euler contra Milstein). De ahí sale que el precio esperado crece a mu pero el precio típico (la mediana) crece a mu menos sigma al cuadrado entre 2. En el USD/MXN el arrastre es chico (0.66 puntos), y el GBM calibrado acierta el centro pero no tiene las colas ni el agrupamiento de volatilidad de los datos reales, así que no sirve para riesgo de cola de corto plazo; y el nivel del log USD/MXN no muestra reversión más allá de lo que da el sesgo de una caminata aleatoria.

Resultados

Convergencia fuerte de Euler y Milstein para el GBM (sigma de 30%, 20,000 caminos):

Pasos	Error de Euler	Error de Milstein
4	2.6391	0.5117
8	1.8837	0.2698
16	1.3687	0.1394
32	0.9711	0.0711
64	0.6855	0.0360
128	0.4877	0.0181

Arrastre por volatilidad con mu de 8%:

Sigma	Rendimiento logarítmico esperado	Arrastre
5%	más 0.0788	0.0013
10%	más 0.0750	0.0050
20%	más 0.0600	0.0200
30%	más 0.0350	0.0450
50%	menos 0.0450	0.1250

GBM calibrado contra USD/MXN real (7,024 días):

Medida	Real	GBM
Curtosis en exceso diaria	10.85	0.00
Días a más de 3 desviaciones	83	19.3
Días a más de 5 desviaciones	22	0.000
Peor día (desviaciones)	12.1	3.9
Autocorrelación de r al cuadrado (rezago 1)	0.231	0.001
Limitaciones
El GBM calibrado supone volatilidad constante y rendimientos normales, así que por construcción no reproduce colas ni agrupamiento (aquí se usa justo para medir esa diferencia); la media y la volatilidad se calibran con toda la muestra y el arrastre se aproxima con un solo sigma para 27 años.
La comparación a 250 días usa ventanas traslapadas del dato real (no son independientes) contra sumas de 250 rendimientos independientes del GBM; las diferencias de percentiles dependen de la semilla.
Las comprobaciones de Ito y de la isometría son por simulación con 100,000 o 20,000 caminos y discretización de 400 a 2,000 tramos; sus errores de 0.5% y la media de exp(W_T) de 1.629 contra 1.649 son parte del ruido de simulación y de la cola derecha larga.
El error fuerte se mide solo para el GBM (que tiene solución exacta) con sigma de 30% y T de 1 año; los órdenes de 0.49 y 0.97 no se verificaron para otros procesos.
Ornstein Uhlenbeck: el sesgo de la estimación de kappa se midió con un solo juego de parámetros (kappa de 2, 3 años); la prueba de reversión del log USD/MXN usa datos mensuales de cierres de mes calendario y una caminata aleatoria con la misma deriva y volatilidad (sin colas gordas ni agrupamiento), y no distingue una reversión muy lenta con 383 meses.
Ejercicio 2: 26 años calendario es una muestra chica para una regresión (error estándar de la pendiente de 0.27) y la volatilidad de cada año se estima con unos 250 rendimientos diarios.

Clase 42: Cambio de medida, Radon Nikodym y Girsanov (intuitivo)
Qué hace
Resuelve a mano un árbol de un periodo (S_0 de 100, sube a 110 o baja a 90, tasa de 1% por periodo, probabilidad real de 0.70): calcula la probabilidad neutral al riesgo q igual a (1 más r menos d) entre (u menos d), la derivada de Radon Nikodym Z igual a q entre p en cada estado, verifica E_P[Z] igual a 1 y que cambiar de medida es ponderar, y valúa un call con strike de 100. Extiende el cálculo a 3 periodos (8 caminos con sus P, Q y Z) y verifica E_Q[X] igual a E_P[Z por X].
Repite el cambio de medida con 50 periodos y 200,000 caminos simulados bajo P, comparando el promedio simple con el ponderado por Z, y mide el tamaño efectivo de muestra al ponderar.
Verifica el teorema de Girsanov con 400,000 caminos de Wiener de 100 tramos y theta de 0.5: E_P[Z] y su martingala en 4 fechas, la media y varianza de W más theta t bajo P y bajo Q, probabilidades de colas y la probabilidad del máximo de toda la trayectoria contra el principio de reflexión.
Escribe el GBM del USD/MXN (calibrado en la clase 41: mu de 3.31%, sigma de 11.51%) bajo P y bajo Q con un diferencial de tasas supuesto de 4%, tabula el precio de mercado del riesgo theta para diferenciales de 0% a 8% y mide el error estándar de mu con 27.9 años de datos.
Valúa un call europeo sobre USD/MXN (último cierre de 19.7725, strike de 20.00, 3 meses, sigma histórica, rd de 7% y rf de 3% como supuestos ilustrativos) con Monte Carlo bajo Q contra la fórmula de Garman Kohlhagen, y repite la simulación bajo P con mu de menos 5% a más 15% para mostrar que el precio ponderado por Z no depende de mu.
Usa Girsanov como muestreo por importancia para estimar P(W_1 mayor a 3.5) con 100,000 simulaciones y 200 repeticiones, contra Monte Carlo simple.
Contenido
clase42_girsanov.ipynb: usa numpy, pandas, scipy y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv (de clases anteriores), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (cambio de medida en un árbol de dos periodos con un put) y uno por cuenta propia (paridad put call por Monte Carlo y probabilidades bajo P y Q). Corre completo en unos 10 segundos. Las tasas de interés son supuestos ilustrativos, no las tasas de hoy.
Qué aprendí
Árbol de un periodo: q de 0.55 contra p de 0.70, Z de 0.7857 si sube y 1.5 si baja, E_P[Z] de 1.0000. El precio de hoy es 100.0000 con Q, 102.9703 con la probabilidad real y otra vez 100.0000 con P ponderando por Z. Un call con strike de 100 vale 5.4455 con Q y 6.9307 con P. Con 3 periodos los pesos Z van de 0.4851 (SSS) a 3.3750 (BBB), E_Q[pago] y E_P[Z por pago] son iguales (9.1416) y el call vale 8.8727.
Con 50 periodos y 200,000 caminos bajo P: E_P[S_N] descontado es 432.161, E_P[Z por S_N] descontado es 99.707 y E_P[Z] es 0.994. El tamaño efectivo de muestra al ponderar es de 2,292 caminos (1.1%) y los pesos van de 4.03 por 10 a la menos 5 hasta 1,541.81, con mediana de 0.095.
Girsanov con theta de 0.5: E_P[Z] de 0.9993 (0.9992, 0.9990 y 0.9997 en t de 0.25, 0.50 y 0.75). La media de W más theta t bajo P es de más 0.5013 y bajo Q de más 0.0016, con varianza de 0.9977. P(W tilde menor a 0) es 0.5005 bajo Q y 0.3090 bajo P; P(W tilde menor a menos 1) es 0.1581 bajo Q (teoría 0.1587) y 0.0667 bajo P. La probabilidad de que el máximo pase de 1 es 0.2918 bajo Q (0.3173 en continuo; con 100 tramos la corrección de discretización lleva la teoría a unos 0.29) y 0.4626 bajo P.
GBM del USD/MXN con c de 4%: theta de menos 0.060; E_P[S_T] de 20.4462 (teoría 20.4374) y E_P[Z por S_T] de 20.5931 (forward bajo Q de 20.5794). Theta va de más 0.287 con c de 0% a menos 0.408 con c de 8%. El error estándar de mu con 27.9 años es de 2.18 puntos (intervalo de 95% de menos 0.97% a más 7.58%) y theta queda entre menos 0.43 y más 0.31.
Call de 3 meses con strike de 20.00: precio exacto de Garman Kohlhagen de 0.4368 pesos y Monte Carlo bajo Q de 0.4368 con más menos 0.0013 (1,000,000 de simulaciones). Probabilidad de terminar en el dinero de 47.82% bajo Q (teoría de 47.85%). Con mu de menos 5%, 0%, 3.31%, 8% y 15%, el promedio ingenuo bajo P es de 0.2524, 0.3450, 0.4213, 0.5436 y 0.7623, el ponderado por Z de 0.4394, 0.4362, 0.4382, 0.4377 y 0.4367, y la probabilidad de terminar en el dinero bajo P de 32.81%, 40.91%, 46.69%, 54.81% y 66.43%.
Muestreo por importancia para P(W_1 mayor a 3.5), teoría de 2.326 por 10 a la menos 4: Monte Carlo simple con media de 2.294 por 10 a la menos 4 y error relativo de 19.3%; muestreo por importancia con media de 2.326 por 10 a la menos 4 y error relativo de 0.7%, una reducción de varianza de 852 veces.
Ejercicio 1 (árbol de dos periodos con u de 1.2, d de 0.8, r de 5% y p de 0.6): q de 0.625, Z de 1.0417 si sube y 0.9375 si baja; E_P[Z] de 1.0000; el put con strike de 100 vale 6.2925 con Q y con P ponderando por Z, y 6.9660 con P sin Z (diferencia de 0.6735); E_Q[S_2] descontado es 100.0000. Con p menor a q el activo rinde menos que la tasa libre de riesgo bajo P (valor esperado descontado de 98.1).
Ejercicio 2 (referencias, con la misma normal para call y put): put por Monte Carlo de 0.4650 con más menos 0.0013 contra 0.4651 exacto; C menos P de alrededor de menos 0.0284 con más menos 0.0022 contra menos 0.0283 de la paridad; probabilidad de terminar en el dinero del put de 52.1% bajo Q y 53.3% bajo P con mu de 3.31%; con c de 6% (rd de 9%) el call vale 0.4854 y su probabilidad bajo Q sube a 51.3%.
Conclusión

Cambiar de medida es reponderar los mismos caminos con la derivada de Radon Nikodym Z, y bajo la medida neutral al riesgo todo activo crece a la tasa libre de riesgo (para una moneda, el diferencial de tasas), así que el precio de un derivado es el valor esperado descontado del pago bajo Q y no depende de mu. En el USD/MXN mu se conoce con un error estándar de 2.18 puntos, de modo que no podría identificarse con datos del activo, y eso es justo lo que Girsanov permite evitar. Q sirve para valuar y P para medir el riesgo de una posición, y la misma herramienta usada a propósito sirve para reducir la varianza de Monte Carlo en eventos raros.

Resultados

Pesos de un árbol y de una simulación, bajo P y Q:

Medida	Estado o caminos	Valor
Árbol de 1 periodo	q (Q) contra p (P)	0.55 contra 0.70
Árbol de 1 periodo	Z si sube, Z si baja	0.7857 y 1.5
Árbol de 3 periodos	Z mínimo y máximo	0.4851 y 3.3750
50 periodos, 200,000 caminos	tamaño efectivo de muestra	2,292 (1.1%)

Call de 3 meses sobre USD/MXN (S_0 de 19.7725, strike de 20.00, tasas supuestas):

mu bajo P	Promedio ingenuo bajo P	Ponderado por Z	P(terminar en el dinero) bajo P
menos 5.00%	0.2524	0.4394	32.81%
0.00%	0.3450	0.4362	40.91%
3.31%	0.4213	0.4382	46.69%
8.00%	0.5436	0.4377	54.81%
15.00%	0.7623	0.4367	66.43%

Precio de mercado del riesgo con mu de 3.31% y sigma de 11.51%:

c (rd menos rf)	theta	Forward a 1 año
0%	más 0.287	19.7725
2%	más 0.114	20.1719
4%	menos 0.060	20.5794
6%	menos 0.234	20.9952
8%	menos 0.408	21.4193
Limitaciones
Las tasas (7% en pesos, 3% en dólares, diferencial de 4%) y el strike de 20.00 son supuestos ilustrativos, no datos de mercado; el precio del call es un ejemplo de Black Scholes con volatilidad constante de 11.51% (histórica) y no una cotización, y no incluye la sonrisa de volatilidad ni la prima de oferta y demanda.
El GBM supone volatilidad constante y rendimientos normales, así que el modelo bajo Q hereda las limitaciones de la clase 41 (no tiene colas gordas ni agrupamiento de volatilidad); la comparación de precios bajo P usa la mu calibrada con un error estándar de 2.18 puntos.
El teorema de Girsanov se verifica con theta constante y con 100 tramos; el máximo de la trayectoria se subestima por la discretización (0.2918 contra 0.3173 de la teoría continua) y no se probó con theta que dependa del tiempo o del estado.
La reponderación con 50 periodos deja un tamaño efectivo de muestra de 1.1%, así que ese procedimiento solo sirve como ilustración; el muestreo por importancia se probó con un solo evento (W_1 mayor a 3.5) y un solo desplazamiento (theta de 3.5), no se optimizó.
El ejercicio 1 usa un árbol recombinante de dos periodos con parámetros inventados y el ejercicio 2 usa las mismas tasas supuestas.

Clase 43: Feynman Kac
Qué hace
Resuelve a mano la ecuación del calor (v_tau igual a un medio de v_xx, con tau como el tiempo que falta) con la idea de que la solución es el promedio de lo que ven muchos borrachos: con g(x) igual a x al cuadrado, v es x al cuadrado más tau. Verifica la ecuación con diferencias finitas y la compara con un Monte Carlo de 1,000,000 de borrachos.
Resuelve un pago con pico, g(x) igual a máximo de x y 0, de tres formas (fórmula cerrada, Monte Carlo y diferencias finitas) y muestra que con dt entre dx al cuadrado igual a un medio el esquema explícito es una caminata aleatoria con probabilidades de un cuarto, un medio y un cuarto.
Escribe el teorema completo (viento, difusión y fuga con descuento) y lo verifica con un Ornstein Uhlenbeck (kappa de 2, s de 0.5, valores ilustrativos): la fórmula cerrada cumple la ecuación con viento y el Monte Carlo con discretización exacta de 400,000 caminos coincide, con y sin descuento de 7%.
Muestra por qué funciona (Ito sobre e a la menos r t por v de T menos t, X_t deja una martingala) y lo comprueba con el call de la clase 42: e a la menos rd t por V(t, S_t) tiene esperanza constante bajo Q y no bajo P (1,000,000 de caminos en 4 fechas).
Resuelve la ecuación de Garman Kohlhagen en una malla de log S con Crank Nicolson y suavizado de Rannacher, mide el orden de convergencia (Nx igual a Nt de 50 a 800) y compara contra la fórmula cerrada y Monte Carlo con 1,000,000 de simulaciones.
Saca delta y gamma de la malla y valúa en otros cinco spots sin volver a resolver.
Contenido
clase43_feynman_kac.ipynb: usa numpy, pandas, scipy y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv actualizado hasta el 16 de diciembre de 2026 (7,032 rendimientos), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (Feynman Kac con g(x) igual a x a la cuarta, con Monte Carlo, fórmula cerrada, verificación de la ecuación y diferencias finitas) y uno por cuenta propia (put y opción digital con la función pde_bs, y su orden de convergencia). Corre completo en unos 10 segundos. Las tasas de interés son supuestos ilustrativos, no las tasas de hoy.
Qué aprendí
Ecuación del calor con g(x) igual a x al cuadrado en x de 1.5 y tau de 2: v igual a 4.2500, con v_tau de 1.0000 igual a un medio de v_xx de 1.0000 y Monte Carlo de 4.2475 con más menos 0.0100.
Pago con pico en tau de 1: en x de 0, la fórmula da 0.39894, el Monte Carlo 0.40028 y las diferencias finitas 0.39888. Las diferencias finitas (malla de 401 puntos, 800 pasos) quedan a menos 0.00002 a menos 0.00006 de la fórmula; el Monte Carlo coincide a menos de 0.0014 en los cinco puntos (comparten los mismos borrachos y sus desviaciones van juntas).
Ornstein Uhlenbeck con x de 0.8 y tau de 0.7: v_tau de menos 0.14047 igual a mu v_x más un medio de s al cuadrado por v_xx (menos 0.14047); Monte Carlo de 0.09740 con más menos 0.00039 contra 0.09762 de la fórmula, y con descuento de 7% 0.09274 contra 0.09295.
Martingala del call (S_0 de 19.9975, strike de 20.00, 3 meses, sigma de 11.51%, tasas de 7% y 3%, precio de 0.5575): bajo Q e a la menos rd t por V(t, S_t) queda entre 0.5572 y 0.5584 (ruido de unos 0.0015); bajo P con mu de 3.34% baja a 0.5531, 0.5488, 0.5438 y 0.5397 al vencimiento, porque mu es menor que c de 4%.
Con el archivo actualizado el call vale 0.5575 pesos por dólar de nocional, contra 0.4368 de la clase 42 con el último cierre de 19.7725 (el dólar se acercó al strike).
Convergencia de la PDE del call (precio exacto de 0.557487): error de menos 0.005753 (50 pasos), menos 0.001378 (100), menos 0.000325 (200), menos 0.000072 (400) y menos 0.000014 (800), con razones de 4.18, 4.25, 4.50 y 5.16 (segundo orden). Con 400 por 400 el precio es 0.5574 en unas decenas de milisegundos; el Monte Carlo con 1,000,000 de simulaciones da 0.5570 con más menos 0.0015.
Delta de 0.57508 (exacta 0.57508) y gamma de 0.33729 (exacta 0.33728) con la malla de 800 por 800; la delta de cobertura de un call de 1 millón de dólares de nocional es de 575,083 dólares. Los precios en spots de 19.50 a 20.50 coinciden con los exactos a 4 o 5 decimales.
Ejercicio 1 (g de x igual a x a la cuarta, x de 1, tau de 1.5): fórmula cerrada x a la cuarta más 6 x al cuadrado tau más 3 tau al cuadrado igual a 16.75; Monte Carlo de 16.78 con más menos 0.06 (varía con la semilla); v_tau y un medio de v_xx son ambos 15.0000; diferencias finitas con 1,200 pasos dan 16.7481.
Ejercicio 2 (referencias, malla de 800 por 800): put de 0.3624 contra 0.3625 exacto; C menos P de 0.19504, igual a la paridad; digital de 0.5471 exacto con probabilidad de terminar en el dinero bajo Q de 55.7%, Monte Carlo cerca de 0.548 con más menos 0.001; delta del digital de 0.3374 (1600 por 1600) contra 0.3372; error del digital de menos 0.0305, menos 0.0147, menos 0.0069, menos 0.0030 y menos 0.0011 con 100, 200, 400, 800 y 1600 pasos (primer orden, por el salto del pago).
Conclusión

Feynman Kac dice que una ecuación diferencial parcial y una esperanza son la misma cosa: la solución de v_tau igual a mu v_x más un medio de sigma al cuadrado v_xx menos r v es el promedio descontado del pago sobre caminos aleatorios. La demostración usa Ito y martingalas: e a la menos r t por v de T menos t, X_t no tiene término de dt. En una variable de estado la ecuación en una malla converge en segundo orden y da el precio, la delta y la gamma de una vez; con muchas variables la malla crece exponencialmente y conviene Monte Carlo (clase 44). Los pagos con saltos bajan el orden de convergencia a uno.

Resultados

Tres métodos para el call de 3 meses sobre USD/MXN (S_0 de 19.9975, strike de 20.00, tasas supuestas):

Método	Precio	Error o desviación
Garman Kohlhagen (fórmula)	0.557487	0
PDE Crank Nicolson 400 por 400	0.5574	menos 0.000072
PDE Crank Nicolson 800 por 800	0.557473	menos 0.000014
Monte Carlo bajo Q, 1,000,000	0.5570	más menos 0.0015

Esperanza de e a la menos rd t por V(t, S_t) del call:

t (años)	Bajo Q	Bajo P (mu de 3.34%)
0.0000	0.5575	0.5575
0.0625	0.5578	0.5531
0.1250	0.5582	0.5488
0.1875	0.5578	0.5438
0.2500	0.5584	0.5397

Delta y gamma del call (malla de 800 por 800):

Cantidad	PDE	Exacta
Delta	0.57508	0.57508
Gamma	0.33729	0.33728
Limitaciones
Las tasas (7% en pesos, 3% en dólares), el strike de 20.00 y la volatilidad constante de 11.51% son supuestos ilustrativos, así que el precio del call de 0.5575 es un ejemplo de Garman Kohlhagen y no una cotización (sin sonrisa de volatilidad ni oferta y demanda). La diferencia contra los 0.4368 de la clase 42 viene de que el archivo ahora llega al 16 de diciembre (último cierre de 19.9975).
Los parámetros del Ornstein Uhlenbeck (kappa de 2, s de 0.5) son ilustrativos y no están calibrados al USD/MXN; el Monte Carlo del OU y de la martingala tienen ruido de simulación (la martingala bajo Q oscila unos 0.0015 alrededor del precio).
La PDE usa una malla uniforme en log S con fronteras de Dirichlet y un ancho de 8 desviaciones; no se probó con otros anchos, con mallas no uniformes ni con volatilidad que dependa de S o del tiempo. El orden de convergencia se midió solo para un call con un strike y un vencimiento.
El pago con pico de la celda 3 usa fronteras simples (0 y x) y un solo tau; el esquema explícito solo es estable con dt entre dx al cuadrado menor o igual a 1, y no se probó con otros pasos.
No cubre opciones americanas (clase 57), volatilidad estocástica (EDP de dos dimensiones, clase 59) ni derivación de Black Scholes por ecuación diferencial (clase 46); y no mide cuántas variables hacen que Monte Carlo le gane a la malla (se menciona, no se mide).
El digital converge en primer orden y no se suavizó el pago ni se usó otro esquema; el error con 1600 pasos (0.0011) sigue arriba de 0.0005.

Clase 44: Monte Carlo y reducción de varianza
Qué hace
Resuelve a mano un ejemplo donde se calcula cuánto ayuda una variable antitética: estimar E de e a la U (igual a e menos 1) con dos evaluaciones. La varianza de e a la U es 0.24204, la covarianza con e a la (1 menos U) es menos 0.23421 (correlación de menos 0.9677), y el estimador antitético tiene 30.9 veces menos varianza que el de dos uniformes independientes. Lo verifica con 400,000 repeticiones.
Define el call de 3 meses de las clases 42 y 43 (S_0 de 19.9975, strike de 20.00, sigma de 11.51%, tasas supuestas de 7% y 3%, precio exacto de Garman Kohlhagen de 0.557487) y seis estimadores: simple, antitético, control con una variable, control con dos variables, estratificado y Sobol. Verifica que son insesgados y mide el error de cada uno repitiendo la estimación muchas veces.
Mide el orden 1 entre raíz de N del método simple (N de 100 a 25,600), la cobertura del intervalo de 95% y la reducción de varianza de cada técnica con N de 4,096 y 8,192, incluida la tabla de eficiencia (varianza por tiempo).
Muestra cuándo las antitéticas empeoran (un straddle, con pago simétrico), la variable de control como regresión (R cuadrada de la regresión del pago contra los controles), la estratificación y Sobol en una dimensión, el muestreo por importancia de la clase 42 para un call muy fuera del dinero (strike de 23.00) y los números aleatorios comunes para una delta por diferencia finita.
Contenido
clase44_monte_carlo.ipynb: usa numpy, pandas, scipy (incluye scipy.stats.qmc para Sobol) y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv actualizado hasta el 16 de diciembre de 2026 (7,032 rendimientos), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (variable de control para el put y la paridad put call) y uno por cuenta propia (muestreo por importancia para una probabilidad de cola y para el precio del call con strike de 23.00, combinado con una variable de control). Corre completo en unos 15 segundos. Las tasas de interés, el strike y el vencimiento son supuestos ilustrativos.
Qué aprendí
Ejemplo a mano: Var(e^U) de 0.24204, Cov de menos 0.23421, varianza del estimador independiente de 0.12102 contra 0.00391 del antitético (30.9 veces menos); la simulación da 0.12117 y 0.00391, con medias de 1.71902 y 1.71834 contra 1.71828.
Error de Monte Carlo del call con el método simple: la desviación de la estimación baja de 0.07374 con N de 100 a 0.00519 con N de 25,600 (teoría sigma del pago entre raíz de N: 0.07540 y 0.00471), con pendiente log log de menos 0.483. Un intervalo de 95% de una corrida con N de 1,000 cubre el precio exacto 94.7% de 2,000 veces. Un decimal más de precisión cuesta 100 veces más simulaciones.
Antitéticas con N de 4,096 y 2,000 repeticiones: call con correlación de menos 0.542 entre f(z) y f(menos z) y 2.27 veces menos varianza (1 entre 1 más rho da 2.18); straddle con correlación de más 0.846 y 0.52 veces (la varianza se duplica).
Variable de control con N de 4,096 y 2,000 repeticiones: la R cuadrada de la regresión del pago contra S_T entre S_0 es 0.7994 con un control y 0.9709 con dos, que implica reducciones teóricas de 5.0 y 34.3 veces; lo medido fue de 4.8 y 33.4 veces (desviación de 0.005245 y 0.001990 contra 0.011500 del simple). Con pocas repeticiones salen números como 4.3 o 26 por ruido.
Estratificación y Sobol en una dimensión con N de 4,096: desviación de 0.0000866 y 0.0000881 contra 0.0114637 del simple, unas 17,000 veces menos varianza; la pendiente del error es de menos 0.51 con simple y menos 1.05 con Sobol. Es el mejor caso posible (un solo aleatorio por camino); no se probó con trayectorias largas.
Muestreo por importancia, call con strike de 23.00 (precio exacto de 0.005051 pesos, probabilidad de terminar en el dinero de 1.11%, z estrella de 2.286), N de 10,000 y 300 repeticiones: el simple ve unos 112 caminos en el dinero y tiene error relativo de 12.6%; con desplazamiento mu de 2.29 unos 4,968 caminos llegan al dinero, el error relativo baja a 1.2% y la varianza es 110.1 veces menor. Con mu de 0, 1, 2, 3 y 4 la reducción es de 1.0, 12.0, 82.5, 162.3 y 49.9 veces.
Delta del call por diferencia finita (exacta de 0.57508, h de 0.01, N de 10,000, 300 repeticiones): con normales distintas la desviación es de 0.50166; con normales comunes 0.00485 (10,684 veces menos varianza) y con el estimador pathwise 0.00488; las medias son 0.57476 y 0.57475.
Eficiencia con N de 8,192 y 1,000 repeticiones (varianza por tiempo, los tiempos dependen de la computadora): antitético 1.9 veces menos varianza, control con una variable 4.9, control con dos variables 32.8, estratificado 36,227 y Sobol 36,531; eficiencias de unas 3, 3, 15, y más de 10,000 en los dos últimos.
Ejercicio 1 (put con control S_T entre S_0, referencias): precio exacto de 0.36245; correlación de menos 0.81 y beta cercana a menos 8.0; error estándar de unos 0.0090 con el simple y 0.0053 con control; reducción de varianza de 2.9 veces. Usar S_T como control del put equivale a la paridad put call.
Ejercicio 2 (referencias, strike de 23.00): probabilidad exacta de 0.011124; error relativo de 9.4% (teoría) a 9.8% (medido) con el simple; con importancia mu de z estrella 1.7% y 34 veces menos varianza, con mu de 1 y de 4 unas 10 y 9 veces; para el precio del call con importancia 133 veces menos varianza y 198 veces al agregar la indicadora ponderada como control.
Conclusión

Monte Carlo baja el error como 1 entre raíz de N, así que la reducción de varianza (obtener el mismo error con menos simulaciones) es lo que decide si un cálculo es viable. Cada técnica explota algo que se sabe del problema: las antitéticas la monotonía del pago, la variable de control una media conocida y la regresión del pago contra ella, la estratificación y Sobol la uniformidad de los puntos, el muestreo por importancia (el Girsanov de la clase 42) la forma del evento raro, y los números aleatorios comunes el hecho de que dos simulaciones cercanas comparten ruido. Hay que probar cada una contra un valor conocido y vigilar que no empeore (el straddle con antitéticas) ni se pase de largo (mu de 4 en el muestreo por importancia).

Resultados

Reducción de varianza para el call ATM de 3 meses (S_0 de 19.9975, strike de 20.00, precio exacto de 0.557487, N de 8,192, 1,000 repeticiones):

Método	Desviación de la estimación	Veces menos varianza
Simple	0.007928	1.0
Antitético	0.005801	1.9
Control con una variable	0.003572	4.9
Control con dos variables	0.001384	32.8
Estratificado	0.000042	36,227
Sobol	0.000041	36,531

Muestreo por importancia del call con strike de 23.00 (precio exacto de 0.005051, N de 10,000):

Desplazamiento mu	Desviación	Error relativo	Veces menos varianza
0 (simple)	0.000628	12.4%	1.0
1	0.000183	3.6%	12.0
2	0.000070	1.4%	82.5
2.29 (z estrella)	0.000061	1.2%	110.1
3	0.000050	1.0%	162.3
4	0.000090	1.8%	49.9

Delta del call (exacta de 0.57508):

Método	Media	Desviación
Diferencia con normales distintas	0.56257	0.50166
Diferencia con normales comunes	0.57476	0.00485
Pathwise	0.57475	0.00488
Limitaciones
Las tasas (7% en pesos, 3% en dólares), el strike de 20.00, el vencimiento de 3 meses y la volatilidad constante de 11.51% son supuestos ilustrativos; el call es un ejemplo de Garman Kohlhagen y no una cotización, y el archivo llega al 16 de diciembre de 2026 (las clases 40 a 42 usan datos hasta el 4 de diciembre).
Todas las comparaciones son de una opción europea con una sola variable aleatoria. La ventaja de la estratificación y de Sobol (unas 17,000 veces) es el mejor caso y no se probó con pagos con trayectoria ni con varios activos, donde se reduce mucho; no se vio el puente browniano ni la ordenación por componentes principales.
Las reducciones de varianza son de una corrida de 300 a 2,000 repeticiones y cambian con la semilla (por ejemplo 4.3 a 5.1 veces para el control con una variable); los tiempos y las eficiencias dependen de la computadora y de cómo se escribió el código.
El muestreo por importancia usa un desplazamiento de una sola dimensión escogido a mano (z estrella) y un solo strike; no se optimizó y no se probó con trayectorias ni con carteras.
La delta por diferencia finita con normales comunes se probó solo con un call (pago continuo); con pagos con saltos (digitales) se espera que sea inestable, pero no se probó en esta clase.
El ejercicio 1 usa un solo put con un solo control y el ejercicio 2 un solo strike; las referencias de los ejercicios vienen de una corrida aparte con otra semilla.

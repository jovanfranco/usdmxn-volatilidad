# Bloque 6: Señales sistemáticas en divisas (clases 23 a 30)

[Volver al README](../README.md)

## Qué hace

* Construye una señal de momentum (tendencia) para seis pares de divisas contra el dólar: si el par subió en las últimas L días la posición es larga, y si bajó es corta, con tamaño ajustado por volatilidad (EWMA con lambda de 0.94, volatilidad objetivo de 10% por par y tope de 3 veces).
* Aplica un rezago de un día: la señal calculada al cierre de t gana el rendimiento de t más 1, para no usar información que todavía no se tenía.
* Prueba cuatro ventanas fijadas antes de ver los resultados (21, 63, 126 y 252 días) y un Combo que promedia las cuatro señales, y las compara con una referencia de siempre largo dólar con la misma escala de volatilidad.
* Corrige por pruebas múltiples con Bonferroni (5 pruebas), revisa la estabilidad por mitades y por año calendario, y mide cómo cambian los resultados con costos de 0, 1, 2, 5 y 10 puntos base por unidad operada. No incluye carry.
* Demuestra cuánto infla un resultado usar información del futuro (fuga de información), comparando el Sharpe con y sin rezago para ventanas de 5, 21, 126 y 252 días y con una prueba de control: se quita a cada par su rendimiento promedio, se remuestrean los días al azar (100 repeticiones) y se corre el mismo pipeline, que debe dar un Sharpe cercano a cero.
* Combina tres señales de signo (momentum de 126 días, reversión de 5 días y reversión de 504 días) en un promedio, con la misma escala de volatilidad (objetivo de 10% por par y tope de 3 veces), y compara el Sharpe combinado observado con el que predice la fórmula según la correlación entre señales.
* Corrige con Bonferroni (4 pruebas: las tres señales y la combinada) y mide costos de 0, 1, 2 y 5 puntos base por unidad operada. No incluye carry.
* Agrega el carry al rendimiento de estar largo en dólares: a cada día se le suma el diferencial de tasas anual (tasa del dólar menos tasa de la otra moneda) entre 252. Las tasas son de corto plazo, de FRED, con un dato por mes y un rezago de un mes (la tasa de un mes solo se usa desde el mes siguiente).
* Prueba una señal de carry de signo (largo USD si el dólar paga más y corto si paga menos), con la misma escala de volatilidad (objetivo de 10% por par y tope de 3 veces), y la compara con el momentum de 126 días, con la combinación de ambos y con la referencia de siempre largo dólar, todos con rendimiento total (precio más intereses).
* Separa el rendimiento del carry en intereses y movimiento del precio, mide su riesgo de cola (peor mes, asimetría y caída máxima), hace un control con las señales repartidas al azar entre pares (200 repeticiones) y prueba costos de 0, 1, 2 y 5 puntos base. Corrige con Bonferroni (3 pruebas).
* Toma el carry de la clase 25 (A) y prueba dos reglas de riesgo: B ajusta el tamaño de la posición según la volatilidad reciente de la cartera (EWMA con lambda de 0.94, apalancamiento igual a 4.5% entre la volatilidad estimada, con tope de 2 veces), y C reduce la exposición a la mitad mientras la cartera esté a más de 3% por debajo de su máximo. Los parámetros (4.5%, tope de 2 y umbral de 3%) se fijaron antes de ver los resultados y no se optimizaron.
* Mide rendimiento, volatilidad, Sharpe, peor mes, asimetría, caída máxima, la pérdida promedio del peor 5% de los días y el cociente de rendimiento entre caída máxima (Calmar). Compara el Sharpe de B y C contra A con un bootstrap por bloques de 21 días (1,000 remuestreos), hace un control mezclando en el tiempo el apalancamiento de B (200 repeticiones) y prueba costos de 0, 1, 2 y 5 puntos base.
* Arma una familia de 19 reglas de riesgo sobre el carry de la clase 25: sin regla (A), 12 de volatilidad objetivo (B, con lambda de 0.90, 0.94, 0.97 y 0.99 y topes de 1.5, 2 y 3) y 6 de reducción de exposición tras una caída (C, con umbrales de 2%, 3% y 5% y exposición de 0.25 o 0.5). Calcula el Sharpe de cada una y corrige la mejor con Bonferroni (19 pruebas).
* Hace una validación hacia adelante: cada 126 días elige la regla con mejor Sharpe en el pasado (ventana creciente, con mínimo de 252 días), la usa los 126 días siguientes y mide el lugar que ocupa entre las 19 en ese periodo. Compara el resultado fuera de muestra contra A, contra el promedio de las 19, contra la regla de la clase 26 y contra la mejor de toda la muestra (que usa el futuro).
* Construye una señal de valor con el tipo de cambio real de cada par: TCR = tipo de cambio por inflación de Estados Unidos entre inflación de la otra moneda (índices de precios al consumidor de FRED con rezago de 2 meses). La señal es el signo contrario de la desviación del logaritmo del TCR contra su promedio de 60 meses: si el dólar está caro la posición es corta, y si está barato es larga. Usa precios desde 2014 y tiene la misma escala de volatilidad (objetivo de 10% por par y tope de 3 veces) y los rendimientos totales con intereses de la clase 25.
* Cuando FRED no tiene inflación reciente, prolonga la serie con el crecimiento de sus últimos 12 meses y lo avisa. Compara valor con carry, momentum de 126 días, carry más valor, carry más valor más momentum, valor solo con precio y la referencia de siempre largo dólar, y corrige con Bonferroni (5 pruebas). Hace un control con las señales de valor repartidas al azar entre pares (200 repeticiones) y prueba costos de 0, 1, 2 y 5 puntos base.
* Repite el estudio de valor solo para USD/MXN con inflación completa de enero de 1995 a octubre de 2026: INPC del INEGI (promedio de las dos quincenas de cada mes) y CPI-U de Estados Unidos sin ajuste estacional (octubre de 2025 interpolado porque el BLS no lo publicó). El tipo de cambio real es USD/MXN promedio mensual por CPI de Estados Unidos entre INPC, y la desviación es su logaritmo menos el promedio de los 60 meses anteriores. Para expresarlo en pesos por dólar se divide entre el cociente CPI de Estados Unidos sobre INPC de octubre de 2026 (dólar a precios de octubre de 2026).
* Estima la vida media con un AR(1) y una prueba ADF, regresa el cambio del USD/MXN en los 12 meses siguientes (desde el cierre del mes siguiente, por el rezago de publicación) contra la desviación con errores Newey-West de 12 rezagos, y lo resume por quintiles. Prueba una regla mensual de largo dólar si está barato y corto si está caro (rezago de 2 meses), con un control que gira la serie de posiciones al azar (2,000 veces), cinco ventanas (36, 48, 60, 84 y 120 meses) con Bonferroni y una versión con intereses (Cetes a 28 días contra T-bill a 3 meses).
* Retoma la regla de valor de USD/MXN de la clase 29 (comprar dólares si la distancia del tipo de cambio real contra su promedio de 60 meses es negativa y venderlos si es positiva, con rezago de 2 meses) y analiza cuándo falla: localiza las tres peores caídas (fecha del máximo, del mínimo, recuperación y meses abajo) y los 5 peores meses con su posición y el movimiento del USD/MXN.
* Prueba tres variantes definidas antes de ver los resultados: una zona neutral (umbrales de 0%, 2.5% y 5% con Bonferroni de 3 pruebas, midiendo cambios de posición por año y tiempo fuera), un tamaño de posición por volatilidad (objetivo de 10% con la volatilidad de 12 meses conocida al cierre del mes anterior y tope de 2 veces) y una validación hacia adelante (walk forward) que cada año escoge entre umbrales de 0%, 2.5%, 5% y 7.5% con el pasado, empezando con 10 años de entrenamiento (2000 a 2009). Mide además costos de 0, 1, 2 y 5 puntos base por unidad de posición cambiada.
  
## Contenido

* `clase23_momentum_fx.ipynb`: momentum con `numpy`, `pandas` y `scipy`. Ejemplo a mano con precios de 100, 102, 104, 103, 101, 100 y 102 y una ventana de 3 días: las señales al cierre de los días 3, 4 y 5 son más 1, menos 1 y menos 1, y ganan los rendimientos del día siguiente (menos 1.942%, más 0.990% y menos 2.000%), con un total de menos 2.952% por los cambios de dirección. Con datos reales de seis pares contra el dólar (USD/MXN, USD/JPY, USD/EUR, USD/GBP, USD/CAD y USD/BRL), se evalúan 1318 días del 28 de septiembre de 2021 al 21 de octubre de 2026 (5.23 años), y los primeros 252 días se usan solo para calentar la señal.
* `clase24_fuga_y_combinar_senales.ipynb`: fuga de información y combinación de señales con `numpy`, `pandas` y `scipy`. Ejemplo a mano de fuga con rendimientos de 1%, menos 2% y 0.5% y señales de signo: con trampa ganan 1%, 2% y 0.5% (total 3.5%) y sin trampa menos 2% y menos 0.5% (total menos 2.5%). Ejemplo a mano de combinación con la fórmula Sharpe combinado igual a S por la raíz de N entre (1 más (N menos 1) por rho), con S de 0.4: para N de 2, 3 y 5 y rho de 0, 0.3 y 0.9 da 0.566, 0.496 y 0.410; 0.693, 0.548 y 0.414; y 0.894, 0.603 y 0.417. Con datos reales de seis pares contra el dólar (USD/MXN, USD/JPY, USD/EUR, USD/GBP, USD/CAD y USD/BRL) se usan 1,570 días del 8 de octubre de 2020 al 21 de octubre de 2026 y se evalúan 1,065 días desde el 15 de septiembre de 2022 (4.23 años), porque la señal de 504 días necesita calentamiento y todas se miden en las mismas fechas.
* `clase25_carry_fx.ipynb`: carry en divisas con `numpy`, `pandas` y `scipy`. Ejemplo a mano de una posición corta en USD/MXN con tasas supuestas de 7% (peso) y 4% (dólar): en 5 días con rendimientos de USD/MXN de 0.2%, menos 0.1%, 0.4%, menos 0.3% y 0.1%, el precio da menos 0.300%, el carry (3% entre 252 por día) da 0.0595% y el total es menos 0.2405%. Con un carry de 3% y una volatilidad de precio de 12%, el Sharpe del carry puro es 0.25, y un año con el precio una desviación en contra deja menos 9%. Con datos reales de seis pares contra el dólar (USD/MXN, USD/JPY, USD/EUR, USD/GBP, USD/CAD y USD/BRL) se usan 1,570 días del 8 de octubre de 2020 al 21 de octubre de 2026 y se evalúan 1,065 días desde el 15 de septiembre de 2022 (4.23 años), las mismas fechas de la clase 24. Las tasas vienen de FRED: interbancaria a 3 meses (OCDE) para Estados Unidos, México, Japón y Canadá, tasa de depósito del BCE para el euro (serie diaria, promediada por mes), y tasa de call money para Gran Bretaña y Brasil. El diferencial promedio contra el dólar desde septiembre de 2022 es de menos 5.30 puntos para USD/MXN, 4.05 para USD/JPY, 1.80 para USD/EUR, 0.27 para USD/GBP, 0.94 para USD/CAD y menos 8.72 para USD/BRL.
* `clase26_gestion_riesgo_carry.ipynb`: gestión de riesgo del carry con `numpy`, `pandas` y `scipy`. Ejemplos a mano: con un objetivo de 4.5% y un tope de 2, una volatilidad estimada de 2%, 3%, 4.5%, 6% y 9% da un apalancamiento de 2.00 (el tope corta el 2.25), 1.50, 1.00, 0.75 y 0.50; una pérdida de 7.43%, 10%, 20% y 50% exige ganar 8.03%, 11.11%, 25% y 100% para recuperarse; y con 6 días de ejemplo (0.4%, 0.3%, menos 2.0%, menos 1.5%, 1.0% y 1.2%) la caída llega a menos 3.5% el día 4 y la exposición del día siguiente baja a 0.5. Con datos reales de los mismos seis pares y tasas de la clase 25 (1,570 días del 8 de octubre de 2020 al 21 de octubre de 2026, con 1,065 días evaluados desde el 15 de septiembre de 2022, 4.23 años).
* `clase27_validacion_reglas_riesgo.ipynb`: validación hacia adelante de reglas de riesgo con `numpy`, `pandas` y `scipy`. Ejemplo a mano con tres estrategias de Sharpe de entrenamiento de 0.8, 0.5 y 0.2 (X, Y y Z) y de prueba de menos 0.1, 0.4 y 0.3: la elegida con el pasado (X) queda en el lugar 3 de 3 y el promedio de las tres (0.20) la habría superado. Simulación de 19 estrategias sin ventaja real con 4.23 años de datos: el Sharpe del mejor promedia 0.89 y el 95% de las veces queda menor a 1.36. Con datos reales de los mismos seis pares y tasas de la clase 25 (1,570 días del 8 de octubre de 2020 al 21 de octubre de 2026, con 1,065 días evaluados desde el 15 de septiembre de 2022, 4.23 años).
* * `clase28_valor_tipo_cambio_real.ipynb`: valor en divisas con `numpy`, `pandas` y `scipy`. Ejemplo a mano: con un tipo de cambio de 17 y una inflación acumulada de 3% en México y 5% en Estados Unidos, el tipo de cambio real pasa de 17.00 a 18.64 (cambio de 9.2%) y el tipo de cambio que lo habría mantenido igual (paridad) es 17.33. Con el dólar a 19 está 9.6% por arriba de esa paridad y la señal es corta en dólares. Con logaritmos, un TCR actual de 2.95 contra un promedio de 2.855 da una desviación de 0.095 (9.5%) y la misma señal.
* `clase29_valor_usdmxn.ipynb`: valor en USD/MXN con `numpy`, `pandas`, `scipy` y `statsmodels`. Ejemplo a mano con seis meses inventados (desviaciones de menos 10, menos 5, 0, 5, 10 y 15 y cambios de 8, 4, 1, menos 1, menos 3 y menos 6): covarianza de menos 38.75, varianza de 72.92 y pendiente de menos 0.531; con phi de 0.97 la vida media es de 22.8 meses. Usa `usdmxn_mensual.csv` (tipo de cambio, INPC y CPI) y `tasas_mensuales.csv` (Cetes a 28 días y T-bill a 3 meses).
* `clase30_cuando_falla_valor.ipynb`: análisis de fallas de la regla de valor con `numpy`, `pandas` y `scipy`, usando `usdmxn_mensual.csv`. Ejemplo a mano con rendimientos mensuales de 2, menos 3, 1, menos 4, menos 2, 3, 5 y menos 1 por ciento: valor acumulado, máximo, caída por mes y caída máxima de menos 7.83% en el mes 5. También cuenta cambios de posición con y sin zona neutral (3 contra 2) y calcula la posición por volatilidad (volatilidad de 20% y objetivo de 10% da 0.50).
  
## Qué aprendí

* Momentum es una hipótesis económica con una regla simple. En un mercado que cambia de dirección pierde, y el rezago de un día es lo que evita hacer trampa con la información del mismo día.
* En estos datos, ninguna de las cuatro ventanas ni el Combo mostró evidencia de ventaja. Los Sharpe antes de costos fueron menos 0.33 (21 días), 0.14 (63 días), menos 0.22 (126 días), 0.21 (252 días) y menos 0.08 (Combo), con un error estándar de 0.44. Los p fueron de 0.45 a 0.85 y con Bonferroni todos quedaron en 1.0.
* La referencia de siempre largo dólar con la misma escala tuvo un Sharpe de 0.50 (t de 1.15, p de 0.25), mayor que el de todas las variantes de momentum, aunque tampoco significativo.
* El Combo tuvo una correlación de 0.12 con siempre largo dólar: no era simplemente una apuesta al dólar. Con la señal de 126 días, la fracción de días largo dólar fue de 0.70 en USD/JPY, 0.67 en USD/CAD, 0.52 en USD/EUR, 0.51 en USD/GBP, 0.45 en USD/BRL y 0.35 en USD/MXN.
* Las ventanas lentas tuvieron un Sharpe positivo en la primera mitad del periodo (de 0.29 a 0.60) y negativo en la segunda (de menos 0.01 a menos 0.82). El Combo por año fue de 0.44 en 2021 (solo desde el 28 de septiembre), 0.95 en 2022, 0.11 en 2023, 0.23 en 2024, menos 0.83 en 2025 y menos 1.31 en 2026 (hasta el 21 de octubre). Cada año tiene un error estándar cercano a 1, así que estas diferencias no son concluyentes.
* Los costos pesan mucho. La rotación fue de 71.4 unidades por año en la ventana de 21 días, 48.6 en la de 63, 34.8 en la de 252 y 43.4 en el Combo. Con 1 punto base el Sharpe de la ventana de 63 días baja de 0.14 a 0.05, y con 5 puntos base es menos 0.28. Cada punto base cuesta cerca de 0.1 de Sharpe.
* La ausencia de evidencia no es evidencia de ausencia: con cinco años, seis pares y un error estándar de 0.44, el experimento solo detectaría una ventaja grande.
* La fuga de información ocurre cuando la señal de hoy gana el rendimiento de hoy, algo que no se podía saber al armar la posición. El rezago de un día la evita, y por eso el código usa `shift(1)`.
* La fuga infla más mientras más corta es la ventana, porque el rendimiento del propio día pesa más dentro de la señal. El Sharpe con rezago contra el Sharpe con trampa fue de menos 0.03 contra 10.90 con 5 días, menos 0.24 contra 4.67 con 21 días, menos 0.78 contra 1.90 con 126 días y 0.03 contra 1.63 con 252 días.
* La prueba de control sirve para saber si el pipeline es honesto: con datos sin patrón, el Sharpe debe dar cerca de cero. Con rezago dio un promedio de menos 0.02 (desviación estándar de 0.44) y sin rezago 2.14 (desviación estándar de 0.32). Un Sharpe de 2.14 con puro ruido solo se explica por la fuga. Se le quita a cada par su rendimiento promedio antes de remuestrear, porque si no la señal puede "descubrir" la tendencia propia del par y el control sale sesgado.
* Combinar señales ayuda según su correlación: con tres señales de Sharpe 0.4, el combinado es 0.693 si son independientes, 0.548 con correlación de 0.3 y 0.414 si son casi copias (0.9). Y si cada señal tiene Sharpe 0, el combinado es 0: combinar reduce el riesgo, pero no crea ventaja donde no la hay.
* En los datos reales, ninguna señal fue significativa. El momentum de 126 días tuvo un Sharpe de menos 0.78 (t de menos 1.60, p de 0.109, y 0.435 con Bonferroni), la reversión de 5 días 0.03 (p de 0.946) y la de 504 días 0.50 (p de 0.309), con un error estándar del Sharpe de 0.49. La combinada tuvo menos 0.24 (p de 0.622). La referencia de siempre largo dólar tuvo 0.15.
* Las señales tuvieron correlaciones bajas o negativas (momentum contra reversión larga, menos 0.52; momentum contra reversión corta, menos 0.12; reversión corta contra larga, 0.06), con un promedio de menos 0.195. La combinada bajó la volatilidad (2.5%, contra 5.0% a 5.7% de las individuales), pero el Sharpe promedio de las individuales era de menos 0.084, así que el combinado también fue negativo: la fórmula predijo menos 0.186 y se observó menos 0.240.
* El Sharpe del momentum de 126 días fue de menos 0.78 en esta clase y de menos 0.22 en la 23, con la misma regla de escala. La diferencia viene del periodo (esta clase evalúa desde el 15 de septiembre de 2022 y la 23 desde el 28 de septiembre de 2021) y muestra cuánto cambia un resultado de Sharpe con la ventana de datos.
* Los costos pesan según la rotación anual. La reversión de 5 días rota 142.87 unidades por año y pasa de un Sharpe de 0.03 a menos 0.22 con 1 punto base, menos 0.46 con 2 y menos 1.20 con 5. La reversión de 504 días rota 26.98 y pasa de 0.50 a 0.44, 0.39 y 0.23. La combinada rota 59.67 y pasa de menos 0.24 a menos 0.48, menos 0.72 y menos 1.43.
* Un resultado nulo, reportado con claridad y con un control que demuestra que el pipeline es honesto, vale más que un Sharpe espectacular que viene de una trampa.
* * El carry es lo que una posición cobra por tener la moneda de mayor tasa, y se suma al rendimiento del precio. Una posición larga en una moneda de tasa alta cobra intereses todos los días, pero el precio puede moverse en contra por más de lo cobrado. Con un carry de 3% y una volatilidad de 12%, el Sharpe sin tendencia del precio es solo 0.25.
* Para no mirar el futuro, la tasa de un mes solo se usa desde el mes siguiente, y la posición de hoy gana el rendimiento de mañana (`shift(1)`), igual que en la clase 24. Las series diarias se pasan a un promedio por mes antes de aplicar el rezago, para que todas las monedas queden con una observación por mes.
* El carry fue la señal con mejor resultado del bloque: rendimiento de 4.37% anual con volatilidad de 4.67%, Sharpe de 0.94, t de 1.93 y p de 0.054, pero con Bonferroni (3 pruebas) el p es 0.163 y el error estándar del Sharpe es 0.49, así que no hay evidencia suficiente de que sea una ventaja real.
* Casi todo el rendimiento viene de los intereses (3.74% anual) y muy poco del precio (0.63%). Con solo el precio, el Sharpe es 0.14. En teoría, las monedas de tasa alta deberían depreciarse lo suficiente para borrar el carry, y aquí el precio no lo borró, pero esa parte del resultado no es significativa.
* La señal fue siempre corto USD contra MXN y BRL (0.00 de días largo USD) y largo USD contra JPY (1.00), EUR (1.00), CAD (0.97) y GBP (0.72), y GBP fue la que más cambió de lado porque su diferencial es el más chico.
* El carry tiene asimetría negativa de menos 0.77: muchos meses chicos a favor y pocos meses grandes en contra. El peor mes fue agosto de 2024, con menos 3.74% (un mes en que el carry con el yen se desarmó, asociación hecha de memoria y no probada), y la caída máxima fue de menos 7.43%, cerca de dos años de intereses. Siempre largo dólar tuvo asimetría de 0.25 y una caída máxima de menos 13.03%.
* Combinar el carry con el momentum no ayudó: la combinada tuvo un Sharpe de 0.13, contra 0.94 del carry solo, porque el momentum de 126 días tuvo un Sharpe de menos 0.60 (t de menos 1.23). La correlación entre ambos fue de menos 0.02, así que son independientes, pero combinar con una señal de Sharpe negativo no ayuda. Es la misma lección de la clase 24.
* Un control con las señales repartidas al azar entre pares sirve para ver si importa que cada par tenga la señal que le toca. Con 200 repeticiones, el Sharpe promedio fue de [PEGAR] (desviación estándar de [PEGAR]) contra 0.94 del carry real, y una fracción de [PEGAR] de los repartos igualó o superó al real. Repartir también los intereses, y no solo las señales, sesga el control a favor, porque regala intereses que el par no paga.
* Los costos pesan según la rotación. El carry rota 11.49 unidades por año y baja de 0.94 a 0.81 con 5 puntos base. El momentum rota 44.69 y pasa de menos 0.60 a menos 0.99, y la combinada rota 23.51 y pasa de 0.13 a menos 0.19. Una señal lenta es más barata de operar.
* La volatilidad se agrupa, así que el riesgo reciente predice el riesgo próximo mejor que lo que el rendimiento reciente predice el rendimiento próximo. Esa es la razón de ajustar el tamaño de la posición por la volatilidad estimada con datos hasta el cierre de t, y aplicarlo al día t más 1.
* La volatilidad objetivo (B) subió el Sharpe del carry de 0.94 a 1.11 y mejoró la cola: la asimetría pasó de menos 0.77 a menos 0.27, el peor mes de menos 3.74% a menos 3.04%, la caída máxima de menos 7.43% a menos 6.87% y el cociente de rendimiento entre caída máxima de 0.59 a 0.77. El apalancamiento promedió 1.03, entre 0.65 y 1.78, y nunca tocó el tope.
* El p de 0.023 de B compara contra cero y hereda gran parte del resultado de A. La comparación relevante es contra A: la diferencia de Sharpe fue de 0.17 con un intervalo de 95% de menos 0.04 a 0.35, que incluye el cero, aunque B ganó en 94% de los remuestreos. Con Bonferroni sobre las cinco estrategias probadas en las clases 25 y 26, el p de B es cercano a 0.11.
* El control con el apalancamiento de B mezclado en el tiempo (mismo promedio, momentos al azar) dio un Sharpe promedio de 0.92 (desviación estándar de 0.09) contra 1.11 real, y solo 1% de los repartos lo igualó. En la caída máxima el azar promedió menos 8.12% (desviación de 0.70) contra menos 6.87% real (4% del azar igual o mejor), y en el peor mes menos 3.95% (desviación de 0.45) contra menos 3.04% real (1%). Las tres medidas están correlacionadas, así que no son tres pruebas independientes.
* B no redujo la pérdida promedio del peor 5% de los días (menos 0.701% contra menos 0.702% de A): un golpe repentino llega antes de que el EWMA lo registre. Ayuda más ante estrés que dura varios días.
* La reducción de exposición tras caída (C) fue la más protectora en la cola: peor mes de menos 1.87% y caída máxima de menos 5.49%. A cambio, el rendimiento bajó de 4.37% a 3.74% y el Sharpe de 0.94 a 0.89, con media exposición en 29% de los días. La diferencia de Sharpe contra A fue de menos 0.05 (intervalo de menos 0.29 a 0.21). Es un costo de protección, parecido a una prima de seguro.
* Los costos pesan según la rotación. A rota 11.49 unidades por año, B 19.94 y C 13.92. Con 5 puntos base, el Sharpe baja a 0.81 en A, 0.90 en B y 0.72 en C.
* Elegir la mejor de varias estrategias con el pasado puede ser engañoso: entre 19 estrategias sin ventaja real, el Sharpe del mejor promedia 0.89 por puro azar (95% de las veces menor a 1.36, con 4.23 años de datos). Un Sharpe alto del mejor de una familia no es evidencia por sí solo, y por eso se corrige por el número de pruebas y se valida hacia adelante.
* Dentro de la familia, las reglas de volatilidad objetivo (B) con reacción más rápida del EWMA tuvieron mejor Sharpe: 1.01 con lambda de 0.99, 1.06 con 0.97, 1.11 con 0.94 y de 1.14 a 1.18 con 0.90, contra 0.94 sin regla. El tope (1.5, 2 o 3) casi no cambió el resultado, porque rara vez se activa. Todas las reglas de reducción tras caída (C) quedaron por debajo de A (de 0.75 a 0.89).
* La mejor regla en toda la muestra (lambda de 0.90 y tope de 1.5) tuvo un Sharpe de 1.18 (p de 0.016), pero con Bonferroni de 19 pruebas el p es 0.295. Como las 19 reglas están muy correlacionadas, Bonferroni es conservador, pero el 1.18 cae dentro de lo que el azar produce entre 19 estrategias independientes.
* En la validación hacia adelante (7 periodos de 126 días desde el 4 de septiembre de 2023), se eligió siempre la misma regla (lambda de 0.90 y tope de 1.5), así que no hubo cambios entre periodos. Su lugar promedio en la prueba fue 5.1 de 19 (sin habilidad se espera 10): quedó en el lugar 1 o 2 en 5 de los 7 periodos y en los lugares 18 y 11 en los otros dos.
* Fuera de muestra (813 días, 3.23 años, con un error estándar del Sharpe de 0.56), la regla elegida tuvo un Sharpe de 1.09 (p de 0.050) contra 0.93 sin regla, 1.01 del promedio de las 19 y 1.06 de la regla de la clase 26. Las diferencias (de 0.04 a 0.17) son mucho menores que el error estándar, y la caída máxima de la elegida (menos 7.37%) casi no mejoró la de A (menos 7.44%).
* Como la regla elegida nunca cambió, la validación hacia adelante da exactamente el mismo resultado que la mejor de toda la muestra, así que aporta poca evidencia independiente. La estabilidad de la elección es una señal a favor, pero no demuestra una ventaja.
* Reaccionar más rápido a la volatilidad cuesta más rotación: A rota 11.49 unidades por año, B con lambda de 0.94 y tope de 2 rota 19.94, B con lambda de 0.90 y tope de 3 rota 27.25 y C con caída de 3% rota 13.92.
* La señal de valor no mostró ventaja: Sharpe de menos 0.27, con t de menos 0.49 y p de 0.62 (Bonferroni de 1.00), con un error estándar de 0.49 en 4.23 años. Ningún Sharpe de la clase se distingue de cero salvo, sin corregir, el carry (0.94, p de 0.054, y 0.271 con Bonferroni de 5 pruebas).
* Valor es una señal lenta: el tipo de cambio real tarda años en regresar a su promedio, y hay 84 meses con señal desde diciembre de 2018. En una muestra de 4.23 años pesa poco la reversión y mucho la deriva del precio y los intereses.
* Separar los intereses ayuda a entender el resultado: con precio solo el Sharpe es 0.13 (rendimiento de 0.62%), y con intereses es menos 0.27 (rendimiento de menos 1.30%), una diferencia de unos 1.9 puntos porcentuales al año. La señal estuvo larga en dólares el 71% de los días contra MXN y el 29% contra BRL, dos monedas con tasas mucho más altas que la de Estados Unidos, así que paga carry negativo.
* En el control con señales repartidas al azar entre pares, el Sharpe promedió 0.54 (desviación de 0.41, de menos 0.34 a 1.33) y el 98% de los repartos igualó o superó el real de menos 0.27. Se lee como que la señal real cae en pares donde se paga carry, no como evidencia de que valor funcione al revés: con 4.23 años y seis pares muy ligados, la diferencia de unas 2 desviaciones no es concluyente.
* Valor y carry se contrarrestan (correlación de menos 0.55), mientras que valor y momentum tienen menos 0.33 y carry y momentum menos 0.02. Combinar carry con valor baja la volatilidad de 4.67% a 2.28% y la caída máxima de menos 7.43% a menos 3.33%, pero también el rendimiento de 4.37% a 1.07% y el Sharpe de 0.94 a 0.47. Reduce el riesgo sin mejorar el rendimiento por unidad de riesgo.
* El momentum de 126 días quedó en menos 0.60 con una caída máxima de menos 20.69%, y carry más valor más momentum en menos 0.05. Valor tiene rotación de 10.28 unidades por año, y con 5 puntos base el Sharpe baja de menos 0.27 a menos 0.40 (casi no cambia la conclusión).
* La calidad de los datos importa más que el modelo: solo las series de inflación de Estados Unidos y de la zona euro llegan a octubre de 2026. Las de México (hasta julio de 2024), Japón (junio de 2021), Gran Bretaña y Canadá (marzo de 2025) y Brasil (abril de 2025) se prolongaron. Para el yen son 64 meses de inflación supuesta, así que su desviación de 24.4% (dólar caro) y que nunca haya estado larga en dólares contra JPY ni CAD son poco confiables. Al repetir USD/MXN con el INPC completo del INEGI (clase 29), la desviación de octubre de 2026 fue de menos 2.6% y no de menos 9.0%, lo que confirma que la inflación prolongada distorsionaba el resultado.
* Con inflación completa, el tipo de cambio real de USD/MXN estaba en octubre de 2026 a menos 2.6% de su promedio de 5 años (a más 3.9% de toda su historia). Con el cierre del 30 de noviembre (19.69) la desviación estimada es de más 3.9% en logaritmos (unos 4.0% como porcentaje simple: 19.69 entre 18.93), suponiendo la misma inflación de noviembre que la de octubre. La distribución histórica va de menos 18.3% a más 30.9% y la mitad central de los meses de menos 4.9% a más 6.7%, así que hoy no es un extremo.
* El promedio de 5 años equivale a USD/MXN de 18.93 a precios de octubre de 2026, y los rangos de la desviación se traducen a niveles: muy barato (menos de menos 15%) abajo de 16.1, barato de 16.1 a 18.0, normal (de menos 5% a más 7%) de 18.0 a 20.3, caro de 20.3 a 22.7 y muy caro (más de 20%) arriba de 22.7. Estos niveles suben unos centavos al mes con la inflación.
* Por rangos, la desviación estuvo en muy barato 4.3% de los meses (diciembre de 1999 a agosto de 2000 y julio de 2023 a mayo de 2024), en barato 20.4%, en normal 50.5%, en caro 18.9% y en muy caro 5.9% (agosto de 2015 a marzo de 2017).
* La desviación de menos 9.0% de USD/MXN de la clase 28 se debía a inflación prolongada de forma artificial (27 meses). Con el INPC completo es de menos 2.6%.
* El tipo de cambio real regresa lento: phi mensual de 0.9726 (error estándar de 0.0107) y vida media de 24.9 meses (2.1 años), probablemente mayor por el sesgo de phi en series persistentes. La prueba ADF da p de 0.026, con poca potencia en 31 años.
* La desviación explica poco el cambio a 12 meses: pendiente de menos 0.243 (t de Newey-West de menos 1.85) y R2 de 5.6%, con 310 meses y solo unos 25 periodos de 12 meses sin traslape. Por subperiodos, de 1999 a 2009 la pendiente es de menos 0.43 (t de menos 2.02, R2 de 16.2%) y de 2010 a 2026 de menos 0.15 (t de menos 0.96, R2 de 2.0%).
* Por quintiles de la desviación, cuando el dólar estaba muy barato o barato el USD/MXN subió 6.5% y 6.4% en los 12 meses siguientes (y 72.6% y 71.0% de las veces, unos 45 y 44 de 62 meses), en el grupo medio bajó 1.9% (41.9%), y cuando estaba caro o muy caro subió 0.9% y 0.2% (46.8% y 43.5%). El promedio de todos los meses es de más 2.4% y la fracción de veces que subió es de 55%. La información está sobre todo en el lado barato.
* La regla de valor tuvo un Sharpe de 0.46 (rendimiento de 5.18%, volatilidad de 11.15%, t de 2.40 y p de 0.017) contra 0.28 de siempre largo dólar (p de 0.150), con 321 meses (26.8 años) y un error estándar aproximado de 0.19. Su caída máxima fue de menos 33.9%. El control con la serie de posiciones girada al azar dio un Sharpe promedio de 0.01 (desviación de 0.16, de menos 0.46 a 0.38), y ninguno de los 2,000 giros igualó el 0.46. Con 100 de base en febrero de 2000, la regla llega a 339 y siempre largo dólar a 196 (solo precio, sin costos).
* La regla no tiene zona neutral: compra si la desviación es negativa y vende si es positiva, así que cambia de posición con movimientos pequeños alrededor de cero (hoy, con más 4%, indicaría vender, pero está dentro de la zona normal y la señal es débil).
* La ventaja baja al alargar la ventana: Sharpe de 0.55 (36 meses, p de Bonferroni de 0.017), 0.43 (48, 0.118), 0.46 (60, 0.085), 0.25 (84, 1.000) y 0.13 (120, 1.000). La señal parece un ciclo de 1 a 3 años más que un valor de largo plazo. Con la ventana fijada antes (60 meses) y Bonferroni de 5 pruebas el resultado no pasa 5%.
* Con intereses, valor tiene Sharpe de 0.44 (rendimiento de 4.94%, p de 0.023, caída máxima de menos 30.0%) y siempre largo dólar de menos 0.16 (rendimiento de menos 1.83%), porque estar largo en dólares contra Cetes paga un diferencial negativo. Valor casi no cambia porque está la mitad del tiempo largo y la mitad corto.
* La regla base de la clase 29 (321 meses, de febrero de 2000 a octubre de 2026) tiene Sharpe de 0.464 (rendimiento de 5.18%, volatilidad de 11.15%, t de 2.40, p de 0.017) contra 0.279 de siempre largo dólar, y una caída máxima de menos 33.9%.
* Sus tres peores caídas: menos 33.9% (máximo en noviembre de 2014, mínimo en noviembre de 2018, recuperación en octubre de 2020, 70 meses abajo, cuando el dólar estuvo muy caro y siguió subiendo), menos 18.8% (julio de 2022 a marzo de 2024, recuperación en noviembre de 2024, 27 meses, en el súper peso) y menos 12.5% (desde mayo de 2025, 17 meses, sin recuperar). Siempre largo dólar tuvo caídas de menos 31.6% (abril de 2020 a marzo de 2024, sin recuperar), menos 24.6% (febrero de 2009 a abril de 2011, recuperación en marzo de 2015) y menos 14.6% (enero a julio de 2017).
* Los 5 peores meses de la regla fueron todos con posición corta en dólares y con USD/MXN al alza: noviembre de 2016 (menos 9.1%, con distancia de 28.4%), octubre de 2018 (menos 8.7%, 7.2%), mayo de 2016 (menos 7.6%, 20.5%), febrero de 2009 (menos 6.4%, 12.5%) y mayo de 2018 (menos 6.4%, 8.3%). La pérdida de la regla viene de vender dólares caros justo antes de un choque, lo que es consistente con la asimetría por quintiles de la clase 29.
* La zona neutral no mejora la regla: Sharpe de 0.464 (umbral de 0%), 0.354 (2.5%, p de Bonferroni de 0.203) y 0.230 (5%, 0.706), con caídas máximas de menos 33.9%, menos 32.9% y menos 32.1%. Con 3 pruebas, la regla base queda en p de Bonferroni de 0.051.
* La regla base cambia de posición solo 1.05 veces al año (1.79 con umbral de 2.5% y 1.05 con 5%), con 0%, 25.2% y 48.0% del tiempo fuera. La debilidad de cambiar de posición por movimientos pequeños alrededor de cero, mencionada en la clase 29, es menor de lo supuesto.
* Escalar la posición por volatilidad empeora la regla: con umbral de 0% el Sharpe baja de 0.464 a 0.392 y la caída máxima sube de menos 33.9% a menos 41.0% (con 5%: de 0.230 a 0.156 y de menos 32.1% a menos 44.1%). La escala promedio es 1.16, mínima de 0.39 y máxima de 2.00. La volatilidad de los 12 meses anteriores es baja antes de los choques, así que la posición es más grande justo antes de ellos.
* Fuera de muestra, de 2010 a octubre de 2026 (202 meses), la regla base con umbral fijo de 0% tiene Sharpe de 0.437 (t de 1.80, p de 0.074) contra 0.236 de siempre largo dólar (p de 0.333). El walk forward, que escoge el umbral cada año con el pasado, da 0.390 (p de 0.112): eligió 2.5% de 2010 a 2019 y 0% de 2020 a 2026, y rindió menos que el umbral fijo de 0%. Escoger el mejor ajuste del pasado costó unos 0.05 de Sharpe.
* Los costos casi no afectan: con 0, 1, 2 y 5 puntos base el Sharpe de la regla base es 0.473, 0.471, 0.469 y 0.463, con rotación de 2.09 unidades al año (1.87 con 2.5% y 1.05 con 5%).
  
## Conclusión de la clase 23

Una señal de momentum de precio con ventanas de 1 a 12 meses, escalada por volatilidad y aplicada a seis pares contra el dólar, no mostró evidencia de ventaja entre octubre de 2021 y octubre de 2026: los Sharpe antes de costos fueron de menos 0.33 a 0.21, con un error estándar de 0.44, y ningún p pasó de 0.45 ni siquiera sin corregir. Con costos supuestos de 1 a 10 puntos base por unidad operada, los resultados empeoraron, y la referencia de siempre largo dólar tuvo un Sharpe mayor (0.50), también sin significancia. El periodo es corto, el análisis no incluye carry y las explicaciones posibles del resultado (un periodo sin tendencias sostenidas, la falta de carry o simplemente que no haya ventaja) no están probadas.
## Conclusión de la clase 24

Una fuga de información, usar sin querer datos que no se conocían al operar, puede inflar un resultado hasta volverlo irreconocible: con una señal de 5 días, el Sharpe pasó de menos 0.03 a 10.90. Se detecta con una prueba de control, que corre el mismo proceso sobre datos remuestreados sin patrón real: un proceso honesto da cerca de cero y el tramposo dio 2.14. Combinar tres señales de precio (momentum de 126 días, reversión de 5 días y reversión de 504 días) en seis pares contra el dólar redujo la volatilidad, porque las señales están poco correlacionadas o correlacionadas en negativo, pero no creó ventaja: ninguna señal fue significativa (el p más bajo fue 0.109 y con Bonferroni 0.435), la combinada tuvo un Sharpe de menos 0.24 y los costos de 1 a 5 puntos base lo empeoraron, sobre todo en las señales de rotación alta. El periodo es de 4.23 años, el análisis no incluye carry y las explicaciones posibles (un periodo sin patrones aprovechables o que simplemente no haya ventaja) no están probadas.
## Conclusión de la clase 25

Sumar el diferencial de tasas al rendimiento de seis pares contra el dólar permitió probar una señal de carry: largo la moneda de mayor tasa y corto la de menor tasa. Entre septiembre de 2022 y octubre de 2026 tuvo el mejor resultado de todo el bloque (Sharpe de 0.94, t de 1.93 y p de 0.054), pero con la corrección de Bonferroni el p es 0.163 y el error estándar del Sharpe es 0.49, así que el experimento no distingue una ventaja real del azar. Casi todo el rendimiento fueron intereses (3.74% anual) y el precio aportó muy poco (0.63%), pero el carry tuvo asimetría negativa (menos 0.77) y una caída máxima de menos 7.43%, cerca de dos años de intereses, un perfil de pocas pérdidas grandes. Combinarlo con el momentum lo empeoró (Sharpe de 0.13), porque el momentum tuvo un Sharpe de menos 0.60, y los costos de 1 a 5 puntos base afectan poco al carry (0.94 a 0.81) y mucho al momentum. El periodo es corto, las tasas son aproximadas y las explicaciones posibles del resultado (una compensación por el riesgo de pérdidas grandes o un periodo favorable para las monedas de tasa alta) no están probadas.
## Conclusión de la clase 26

Dos reglas de riesgo aplicadas al carry de la clase 25 redujeron las pérdidas grandes entre septiembre de 2022 y octubre de 2026. Ajustar el apalancamiento por la volatilidad reciente de la cartera (objetivo de 4.5%) subió el Sharpe de 0.94 a 1.11 y llevó la asimetría de menos 0.77 a menos 0.27, y un control con el apalancamiento mezclado en el tiempo favorece que reduzca el riesgo en los momentos adecuados (1% del azar iguala el Sharpe real). Pero la mejora del Sharpe contra el carry base no se distingue de cero (diferencia de 0.17, intervalo de 95% de menos 0.04 a 0.35), no redujo la pérdida promedio de los peores días, y el p de 0.023 pierde fuerza al corregir por las cinco estrategias probadas. Reducir a la mitad la exposición tras una caída de 3% dio la menor caída máxima (menos 5.49%), pero a cambio de rendimiento y sin mejorar el Sharpe. El periodo es de 4.23 años con pocos episodios de estrés, así que no se puede saber si las reglas funcionarían en una crisis distinta, y las explicaciones posibles (que la volatilidad se agrupa y se puede anticipar parcialmente, o simplemente que los episodios de esta muestra fueron favorables) no están probadas.
## Conclusión de la clase 27

Con una familia de 19 reglas de riesgo sobre el carry, las de volatilidad objetivo con reacción más rápida (lambda de 0.90) tuvieron el mejor Sharpe (1.18 contra 0.94 sin regla), pero con la corrección de Bonferroni para 19 pruebas el p de la mejor es 0.295, y el mejor Sharpe de 19 estrategias sin ventaja ya promedia 0.89 por azar. En la validación hacia adelante, elegir con el pasado escogió siempre la misma regla, que quedó en promedio en el lugar 5.1 de 19 (se espera 10 sin habilidad), y obtuvo un Sharpe fuera de muestra de 1.09 contra 0.93 sin regla, una diferencia menor que el error estándar de 0.56. El resultado es consistente con la idea de que reaccionar rápido a la volatilidad ayuda al carry, pero no la demuestra: el periodo es corto (3.23 años fuera de muestra), la familia de reglas se armó después de ver el resultado de la clase 26 y las explicaciones posibles (que la volatilidad se agrupa y se anticipa parcialmente, o simplemente que esta muestra fue favorable) no están probadas.
## Conclusión de la clase 28

Una señal de valor basada en el tipo de cambio real contra su promedio de 5 años no mostró ventaja en seis pares contra el dólar entre septiembre de 2022 y octubre de 2026 (Sharpe de menos 0.27, p de 0.62 y error estándar de 0.49). La señal quedó larga en dólares contra MXN y BRL, que pagan carry negativo, y con solo precio el Sharpe es 0.13. Valor se correlaciona en menos 0.55 con el carry, y combinarlos baja la volatilidad de 4.67% a 2.28% y la caída máxima de menos 7.43% a menos 3.33%, pero el Sharpe baja de 0.94 a 0.47. El resultado es poco confiable en cinco de las seis monedas porque la inflación se prolongó artificialmente de 18 a 64 meses. Las desviaciones de la última fecha por par no deben tomarse como un dato descriptivo: solo la del euro (menos 4.4%) usa inflación completa, y la de USD/MXN (menos 9.0%) se corrigió a menos 2.6% al repetirla con el INPC completo en la clase 29.
## Conclusión de la clase 29

Con 31 años de inflación completa de México y Estados Unidos, el tipo de cambio real de USD/MXN estaba en octubre de 2026 a menos 2.6% de su promedio de 5 años (alrededor de 4% arriba con el cierre del 30 de noviembre: 19.69 contra un promedio de 18.93), dentro de su rango normal, y tarda unos 2 años en reducir la desviación a la mitad. La desviación explica poco el cambio de los 12 meses siguientes (R2 de 5.6%) y la relación se debilitó desde 2010. Después de meses con el dólar barato, el USD/MXN estaba más alto un año después en 72% de los casos contra 55% del total. Una regla de valor tuvo un Sharpe de 0.46 que ningún giro al azar igualó, y se mantuvo con intereses (0.44), pero la ventaja baja al alargar la ventana, con la ventana de 60 meses el p con Bonferroni es de 0.085 y la caída máxima fue de menos 33.9%. Es una señal prometedora y lenta, no concluyente, y en este momento es neutral: no indica un peso caro ni uno barato.
## Conclusión de la clase 30

La regla simple de valor para USD/MXN, sin zona neutral y sin ajuste por volatilidad, fue la mejor de las variantes: la zona neutral baja el Sharpe de 0.46 a 0.35 y 0.23, escalar por volatilidad lo baja a 0.39 y empeora la caída máxima de menos 33.9% a menos 41.0%, y escoger el umbral cada año con el pasado da 0.39 contra 0.44 del umbral fijo de 0%. Sus riesgos reales son los periodos largos bajo el agua (70 meses entre 2014 y 2020, y una caída de menos 12.5% sin recuperar desde mayo de 2025) y las pérdidas cuando vende dólares justo antes de un choque (los 5 peores meses, con USD/MXN al alza de 6.4% a 9.1%). Entre 2010 y 2026 su ventaja contra siempre largo dólar (0.44 contra 0.24) no pasa 5% (p de 0.074). Los costos casi no importan. Sirve como contexto de largo plazo, no como señal para operar.

## Resultados de la clase 23

Evaluación del 28 de septiembre de 2021 al 21 de octubre de 2026 (5.23 años), escala de volatilidad de 10% por par y cartera igual ponderada de los seis pares, antes de costos:

| Estrategia | Rend. anual | Volatilidad | Sharpe | t | p | Caída máxima | p con Bonferroni |
|---|---|---|---|---|---|---|---|
| Momentum 21 días | menos 1.98% | 5.99% | menos 0.330 | menos 0.755 | 0.450 | menos 14.95% | 1.0 |
| Momentum 63 días | 0.80% | 5.82% | 0.137 | 0.313 | 0.754 | menos 10.36% | 1.0 |
| Momentum 126 días | menos 1.27% | 5.74% | menos 0.220 | menos 0.504 | 0.614 | menos 21.99% | 1.0 |
| Momentum 252 días | 1.08% | 5.22% | 0.207 | 0.474 | 0.635 | menos 9.18% | 1.0 |
| Combo (promedio de las 4) | menos 0.34% | 4.23% | menos 0.081 | menos 0.184 | 0.854 | menos 10.37% | 1.0 |
| Siempre largo USD | 3.76% | 7.50% | 0.501 | 1.146 | 0.252 | menos 11.75% | no aplica |

El error estándar aproximado del Sharpe es 0.44. Bonferroni se aplicó con 5 pruebas, y es conservador porque las señales están correlacionadas.

Sharpe por mitad del periodo:

| Estrategia | Primera mitad | Segunda mitad |
|---|---|---|
| Momentum 21 días | menos 0.30 | menos 0.36 |
| Momentum 63 días | 0.29 | menos 0.01 |
| Momentum 126 días | 0.38 | menos 0.82 |
| Momentum 252 días | 0.60 | menos 0.16 |
| Combo | 0.31 | menos 0.45 |
| Siempre largo USD | 0.67 | 0.34 |

Sharpe del Combo por año calendario: 2021, 0.44; 2022, 0.95; 2023, 0.11; 2024, 0.23; 2025, menos 0.83; 2026, menos 1.31.

Fracción de días largo dólar con la señal de 126 días: USD/MXN 0.35, USD/JPY 0.70, USD/EUR 0.52, USD/GBP 0.51, USD/CAD 0.67 y USD/BRL 0.45. Correlación del Combo con siempre largo USD: 0.12.

Rotación anual y Sharpe según el costo por unidad operada (los puntos base son un supuesto, no un costo real):

| Estrategia | Rotación anual | 0 pb | 1 pb | 2 pb | 5 pb | 10 pb |
|---|---|---|---|---|---|---|
| Momentum 21 días | 71.40 | menos 0.33 | menos 0.45 | menos 0.57 | menos 0.92 | menos 1.51 |
| Momentum 63 días | 48.64 | 0.14 | 0.05 | menos 0.03 | menos 0.28 | menos 0.70 |
| Momentum 252 días | 34.83 | 0.21 | 0.14 | 0.07 | menos 0.13 | menos 0.46 |
| Combo (promedio de las 4) | 43.37 | menos 0.08 | menos 0.18 | menos 0.29 | menos 0.59 | menos 1.10 |

## Resultados de la clase 24

Evaluación del 15 de septiembre de 2022 al 21 de octubre de 2026 (1,065 días, 4.23 años), con escala de volatilidad de 10% por par, cartera igual ponderada de los seis pares (USD/EUR y USD/GBP invertidos para que los seis sean unidades de moneda extranjera por dólar) y rezago de un día, antes de costos:

| Estrategia | Rend. anual | Volatilidad | Sharpe | t | p | p con Bonferroni |
|---|---|---|---|---|---|---|
| Momentum 126 días | menos 4.47% | 5.72% | menos 0.780 | menos 1.603 | 0.109 | 0.435 |
| Reversión corta 5 días | 0.19% | 5.74% | 0.033 | 0.068 | 0.946 | 1.0 |
| Reversión larga 504 días | 2.48% | 5.01% | 0.495 | 1.018 | 0.309 | 1.0 |
| Combinada (promedio de las 3) | menos 0.60% | 2.50% | menos 0.240 | menos 0.492 | 0.622 | 1.0 |
| Siempre largo USD | 1.10% | 7.48% | 0.147 | 0.303 | 0.762 | no aplica |

El error estándar aproximado del Sharpe es 0.49. Bonferroni se aplicó con 4 pruebas.

Fuga de información (Sharpe con rezago contra sin rezago, momentum, antes de costos):

| Ventana | Con rezago (honesto) | Sin rezago (trampa) |
|---|---|---|
| 5 días | menos 0.03 | 10.90 |
| 21 días | menos 0.24 | 4.67 |
| 126 días | menos 0.78 | 1.90 |
| 252 días | 0.03 | 1.63 |

Prueba de control con datos sin promedio y remuestreados (100 repeticiones, momentum de 126 días): con rezago, promedio de menos 0.02 y desviación estándar de 0.44; sin rezago, promedio de 2.14 y desviación estándar de 0.32. Para la cartera combinada con rezago, promedio de menos 0.02 y desviación estándar de 0.52.

Correlación entre los rendimientos de las señales: momentum contra reversión corta, menos 0.12; momentum contra reversión larga, menos 0.52; reversión corta contra reversión larga, 0.06. Sharpe promedio de las individuales, menos 0.084; correlación promedio, menos 0.195; Sharpe combinado que predice la fórmula, menos 0.186; observado, menos 0.240.

Rotación anual y Sharpe según el costo por unidad operada (los puntos base son un supuesto, no un costo real):

| Estrategia | Rotación anual | 0 pb | 1 pb | 2 pb | 5 pb |
|---|---|---|---|---|---|
| Momentum 126 días | 44.69 | menos 0.78 | menos 0.86 | menos 0.94 | menos 1.17 |
| Reversión corta 5 días | 142.87 | 0.03 | menos 0.22 | menos 0.46 | menos 1.20 |
| Reversión larga 504 días | 26.98 | 0.50 | 0.44 | 0.39 | 0.23 |
| Combinada (promedio de las 3) | 59.67 | menos 0.24 | menos 0.48 | menos 0.72 | menos 1.43 |

## Resultados de la clase 25

Evaluación del 15 de septiembre de 2022 al 21 de octubre de 2026 (1,065 días, 4.23 años), con escala de volatilidad de 10% por par, cartera igual ponderada de los seis pares y rezago de un día, antes de costos. Los rendimientos incluyen intereses (diferencial anual entre 252), salvo donde dice solo precio:

| Estrategia | Rend. anual | Volatilidad | Sharpe | t | p | p con Bonferroni |
|---|---|---|---|---|---|---|
| Carry (con intereses) | 4.37% | 4.67% | 0.936 | 1.925 | 0.054 | 0.163 |
| Carry (solo precio) | 0.63% | 4.67% | 0.136 | 0.280 | 0.780 | no aplica |
| Momentum 126 días (rend. total) | menos 3.43% | 5.73% | menos 0.598 | menos 1.230 | 0.219 | 0.656 |
| Combinada carry + momentum | 0.47% | 3.66% | 0.129 | 0.266 | 0.790 | 1.0 |
| Siempre largo USD (rend. total) | 0.53% | 7.48% | 0.070 | 0.144 | 0.885 | no aplica |

El error estándar aproximado del Sharpe es 0.49. Bonferroni se aplicó con 3 pruebas (carry, momentum y combinada). La correlación entre el carry y el momentum es de menos 0.02.

Fracción de días largo USD con la señal de carry: USD/MXN 0.00, USD/JPY 1.00, USD/EUR 1.00, USD/GBP 0.72, USD/CAD 0.97 y USD/BRL 0.00. Rendimiento anual del carry: precio 0.63%, intereses 3.74% y total 4.37%.

Riesgo de cola (rendimientos mensuales):

| Estrategia | Peor mes | Mejor mes | Asimetría | Caída máxima |
|---|---|---|---|---|
| Carry (con intereses) | menos 3.74% | 2.48% | menos 0.77 | menos 7.43% |
| Combinada carry + momentum | menos 2.96% | 2.29% | menos 0.50 | menos 8.91% |
| Siempre largo USD (rend. total) | menos 4.53% | 4.91% | 0.25 | menos 13.03% |

El peor mes del carry fue agosto de 2024.

Control con las señales de carry repartidas al azar entre pares (200 repeticiones, con rendimientos e intereses reales): Sharpe real del carry de 0.94; con señales al azar, promedio de [PEGAR], desviación estándar de [PEGAR], y una fracción de [PEGAR] de los repartos con Sharpe igual o mayor al real.

Rotación anual y Sharpe según el costo por unidad operada (los puntos base son un supuesto, no un costo real):

| Estrategia | Rotación anual | 0 pb | 1 pb | 2 pb | 5 pb |
|---|---|---|---|---|---|
| Carry | 11.49 | 0.94 | 0.91 | 0.89 | 0.81 |
| Momentum 126 días | 44.69 | menos 0.60 | menos 0.68 | menos 0.75 | menos 0.99 |
| Combinada carry + momentum | 23.51 | 0.13 | 0.07 | 0.00 | menos 0.19 |
## Resultados de la clase 26

Evaluación del 15 de septiembre de 2022 al 21 de octubre de 2026 (1,065 días, 4.23 años), con los rendimientos totales (precio más intereses) de la clase 25 y la misma escala de volatilidad por par. A es el carry de la clase 25; B ajusta el apalancamiento a una volatilidad objetivo de 4.5% de la cartera (tope de 2); C reduce la exposición a la mitad mientras la cartera esté a más de 3% de su máximo:

| Medida | A: carry base | B: volatilidad objetivo | C: media exposición tras caída |
|---|---|---|---|
| Rendimiento anual | 4.37% | 5.27% | 3.74% |
| Volatilidad | 4.67% | 4.75% | 4.22% |
| Sharpe | 0.936 | 1.109 | 0.887 |
| t | 1.925 | 2.280 | 1.824 |
| p | 0.054 | 0.023 | 0.068 |
| Peor mes | menos 3.74% | menos 3.04% | menos 1.87% |
| Asimetría mensual | menos 0.77 | menos 0.27 | menos 0.20 |
| Caída máxima | menos 7.43% | menos 6.87% | menos 5.49% |
| Pérdida promedio del peor 5% de los días | menos 0.70% | menos 0.70% | menos 0.66% |
| Rendimiento entre caída máxima | 0.59 | 0.77 | 0.68 |

El error estándar aproximado del Sharpe es 0.49. Apalancamiento de B: promedio de 1.03, mínimo de 0.65, máximo de 1.78 y 0% de los días en el tope. C estuvo con media exposición en 29% de los días.

Bootstrap por bloques de 21 días (1,000 remuestreos), diferencia de Sharpe contra A:

| Comparación | Diferencia promedio | Intervalo de 95% | Fracción mayor que cero |
|---|---|---|---|
| B menos A | 0.17 | de menos 0.04 a 0.35 | 0.94 |
| C menos A | menos 0.05 | de menos 0.29 a 0.21 | 0.34 |

Control con el apalancamiento de B mezclado en el tiempo (200 repeticiones, mismo promedio):

| Medida | Real | Al azar (promedio) | Desviación estándar | Fracción del azar igual o mejor |
|---|---|---|---|---|
| Sharpe | 1.11 | 0.92 | 0.09 | 0.01 |
| Caída máxima | menos 6.87% | menos 8.12% | 0.70 | 0.04 |
| Peor mes | menos 3.04% | menos 3.95% | 0.45 | 0.01 |

Rotación anual y Sharpe según el costo por unidad operada (los puntos base son un supuesto, no un costo real):

| Estrategia | Rotación anual | 0 pb | 1 pb | 2 pb | 5 pb |
|---|---|---|---|---|---|
| A: carry base | 11.49 | 0.94 | 0.91 | 0.89 | 0.81 |
| B: volatilidad objetivo | 19.94 | 1.11 | 1.07 | 1.03 | 0.90 |
| C: media exposición tras caída | 13.92 | 0.89 | 0.85 | 0.82 | 0.72 |
## Resultados de la clase 27

Evaluación del 15 de septiembre de 2022 al 21 de octubre de 2026 (1,065 días, 4.23 años), con la familia de 19 reglas sobre el carry de la clase 25, rendimientos totales y rezago de un día.

Sharpe de la familia en toda la muestra (esto usa el futuro y no es un resultado fuera de muestra):

| Regla | Sharpe |
|---|---|
| A: sin regla | 0.94 |
| B: lambda de 0.99 (topes de 1.5, 2 y 3) | 1.01 |
| B: lambda de 0.97 (topes de 1.5, 2 y 3) | 1.06 |
| B: lambda de 0.94 (topes de 3 y 2 / de 1.5) | 1.11 / 1.12 |
| B: lambda de 0.90 (topes de 3 y 2 / de 1.5) | 1.14 / 1.18 |
| C: caída de 2%, exposición de 0.25 / 0.5 | 0.75 / 0.85 |
| C: caída de 3%, exposición de 0.25 / 0.5 | 0.84 / 0.89 |
| C: caída de 5%, exposición de 0.25 / 0.5 | 0.84 / 0.88 |

La mejor en toda la muestra es B con lambda de 0.90 y tope de 1.5: Sharpe de 1.18, p de 0.016 y p con Bonferroni (19 pruebas) de 0.295.

Validación hacia adelante (cada 126 días, ventana creciente con mínimo de 252 días). La regla elegida fue siempre B con lambda de 0.90 y tope de 1.5:

| Desde | Sharpe entrenamiento | Sharpe prueba | Lugar entre 19 | Sharpe prueba de A | Sharpe prueba del promedio |
|---|---|---|---|---|---|
| 2023-09-04 | 1.44 | 1.33 | 1 | 0.98 | 1.07 |
| 2024-02-27 | 1.41 | menos 1.18 | 18 | menos 0.78 | menos 0.85 |
| 2024-08-21 | 0.73 | 0.82 | 1 | 0.42 | 0.62 |
| 2025-02-14 | 0.74 | 0.39 | 11 | 0.73 | 0.42 |
| 2025-08-13 | 0.68 | 2.96 | 2 | 2.83 | 2.87 |
| 2026-02-09 | 1.00 | 2.24 | 1 | 1.85 | 2.00 |
| 2026-08-04 | 1.15 | 1.58 | 2 | 1.16 | 1.22 |

Lugar promedio de la elegida en la prueba: 5.1 de 19 (sin habilidad se espera 10).

Resultado fuera de muestra (813 días, 3.23 años, mismas fechas para todas):

| Estrategia | Rend. anual | Volatilidad | Sharpe | t | p | Caída máxima |
|---|---|---|---|---|---|---|
| Elegida con el pasado | 5.28% | 4.83% | 1.093 | 1.964 | 0.050 | menos 7.37% |
| A: sin regla | 4.27% | 4.61% | 0.927 | 1.665 | 0.096 | menos 7.44% |
| Promedio de las 19 | 4.44% | 4.38% | 1.014 | 1.821 | 0.069 | menos 6.40% |
| B: lambda de 0.94, tope de 2 (clase 26) | 5.04% | 4.76% | 1.058 | 1.901 | 0.057 | menos 6.87% |
| Mejor en toda la muestra (usa el futuro) | 5.28% | 4.83% | 1.093 | 1.964 | 0.050 | menos 7.37% |

El error estándar aproximado del Sharpe fuera de muestra es 0.56. No hubo cambios de regla entre periodos, así que la elegida y la mejor de toda la muestra coinciden.

Rotación anual de cuatro reglas de la familia (unidades operadas por año): A, 11.49; B con lambda de 0.94 y tope de 2, 19.94; B con lambda de 0.90 y tope de 3, 27.25; C con caída de 3% y exposición de 0.5, 13.92.
## Resultados de la clase 28

Evaluación del 15 de septiembre de 2022 al 21 de octubre de 2026 (4.23 años), con rendimientos totales (precio más intereses), rezago de un día, rezago de 2 meses en la inflación, ventana de 60 meses y escala de volatilidad de 10% por par.

Desviación del tipo de cambio real contra su promedio de 5 años en el último mes con dato (positiva significa dólar caro):

| Par | Desviación | Señal | Inflación |
|---|---|---|---|
| USD/MXN | menos 9.0% | largo USD | prolongada 27 meses |
| USD/JPY | 24.4% | corto USD | prolongada 64 meses |
| USD/EUR | menos 4.4% | largo USD | completa |
| USD/GBP | menos 4.6% | largo USD | prolongada 19 meses |
| USD/CAD | 6.4% | corto USD | prolongada 19 meses |
| USD/BRL | menos 3.4% | largo USD | prolongada 18 meses |

Nota: con el INPC completo (clase 29), la desviación de USD/MXN en octubre de 2026 es de menos 2.6%.

El primer mes con señal de valor es diciembre de 2018 (84 meses con señal). Fracción de días largo en dólares con la señal de valor: MXN 0.71, JPY 0.00, EUR 0.20, GBP 0.45, CAD 0.00 y BRL 0.29.

| Estrategia | Rendimiento | Volatilidad | Sharpe | t | p | p Bonferroni | Peor mes | Asimetría | Caída máxima |
|---|---|---|---|---|---|---|---|---|---|
| Valor | menos 1.30% | 4.89% | menos 0.27 | menos 0.49 | 0.623 | 1.000 | menos 2.29% | 0.15 | menos 6.25% |
| Carry | 4.37% | 4.67% | 0.94 | 1.93 | 0.054 | 0.271 | menos 3.74% | menos 0.77 | menos 7.43% |
| Momentum 126d | menos 3.43% | 5.73% | menos 0.60 | menos 1.23 | 0.219 | 1.000 | menos 4.84% | menos 0.07 | menos 20.69% |
| Carry + valor | 1.07% | 2.28% | 0.47 | 0.86 | 0.389 | 1.000 | menos 1.07% | 0.81 | menos 3.33% |
| Carry + valor + momentum | menos 0.09% | 1.85% | menos 0.05 | menos 0.09 | 0.932 | 1.000 | menos 1.79% | menos 0.31 | menos 5.62% |
| Valor (solo precio) | 0.62% | 4.89% | 0.13 | 0.23 | 0.816 | | menos 2.18% | 0.08 | menos 5.97% |
| Siempre largo USD | 0.53% | 7.48% | 0.07 | 0.14 | 0.885 | | menos 4.53% | 0.25 | menos 13.03% |

Error estándar aproximado del Sharpe: 0.49.

Correlación entre los rendimientos de las señales: valor y carry, menos 0.55; valor y momentum, menos 0.33; carry y momentum, menos 0.02. Fracción de días en que valor y carry coinciden en el signo: MXN 0.10, JPY 0.00, EUR 0.20, GBP 0.34, CAD 0.03 y BRL 0.52.

Control con las señales de valor repartidas al azar entre pares (200 repeticiones): Sharpe promedio de 0.54, desviación de 0.41, mínimo de menos 0.34 y máximo de 1.33. La fracción con Sharpe igual o mayor al real (menos 0.27) fue 0.980.

Costos (Sharpe con 0, 1, 2 y 5 puntos base por unidad operada):

| Estrategia | Rotación anual | 0 pb | 1 pb | 2 pb | 5 pb |
|---|---|---|---|---|---|
| Valor | 10.28 | menos 0.27 | menos 0.29 | menos 0.32 | menos 0.40 |
| Carry | 11.49 | 0.94 | 0.91 | 0.89 | 0.81 |
| Carry + valor | 3.03 | 0.47 | 0.45 | 0.43 | 0.38 |
| Carry + valor + momentum | 12.30 | menos 0.05 | menos 0.13 | menos 0.21 | menos 0.46 |
## Resultados de la clase 29

Datos mensuales de enero de 1995 a octubre de 2026 (383 meses con noviembre de 2026 solo con tipo de cambio). Desviación del logaritmo del tipo de cambio real contra su promedio de 60 meses, que empieza en diciembre de 1999. Regla de valor de febrero de 2000 a octubre de 2026 (321 meses, 26.8 años).

Desviación de octubre de 2026: menos 2.6% contra el promedio de 5 años y más 3.9% contra el de toda la historia. Cierre del 30 de noviembre de 2026: 19.69, con 6.6% arriba del promedio de octubre y desviación estimada de más 3.9% (más 4.0% como porcentaje simple, 19.69 entre 18.93).

Distribución de la desviación de 5 años: mínimo de menos 18.3%, primer cuartil de menos 4.9%, mediana de menos 0.4%, tercer cuartil de 6.7% y máximo de 30.9%.

Rangos de la desviación en niveles de USD/MXN a precios de octubre de 2026 (promedio de 5 años de 18.93) y periodos en que ocurrieron (episodios de menos de 3 meses omitidos):

| Rango | Lectura | USD/MXN | Meses | Periodos |
|---|---|---|---|---|
| Menos de menos 15% | Muy barato | Menos de 16.1 | 4.3% | Dic 1999 a ago 2000; jul 2023 a may 2024 |
| De menos 15% a menos 5% | Barato | 16.1 a 18.0 | 20.4% | May 2000 a ago 2002; nov 2022 a nov 2023; jul 2025 a sep 2026 |
| De menos 5% a más 7% | Normal | 18.0 a 20.3 | 50.5% | Sep 2002 a mar 2008; dic 2009 a ene 2015; ene 2019 a oct 2022; ago 2024 a jun 2025 |
| De más 7% a más 20% | Caro | 20.3 a 22.7 | 18.9% | Abr a oct 2004; oct 2008 a nov 2009; feb 2015 a abr 2016; abr 2017 a dic 2018; mar a ago 2020 |
| Más de más 20% | Muy caro | Más de 22.7 | 5.9% | Ago 2015 a mar 2017 |

Vida media: phi mensual de 0.9726 (error estándar de 0.0107), vida media de 24.9 meses. ADF de menos 3.10 (p de 0.026).

Regresión del cambio de USD/MXN a 12 meses contra la desviación (errores Newey-West de 12 rezagos):

| Periodo | Meses | Pendiente | t | R2 |
|---|---|---|---|---|
| Toda la muestra | 310 | menos 0.243 | menos 1.85 | 0.056 |
| 1999 a 2009 | 121 | menos 0.434 | menos 2.02 | 0.162 |
| 2010 a 2026 | 189 | menos 0.148 | menos 0.96 | 0.020 |

Por quintiles de la desviación:

| Grupo | Meses | Desviación promedio | Cambio a 12 meses | Veces que subió |
|---|---|---|---|---|
| 1 muy barato | 62 | menos 13.0% | 6.5% | 72.6% |
| 2 | 62 | menos 3.4% | 6.4% | 71.0% |
| 3 | 62 | 0.0% | menos 1.9% | 41.9% |
| 4 | 62 | 5.1% | 0.9% | 46.8% |
| 5 muy caro | 62 | 15.2% | 0.2% | 43.5% |

Cambio promedio de todos los meses: más 2.4% a 12 meses, y subió en 55% de los meses.

Regla de valor, sin intereses (error estándar aproximado del Sharpe de 0.19):

| Estrategia | Rendimiento | Volatilidad | Sharpe | t | p | Caída máxima |
|---|---|---|---|---|---|---|
| Valor (corto si caro) | 5.18% | 11.15% | 0.46 | 2.40 | 0.017 | menos 33.9% |
| Siempre largo USD | 3.13% | 11.22% | 0.28 | 1.44 | 0.150 | menos 31.6% |

La regla estuvo larga en dólares 52% de los meses. Con 100 de base en febrero de 2000 llega a 339 contra 196 de siempre largo dólar. Control con la serie de posiciones girada al azar (2,000 repeticiones): Sharpe promedio de 0.01, desviación de 0.16, mínimo de menos 0.46 y máximo de 0.38. Fracción con Sharpe igual o mayor al real: 0.000.

Ventanas del promedio:

| Ventana | Meses | Rendimiento | Sharpe | t | p | p Bonferroni | Caída máxima |
|---|---|---|---|---|---|---|---|
| 36 | 345 | 6.11% | 0.55 | 2.94 | 0.003 | 0.017 | menos 30.2% |
| 48 | 333 | 4.78% | 0.43 | 2.27 | 0.024 | 0.118 | menos 36.1% |
| 60 | 321 | 5.18% | 0.46 | 2.40 | 0.017 | 0.085 | menos 33.9% |
| 84 | 297 | 2.90% | 0.25 | 1.25 | 0.211 | 1.000 | menos 45.0% |
| 120 | 261 | 1.52% | 0.13 | 0.59 | 0.556 | 1.000 | menos 50.9% |

Con intereses (Cetes a 28 días contra T-bill a 3 meses):

| Estrategia | Rendimiento | Volatilidad | Sharpe | t | p | Caída máxima |
|---|---|---|---|---|---|---|
| Valor con intereses | 4.94% | 11.18% | 0.44 | 2.28 | 0.023 | menos 30.0% |
| Siempre largo USD con intereses | menos 1.83% | 11.26% | menos 0.16 | menos 0.84 | 0.402 | menos 52.1% |
## Resultados de la clase 30

Regla base de la clase 29, de febrero de 2000 a octubre de 2026 (321 meses). Tres peores caídas:

| Estrategia | Máximo | Mínimo | Profundidad | Recuperación | Meses abajo |
|---|---|---|---|---|---|
| Regla base | nov 2014 | nov 2018 | menos 33.9% | oct 2020 | 70 |
| Regla base | jul 2022 | mar 2024 | menos 18.8% | nov 2024 | 27 |
| Regla base | may 2025 | ago 2026 | menos 12.5% | sin recuperar | 17 |
| Siempre largo USD | abr 2020 | mar 2024 | menos 31.6% | sin recuperar | 78 |
| Siempre largo USD | feb 2009 | abr 2011 | menos 24.6% | mar 2015 | 72 |
| Siempre largo USD | ene 2017 | jul 2017 | menos 14.6% | mar 2020 | 37 |

Los 5 peores meses de la regla (todos con posición corta en dólares):

| Mes | Rendimiento de la regla | Cambio del USD/MXN | Distancia al promedio |
|---|---|---|---|
| nov 2016 | menos 9.1% | 9.1% | 28.4% |
| oct 2018 | menos 8.7% | 8.7% | 7.2% |
| may 2016 | menos 7.6% | 7.6% | 20.5% |
| feb 2009 | menos 6.4% | 6.4% | 12.5% |
| may 2018 | menos 6.4% | 6.4% | 8.3% |

Zona neutral (3 umbrales, Bonferroni de 3 pruebas):

| Umbral | Rendimiento | Volatilidad | Sharpe | p | p Bonferroni | Caída máxima | Cambios por año | Tiempo fuera |
|---|---|---|---|---|---|---|---|---|
| 0.0% | 5.18% | 11.15% | 0.464 | 0.017 | 0.051 | menos 33.9% | 1.05 | 0.0% |
| 2.5% | 3.61% | 10.19% | 0.354 | 0.068 | 0.203 | menos 32.9% | 1.79 | 25.2% |
| 5.0% | 1.99% | 8.67% | 0.230 | 0.235 | 0.706 | menos 32.1% | 1.05 | 48.0% |

Tamaño por volatilidad (objetivo de 10%, tope de 2 veces):

| Estrategia | Rendimiento | Volatilidad | Sharpe | t | p | Caída máxima |
|---|---|---|---|---|---|---|
| Umbral 0%, sin escalar | 5.18% | 11.15% | 0.464 | 2.40 | 0.017 | menos 33.9% |
| Umbral 0%, escalada | 4.86% | 12.40% | 0.392 | 2.03 | 0.044 | menos 41.0% |
| Umbral 5%, sin escalar | 1.99% | 8.67% | 0.230 | 1.19 | 0.235 | menos 32.1% |
| Umbral 5%, escalada | 1.48% | 9.49% | 0.156 | 0.81 | 0.421 | menos 44.1% |

Escala promedio de 1.16 (mínima de 0.39 y máxima de 2.00).

Validación hacia adelante, de enero de 2010 a octubre de 2026 (202 meses):

| Estrategia | Rendimiento | Volatilidad | Sharpe | t | p | Caída máxima |
|---|---|---|---|---|---|---|
| Walk forward (escoge cada año) | 4.41% | 11.32% | 0.390 | 1.60 | 0.112 | menos 32.9% |
| Umbral fijo 0.0% | 5.29% | 12.09% | 0.437 | 1.80 | 0.074 | menos 33.9% |
| Umbral fijo 2.5% | 2.62% | 10.90% | 0.240 | 0.99 | 0.326 | menos 32.9% |
| Umbral fijo 5.0% | 0.94% | 8.96% | 0.105 | 0.43 | 0.668 | menos 32.1% |
| Umbral fijo 7.5% | 0.83% | 7.68% | 0.108 | 0.44 | 0.658 | menos 29.8% |
| Siempre largo USD | 2.88% | 12.16% | 0.236 | 0.97 | 0.333 | menos 31.6% |

Umbral escogido por año: 2.5% de 2010 a 2019 y 0.0% de 2020 a 2026.

Costos (Sharpe con 0, 1, 2 y 5 puntos base por unidad cambiada):

| Estrategia | 0 pb | 1 pb | 2 pb | 5 pb | Rotación anual |
|---|---|---|---|---|---|
| Regla base (umbral 0%) | 0.473 | 0.471 | 0.469 | 0.463 | 2.09 |
| Umbral 2.5% | 0.364 | 0.362 | 0.360 | 0.355 | 1.87 |
| Umbral 5% | 0.240 | 0.239 | 0.238 | 0.234 | 1.05 |
| Umbral 5% escalada | 0.166 | 0.165 | 0.163 | 0.158 | 1.59 |

## Limitaciones

* Hay una sola muestra de 5.23 años y solo seis pares, todos contra el dólar y muy ligados a un mismo factor. El error estándar del Sharpe es 0.44, así que el análisis solo detecta ventajas grandes, y que no salga una ventaja no demuestra que no exista.
* Los rendimientos son solo de precio y no incluyen el carry (diferencial de tasas), que en divisas es una parte grande del rendimiento de una posición larga o corta.
* Las reglas las elegí yo y no se optimizaron: signo del rendimiento acumulado, ventanas de 21, 63, 126 y 252 días, volatilidad EWMA con lambda de 0.94, volatilidad objetivo de 10% por par, tope de 3 veces y promedio simple entre pares. Otras reglas (señales continuas, otras ventanas, otros pesos) podrían dar otros resultados.
* Los costos de 0 a 10 puntos base por unidad operada son un supuesto mío y no los costos de la mesa. Cambian por par (MXN y BRL cuestan más) y no se modelaron el spread por par, el deslizamiento ni el financiamiento.
* La volatilidad de las carteras (4.2% a 6.0%) quedó por debajo de la objetivo de 10% por par por el efecto de la diversificación, y el Sharpe no cambia con la escala.
* Bonferroni con 5 pruebas es conservador porque las señales están correlacionadas, y el Combo es una sexta construcción que no se corrigió aparte. Los Sharpe por año tienen errores estándar cercanos a 1, y 2021 (desde el 28 de septiembre) y 2026 (hasta el 21 de octubre) son años parciales.
* La referencia de siempre largo dólar no es una estrategia propuesta y su resultado depende de que el dólar haya subido o bajado en el periodo. No es directamente comparable con los Sharpe de la clase 21, que usan otra ventana y otros pesos.
* En la clase 24 hay una sola muestra de 4.23 años y seis pares muy ligados a un mismo factor. El error estándar del Sharpe es 0.49, así que cualquier Sharpe entre menos 0.78 y 0.50 es compatible con cero, y que no salga ventaja no demuestra que no exista.
* El periodo de evaluación de la clase 24 (desde el 15 de septiembre de 2022) es más corto que el de la clase 23 (desde el 28 de septiembre de 2021) porque la señal de 504 días necesita calentamiento, así que los Sharpe de ambas clases no son directamente comparables.
* La combinada es un promedio simple de tres señales elegidas por mí, sin optimizar. Con un Sharpe promedio negativo entre las individuales, combinar no podía producir un resultado positivo, y la fórmula de Sharpe combinado es una aproximación que supone correlaciones y Sharpe parecidos entre señales.
* Bonferroni con 4 pruebas es conservador porque las señales están correlacionadas. La prueba de control solo valida que el pipeline no hace trampa con el rezago, no que las señales tengan ventaja.
* Los costos de 1, 2 y 5 puntos base por unidad operada son un supuesto mío y no los costos de la mesa. No se modelaron el spread por par ni el deslizamiento. Las posiciones son solo de precio, sin carry.
* * El carry de la clase 25 se aproxima con tasas de corto plazo de FRED, con un dato por mes, y no con puntos forward ni con la base cruzada de divisas, que son lo que realmente se cobra. Las series son de distintas fuentes (interbancaria a 3 meses de la OCDE para Estados Unidos, México, Japón y Canadá; tasa de depósito del BCE para el euro; y call money para Gran Bretaña y Brasil), así que los diferenciales no son totalmente comparables entre pares. La tasa del yen se congela desde septiembre de 2026 (último dato disponible), y el rezago de un mes hace que cada tasa use información atrasada.
* Los intereses se aproximan como el diferencial anual entre 252 por día, sin capitalización, y suponen que se puede prestar y pedir prestado a la tasa de la serie, sin costo de financiamiento ni diferencial por moneda. Para Brasil y México la posición real tiene costos y restricciones que no se modelaron.
* Hay una sola muestra de 4.23 años y seis pares muy ligados a un mismo factor, con un error estándar del Sharpe de 0.49. Un Sharpe de 0.94 está a unos 1.9 errores estándar del cero, y con Bonferroni (3 pruebas) el p es 0.163. La señal es simple (el signo del diferencial) y no se optimizó.
* El carry tiene asimetría negativa y el periodo contiene pocos episodios de caída fuerte, así que la caída máxima de menos 7.43% puede subestimar el riesgo en otros periodos. Su Sharpe depende en gran parte de unos pocos pares (MXN, BRL y JPY, con los diferenciales más grandes).
* El Sharpe del momentum de 126 días (menos 0.60) no es comparable con los de las clases 23 y 24, porque cambian el periodo y el uso de rendimientos con intereses. Los costos de 1, 2 y 5 puntos base son un supuesto mío y no los costos de la mesa.
* * La muestra de 4.23 años contiene pocos episodios de estrés, así que las medidas de cola (peor mes, asimetría y caída máxima) dependen de uno o dos eventos y tienen un margen de error grande. La mejora de B contra A no se distingue de cero (intervalo de 95% de menos 0.04 a 0.35), y con Bonferroni sobre las cinco estrategias de las clases 25 y 26 el p de B es cercano a 0.11.
* Los parámetros (4.5%, tope de 2, umbral de 3% y media exposición) se fijaron antes de ver los resultados, pero el objetivo de 4.5% está cerca de la volatilidad del carry base (4.67%), y no se probaron otros valores ni se validaron hacia adelante.
* La regla C mide la caída sobre el carry base sin la reducción de exposición, no sobre la cartera realmente operada, y por eso puede volver a plena exposición antes o después de lo que lo haría una regla sobre la cartera real.
* B sube el apalancamiento hasta 1.78 en periodos tranquilos, lo que implica financiamiento y margen que no se modelaron. El control con el apalancamiento mezclado solo se aplicó a B, y no a C.
* Los estimadores de volatilidad con EWMA reaccionan después del primer golpe, así que B no reduce el riesgo de una caída repentina de un solo día (la pérdida promedio del peor 5% de los días no cambió).
* Los costos de 1, 2 y 5 puntos base por unidad operada son un supuesto mío y no los costos de la mesa. Las limitaciones de la clase 25 sobre las tasas aproximadas, sin puntos forward, también aplican.
  * El resultado fuera de muestra cubre 3.23 años y 7 periodos de 126 días, con un error estándar del Sharpe de 0.56. Las diferencias entre la regla elegida (1.09), A (0.93), el promedio de las 19 (1.01) y la regla de la clase 26 (1.06) son menores que ese error, y el p de 0.050 de la elegida no se corrige por las 19 reglas probadas.
* La familia de 19 reglas se armó después de ver, en la clase 26, que la volatilidad objetivo funcionaba en esta misma muestra, así que la validación hacia adelante no es completamente limpia: la idea de B ya salió de estos datos, y eso sesga el resultado a favor de B.
* Como la regla elegida fue siempre la misma, la validación hacia adelante coincide con la mejor de toda la muestra y aporta poca evidencia independiente. Además, las 19 reglas están muy correlacionadas (las de volatilidad objetivo, con distinto tope, dan casi el mismo Sharpe), así que el número efectivo de pruebas es menor a 19 y Bonferroni es conservador, mientras que la simulación del mejor de 19 estrategias (que supone independencia) sobrestima el azar.
* La parrilla de parámetros (lambda, tope, umbral y exposición) es de pocos valores y no incluye el objetivo de volatilidad (4.5%), que se mantuvo fijo. Un objetivo distinto cambia el apalancamiento promedio, pero no el Sharpe de las reglas B salvo por el tope.
* No se midieron los costos de la regla elegida (lambda de 0.90 y tope de 1.5), solo la rotación de cuatro reglas de la familia. Reaccionar más rápido a la volatilidad aumenta la rotación (27.25 con lambda de 0.90 y tope de 3 contra 11.49 de A), lo que reduce el Sharpe con costos, y los puntos base son un supuesto.
* Las limitaciones de las clases 25 y 26 sobre las tasas aproximadas, el apalancamiento sin costo de financiamiento y las pocas caídas fuertes en la muestra también aplican.
* * La inflación de la clase 28 está completa solo para Estados Unidos y la zona euro. Para México, Japón, Gran Bretaña, Canadá y Brasil se prolongó con el crecimiento de los últimos 12 meses de cada serie (de 18 a 64 meses), así que el tipo de cambio real de esas monedas contiene inflación supuesta. El caso del yen (64 meses prolongados con una inflación de 2020 y 2021 cercana a cero) probablemente exagera la desviación de 24.4% y deja la señal siempre corta en dólares; la de CAD también quedó en 0.00 de días largos. El resultado por par y el de la cartera no son confiables hasta repetirlo con inflación completa.
* La ventana de 60 meses y el rezago de 2 meses se fijaron antes de ver los resultados y no se optimizaron, pero valor se mueve en horizontes de años y la muestra de evaluación tiene 4.23 años con seis pares muy ligados, así que el análisis solo detecta ventajas muy grandes, y que no salga una ventaja no demuestra que no exista. Las señales empiezan en diciembre de 2018, pero la evaluación comienza en septiembre de 2022 porque el carry de la clase 25 empieza después del calentamiento.
* El control con señales repartidas al azar mezcla pares con distinto diferencial de tasas, y su promedio positivo (0.54) refleja en parte que valor cayó en pares donde pagar carry era caro. No es una prueba de que la señal sea inversa. Bonferroni con 5 pruebas es conservador porque las señales están correlacionadas.
* Se usa el tipo de cambio bilateral y no un tipo de cambio real efectivo (contra una canasta de socios comerciales), que es lo que normalmente se usa para medir el valor de una moneda. Las limitaciones de la clase 25 sobre las tasas aproximadas, y los costos supuestos de 1, 2 y 5 puntos base, también aplican.
* Es un solo par con unos 25 periodos de 12 meses sin traslape, así que cualquier resultado tiene un margen de error grande. Los periodos de 12 meses se traslapan en la regresión (por eso los errores Newey-West) y los quintiles contienen pocos episodios independientes (62 meses cada uno, unos 5 años), así que el 72% de veces que subió tras un dólar barato no son 45 eventos independientes.
* Con 5 ventanas y Bonferroni, la fijada antes (60 meses) no pasa 5% (p de 0.085), y las ventanas más cortas funcionan mejor, lo que sugiere que la señal es un ciclo de pocos años. La de 36 meses se vio después de los resultados. Las cinco ventanas están muy correlacionadas, así que Bonferroni es conservador.
* La regla no escala por volatilidad y no tiene zona neutral (cambia de posición con movimientos pequeños alrededor de cero), y tiene una caída máxima de menos 33.9% sin revisar en qué años ocurrió. No incluye costos de operación ni spreads, y las posiciones se toman al cierre del mes con un rezago de 2 meses para la inflación.
* La inflación se publica con rezago y la del INPC puede revisarse. La desviación estimada de hoy supone que la inflación de noviembre es igual a la de octubre, y los niveles de USD/MXN de los rangos usan la inflación de octubre y suben unos centavos al mes. El CPI de octubre de 2025 es una interpolación.
* Los periodos de cada rango omiten episodios de menos de 3 meses y unen los separados por menos de 3 meses, y las fracciones de meses son aproximadas.
* El carry se aproxima con el promedio mensual de las subastas de Cetes a 28 días (rendimiento) contra el T-bill a 3 meses de FRED (base de descuento), dividiendo el diferencial anual entre 12 con un mes de rezago, y no con puntos forward. En 1995, con tasas de Cetes arriba de 40%, la aproximación es gruesa.
* Se usa el tipo de cambio bilateral con Estados Unidos y no un tipo de cambio real efectivo contra una canasta de socios, y la ventana de 60 meses supone un promedio estable en el tiempo, aunque el nivel de equilibrio puede haber cambiado.
* Los umbrales (0%, 2.5%, 5% y 7.5%) y el objetivo de volatilidad (10% con tope de 2 veces) se fijaron antes de ver los resultados y son pocos, así que el análisis no descarta otras formas de zona neutral o de tamaño. El walk forward usa solo 17 decisiones anuales y el resultado fuera de muestra (202 meses) sigue siendo de un solo par con pocos episodios independientes.
* Las caídas máximas se miden con rendimientos mensuales de cierre a cierre, así que no capturan la caída dentro del mes. Las fechas de recuperación dependen del último dato (octubre de 2026): la caída de menos 12.5% desde mayo de 2025 sigue abierta.
* Los costos son supuestos de 1, 2 y 5 puntos base por unidad de posición cambiada, sin spread dependiente de la volatilidad ni costo de financiamiento, y la regla ignora el carry en esta clase (el carry se vio en la clase 29).
* Los 5 peores meses coinciden con eventos políticos y de mercado (elecciones, crisis), pero la clase no prueba que esos eventos sean la causa, solo que ocurrieron con posición corta en dólares.

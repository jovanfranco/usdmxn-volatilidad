# Opciones y volatilidad (clases 45 a 63)

Detalle de cada clase del bloque 8: qué hace, qué aprendí, resultados y limitaciones. El resumen está en el README.

## Clase 45: Bases de opciones, arbitraje, payoffs y paridad put call

### Qué hace

* Resuelve a mano qué paga un call de 1,000,000 de dólares con strike de 20.00 y prima de 0.5575 (557,487 pesos): con S_T de 21.50 la utilidad es de 942,513 pesos, con S_T de 19.00 la pérdida es de 557,487 (la prima) y el break even es 20.5575.
* Define la opción de las clases 42 a 44 (S_0 de 19.9975 al 16 de diciembre de 2026, strike de 20.00, 3 meses, sigma de 11.51% con 7,032 rendimientos, tasas supuestas de 7% en pesos y 3% en dólares): call de 0.5575 y put de 0.3625 pesos por dólar (Garman Kohlhagen).
* Demuestra la paridad put call (call menos put es un forward) con una rejilla de 2,000 valores de S_T, con los precios del modelo y con el forward de la paridad cubierta de tasas.
* Arma un arbitraje por paridad con cotizaciones supuestas (call de 0.6000, put de 0.3625), muestra que el flujo al vencimiento es cero en cinco escenarios y calcula la banda que abren los costos.
* Revisa las cotas de no arbitraje (cota inferior, monotonía en K y convexidad) con los precios del modelo y con un error de captura, que se detecta como una mariposa de costo negativo.
* Separa la prima en valor intrínseco y valor tiempo y mide cómo crece la prima con el plazo.
* Valúa el call con un árbol de una etapa por réplica (dólares y préstamo) y por probabilidad neutral al riesgo, y comprueba que la deriva real no aparece.
* Calcula qué habría pagado el call y el put en 6,969 ventanas históricas de 63 días hábiles desde 2000.

### Contenido

* `clase45_opciones_paridad.ipynb`: usa `numpy`, `pandas`, `scipy` y `matplotlib` (no hay que instalar nada en Colab) con `usdmxn_diario.csv` actualizado hasta el 16 de diciembre de 2026 (7,032 rendimientos), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (call spread) y uno por cuenta propia (detectar y dimensionar un arbitraje, con costos y con revisión de convexidad). Corre completo en unos 3 segundos. Las tasas, el strike, el vencimiento y las cotizaciones de las celdas 4 y 5 y del ejercicio 2 son supuestos ilustrativos.

### Qué aprendí

* Payoffs: el comprador del call tiene break even en 20.5575 (20.5673 con la prima financiada a 7%) y el del put en 19.6375; la pérdida máxima del comprador es la prima (557,487 pesos el call y 362,452 el put por 1,000,000 de dólares).
* Paridad put call: C menos P es 0.195035 y S e^(−rf T) menos K e^(−rd T) es 0.195035 (diferencia del orden de 1e-15); el forward a 3 meses es 20.1985 (0.2010 pesos sobre el spot) y e^(−rd T)(F menos K) es 0.195035. No usa sigma.
* Arbitraje: con call de 0.6000 y put de 0.3625 la desviación es de +0.0425 pesos por dólar (ganancia de hoy de 0.0425) y el flujo al vencimiento es cero; con costos supuestos de 0.010 por opción y 0.003 en el spot, la ganancia neta es de 0.0195 (19,465 pesos por 1,000,000 de dólares) y la banda sin arbitraje es de 0.023.
* Cotas: los precios del modelo tienen 0 violaciones de monotonía, de la cota de caída y de convexidad; con el call de 20.50 en 0.3759 (en lugar de 0.3259) la mariposa 20.00, 20.50 y 21.00 cuesta menos 0.0213 (21,266 pesos por 1,000,000 de dólares, antes de costos) con pago siempre mayor o igual a cero.
* Valor tiempo: es máximo en el dinero (0.5589 con S de 20.00, contra 0.0637 con 18.50 y 0.2267 con 21.50); cuadruplicar el plazo de 3 a 12 meses multiplica la prima por 2.34 (0.5575 a 1.3042).
* Árbol de una etapa: el dólar queda en 21.1819 o 18.8793; la réplica es de 0.5095 dólares y un préstamo de 9.5226 pesos, con precio de 0.6654 (igual con q de 0.5729), contra 0.5575 de Garman Kohlhagen; la delta de la réplica es 0.509 y la de Garman Kohlhagen 0.575.
* Historia (6,969 ventanas traslapadas): el call terminó en el dinero 48.2% de las veces y el put 51.8%; pago medio del call 0.4795 (mediana 0, percentil 95 de 2.0500, percentil 99 de 5.2863, máximo 7.5454) y del put 0.3249; el call pagó más de 5 veces su prima en 2.7% de las ventanas; la identidad pago call menos pago put igual a S_T menos K se cumple con diferencia máxima de 0.
* Ejercicio 1 (call spread 20.00 y 21.00, referencias): calls de 0.5575 y 0.1731, prima neta de 0.3844, ganancia máxima de 0.6156, pérdida máxima de 0.3844 y break even en 20.3844.
* Ejercicio 2 (referencias): con call de 0.5900 y put de 0.3600 la desviación es de +0.0350 (34,965 pesos por 1,000,000 de dólares), neta de costos 0.0120 (11,965 pesos), y la mariposa 19.50, 20.00 y 20.50 cuesta +0.0900, así que no hay violación de convexidad.

### Conclusión

Una opción es un seguro y su precio no es una opinión: está amarrado por relaciones que no necesitan modelo. La paridad put call dice que call menos put es un forward, y de ahí salen el arbitraje cuando se rompe (con una banda que fijan los costos), las cotas y la convexidad (una mariposa nunca cuesta menos que cero) y, con un árbol de una etapa, la idea de que el precio sale de replicar el pago con dólares y un préstamo, sin depender de hacia dónde crea cada quien que va el dólar. Es la base de Black Scholes por ecuación diferencial (clase 46) y de la valuación neutral al riesgo (clase 47).

### Resultados

Opción de referencia (S_0 de 19.9975, strike de 20.00, 3 meses, sigma de 11.51%, tasas supuestas de 7% y 3%):

| Concepto | Valor |
|---|---|
| Call (Garman Kohlhagen) | 0.5575 |
| Put (Garman Kohlhagen) | 0.3625 |
| Call menos put | 0.195035 |
| Forward a 3 meses | 20.1985 |
| Break even call comprado | 20.5575 |
| Break even put comprado | 19.6375 |

Valor tiempo del call de 3 meses con strike de 20.00:

| Spot | Prima | Intrínseco | Valor tiempo |
|---|---|---|---|
| 18.50 | 0.0637 | 0.0000 | 0.0637 |
| 19.75 | 0.4256 | 0.0000 | 0.4256 |
| 20.00 | 0.5589 | 0.0000 | 0.5589 |
| 20.25 | 0.7132 | 0.2500 | 0.4632 |
| 21.50 | 1.7267 | 1.5000 | 0.2267 |

Pago histórico a 3 meses (6,969 ventanas traslapadas desde 2000):

| | Call | Put |
|---|---|---|
| Termina en el dinero | 48.2% | 51.8% |
| Pago medio | 0.4795 | 0.3249 |
| Pago medio descontado | 0.4712 | 0.3192 |

### Limitaciones

* Las tasas (7% en pesos, 3% en dólares), el strike de 20.00, el vencimiento de 3 meses, la volatilidad constante de 11.51% y todas las cotizaciones de mercado de las celdas de arbitraje y de los ejercicios son supuestos ilustrativos; no son cotizaciones reales.
* El árbol de una etapa solo conoce dos escenarios y sobrestima el precio (0.6654 contra 0.5575); se afina con más pasos en la clase 48.
* Las ventanas históricas de 63 días se traslapan, así que no son observaciones independientes; comparar el pago medio con la prima mezcla la medida real con la neutral al riesgo y no prueba que la prima esté cara o barata.
* La paridad exacta es para opciones europeas; con ejercicio anticipado (americanas) solo valen desigualdades, que no se vieron en esta clase.
* Los costos del arbitraje (0.010 por opción y 0.003 en el spot) son supuestos; no se incluyó financiamiento distinto del supuesto, margen ni costos de crédito.
* No se probaron strikes ni plazos distintos con datos de mercado reales.

## Clase 46: Supuestos de Black Scholes y derivación por ecuación diferencial

### Qué hace

* Deduce a mano la ecuación de Garman Kohlhagen (V_t + ½σ²S²V_SS + (rd − rf) S V_S − rd V = 0) con la fórmula de Ito, la cobertura delta (Δ = V_S) y el no arbitraje, y muestra que la deriva μ se cancela.
* Comprueba con diferencias finitas que el call de Garman Kohlhagen (S_0 de 19.9975 al 16 de diciembre de 2026, strike de 20.00, 3 meses, sigma de 11.51% con 7,032 rendimientos, tasas supuestas de 7% y 3%) cumple la ecuación en 10 puntos (5 spots y 2 plazos), y que no la cumpliría si μ apareciera en ella.
* Verifica la relación entre theta y gamma y el paso de la ecuación a la ecuación del calor (u_τ = ½σ²u_xx), con el precio como promedio del pago contra una normal.
* Simula la cobertura delta de un vendedor del call con 4 a 252 rebalanceos en tres mundos con distinta μ, con volatilidad equivocada (σ_h de 8% a 16%) y con costos de operar.
* Repite la cobertura diaria en 6,969 ventanas históricas de 63 días hábiles del USD/MXN desde 2000.
* Mide con los datos los supuestos de volatilidad constante y de rendimientos normales, y el peso de las tasas.

### Contenido

* `clase46_black_scholes_edp.ipynb`: usa `numpy`, `pandas`, `scipy` y `matplotlib` (no hay que instalar nada en Colab) con `usdmxn_diario.csv` actualizado hasta el 16 de diciembre de 2026 (7,032 rendimientos), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (qué funciones cumplen la ecuación: put, forward, depósito en dólares, el dólar a secas y otra sigma) y uno por cuenta propia (cobertura con volatilidad equivocada y con costos). Corre completo en unos 12 segundos. Las tasas, el strike, el vencimiento y los costos de operar son supuestos ilustrativos.

### Qué aprendí

* Ecuación: el residuo de la ecuación con la fórmula de Garman Kohlhagen es de orden 1e-5 (de menos 2.4e-05 a más 1.2e-05) contra términos de 0.016 a 0.84; con μ de 15% en la ecuación el residuo sería de 0.8647 a 1.6477, y con μ de 3.34% de menos 0.0519 a menos 0.0989.
* Theta y gamma: con delta de 0.57508 y gamma de 0.33728, theta es de menos 1.3141 por año (menos 0.00360 por día), ½σ²S²Γ vale 0.8931 y Θ más ½σ²S²Γ es menos 0.4210, igual a rd V menos (rd menos rf) S Δ.
* Ecuación del calor: el residuo de u_τ menos ½σ²u_xx es de orden 1e-5 (mayor de 9.1e-05) y el promedio del pago contra la normal da 0.567329, igual al de la fórmula (diferencia de 3.8e-11), con precio de 0.557487 al multiplicar por e^(−rd τ).
* Cobertura discreta (20,000 caminos): con 63 rebalanceos la media del P&L es de menos 0.0011, más 0.0005 y menos 0.0002 para μ de menos 10%, 3.34% y 15%; la desviación baja de 0.1858 con 4 rebalanceos a 0.0493 con 63 y 0.0254 con 252 (33% de la prima de 0.5575 con 4 y 4.6% con 252), con pendiente en log log de menos 0.480.
* Volatilidad equivocada: vendiendo a σ_h de 8%, 10%, 11.51%, 14% y 16% con σ_r de 11.51%, el P&L medio es de menos 0.1381, menos 0.0597, menos 0.0001, más 0.0989 y más 0.1785, y la fórmula e^(rd T) ½(σ_h² menos σ_r²) ∫ e^(−rd t) S² Γ dt da menos 0.1382, menos 0.0596, 0.0000, más 0.0989 y más 0.1784.
* Costos de 1 punto base: el costo medio sube de 0.0026 con 4 rebalanceos a 0.0062 con 63 y 0.0112 con 252, mientras la desviación baja de 0.1856 a 0.0262.
* Historia real (6,969 ventanas traslapadas, rebalanceo diario, σ de 11.51%): desviación del P&L de 0.1657 contra 0.0496 simulada (3.34 veces), asimetría de menos 1.82 y curtosis de 8.17 (contra menos 0.22 y 1.66), percentil 1 de menos 0.5558 y mínimo de menos 1.6242; P&L peor que menos la prima en 0.99% de las ventanas (0.00% simulado) y pérdida de más de 0.10 en 12.0% (2.8% simulado); P&L medio de más 0.0632.
* Volatilidad realizada por ventana: mediana de 9.56%, percentil 5 de 5.40%, percentil 95 de 19.75% y máximo de 39.59%; en 30.6% de las ventanas superó 11.51% (P&L medio de menos 0.1155) y en las demás el P&L medio fue de más 0.1420; correlación de 0.856 con la fórmula.
* Supuestos medidos: volatilidad anual por año calendario de 6.2% (2005) a 20.4% (2008), razón de 3.3 veces, con los tres años más bajos en 6.5% y los tres más altos en 18.5%; volatilidad realizada de 63 días de 5.4% (percentil 5) a 19.7% (percentil 95) con máximo de 39.6%; autocorrelación de los rendimientos al cuadrado de 0.23, 0.38, 0.22, 0.28 y 0.22; curtosis en exceso de 10.84 y asimetría de 0.84; días a más de 3, 4 y 5 desviaciones: 83, 31 y 22 contra 19.0, 0.45 y 0.004 esperados.
* Sensibilidad del call a las tasas: un punto de rd mueve el precio más 0.0277, uno de rf menos 0.0283 y uno de σ más 0.0388.
* Ejercicio 1 (referencias): residuos de 6.2e-06 en valor absoluto para el put, de 9.4e-11 para el forward (valor 0.195035, con gamma cero) y de 1.0e-10 para el depósito en dólares; el dólar a secas tiene residuo de menos 0.599925, igual a menos rf S; con σ de 20% en fórmula y ecuación el residuo es de menos 3.3e-06 (call de 0.8890).
* Ejercicio 2 (referencias de otra corrida): con σ_r de 18% el P&L medio es de unos menos 0.259 (desviación de 0.145; la prima con σ_h de 18% es de 0.8107 contra 0.5575) y con σ_r de 8% de unos más 0.139; con costo de 10 puntos base el mínimo de costo medio más desviación queda en 63 rebalanceos (0.117), con 25 puntos base en 16 (0.197) y con 2 puntos base en 252 (0.049).

### Conclusión

La ecuación de Black Scholes sale de armar con dólares una sombra de la opción: si se cubre con Δ igual a V_S, el riesgo y la deriva μ desaparecen y lo que queda debe ganar la tasa en pesos. Theta y gamma se compensan, y con un cambio de variable es la ecuación del calor de la clase 43. En la práctica la cobertura es discreta y su error baja como uno entre raíz de n; y lo que decide el resultado del vendedor es la volatilidad realizada contra la volatilidad con que cobró, no hacia dónde va el dólar. En USD/MXN la volatilidad no es constante y los rendimientos no son normales, así que la cobertura real tuvo 3.34 veces el error de la simulada: Black Scholes se usa como lenguaje de precios (volatilidad implícita), no como descripción del mercado.

### Resultados

Error de cobertura delta del vendedor de un call de 3 meses (σ de 11.51%, μ de 3.34%, 20,000 caminos):

| Rebalanceos | Desviación del P&L | Desviación sobre la prima |
|---|---|---|
| 4 | 0.1858 | 33.3% |
| 16 | 0.0968 | 17.4% |
| 63 | 0.0493 | 8.8% |
| 252 | 0.0254 | 4.6% |

Vendedor cubierto a σ_h con el dólar a σ_r de 11.51% (252 rebalanceos):

| σ_h | Prima | P&L medio | Fórmula |
|---|---|---|---|
| 8.00% | 0.4222 | −0.1381 | −0.1382 |
| 10.00% | 0.4991 | −0.0597 | −0.0596 |
| 11.51% | 0.5575 | −0.0001 | 0.0000 |
| 14.00% | 0.6544 | +0.0989 | +0.0989 |
| 16.00% | 0.7325 | +0.1785 | +0.1784 |

Cobertura de 63 días: mundo normal contra historia real:

| | Media | Desviación | Asimetría | Curtosis | Percentil 1 | Mínimo |
|---|---|---|---|---|---|---|
| Simulada | −0.0004 | 0.0496 | −0.22 | 1.66 | −0.1349 | −0.3358 |
| Historia real (6,969 ventanas) | +0.0632 | 0.1657 | −1.82 | 8.17 | −0.5558 | −1.6242 |

### Limitaciones

* Las tasas (7% en pesos, 3% en dólares), el strike de 20.00, el vencimiento de 3 meses, los costos de operar (1 punto base) y la volatilidad de 11.51% (de toda la muestra, no una implícita ni una estimada solo con datos pasados) son supuestos ilustrativos.
* Las ventanas históricas de 63 días se traslapan, así que no son observaciones independientes, y las tasas supuestas se aplican a todos los años. El P&L medio positivo de la historia (más 0.0632) viene de que la volatilidad realizada mediana (9.56%) quedó debajo de la usada, y no es una ventaja.
* La cobertura se simula con un solo vendedor, un solo strike y un solo vencimiento; no se modeló spread de compra y venta distinto al costo proporcional, ni márgenes, ni financiamiento distinto del supuesto.
* La fórmula del error de cobertura es una aproximación de primer orden y se probó con volatilidad constante; con volatilidad estocástica o saltos (clases 58 a 61) no se probó.
* La medición de los supuestos usa solo USD/MXN diario de cierre; las tasas no se midieron con datos de mercado.
* Las referencias del ejercicio 2 vienen de una corrida aparte con otra semilla, así que difieren un poco de la del notebook.

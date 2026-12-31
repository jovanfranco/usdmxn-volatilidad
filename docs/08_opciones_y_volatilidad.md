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

Clase 47: Valuación neutral al riesgo
Qué hace
Encuentra a mano la probabilidad neutral al riesgo q en un mercado de una etapa (spot de 20.00, dólar a 22.00 o 18.00 en 3 meses, tasas supuestas de 7% en pesos y 3% en dólares) con la condición de que el depósito en dólares cueste hoy su promedio descontado, y comprueba el precio del call con la réplica.
Muestra el caso sin q (arbitraje, con el dólar yendo solo a 22.00 o 20.50) y un mercado incompleto de tres escenarios y dos activos, donde el precio del call es un rango calculado con programación lineal.
Cambia de numerario de la cuenta en pesos a la cuenta en dólares con la derivada de Radon Nikodym S_T sobre F, muestra la paradoja de Siegel y valúa el call de dólares como put de pesos en dólares (S_0 de 19.9975 al 16 de diciembre de 2026, strike de 20.00, 3 meses, sigma de 11.51% con 7,032 rendimientos).
Obtiene la densidad neutral al riesgo con la fórmula de Breeden y Litzenberger (281 strikes de 14 a 28) y la compara con la distribución real de 6,969 ventanas históricas de 63 días hábiles.
Valúa siete pagos distintos (forward, call, put, digital, S_T al cuadrado, ln S_T y un call con tope) con fórmula cerrada y con Monte Carlo bajo Q (2,000,000 de normales con antitéticas).
Contenido
clase47_neutral_riesgo.ipynb: usa numpy, pandas, scipy y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv actualizado hasta el 16 de diciembre de 2026 (7,032 rendimientos), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (mercado incompleto, paridad con cualquier q, straddle y teorema fundamental) y uno por cuenta propia (numerario, densidad con otra volatilidad y colas). Corre completo en unos 4 segundos. Las tasas, el strike, el vencimiento y los escenarios del juguete son supuestos ilustrativos.
Qué aprendí
Mercado completo: el forward es 20.2010, q es 0.55025 (1 menos q es 0.44975) y el call de strike 20.00 vale 1.0814 por q y por réplica (0.49626 dólares y un préstamo de 8.8439 pesos); una probabilidad de opinión de 30% de que suba daría 0.5896.
Arbitraje: con el dólar yendo solo a 22.00 o 20.50, q es de menos 0.1993 (negativa), lo que equivale a un arbitraje.
Mercado incompleto (22.00, 20.00 y 18.00): las q extremas son (0.1005, 0.8995, 0) y (0.5503, 0, 0.4497); el call vale entre 0.1975 y 1.0814 y el precio de dos escenarios es el extremo superior.
Cambio de numerario: bajo la medida en pesos, E[S_T] es 20.1985 (el forward) y E[1/S_T] es 0.049673, que queda 0.332% arriba de 1/F (0.049509); bajo la medida en dólares, E[1/S_T] es 0.049509 y E[S_T] es 20.2655.
Derivada de Radon Nikodym: E_f[max(1 menos K/S_T, 0)] es 0.028099 (error estándar de 0.000036) y reponderando los caminos en pesos por S_T sobre F es 0.028100 (0.000027); E_d[S_T/F] es 1.000001.
Dualidad: el call en pesos sale de 0.557705 (error estándar de 0.000705) por Monte Carlo bajo la medida en dólares, y de 0.557487 con Garman Kohlhagen al revés y con el directo.
Densidad de Breeden y Litzenberger: difiere de la lognormal exacta en 5.39e-05 como máximo (pico de 0.3444), integra 1.000000 y su media es 20.1985; el digital de strike 20.00 es 0.547126 por derivada contra 0.547137 exacto y Q(S_T mayor a 20) es 0.5568.
Real contra neutral: la media histórica es 20.1547 (Q: 20.1985), la mediana 19.9564 (Q: 20.1651) y la desviación 1.1656 (Q: 1.1632); la curtosis en exceso de ln S_T es 4.52 y la asimetría 1.42; P(S_T mayor a 24) es 1.55% contra 0.12% de Q (unas 12.5 veces), y P(S_T mayor a 18) es 99.35% contra 97.58%.
Pagos bajo Q (fórmula contra Monte Carlo): forward 0.19504 y 0.19501, call 0.55749 y 0.55725, put 0.36245 y 0.36225, digital 0.54714 y 0.54724, S_T al cuadrado 402.23052 y 402.22810, ln S_T 2.95184 y 2.95184, call con tope en 21.50 0.47427 y 0.47413; todas dentro de 1 error estándar.
Ejercicio 1 (referencias): el put vale entre 0.0000 y 0.8839; call menos put es 0.1975 con las dos q extremas, igual a e^(−rd T)(F menos K); el straddle vale entre 0.1975 y 1.9653; con los escenarios 22.00, 21.00 y 20.50 el problema es infactible (estado 2).
Ejercicio 2 (referencias): el call de strike 21.00 vale 0.17312; la diferencia de Jensen es de 0.332% con sigma de 11.51% y de 1.331% con 23%; con sigma de 15% la densidad integra 0.99999 con media de 20.1983; Q(S_T mayor a 24) es 0.12% contra 1.55% de la historia y la volatilidad lognormal que iguala a la historia es de unos 16%.
Conclusión

La probabilidad neutral al riesgo no es una creencia: es el peso que hace que cada activo cueste hoy su promedio descontado. Existe si y solo si no hay arbitraje y es única si el mercado es completo; con más escenarios que activos el precio es un rango. Depende del numerario (la paradoja de Siegel es la diferencia entre medir en pesos o en dólares), la densidad de Q sale de los precios de las opciones y es distinta de la real, que tiene cola derecha más pesada, y cualquier pago se valúa promediando bajo Q y descontando. Q sirve para valuar y la medida real para medir riesgo; no se pueden mezclar.

Resultados

Mercado de una etapa (spot de 20.00, dólar a 22.00 o 18.00, tasas supuestas de 7% y 3%):

Concepto	Valor
Forward a 3 meses	20.2010
q (que suba)	0.55025
Call de strike 20.00 (dos escenarios)	1.0814
Rango del call con tres escenarios	0.1975 a 1.0814
Rango del put con tres escenarios	0.0000 a 0.8839
Rango del straddle con tres escenarios	0.1975 a 1.9653

Cambio de numerario (S_0 de 19.9975, sigma de 11.51%, 3 meses):

Medida	E[S_T]	E[1/S_T]
Pesos (Q_d)	20.1985	0.049673
Dólares (Q_f)	20.2655	0.049509

Probabilidad de que S_T supere K a 3 meses:

K	Q (lognormal)	P (historia)
18.00	0.9758	0.9935
19.00	0.8495	0.8987
20.00	0.5568	0.4823
21.00	0.2404	0.1650
22.00	0.0651	0.0535
23.00	0.0111	0.0234
24.00	0.0012	0.0155
Limitaciones
Las tasas (7% en pesos, 3% en dólares), el strike de 20.00, el vencimiento de 3 meses, los escenarios del juguete (22.00, 20.00, 18.00 y 22.00, 21.00, 20.50) y la volatilidad constante de 11.51% son supuestos ilustrativos.
La densidad de Q se calcula con una sola volatilidad, así que es lognormal por construcción; con precios de mercado reales sería la de una superficie de volatilidad (clases 53 y 54).
La distribución real usa ventanas históricas de 63 días traslapadas aplicadas al spot de hoy, no son observaciones independientes, y la comparación con Q mezcla las tasas supuestas con 27 años de historia.
La derivación de la dualidad y del cambio de numerario es con volatilidad constante y tasas constantes; con tasas estocásticas o volatilidad estocástica el cambio de numerario también cambia las deltas y no se probó.
El rango de un mercado incompleto se calculó con tres escenarios de juguete y no con un modelo de saltos o de volatilidad estocástica.
El Monte Carlo usa 2,000,000 de normales con antitéticas y una sola semilla; los errores estándar son de ese tamaño de muestra.

Clase 48: Árboles binomiales
Qué hace
Arma a mano un árbol de Cox, Ross y Rubinstein de 2 periodos para el call de 3 meses de USD/MXN (S_0 de 19.9975 al 16 de diciembre de 2026, strike de 20.00, tasas supuestas de 7% en pesos y 3% en dólares, sigma de 11.51% con 7,032 rendimientos) y lo resuelve hacia atrás con la probabilidad q de la clase 47.
Define una función de árbol de n periodos (europeas y americanas, calls y puts, CRR y Jarrow Rudd) y mide su convergencia contra Garman Kohlhagen de n = 1 a 1000, con el promedio de n y n + 1 y con extrapolación de Richardson.
Valúa opciones americanas (put y call) con n = 1000, calcula la frontera de ejercicio del put y la prima por strike, y repite con las tasas al revés.
Saca delta, gamma y theta de los primeros nodos del árbol y las compara con las exactas, y compara la delta del put europeo y del americano.
Arma árboles con ingredientes equivocados (sigma de 8% y 15%, probabilidad de opinión en lugar de q) para ver cuánto cambia el precio.
Contenido
clase48_arboles_binomiales.ipynb: usa numpy, pandas, scipy y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv actualizado hasta el 16 de diciembre de 2026 (7,032 rendimientos), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (put americano de strike 20.50 en 3 periodos, tabla de nodos y efecto de la tasa en pesos) y uno por cuenta propia (digital, prima del call americano según rf, griegas con otro strike, call con barrera y reflexión sobre la probabilidad de opinión). Corre completo en unos 3 segundos. Las tasas, el strike y el vencimiento son supuestos ilustrativos.
Qué aprendí
A mano con n = 2: u es 1.04153, d es 0.96013 y q es 0.55141; los precios finales son 21.6928, 19.9975 y 18.4347, el call solo paga arriba (1.6928) y vale 0.5058 en el nodo inicial contra 0.5575 de Garman Kohlhagen; con p de 0.5 en lugar de q saldría 0.4159.
Precio del call por número de periodos: 0.6654 con n = 1, 0.5058 con 2, 0.5943 con 3, 0.5465 con 10, 0.5553 con 50, 0.5564 con 100, 0.5573 con 500 y 0.5574 con 1000.
Convergencia: el error crudo es de menos 0.00216 con n = 50, menos 0.00105 con 100 y menos 0.00024 con 400 (pendiente log log de menos 1.03, o sea proporcional a 1 sobre n); el promedio de n y n + 1 baja el error a menos 0.00002 con 50 y a 0.00001 con 100; Richardson con el promedio da 0.000021. El error crudo deja de pasar de 0.001 desde n = 108 y el del promedio desde n = 7. Con n = 50 y strikes de 19.00 a 21.00 el error va de menos 0.00252 a más 0.00216 y cambia de signo 12 veces.
Americanas con rd de 7% y rf de 3%: el put vale 0.3813 contra 0.3625 europeo (prima de 0.0189, 5.2%) y el call 0.5574 contra 0.5575 (sin prima real). Con las tasas al revés el call americano vale 0.3790 contra 0.3603 europeo (prima de 0.0187) y el put no gana nada.
Frontera de ejercicio del put (ejercer si el spot baja de): 18.628 en t de 0.010 años, 18.798 en 0.100, 19.143 en 0.200 y 19.495 en 0.240. La paridad con americanas es una banda: C menos P es 0.1761, entre menos 0.1519 y 0.3445 (con europeas es 0.1950).
Prima del put americano por strike (n = 1000): 2.1% con K de 18.00 (0.0091 europeo, 0.0093 americano), 3.4% con 19.00, 5.2% con 20.00, 8.2% con 21.00 (0.9607 y 1.0396) y 10.9% con 22.00 (1.8064 y 2.0025).
Griegas del árbol (n = 1000) contra exactas: delta 0.57506 contra 0.57508, gamma 0.33753 contra 0.33728 y theta de menos 1.3147 contra menos 1.3141 por año; con n = 10 salen 0.57360, 0.36721 y menos 1.3909. La delta del put americano llega a menos 1.0000 con spots de 17.00 y 18.00 y es menos 0.4468 con spot de 20.00 (europea menos 0.4166).
Árbol de Jarrow Rudd contra CRR: con n = 1000 dan 0.55755 y 0.55740 contra 0.55749 exacto. Con n = 500 y sigma de 8% el call sale 0.4221, con 15% sale 0.6932 (bien armado 0.5573), con p de 0.50 sale 0.4664 y con p de 0.51 sale 0.7790. La distribución final con n = 400 tiene E[S_T] de 20.1985 y desviación de ln S_T de 0.05754, igual a sigma por raíz de T, y q por periodo es 0.50363.
Ejercicio 1 (referencias): put de strike 20.50, europeo 0.6141 con n = 3 y 0.6222 con n = 500 (Garman Kohlhagen 0.6222), americano 0.6556 y 0.6629 (prima de 0.0406, 6.5%); en el periodo 2 solo se ejerce en el nodo de 18.7120 (1.7880 contra 1.7155 de seguir); la prima con n = 500 es 0.0012 con rd de 3%, 0.0181 con 5%, 0.0406 con 7% y 0.0662 con 9%.
Ejercicio 2 (referencias): digital de strike 20.00 con exacto de 0.54714 y árbol de 0.50915 (n = 100), 0.54813 (101), 0.53570 (1000) y 0.54799 (1001), y el promedio no ayuda (0.52864); prima del call americano de menos 0.0002 con rf de 0% y 3%, 0.00127 con 7%, 0.00971 con 9% y 0.01994 con 11%; call de strike 21.00 con delta de 0.25667 (exacta 0.25671) y gamma de 0.27907 (0.27903); call up and out con barrera en 21.50 de 0.1826, 0.1818, 0.1704 y 0.1741 con n de 100, 400, 1000 y 2000, contra 0.5575 del call normal.
Conclusión

Un árbol binomial es la réplica de una etapa repetida n veces: con u, d y q de CRR se baja de los pagos finales al precio, y con n de 100 a 1000 el call de USD/MXN queda a menos de un décimo de centavo del exacto. El error baja como 1 sobre n pero el precio baila según dónde cae el strike entre los nodos, y promediar n y n + 1 lo calma. Su ventaja sobre Black Scholes es el ejercicio anticipado: con rd mayor que rf el put americano vale 5.2% más que el europeo y con rf mayor que rd es el call. Las griegas salen de los primeros nodos, y los ingredientes (sigma y las dos tasas) deciden el precio; con una probabilidad de opinión en lugar de q el árbol deja de valuar.

Resultados

Call de 3 meses (strike 20.00, exacto de Garman Kohlhagen 0.5575) por número de periodos:

n	Precio	Error
1	0.6654	+0.10788
2	0.5058	−0.05171
3	0.5943	+0.03680
10	0.5465	−0.01104
50	0.5553	−0.00216
100	0.5564	−0.00105
500	0.5573	−0.00019
1000	0.5574	−0.00009

Prima de ejercicio anticipado (n = 1000):

Opción	Europea	Americana	Prima
Put con rd de 7% y rf de 3%	0.3625	0.3813	0.0189
Call con rd de 7% y rf de 3%	0.5575	0.5574	sin prima real
Call con rd de 3% y rf de 7%	0.3603	0.3790	0.0187
Put con rd de 3% y rf de 7%	0.5603	0.5602	sin prima real

Griegas del call (exactas de Garman Kohlhagen: delta 0.57508, gamma 0.33728, theta menos 1.3141):

n	Precio	Delta	Gamma	Theta
10	0.54645	0.57360	0.36721	−1.3909
50	0.55533	0.57477	0.34271	−1.3280
200	0.55698	0.57500	0.33859	−1.3174
1000	0.55740	0.57506	0.33753	−1.3147
Limitaciones
Las tasas (7% en pesos, 3% en dólares), el strike de 20.00, el vencimiento de 3 meses y la volatilidad constante de 11.51% (la de toda la muestra, no una implícita) son supuestos ilustrativos.
El árbol usa sigma y tasas constantes; no se probó volatilidad estocástica, saltos ni tasas estocásticas, y con varias fuentes de riesgo el número de nodos se vuelve inmanejable (la clase 49 usa Monte Carlo).
La convergencia se midió con un solo call y un solo strike (más un barrido de strikes con n = 50); el promedio de n y n + 1 y Richardson no mejoran el digital ni la barrera.
La prima de ejercicio anticipado y la frontera se calcularon con n = 1000 y la frontera sale en escalones porque el spot solo toma los valores de los nodos.
El call con barrera no converge limpio (0.1704 a 0.1826 según n) porque la barrera cae entre nodos; no se ajustó el árbol para que la barrera caiga en un nodo.
Las griegas del árbol (gamma y theta sobre todo) tardan más en converger que el precio y la delta, y no se calcularon vega ni rho.

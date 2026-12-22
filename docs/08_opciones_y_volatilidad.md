Clase 45: Bases de opciones, arbitraje, payoffs y paridad put call
Qué hace
Resuelve a mano qué paga un call de 1,000,000 de dólares con strike de 20.00 y prima de 0.5575 (557,487 pesos): con S_T de 21.50 la utilidad es de 942,513 pesos, con S_T de 19.00 la pérdida es de 557,487 (la prima) y el break even es 20.5575.
Define la opción de las clases 42 a 44 (S_0 de 19.9975 al 16 de diciembre de 2026, strike de 20.00, 3 meses, sigma de 11.51% con 7,032 rendimientos, tasas supuestas de 7% en pesos y 3% en dólares): call de 0.5575 y put de 0.3625 pesos por dólar (Garman Kohlhagen).
Demuestra la paridad put call (call menos put es un forward) con una rejilla de 2,000 valores de S_T, con los precios del modelo y con el forward de la paridad cubierta de tasas.
Arma un arbitraje por paridad con cotizaciones supuestas (call de 0.6000, put de 0.3625), muestra que el flujo al vencimiento es cero en cinco escenarios y calcula la banda que abren los costos.
Revisa las cotas de no arbitraje (cota inferior, monotonía en K y convexidad) con los precios del modelo y con un error de captura, que se detecta como una mariposa de costo negativo.
Separa la prima en valor intrínseco y valor tiempo y mide cómo crece la prima con el plazo.
Valúa el call con un árbol de una etapa por réplica (dólares y préstamo) y por probabilidad neutral al riesgo, y comprueba que la deriva real no aparece.
Calcula qué habría pagado el call y el put en 6,969 ventanas históricas de 63 días hábiles desde 2000.
Contenido
clase45_opciones_paridad.ipynb: usa numpy, pandas, scipy y matplotlib (no hay que instalar nada en Colab) con usdmxn_diario.csv actualizado hasta el 16 de diciembre de 2026 (7,032 rendimientos), sin archivos nuevos. Incluye una figura de 4 paneles y dos ejercicios: uno guiado (call spread) y uno por cuenta propia (detectar y dimensionar un arbitraje, con costos y con revisión de convexidad). Corre completo en unos 3 segundos. Las tasas, el strike, el vencimiento y las cotizaciones de las celdas 4 y 5 y del ejercicio 2 son supuestos ilustrativos.
Qué aprendí
Payoffs: el comprador del call tiene break even en 20.5575 (20.5673 con la prima financiada a 7%) y el del put en 19.6375; la pérdida máxima del comprador es la prima (557,487 pesos el call y 362,452 el put por 1,000,000 de dólares).
Paridad put call: C menos P es 0.195035 y S e^(−rf T) menos K e^(−rd T) es 0.195035 (diferencia del orden de 1e-15); el forward a 3 meses es 20.1985 (0.2010 pesos sobre el spot) y e^(−rd T)(F menos K) es 0.195035. No usa sigma.
Arbitraje: con call de 0.6000 y put de 0.3625 la desviación es de +0.0425 pesos por dólar (ganancia de hoy de 0.0425) y el flujo al vencimiento es cero; con costos supuestos de 0.010 por opción y 0.003 en el spot, la ganancia neta es de 0.0195 (19,465 pesos por 1,000,000 de dólares) y la banda sin arbitraje es de 0.023.
Cotas: los precios del modelo tienen 0 violaciones de monotonía, de la cota de caída y de convexidad; con el call de 20.50 en 0.3759 (en lugar de 0.3259) la mariposa 20.00, 20.50 y 21.00 cuesta menos 0.0213 (21,266 pesos por 1,000,000 de dólares, antes de costos) con pago siempre mayor o igual a cero.
Valor tiempo: es máximo en el dinero (0.5589 con S de 20.00, contra 0.0637 con 18.50 y 0.2267 con 21.50); cuadruplicar el plazo de 3 a 12 meses multiplica la prima por 2.34 (0.5575 a 1.3042).
Árbol de una etapa: el dólar queda en 21.1819 o 18.8793; la réplica es de 0.5095 dólares y un préstamo de 9.5226 pesos, con precio de 0.6654 (igual con q de 0.5729), contra 0.5575 de Garman Kohlhagen; la delta de la réplica es 0.509 y la de Garman Kohlhagen 0.575.
Historia (6,969 ventanas traslapadas): el call terminó en el dinero 48.2% de las veces y el put 51.8%; pago medio del call 0.4795 (mediana 0, percentil 95 de 2.0500, percentil 99 de 5.2863, máximo 7.5454) y del put 0.3249; el call pagó más de 5 veces su prima en 2.7% de las ventanas; la identidad pago call menos pago put igual a S_T menos K se cumple con diferencia máxima de 0.
Ejercicio 1 (call spread 20.00 y 21.00, referencias): calls de 0.5575 y 0.1731, prima neta de 0.3844, ganancia máxima de 0.6156, pérdida máxima de 0.3844 y break even en 20.3844.
Ejercicio 2 (referencias): con call de 0.5900 y put de 0.3600 la desviación es de +0.0350 (34,965 pesos por 1,000,000 de dólares), neta de costos 0.0120 (11,965 pesos), y la mariposa 19.50, 20.00 y 20.50 cuesta +0.0900, así que no hay violación de convexidad.
Conclusión

Una opción es un seguro y su precio no es una opinión: está amarrado por relaciones que no necesitan modelo. La paridad put call dice que call menos put es un forward, y de ahí salen el arbitraje cuando se rompe (con una banda que fijan los costos), las cotas y la convexidad (una mariposa nunca cuesta menos que cero) y, con un árbol de una etapa, la idea de que el precio sale de replicar el pago con dólares y un préstamo, sin depender de hacia dónde crea cada quien que va el dólar. Es la base de Black Scholes por ecuación diferencial (clase 46) y de la valuación neutral al riesgo (clase 47).

Resultados

Opción de referencia (S_0 de 19.9975, strike de 20.00, 3 meses, sigma de 11.51%, tasas supuestas de 7% y 3%):

Concepto	Valor
Call (Garman Kohlhagen)	0.5575
Put (Garman Kohlhagen)	0.3625
Call menos put	0.195035
Forward a 3 meses	20.1985
Break even call comprado	20.5575
Break even put comprado	19.6375

Valor tiempo del call de 3 meses con strike de 20.00:

Spot	Prima	Intrínseco	Valor tiempo
18.50	0.0637	0.0000	0.0637
19.75	0.4256	0.0000	0.4256
20.00	0.5589	0.0000	0.5589
20.25	0.7132	0.2500	0.4632
21.50	1.7267	1.5000	0.2267

Pago histórico a 3 meses (6,969 ventanas traslapadas desde 2000):

	Call	Put
Termina en el dinero	48.2%	51.8%
Pago medio	0.4795	0.3249
Pago medio descontado	0.4712	0.3192
Limitaciones
Las tasas (7% en pesos, 3% en dólares), el strike de 20.00, el vencimiento de 3 meses, la volatilidad constante de 11.51% y todas las cotizaciones de mercado de las celdas de arbitraje y de los ejercicios son supuestos ilustrativos; no son cotizaciones reales.
El árbol de una etapa solo conoce dos escenarios y sobrestima el precio (0.6654 contra 0.5575); se afina con más pasos en la clase 48.
Las ventanas históricas de 63 días se traslapan, así que no son observaciones independientes; comparar el pago medio con la prima mezcla la medida real con la neutral al riesgo y no prueba que la prima esté cara o barata.
La paridad exacta es para opciones europeas; con ejercicio anticipado (americanas) solo valen desigualdades, que no se vieron en esta clase.
Los costos del arbitraje (0.010 por opción y 0.003 en el spot) son supuestos; no se incluyó financiamiento distinto del supuesto, margen ni costos de crédito.
No se probaron strikes ni plazos distintos con datos de mercado reales.

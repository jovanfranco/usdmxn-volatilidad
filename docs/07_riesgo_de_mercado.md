# Bloque 7: Riesgo de mercado (clases 31 y 32, en curso)

[Volver al README](../README.md)

## Qué hace

* Calcula el valor en riesgo (VaR) y el expected shortfall (ES) de una posición de 500 000 dólares en USD/MXN, larga y corta, a 1 día y a 4 días (96 horas), con niveles de 95% y 99%. La pérdida se mide en pesos como monto por S0 por (e elevado al rendimiento logarítmico menos 1), con S0 igual al último cierre (19.6904 el 30 de noviembre de 2026).
* Calcula el VaR de tres formas: histórico (cola de los rendimientos pasados aplicados a la posición de hoy), paramétrico con una normal y volatilidad EWMA (lambda de 0.94, como en la clase 17) y Monte Carlo con una t de Student (200 000 simulaciones, grados de libertad ajustados con los datos y escala igual a la volatilidad EWMA de hoy).
* Usa como muestra principal los rendimientos diarios de 2000 a 2026 (7,021 días) y compara con los últimos 2 años (504 días). Los rendimientos de 1995 y 1996 (crisis del peso) se muestran aparte.
* Hace un adelanto de la clase 33: cuenta, día por día desde 2005 y sin mirar el futuro, cuántas veces la pérdida superó el VaR al 99% con tres métodos (histórico de 500 días, normal EWMA y t con EWMA), para la posición larga y la corta.
* Traduce el VaR a centavos de tipo de cambio (con 500 000 USD, cada centavo vale 5 000 pesos).
* Clase 32: calcula el expected shortfall (ES) de la misma posición con tres métodos (histórico, normal con fórmula cerrada y t de Student con fórmula cerrada) y compara la razón ES entre VaR. Mide la incertidumbre del VaR y del ES con un bootstrap de 1,000 remuestreos (intervalo de 95%, posición corta en dólares) en la muestra de 2000 a 2026 y en los últimos 2 años.
* Clase 32: arma dos carteras con posiciones de 500 000 USD cada una (A: largo en USD/MXN y largo en USD/BRL; B: largo en USD/MXN y corto en USD/BRL) con 492 rendimientos diarios del 2 de enero de 2025 al 20 de noviembre de 2026. Las pérdidas se miden en dólares como monto por (1 menos e elevado a menos el rendimiento) por el lado de la posición. Calcula VaR y ES al 95% y 97.5%, el beneficio de diversificación contra la suma de las partes, la contribución de cada posición al ES (su pérdida promedio en los días de la cola de la cartera) y revisa la subaditividad en 20 niveles de confianza (de 90% a 99.5%).

## Contenido

* `clase31_var_usdmxn.ipynb`: VaR y ES con `numpy`, `pandas`, `scipy` y `matplotlib`. Ejemplo a mano con 20 días inventados (en miles de pesos): los 5 peores son menos 30, menos 22, menos 15, menos 9 y menos 8, el VaR al 90% es 22 mil (el segundo peor día), el ES al 90% es 26 mil (promedio de los dos peores) y el paramétrico con desviación de 12.3 da 15.8 mil. La desviación a 4 días sería 12.3 por la raíz de 4, es decir 24.6. Con datos reales se usa el archivo `usdmxn_diario.csv`: 8,322 cierres diarios del 2 de enero de 1995 al 30 de noviembre de 2026, que se arma uniendo archivos de datos históricos diarios (cada fecha una sola vez).
* `clase32_expected_shortfall.ipynb`: ES con `numpy`, `pandas`, `scipy` y `matplotlib`. Ejemplo a mano con dos bonos independientes que pierden 100 con probabilidad de 4%: el VaR al 95% de cada bono es 0 y el ES 80; la cartera pierde 0 con 92.16%, 100 con 7.68% y 200 con 0.16%, su VaR al 95% es 100 (más que la suma, 0) y su ES es 103.2 (menos que la suma, 160). Con datos reales se usan `usdmxn_diario.csv` (la misma muestra de la clase 31, 7,021 días desde 2000) y `pares_2025_2026.csv` (cierres diarios de USD/MXN, USD/BRL y EUR/USD con fechas comunes, del 1 de enero de 2025 al 20 de noviembre de 2026, 493 cierres).

## Qué aprendí

* El VaR es el umbral de pérdida que se supera con poca frecuencia (1 de cada 100 días al 99%). El ES es el promedio de lo que se pierde en los días en que se supera. El VaR dice dónde empieza el problema y el ES qué tan profundo es.
* Los rendimientos diarios de USD/MXN tienen colas gordas y asimetría positiva. De 2000 a 2026 la desviación diaria es 0.73%, la asimetría 0.84 y la curtosis en exceso 10.86 (peor día menos 6.54%, mejor día 8.77%). En los últimos 2 años la desviación es 0.59% y la curtosis 2.81. Desde 1995 la curtosis es 33.08, con un peor día de menos 15.42% (10 de marzo de 1995).
* Estar corto en dólares tiene más riesgo que estar largo: el peso se debilita de golpe más de lo que se fortalece. Con la muestra de 2000 a 2026 y 500 000 USD, el VaR al 99% a 1 día es 171,146 pesos largo y 195,357 corto (34.2 y 39.1 centavos), y el ES 231,899 y 294,574 (46.4 y 58.9 centavos).
* El VaR histórico hereda la calma del pasado reciente: con solo los últimos 2 años el VaR al 99% a 1 día baja a 142,179 largo y 171,198 corto, y el ES a 174,565 y 209,134.
* A 4 días el VaR al 99% es 317,460 largo y 401,762 corto (63.5 y 80.4 centavos). La regla de la raíz del tiempo (VaR de 1 día por 2) da 342,291 y 390,714, con una razón real contra la regla de 0.93 largo y 1.03 corto: es una aproximación razonable, pero no exacta.
* El paramétrico con EWMA depende de la volatilidad de hoy: 0.79% diaria, contra 0.59% de los últimos 2 años y 0.80% de los últimos 20 días (noviembre de 2026 tuvo un día de más 2.36%). Da un VaR al 99% de 180,670 pesos a 1 día y 361,340 a 4 días, igual para largo y corto porque la normal es simétrica.
* Al 99% el VaR normal queda entre el histórico largo y el corto, así que el VaR solo no delata sus límites. El problema aparece en el ES: normal 206,987 contra 231,899 largo y 294,574 corto del histórico. La normal no ve qué tan profunda es la cola.
* El Monte Carlo con t de Student (3.74 grados de libertad) da un VaR al 99% a 1 día de 202,927 largo y 211,454 corto, y un ES de 283,948 y 303,081. Es más conservador que el normal, pero su t es simétrica y no reproduce la diferencia entre largo y corto.
* En la prueba día por día (5,717 días desde 2005, 57.2 excepciones esperadas al 99%), la posición larga tuvo 74 excepciones con el histórico de 500 días (1.29%), 57 con el normal EWMA (1.00%) y 26 con la t con EWMA (0.45%). La posición corta tuvo 70 (1.22%), 127 (2.22%) y 90 (1.57%). El normal fue el método que peor cubrió la posición corta.
* El ES promedia la cola y es coherente: nunca dice que juntar posiciones aumenta el riesgo (subaditividad). El VaR no siempre cumple esa propiedad. Con los dos bonos, la cartera tiene un VaR al 95% de 100 contra 0 de la suma, y un ES de 103.2 contra 160. Con las carteras de USD/MXN y USD/BRL el VaR sí cumplió la subaditividad en los 20 niveles probados, igual que el ES.
* Con la misma muestra (2000 a 2026, desviación diaria de 0.725%, 3.74 grados de libertad en la t), la razón ES entre VaR al 99% es 1.15 con la normal, 1.42 con la t, 1.35 con el histórico largo y 1.51 con el histórico corto. Al 97.5% es 1.19, 1.47, 1.39 y 1.48. La normal subestima el ES (190,253 pesos al 99% contra 231,899 largo y 294,574 corto del histórico). La t queda entre los dos lados (269,496) porque es simétrica. La fórmula cerrada del ES de la t (2.737%) coincide con una simulación de 2 millones de datos (2.747%).
* Con una normal, el ES al 97.5% (2.338 desviaciones) casi iguala al VaR al 99% (2.326). Esa es la lógica de que Basilea use ES al 97.5%: pide una cantidad parecida a la del VaR al 99% en una normal, pero sensible a colas gordas.
* El ES se estima con más error que el VaR. En 5 de las 6 combinaciones de muestra y nivel, el intervalo de 95% del ES es más ancho: con 2000 a 2026 al 99% (70 días en la cola) el VaR mide 13% de la estimación y el ES 27%. Con los últimos 2 años al 99% (5 días en la cola) el VaR mide 58% y el ES 38%, es decir, ambos son muy imprecisos.
* En la cartera de 2025 a 2026 (correlación diaria entre USD/MXN y USD/BRL de 0.48), estar largo en los dos tiene poco beneficio de diversificación (12% del VaR y 11% del ES al 95%; 8% y 10% al 97.5%), y estar largo en pesos y corto en reales lo reduce mucho (51% y 39% al 95%; 47% y 32% al 97.5%).
* Contribución al ES al 95%: en la cartera A, USD/MXN aporta 5,733 dólares y USD/BRL 7,229 (56%), con peor día el 9 de abril de 2025 (pérdida de 31,748 dólares). En la B, USD/MXN aporta 1,365 y USD/BRL 7,507 (85%), con peor día el 26 de octubre de 2026 (pérdida de 43,051 dólares, cuando el USD/BRL subió 8.4% y el USD/MXN casi no se movió).

## Conclusión de la clase 31

Para una posición típica de 500 000 USD, el riesgo de un mal día al 99% está en el orden de 170 a 210 mil pesos a 1 día y de 320 a 400 mil a 4 días, según si estás largo o corto y según el método. Ninguno de los tres es mejor en general: el histórico ve la asimetría pero depende del periodo, el normal reacciona a la volatilidad pero no ve la cola, y la t ve colas gordas pero simétricas. Una decisión de límites debería mirar los tres, y el ES más que el VaR.

## Resultados de la clase 31

VaR y ES en pesos para 500 000 USD, muestra de 2000 a 2026 (histórico):

| Horizonte | Posición | VaR 95% | VaR 99% | ES 95% | ES 99% |
|---|---|---|---|---|---|
| 1 día | Larga en USD | 100,771 | 171,146 | 148,161 | 231,899 |
| 1 día | Corta en USD | 117,570 | 195,357 | 175,059 | 294,574 |
| 4 días | Larga en USD | 192,615 | 317,460 | 274,411 | 426,320 |
| 4 días | Corta en USD | 230,842 | 401,762 | 357,976 | 614,685 |

VaR al 99% a 1 día, tres métodos (pesos):

| Posición | Histórico 2000 a hoy | Histórico 2 años | Normal EWMA | Monte Carlo t |
|---|---|---|---|---|
| Larga en USD | 171,146 | 142,179 | 180,670 | 202,927 |
| Corta en USD | 195,357 | 171,198 | 180,670 | 211,454 |

Excepciones del VaR al 99% a 1 día (5,717 días desde 2005, 57.2 esperadas):

| Posición | Histórico 500 días | Normal EWMA | t con EWMA |
|---|---|---|---|
| Larga en USD | 74 (1.29%) | 57 (1.00%) | 26 (0.45%) |
| Corta en USD | 70 (1.22%) | 127 (2.22%) | 90 (1.57%) |

## Resultados de la clase 32

VaR y ES en pesos para 500 000 USD a 1 día, muestra de 2000 a 2026:

| Nivel | Método | VaR | ES | ES entre VaR |
|---|---|---|---|---|
| 97.5% | Normal | 139,910 | 166,881 | 1.19 |
| 97.5% | t de Student | 138,963 | 203,633 | 1.47 |
| 97.5% | Histórico, largo en USD | 130,636 | 182,085 | 1.39 |
| 97.5% | Histórico, corto en USD | 148,483 | 220,011 | 1.48 |
| 99% | Normal | 166,064 | 190,253 | 1.15 |
| 99% | t de Student | 189,652 | 269,496 | 1.42 |
| 99% | Histórico, largo en USD | 171,146 | 231,899 | 1.35 |
| 99% | Histórico, corto en USD | 195,357 | 294,574 | 1.51 |

Bootstrap de la posición corta (1,000 remuestreos, intervalo de 95%, ancho como porcentaje de la estimación):

| Muestra | Nivel | Días en la cola | VaR | Ancho VaR | ES | Ancho ES |
|---|---|---|---|---|---|---|
| 2000 a hoy | 95% | 351 | 117,570 | 8% | 175,059 | 12% |
| 2000 a hoy | 97.5% | 176 | 148,483 | 11% | 220,011 | 17% |
| 2000 a hoy | 99% | 70 | 195,357 | 13% | 294,574 | 27% |
| Últimos 2 años | 95% | 25 | 103,487 | 22% | 141,260 | 29% |
| Últimos 2 años | 97.5% | 13 | 122,409 | 30% | 169,691 | 37% |
| Últimos 2 años | 99% | 5 | 171,198 | 58% | 209,134 | 38% |

Carteras de 500 000 USD en cada posición, en dólares (492 días, 2025 a 2026):

| Nivel | Cartera | VaR | ES | Beneficio VaR | Beneficio ES |
|---|---|---|---|---|---|
| 95% | Solo USD/MXN | 4,225 | 6,346 | | |
| 95% | Solo USD/BRL | 5,732 | 8,231 | | |
| 95% | A: largo MXN y largo BRL | 8,755 | 12,962 | 12% | 11% |
| 95% | B: largo MXN y corto BRL | 4,903 | 8,872 | 51% | 39% |
| 97.5% | Solo USD/MXN | 5,698 | 7,608 | | |
| 97.5% | Solo USD/BRL | 6,796 | 10,055 | | |
| 97.5% | A: largo MXN y largo BRL | 11,474 | 15,833 | 8% | 10% |
| 97.5% | B: largo MXN y corto BRL | 6,669 | 11,956 | 47% | 32% |

## Limitaciones

* La posición es fija (500 000 USD), sin cobertura ni límites de pérdida intradía. Si una operación se cierra el mismo día, su pérdida tiende a ser menor que el VaR a 1 día de cierre, que supone mantener la posición toda la noche.
* Se usan rendimientos de cierre a cierre. Un horizonte de 96 horas se aproxima con 4 días hábiles, y los rendimientos de 4 días se traslapan, así que hay menos información independiente de lo que parece.
* La muestra principal empieza en 2000 y excluye 1995 y 1996. Una muestra que incluya la crisis del peso daría un VaR mucho mayor.
* El Monte Carlo usa una t simétrica con días independientes: no reproduce la asimetría ni el agrupamiento de volatilidad (esa parte la captura solo el EWMA, que fija la escala de hoy).
* La prueba de excepciones es un adelanto con un solo nivel (99%) y sin prueba estadística; la prueba formal (Kupiec) y las rachas de excepciones se ven en la clase 33.
* Los cierres vienen de archivos de datos históricos subidos a mano; pueden diferir un poco de otras fuentes.
* Clase 32: la cartera usa solo 492 días (2025 a 2026) y niveles de 95% y 97.5%, así que sus cifras tienen un margen de error grande. Las pérdidas en dólares usan una aproximación (monto por 1 menos e elevado a menos el rendimiento) y se ignora el costo de financiamiento.
* Clase 32: el bootstrap trata los días como independientes y por eso subestima el ancho real de los intervalos (la volatilidad se agrupa).
* Clase 32: el día del 26 de octubre de 2026 (USD/BRL de más 8.4%, de 4.98 a 5.42) domina la cartera B y no se comprobó con otra fuente. Si fuera un error del dato, el resultado de B cambiaría mucho.
* Clase 32: la t de Student es simétrica y no reproduce la diferencia entre largo y corto.

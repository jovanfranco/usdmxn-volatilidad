# Temario: camino a quant (mercados, volatilidad y señales sistemáticas)

Meta: trabajar en un fondo sistemático grande, en todos los mercados. Una clase diaria, con un proyecto de portafolio por bloque.

**Una sola numeración, igual que el repo y los notebooks de Colab.** Cada clase tiene un número único y el notebook se llama `claseNN_tema.ipynb` (por ejemplo `clase31_var_usdmxn.ipynb`). Las clases 1 a 30 ya están hechas. Las clases 31 a 101 completan las 91 sesiones del temario (de la 9 en adelante, contando las que ya hiciste), y las 102 a 114 son las 13 opcionales. Total: **114 clases**.

Fuera del temario base y mencionadas solo como contexto: SARIMA (la estacionalidad pesa poco en rendimientos). Todo lo demás que quedó fuera del núcleo está en las opcionales.

## Hechas (1 a 30)

| Clase | Tema | Estado |
|---|---|---|
| 1 a 8 | Fundamentos iniciales (previos al temario de 91) | Hecho |
| 9 | Probabilidad y estadística I | Hecho |
| 10 | Probabilidad y estadística II, con problemas de entrevista | Hecho |
| 11 | Álgebra lineal I | Hecho |
| 12 | Álgebra lineal II: covarianza, PCA y mínimos cuadrados | Hecho |
| 13 | Cálculo y optimización | Hecho |
| 14 | Regresión lineal: MCO, supuestos y diagnóstico | Hecho |
| 15 | Regresión: ridge, lasso y validación | Hecho |
| 16 | Series de tiempo: estacionariedad, ACF/PACF, ARMA, ARIMA, AIC y BIC | Hecho |
| 17 | EWMA, ARCH, GARCH y GJR | Hecho |
| 18 | Pruebas múltiples y sobreajuste del backtest | Hecho |
| 19 | Validación walk forward | Hecho |
| 20 | Portafolios: retorno, riesgo y media varianza | Hecho |
| 21 | Portafolios: mínima varianza, shrinkage y factores | Hecho |
| 22 | Portafolios largo y corto, beta y caída máxima | Hecho |
| 23 | Momentum | Hecho |
| 24 | Fuga de información | Hecho |
| 25 | Combinación de señales | Hecho |
| 26 | Carry | Hecho |
| 27 | Riesgo del carry y validación de la señal | Hecho |
| 28 | Valor en divisas: tipo de cambio real (extra por trabajo de mesa) | Hecho |
| 29 | Valor en USD/MXN con 31 años de inflación completa (extra) | Hecho |
| 30 | Cuándo falla la regla de valor (extra) | Hecho |

Nota: las clases 28 a 30 fueron extra por trabajo de mesa. Los temas de las clases 1 a 8 y los títulos exactos los tomé del repo; corrígeme lo que no coincida.

## Pendientes del temario base (31 a 101)

### Riesgo de mercado

| Clase | Tema | Estado |
|---|---|---|
| 31 | VaR histórico, paramétrico y Monte Carlo (tu posición típica en USD/MXN) | Pendiente |
| 32 | Expected shortfall | Pendiente |
| 33 | Pruebas de estrés y backtesting de VaR | Pendiente |

### Series de tiempo pendientes y backtesting por eventos

| Clase | Tema | Estado |
|---|---|---|
| 34 | EGARCH y comparación de modelos de volatilidad en USD/MXN | Pendiente |
| 35 | VAR y causalidad de Granger | Pendiente |
| 36 | Cointegración, VECM y estrategias de pares | Pendiente |
| 37 | HMM para regímenes | Pendiente |
| 38 | Filtro de Kalman | Pendiente |
| 39 | Backtesting por eventos | Pendiente |

### Cálculo estocástico

| Clase | Tema | Estado |
|---|---|---|
| 40 | Caminata aleatoria, Wiener, Markov y martingalas | Pendiente |
| 41 | Ecuaciones diferenciales estocásticas, integral y fórmula de Ito | Pendiente |
| 42 | Cambio de medida, Radon Nikodym y Girsanov (intuitivo) | Pendiente |
| 43 | Feynman Kac | Pendiente |
| 44 | Monte Carlo y reducción de varianza | Pendiente |

### Derivados y volatilidad

| Clase | Tema | Estado |
|---|---|---|
| 45 | Bases de opciones, arbitraje, payoffs, paridad put call | Pendiente |
| 46 | Supuestos de Black Scholes y derivación por ecuación diferencial | Pendiente |
| 47 | Valuación neutral al riesgo | Pendiente |
| 48 | Árboles binomiales | Pendiente |
| 49 | Monte Carlo para opciones | Pendiente |
| 50 | Griegas de primer orden: delta, vega, theta, rho | Pendiente |
| 51 | Griegas de segundo orden: gamma, vanna, charm, vomma | Pendiente |
| 52 | Cobertura dinámica con griegas | Pendiente |
| 53 | Volatilidad implícita, sonrisa, sesgo y curtosis | Pendiente |
| 54 | Superficie de volatilidad (colas gordas de USD/MXN) | Pendiente |
| 55 | Exóticas I: barrera y lookback con Monte Carlo | Pendiente |
| 56 | Exóticas II: asiáticas y digitales | Pendiente |
| 57 | Opciones americanas con árboles | Pendiente |
| 58 | Volatilidad local y fórmula de Dupire | Pendiente |
| 59 | Heston: derivación ligera | Pendiente |
| 60 | Heston: simulación Monte Carlo | Pendiente |
| 61 | SABR y calibración | Pendiente |
| 62 | SVI y SSVI | Pendiente |
| 63 | Manejo del riesgo de volatilidad | Pendiente |

### Tasas de interés

| Clase | Tema | Estado |
|---|---|---|
| 64 | Precio de bonos, cupón cero, rendimiento al vencimiento y curvas | Pendiente |
| 65 | Tasas spot y forward, bootstrapping, curvas de descuento y par yield | Pendiente |
| 66 | Duración y convexidad | Pendiente |
| 67 | Vasicek y CIR | Pendiente |
| 68 | Hull White y calibración | Pendiente |
| 69 | FRAs, swaps, curva de swaps y ajustes de convexidad | Pendiente |
| 70 | Swaps de divisas y cross currency | Pendiente |
| 71 | Caps, floors, caplets, swaptions con Black y volatilidad implícita de tasas | Pendiente |
| 72 | Manejo del riesgo de tasas | Pendiente |

### Microestructura y market making

| Clase | Tema | Estado |
|---|---|---|
| 73 | Estructura de mercado, dark pools, órdenes, libro L1 a L3, tick, spread y liquidez (más mención de latencia y HFT) | Pendiente |
| 74 | Microprice, desbalance del libro y flujo, CVD, VPIN, cola, llegadas y cancelaciones | Pendiente |
| 75 | Impacto, deslizamiento, VWAP, TWAP, POV, implementation shortfall y Almgren Chriss | Pendiente |
| 76 | Market making: inventario, Avellaneda Stoikov, selección adversa y cobertura | Pendiente |
| 77 | Modelos del libro (Poisson, Markov, Hawkes), llenado, backtesting con libro y arbitraje estadístico | Pendiente |

### Acciones y futuros (temas por definir)

| Clase | Tema | Estado |
|---|---|---|
| 78 | Acciones I: factores y valor | Pendiente |
| 79 | Acciones II: calidad y eventos corporativos | Pendiente |
| 80 | Acciones III: long short | Pendiente |
| 81 | Acciones IV: construcción de portafolio de acciones | Pendiente |
| 82 | Futuros I: curva y roll | Pendiente |
| 83 | Futuros II: commodities | Pendiente |
| 84 | Multiactivo: portafolio entre clases de activos | Pendiente |

### Machine learning

| Clase | Tema | Estado |
|---|---|---|
| 85 | Supervisado y no supervisado, pérdidas, gradiente descendente, validación cruzada para series de tiempo | Pendiente |
| 86 | Regularización L1 y L2, polinomial y logística | Pendiente |
| 87 | Repaso: k vecinos, Naive Bayes, SVM y truco del kernel | Pendiente |
| 88 | Árboles, bosques y boosting (XGBoost, LightGBM) | Pendiente |
| 89 | Perceptrón, redes, retropropagación y activaciones | Pendiente |
| 90 | RNN, LSTM, GRU, atención e introducción a transformers | Pendiente |
| 91 | Variables financieras, sobreajuste, walk forward y modelos sensibles al riesgo | Pendiente |

### Herramientas y paper trading (por definir)

| Clase | Tema | Estado |
|---|---|---|
| 92 | SQL | Pendiente |
| 93 | Git | Pendiente |
| 94 | C++ | Pendiente |
| 95 | Paper trading con APIs | Pendiente |

### Entrevistas (por definir)

| Clase | Tema | Estado |
|---|---|---|
| 96 | Probabilidad | Pendiente |
| 97 | Mercados | Pendiente |
| 98 | Programación | Pendiente |
| 99 | Derivados | Pendiente |
| 100 | Estadística | Pendiente |
| 101 | Caso de trading | Pendiente |

## Opcionales (102 a 114)

| Clase | Tema | Estado |
|---|---|---|
| 102 | CNN, autoencoders, VAE y GAN | Opcional |
| 103 | Aprendizaje por refuerzo | Opcional |
| 104 | Crédito I: PD, LGD, EAD, Merton y KMV | Opcional |
| 105 | Crédito II: CDS, CVA, riesgo de contraparte y Basel | Opcional |
| 106 | Diferencias finitas para opciones | Opcional |
| 107 | Longstaff Schwartz y Carr Madan | Opcional |
| 108 | Volatilidad avanzada: local estocástica, Bergomi Guyon, CVI y Andreasen Huge | Opcional |
| 109 | Tasas de dos factores, HJM y LMM | Opcional |
| 110 | Jamshidian, opciones sobre bonos y productos estructurados | Opcional |
| 111 | Browniano fraccionario y teorema de Gyongy | Opcional |
| 112 | Infraestructura HFT: latencia, co-location y enrutamiento | Opcional |
| 113 | Arquitectura de un sistema de trading y nube | Opcional |
| 114 | LLMs y agentes en investigación | Opcional |

## Mapa contra el programa EPAT

| Módulo de EPAT | Clases |
|---|---|
| Fundamentos | 1 a 13 |
| Estadística y series de tiempo | 14 a 17 y 34 a 39 |
| Estrategias en acciones, FX y futuros | 18 a 30 y 78 a 84 |
| Portafolios y riesgo | 20 a 22 y 31 a 33 |
| Opciones y volatilidad | 45 a 63 |
| Microestructura | 73 a 77 |
| Machine learning | 85 a 91 |
| Proyecto final | Proyectos de portafolio |

## Siguiente

Clase 31: VaR de tu posición típica en USD/MXN.

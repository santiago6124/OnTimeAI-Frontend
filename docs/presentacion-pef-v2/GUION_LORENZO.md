# Guion de Lorenzo: diapositivas 12–15 y demo web

Documento de apoyo para el tramo de Lorenzo en la PEF. No modifica el deck: lo acompaña. Según [REPARTO.md](REPARTO.md), Lorenzo presenta:

| Tramo | Diapositivas | Tiempo |
|---|---|---|
| Modelo, cold start, cascada y resultados | 12–15 | 7,5 min |
| Demo web, pasos 1–4 | después de la 18 | 4 min |
| **Total** | | **11,5 min** |

Todas las cifras están verificadas contra la base de conocimiento (Apéndice A) y contra el texto del IPI. Al final de cada bloque se indica la sección del IPI que la respalda, por si el tribunal pregunta de dónde sale un número.

Capturas de las cuatro diapositivas: carpeta [`guion-lorenzo/`](guion-lorenzo/).

---

## 1. Mapa del tramo

| # | Diapositiva | Idea que tiene que quedar | Tiempo | Acumulado |
|---|---|---|---|---|
| 12 | El modelo | Elegimos LightGBM con evidencia propia, no por preferencia | 2:00 | 2:00 |
| 13 | Cold start | Sin el historial del avión no hay predicción, y lo resolvimos | 2:00 | 4:00 |
| 14 | Efecto cascada | Con poca holgura la demora se amplifica, y eso sí se puede anticipar | 2:00 | 6:00 |
| 15 | Resultados | Supera la meta en vivo, sobre vuelos reales | 1:30 | 7:30 |

El hilo de las cuatro es uno solo: **la demora se hereda, por eso seguimos al avión y nos medimos contra la realidad.** Si en algún momento se pierde el hilo, volver a esa frase.

**Entrada (viene de Santiago, diapositiva 11, Arquitectura).** Santiago cierra con el pipeline cada 15 minutos. Lorenzo arranca con: *«Ese pipeline necesita un modelo adentro. Les cuento cuál elegimos y por qué.»*

**Salida (pasa a Santiago, diapositiva 16, La lección central).** Lorenzo cierra con: *«El 0,86 de test parecía el final. No lo era, y Santiago les cuenta por qué.»*

---

## 2. Guion por diapositiva

El texto es una guía para decir con palabras propias, no para leer. Está calculado a un ritmo tranquilo, unas 130 palabras por minuto. Lo que está en **negrita** son las cifras que sí o sí tienen que decirse.

### 12 · El modelo (2:00)

![Diapositiva 12](guion-lorenzo/12-el-modelo.jpg)

**Qué decir**

> El anteproyecto proponía una red neuronal. No nos quedamos con esa idea: comparamos cinco modelos sobre el mismo dataset y con el mismo corte temporal.
>
> Ganó LightGBM, con un AUC de **0,86** en test. La red neuronal llegó a **0,809**, XGBoost a **0,821**, random forest a **0,791** y la regresión logística a **0,712**.
>
> Además de ganar en discriminación, LightGBM entrena en **unos 6 minutos**, frente a **45** de la red. Eso importa porque el modelo hay que reentrenarlo. Y como es un modelo de árboles, se puede explicar vuelo por vuelo con **SHAP**, de forma exacta.
>
> Lo entrenamos con **unos 27 millones de vuelos** domésticos de EE. UU., de 2021 a 2024, con meteorología METAR. El corte es **temporal, 60/20/20**: entrenamos con el pasado y probamos con el futuro, nunca al azar, para no filtrar información de la misma temporada.
>
> Usa **84 variables**, en cuatro familias: clima en origen y destino, calendario, el historial del avión y la red de aeropuertos. La más importante es la demora con la que llegó el avión en su tramo anterior. Y ahí aparece el problema de la próxima diapositiva.

**Cifras clave:** 0,86 · 0,821 · 0,809 · 0,791 · 0,712 · 6 frente a 45 min · ~27 M vuelos · 60/20/20 · 84 variables.

**Cuidado**
- El rótulo de la diapositiva dice «27 M vuelos de entrenamiento». Los ~27 M son el dataset completo; la partición de entrenamiento son 16.203.347 filas. Decir «el dataset tiene unos 27 millones de vuelos» evita la objeción.
- «7× más rápido» es frente a la red neuronal (45 / 6 = 7,5). Frente a XGBoost es 2×.

*Respaldo: IPI §7.3, Tabla 14, Anexos C y D.*

### 13 · Cold start (2:00)

![Diapositiva 13](guion-lorenzo/13-cold-start.jpg)

**Qué decir**

> Si la variable más importante es la demora del tramo anterior, ¿qué pasa cuando no sabemos de dónde viene el avión? Eso es el cold start. Lo descubrimos en mayo, al probar contra vuelos reales: un avión que venía de un aeropuerto que el modelo no conocía lo dejaba sin historial, y la predicción se caía.
>
> Lo resolvimos con tres acciones. Primero, pasamos de ATL y 16 aeropuertos a **datos nacionales**. Segundo, en cada predicción reconstruimos la cadena del avión por su matrícula: este vuelo sale de Atlanta, el avión llegó de Detroit, y antes venía de Minneapolis. Tercero, si aun así falta el tramo anterior, bajamos un escalón: aerolínea, ruta y franja horaria; después aerolínea y ruta; después aerolínea; y por último el promedio global.
>
> La meta era tener el tramo previo en el 90 % de los vuelos. Llegamos a **92,3 %**, y en la ventana oficial de validación, el **99,5 % de 13.438 salidas** de ATL tenía identificado su vuelo anterior.
>
> Para conseguir esos datos, AeroAPI costaba entre **30 y 60 dólares por mes**. Construimos un servicio propio de recolección que cuesta **unos 2 dólares por mes**. Y al extender la recolección al horario futuro, la primera predicción de cada vuelo pasó de salir **unos 46 minutos antes a unas 6 horas antes**.

**Cifras clave:** 90 % meta · 92,3 % (junio 2026) · 99,5 % de 13.438 salidas (30/10–12/11) · 30–60 USD/mes frente a ~2 USD/mes (0,06 USD/día; la diapositiva dice 1,8) · ~46 min → ~6 h (mediana 351 min).

**Cuidado**
- 92,3 % y 99,5 % son de períodos distintos (junio y la ventana oficial). Decirlo así si preguntan.
- No confundir con «salidas con predicción de 46 % a 92 %» (24/09): es otra métrica, la proporción de vuelos que tienen predicción, no la de linaje.
- La cadena DL1022 → DL877 es ilustrativa, no un caso real. Si el tribunal pregunta, decirlo.
- La nota al pie ya aclara que Flightradar24 no es una API oficial. Si preguntan, ver la pregunta 6 más abajo.

*Respaldo: IPI §7.3–7.4, §8, §12.3.*

### 14 · Efecto cascada (2:00)

![Diapositiva 14](guion-lorenzo/14-efecto-cascada.jpg)

**Qué decir**

> El título del proyecto habla de efecto cascada, y esto es lo que medimos. Tomamos **779.777 pares** de tramos consecutivos del mismo avión y miramos qué parte de la demora de llegada pasa a la salida siguiente, según cuánto tiempo tiene el avión en tierra.
>
> El resultado no es obvio. Con **20 a 45 minutos** de holgura, la demora no se absorbe: se amplifica. El tramo siguiente sale con el **136 %** de la demora con que llegó. Con 70 a 100 minutos se pasa casi entera, el **97 %**. Recién con más de tres horas se absorbe, y queda el **7 %**.
>
> Atlanta está en la zona mala: su holgura mediana es de **67 minutos**, y dos de cada tres rotaciones no absorben la demora.
>
> Lo validamos sobre **18.142 rotaciones reales** de ATL. El error medio fue de **28,1 minutos**, frente a 41,9 y 43,6 de las referencias ingenuas. Y para anticipar si el tramo siguiente va a heredar la demora, el F1 es de **79,8 %**.
>
> Comparen con el **31,4 %** del modelo que predice cada vuelo por separado. La conclusión es esta: saber si una demora va a ocurrir es difícil; una vez que ocurrió, saber hacia dónde se propaga es mucho más predecible. Y eso es lo que le sirve al operador para contener el problema. Está en producción desde el **19 de octubre**, con un simulador en el detalle de cada vuelo, que vamos a ver en la demo.

**Cifras clave:** 779.777 pares (BTS 2022–2024) · 136 % / 97 % / 7 % · 67 min · 18.142 rotaciones · MAE 28,1 frente a 41,9 y 43,6 · F1 79,8 % frente a 31,4 % · en producción desde el 19/10/2026.

**Cuidado**
- La cascada no es un modelo de machine learning: es una tabla de propagación medida en dos dimensiones (holgura y tamaño de la demora). Fuera de ajuste, sobre 390.045 pares, dio un MAE de 18,2 min sin sesgo.
- Solo modela la rotación del avión. Quedan fuera tripulación, puertas y congestión del aeropuerto.

*Respaldo: IPI §7.3, §7.4.*

### 15 · Resultados (1:30)

![Diapositiva 15](guion-lorenzo/15-resultados.jpg)

**Qué decir**

> La pregunta que importa es si esto funciona con vuelos de verdad. La meta era un AUC de **0,70**. En la ventana oficial, del **30 de octubre al 12 de noviembre**, sobre **11.354 vuelos** con resultado real, obtuvimos **0,773**, con un intervalo de confianza del 95 % de **0,757 a 0,789**. Todo el intervalo queda por encima de la meta.
>
> Medimos con la última predicción emitida antes del despegue de cada vuelo, que es la que todavía permite actuar.
>
> El Brier es de **0,074**: las probabilidades están bien calibradas. Y la PR-AUC, que es la métrica más exigente cuando hay pocas demoras, **triplica** la del azar: 0,279 frente a 0,092.
>
> ¿Por qué baja de 0,86 a 0,77? Porque entrenamos con datos nacionales, con un **22 %** de demoras, y operamos en un hub con un **9 %**. El modelo no se rompió: cambió la realidad que mide. El 0,86 de test parecía el final. No lo era, y Santiago les cuenta por qué.

**Cifras clave:** meta 0,70 · 0,773 (IC 95 %: 0,757–0,789) · 30/10–12/11/2026 · 11.354 vuelos · Brier 0,074 · PR-AUC 0,279 frente a 0,092 (3×) · demoras 22 % frente a 9 %.

**Cuidado**
- No adelantar la explicación de calibración ni de *leakage*: es lo que cuenta Santiago en la 16.
- En la diapositiva 17 aparece CP-02 con AUC 0,772 sobre 11.916 vuelos. Es otra corrida (el recorrido del 13/11), con una muestra un poco distinta. Si alguien nota la diferencia: «0,773 es la métrica oficial de la ventana; 0,772 es la ejecución del caso de prueba en el laboratorio. Coinciden».

*Respaldo: IPI §7.5, Tabla 16, Anexo E.*

---

## 3. Demo web, pasos 1–4 (4:00)

La demo cuenta una sola historia: **un vuelo de riesgo alto de hoy en ATL, de punta a punta.** Es la misma secuencia del recorrido del 13/11 (IPI, Anexo E.5).

**Entrada.** Santiago muestra la diapositiva 18 («Veamos un vuelo real de hoy en Atlanta») y le pasa la palabra a Lorenzo.

| Paso | Qué se muestra | Qué se dice | Tiempo |
|---|---|---|---|
| 1 | Ingreso con Google y **tablero de Operaciones**: vuelos del día, probabilidad promedio, reparto por riesgo, gráfico horario | «Esto es lo que ve un operador a primera hora: cuántos vuelos hay hoy, cuántos están en riesgo y a qué hora se concentran.» | 1:00 |
| 2 | **Vuelos ATL**: mapa y tabla, filtro por riesgo alto, elegir el vuelo preparado | «El semáforo concentra la atención donde más rinde. Este es el vuelo que elegimos esta mañana.» | 0:30 |
| 3 | **Detalle del vuelo**: probabilidad, evolución por ciclos y factores SHAP | «No es una alarma opaca. La probabilidad se recalcula cada 15 minutos, y cada factor dice cuánto suma o resta. Acá, por ejemplo, pesa la demora con que llegó el avión.» | 1:30 |
| 4 | **Efecto cascada** y simulador **+60 min** | «Si este avión sale una hora tarde, esto es lo que heredan sus próximos vuelos. Es la tabla de la diapositiva 14, aplicada a este avión.» | 1:00 |

**Salida.** *«Lo mismo, para el pasajero, en el teléfono. Santiago.»* → Santiago sigue con la app de iOS (paso 5) y el laboratorio (paso 6).

**Qué no decir o qué aclarar si aparece en pantalla**
- **Semáforo:** marca como alto riesgo a un porcentaje fijo de vuelos por ciclo (~22 %), no la tasa de demoras. La probabilidad es el indicador principal.
- **Mapa:** las posiciones son estimaciones geométricas, no telemetría.
- **SHAP:** explica el modelo base. Los ajustes en vivo (demora de salida, estado del día) se muestran aparte.
- **Rótulo «ATL 2021-2024»:** si aparece en la interfaz, es un nombre heredado; el v9 es nacional.
- **Carga del detalle:** tarda alrededor de 1,3 s. Seguir hablando mientras carga, no esperar en silencio.

**Preparación (el día de la PEF)**
- [ ] 10 a 15 minutos antes, abrir la web y recorrer tablero, vuelos y un detalle para despertar la API (el arranque en frío llegó a 10,3 s).
- [ ] Sesión iniciada en el navegador de la notebook que se proyecta.
- [ ] Elegir esa mañana el vuelo de la historia: riesgo alto, salida todavía pendiente. Tener anotado uno de reserva.
- [ ] Probar la proyección en el aula, con la resolución real.
- [ ] Plan B a mano: video de 2 minutos con la misma secuencia y, si no hay video, las capturas del deck.
- [ ] Ensayar los 4 minutos con cronómetro al menos dos veces.

---

## 4. Preguntas probables del tribunal sobre este tramo

Respuestas para decir en 20 a 40 segundos. Ordenadas de la más probable a la menos probable.

**1. ¿Por qué el AUC baja de 0,86 en test a 0,77 en vivo?**
Por cambio de distribución. Se entrenó con datos nacionales, con ~22 % de demoras, y opera en ATL con 9–11 %. Además, 11 variables no tienen fuente en vivo (viento en ruta de ERA5 y trayectoria ADS-B) y se completan con valores neutros. Lo mitigamos con calibración isotónica sobre vuelos reales de ATL, y 0,773 sigue sobre la meta, con todo el intervalo de confianza por encima de 0,70. *(§7.5)*

**2. En septiembre hubo mediciones de 0,61 a 0,68. ¿No contradice el cumplimiento?**
Fueron mediciones puntuales sobre ventanas cortas y con muy pocas demoras (7,7 %), donde el AUC varía mucho. Por eso el IPI las informa todas, declara el cumplimiento solo para la ventana oficial y propone reentrenar con datos de la temporada actual. *(§7.5, §12.3)*

**3. ¿Por qué LightGBM y no una red neuronal, si el anteproyecto la proponía?**
Por comparación empírica en el mismo split: 0,86 frente a 0,809 de AUC, 6 frente a 45 minutos de entrenamiento y explicación SHAP exacta. En datos tabulares los ensambles de árboles suelen ganar, y acá también. *(§7.3)*

**4. ¿Cómo evitaron el *leakage*?**
Con partición temporal 60/20/20, el mismo pipeline de variables para entrenar y para predecir, y ventanas calculadas solo con el pasado. En vivo se mide con la última predicción previa al despegue. Justamente uno de los defectos que encontramos fue una métrica que usaba predicciones posteriores al despegue; corregirla bajó el número reportado. *(§7.2.5, §7.5)*

**5. ¿Qué pasa si no encuentran el tramo anterior del avión?**
Se baja un escalón en el *fallback*: aerolínea + ruta + franja, después aerolínea + ruta, después aerolínea, después el promedio global. En la ventana oficial eso pasó en menos del 1 % de las salidas: el 99,5 % tenía su vuelo anterior identificado. *(§7.4)*

**6. ¿Es legal recolectar datos de Flightradar24?**
Sirve para la operación académica, sin ingresos. Sus términos no habilitan uso comercial, por eso la versión de la librería está fijada y el escenario productivo presupuesta AeroAPI. Está declarado como riesgo (R11). *(§7.3, §9.2)*

**7. ¿Cómo puede transferirse más del 100 % de la demora?**
Es lo que muestran los datos: con 20 a 45 minutos en tierra, el tramo siguiente sale con el 136 % de la demora de llegada. Con tan poco margen no hay forma de recuperar tiempo y la rotación se comprime. El IPI informa la medición; no atribuye la causa a un mecanismo puntual, así que conviene no inventarla. *(§7.3)*

**8. ¿Qué aporta la cascada si ya tienen un modelo por vuelo?**
Responde otra pregunta. El modelo por vuelo estima si habrá demora; la cascada, una vez que la demora existe, estima cuánto heredan los vuelos siguientes del avión. Lo hace con F1 79,8 % y MAE 28,1 min, frente a 41,9 de la referencia ingenua. Sirve para contener la disrupción. *(§7.3)*

**9. ¿La cascada es un modelo de machine learning?**
No. Es una tabla de propagación medida en dos dimensiones, holgura y tamaño de la demora, porque la relación no se ajustaba a una fórmula cerrada. Fuera de ajuste, sobre 390.045 pares, dio un MAE de 18,2 min sin sesgo; las fórmulas cerradas sub o sobreestimaban. *(§7.3)*

**10. ¿Por qué no usaron *accuracy*?**
Porque con pocas demoras, un modelo que nunca predice demora tendría una *accuracy* alta y no serviría. AUC, PR-AUC, Brier y ECE miden discriminación y calibración, que es el estándar del dominio. *(§6.5)*

**11. ¿Qué significa un Brier de 0,074? ¿Es bueno?**
Es el error cuadrático medio entre la probabilidad emitida y lo que pasó; cuanto más bajo, mejor. Baja también cuando hay pocas demoras, por eso lo acompañamos con la PR-AUC, que triplica la del azar, y con el ECE. Como referencia (cuenta propia, no está en el IPI): predecir siempre la tasa base de 9,2 % daría un Brier de ~0,084, así que el modelo mejora esa referencia. *(§7.5)*

**12. Si las demoras son el 9 %, ¿por qué el semáforo marca el 22 % de los vuelos?**
Es un umbral por cuantil: no estima la tasa de demoras, fija cuántos vuelos se priorizan en cada ciclo para que la carga del operador sea estable. La probabilidad continua es el indicador principal. *(§6.5, §7.4)*

**13. ¿Por qué el F1 en vivo es tan bajo (26,7 % en la ventana oficial)?**
Porque el F1 depende de la tasa de positivos. Con 9 % de demoras baja aunque la discriminación se mantenga. Por eso la métrica oficial es el AUC, que no depende del umbral. *(§7.5, Tabla 16)*

**14. ¿El panel SHAP explica la probabilidad final?**
Explica el modelo base. Los ajustes en vivo, como la demora de salida o el estado del día, se muestran por separado. Es una limitación declarada en la interfaz. *(§7.2.1)*

**15. ¿Qué harían distinto?**
Medir en vivo desde el primer día y fijar desde el inicio la regla de la métrica oficial. Y reentrenar con datos de la temporada actual, que es la acción pendiente más relevante. *(Respuesta sugerida a partir del cap. 13.)*

---

## 5. Observaciones sobre las diapositivas 12–15 para revisar juntos

No se tocaron las diapositivas. Estos son puntos para decidir en el ensayo:

1. **Diapositiva 12, «27 M vuelos de entrenamiento».** Los ~27 M son el dataset; el entrenamiento son 16,2 M. Opciones: cambiar a «27 M vuelos en el dataset» o decirlo así en voz alta.
2. **Diapositiva 13, «mismo avión, 3 tramos antes».** En la cadena dibujada, DL1022 está dos tramos antes del vuelo a predecir. Como la cadena es ilustrativa, conviene «2 tramos antes» o «tramos anteriores».
3. **Diapositiva 13, 92,3 % y 99,5 %.** Son de períodos distintos y la diapositiva no lo dice. Basta con decirlo en voz alta.
4. **Diapositiva 15 frente a 17.** 0,773 (oficial) y 0,772 (CP-02) pueden llamar la atención. Tener lista la respuesta de arriba.
5. **Tiempo.** La 12 y la 14 son las más cargadas. Si en el ensayo se pasan de 2 minutos, recortar primero la lista de los cinco modelos (alcanza con nombrar LightGBM, la red y la logística).

# Calculadora de GDU y riegos 🌽

Calcula los **grados día acumulados** de una parcela a partir de sus coordenadas, dice **en qué etapa va el cultivo** y sugiere un **calendario de riegos** con fechas, ventanas, lámina, volumen y horas de riego.

Es una página web de un solo archivo: no necesita servidor, cuenta ni instalación. Abre `index.html` en el navegador o úsala en línea:

**👉 https://arrivedbog593.github.io/GDU/**

Pensada para maíz blanco de riego en el norte de Sinaloa, usa el mismo modelo de programación de riego que el programa IrriModel del INIFAP, calibrado para el Valle del Fuerte.

---

## Qué hace

**Grados día**
- Coordenadas en decimal (`25.7908`, `-108.9963`) o en grados, minutos y segundos (`25°47'26.9"N`, `108 59 46.7 O`). Acepta `O` de oeste y coma decimal.
- Botones para Los Mochis, Guasave y la ubicación del teléfono.
- Preajustes de cultivo con temperatura base, tope y GDU objetivo.
- Gráfica de GDU diario y acumulado, línea de objetivo y fecha estimada en que se alcanza.

**Etapas del cultivo** (maíz)
- Etapa actual, siguiente etapa con fecha, periodo crítico de agua (floración a grano lechoso), fecha estimada de madurez fisiológica (capa negra) y **fecha estimada de cosecha**. Son dos cosas distintas: en la madurez el grano todavía trae 30 a 40 % de humedad; se cosecha cuando baja a 13–15 %.
- Aunque la siembra sea hoy, el cálculo llega hasta la cosecha: los días que todavía no tienen clima real se llenan con el promedio de los 3 años anteriores.
- **Ajuste local** con la fecha real de cosecha (o de madurez) de un ciclo pasado, para que el modelo se ajuste al híbrido y a la parcela.
- La cosecha se da como **desde cuándo se puede empezar a cosechar**; la fecha real depende también de la logística (trilladora, orden de las parcelas).

**Datos guardados**
- Al calcular, la página guarda en el teléfono la parcela, la fecha de siembra, el cultivo, los °D calibrados, el riego y los riegos anotados. La próxima vez ya están puestos; solo cambia lo que haga falta. Se borran con *Borrar los datos guardados*.
- Tira visual con todas las etapas, el día de hoy y los riegos encima.

**Riegos**
- Balance diario de agua en el suelo con lluvia y evapotranspiración reales.
- Fecha recomendada y ventana de cada riego, lámina neta y bruta, y si cae en periodo crítico.
- Volumen en m³ y horas de riego según la superficie y el gasto del canal.
- Riegos ya aplicados: se anotan con fecha y lámina, el calendario se recalcula desde ahí y cada riego se califica (en buen punto, tarde, adelantado, lámina insuficiente).
- Avisa cuál es el último riego del ciclo y si los riegos previstos no alcanzan.
- **Cuándo regar**, a elegir:
  - **Práctica del valle + grados día** (de fábrica): como se suele regar en el valle (no es una regla fija), un riego de auxilio cada 40 días con 3 riegos y cada 30 con 4, hasta los 120 días; de ahí a madurez ya no se riega. Cada fecha se ajusta a la mitad con los grados día: se toma el punto medio entre la fecha por días y la fecha en que la parcela junta los °D que una siembra del 5 de noviembre junta en esos días en un año normal (promedio de los últimos 3 años en la misma parcela). Así un invierno frío o una siembra tardía la recorren un poco, y uno caliente la adelanta un poco, sin moverla de más. En la siembra del 27 de noviembre de 2026 da 43, 83 y 121 días; en la del 3 de noviembre de 2025 (invierno muy caliente), 36, 69 y 106.
  - **Calendario del INIFAP**: el reparto de riegos por gravedad que recomienda el INIFAP para suelos franco-arcillosos del Valle del Fuerte (Cuadro 8 de Ojeda-Bustamante et al., 2006). Con 3 riegos de auxilio: 500, 747 y 996 °D; con 4: 436, 616, 819 y 1006. El Cuadro 8 les pone nombres redondeados ("R1" a 747 y "R3" a 996) que no cuadran con su propio Cuadro 3 de etapas, donde 747 cae entre la espiga (665) y el jilote (823) y 996 al inicio del grano acuoso (978); la página usa los nombres del Cuadro 3: 8 hojas, floración y grano acuoso con 3 riegos, y 6 a 7 hojas, antes de la espiga, jiloteo y grano acuoso con 4. Cada valor se lleva a la misma etapa en la línea de etapas de la página (se ubica entre qué dos etapas del Cuadro 3 cae y se pone en la misma proporción entre esas etapas de la página), para que el riego de floración caiga en floración aunque la página haya acomodado la espiga y el grano con lo que se ve en campo. 
  - **Por etapa: 10 hojas, floración, grano masoso:** cada riego de auxilio en su etapa, con la fecha que dan los grados día de la parcela. Con 3 riegos: 10 hojas (V10), floración (VT) y grano masoso (R4). Con 4: 8 hojas, 14 hojas, jiloteo (R1) y grano masoso (R4), que es donde caen los riegos de cada 30 días en una siembra de principios de noviembre. Con 1, 2, 5 o 6 riegos hay su propio reparto. Cada tarjeta dice los días de sembrado y cómo va el suelo según el balance de agua, y la nota compara con la regla de regar cada 120/n días.
  - **Según el agua del suelo:** cada riego cuando el balance dice que el suelo llegó al punto de riego (lo de abajo).

  En el ciclo 2025-26 (siembra del 3 de noviembre), con 3 riegos el calendario del INIFAP cae a los 54, 88 y 119 días y el de etapas a los 47, 92 y 135; la regla del valle es 40-80-120. En una siembra tardía, como la del 27 de noviembre de 2026, el frío los recorre: el INIFAP da 72, 106 y 135 días. Eso coincide con el Cuadro 2 del artículo, donde las siembras de fines de noviembre tardan mucho más en juntar los mismos grados día.
- **Fecha del riego de presiembra** (opcional): entre ese riego y la siembra la capa de arriba se seca (evaporación de suelo desnudo, FAO-56: hasta unos 25 mm en suelo arcilloso, la mayor parte en la primera semana). Ese faltante se descuenta del agua del suelo conforme baja la raíz, así que adelanta el día en que el suelo pide agua.
- **Riegos limitados** (en el modo según el agua del suelo): si los riegos permitidos (por ejemplo 3 de auxilio, aparte del de presiembra) no alcanzan para todo el ciclo, busca las fechas que dejan menos sed en las etapas que más pesan en el rendimiento (floración sobre todo) y dice cuántos días de sed quedan y en qué etapa.

**Varias parcelas desde Excel**
- Se sube un Excel (`.xlsx`, `.xls`, `.ods`) o CSV con una fila por cada parte sembrada, y se calculan todas de una vez. Ver [Varias parcelas](#varias-parcelas-desde-excel) abajo.

**Salidas**
- CSV con el detalle diario, los riegos y los parámetros (abre directo en Excel).
- Con varias parcelas, el resumen se descarga en Excel.
- Impresión o PDF desde el navegador.

---

## Cómo usarla

1. Captura las coordenadas de la parcela y su superficie.
2. Pon la fecha de siembra. La fecha final es hasta dónde se usa clima real (por defecto, hoy); el cálculo sigue solo con promedios hasta la cosecha. Para probar un año pasado, pon la siembra de ese año y una fecha final: lo que pase de ahí se estima como si fuera ese día.
3. Elige el cultivo. Para maíz deja activada la **calibración INIFAP del Valle del Fuerte**. Si conoces la siembra y la cosecha de un ciclo pasado en la misma parcela con el mismo híbrido, úsalas en **Ajuste local** (ver abajo).
4. En riegos, elige tipo de suelo y método, la lámina bruta máxima por riego, el gasto en L/s y cuántos riegos hay contemplados.
5. Si ya se regó, anota cada riego con su fecha y lámina.
6. Presiona **Calcular acumulado**.

En el teléfono: abre la página en Chrome y elige **Agregar a pantalla principal** para tenerla como app.

### Varias parcelas desde Excel

1. Toca **Descargar plantilla** (o usa tu propio Excel con encabezados parecidos).
2. Llena una fila por cada parte sembrada. Si una parcela se sembró en dos tandas (por ejemplo 6 ha un día y 2 ha unos días después, porque una parte seguía mojada), van dos filas con el mismo nombre de parcela.

   | Columna | Obligatoria | Qué lleva |
   |---|---|---|
   | Parcela | sí | Nombre. Si va vacía (celdas combinadas), toma el de la fila de arriba. |
   | Siembra | sí | Fecha de Excel o texto día/mes/año: `10/11/2026`, `10-nov-2026`, `10 de noviembre de 2026`. |
   | Latitud y Longitud | sí, en al menos una fila de la parcela | Decimal o grados, minutos y segundos. También sirve una sola columna «Coordenadas» con `25.9091, -109.1211`, como la copia Google Maps. Una longitud sin signo se toma como Oeste. |
   | Parte | no | Letra o nombre de la tanda; si falta y la parcela tiene varias filas, se ponen A, B, C… |
   | Hectáreas | no | Para el volumen de agua de cada riego. |
   | Riego 1, Riego 2… | no | Fechas de los riegos de auxilio ya hechos (el de presiembra no se anota). También se reconocen «1er riego de auxilio», «2do riego»… |
   | Lámina 1, Lámina 2… | no | mm brutos de cada riego; si falta, la lámina de la página. |
   | Riegos previstos | no | Si una parcela tiene un número de riegos distinto al de la página. |
   | Presiembra | no | Fecha del riego de presiembra (o sí/no); si falta, la casilla de la página. |

   Las columnas que no se reconocen (semilla, notas) se ignoran, y puede haber un título arriba de los encabezados.
3. Toca **Subir Excel o CSV…**. La página dice cuántas partes y parcelas leyó y qué filas tuvieron problema. La lista se queda guardada en el teléfono hasta que la quites.
4. Revisa la fecha final, el cultivo y los datos de riego del formulario (valen para todas) y toca **Calcular todas las parcelas**.

El resultado es una tabla con el próximo riego (en rojo si ya tocaba), la fecha desde la que se puede cosechar, la etapa, los GDU, los riegos hechos y la madurez de cada parte. Se puede ordenar por próximo riego o por cosecha. Al tocar un nombre se abre el detalle completo de esa parte, y el resumen se descarga en Excel.

**Pocas consultas de clima.** Las parcelas a menos de 5 km entre sí forman una zona y comparten el clima: Open-Meteo lo da en cuadros de varios kilómetros, así que pedirlo por separado daría prácticamente lo mismo. Las zonas que estén más lejos conservan su propio clima. Todas las zonas van en una sola petición, desde la siembra más temprana hasta la fecha final; cada parte usa los días desde su propia siembra. Los promedios de años anteriores también se piden una sola vez. Así, 15 parcelas en 3 zonas son 5 peticiones en total, no 75.

El lector de Excel ([SheetJS](https://sheetjs.com/), versión 0.18.5 desde jsDelivr, con verificación de integridad) solo se baja al usar esta parte. El archivo se lee en el mismo teléfono y no se sube a ningún servidor.

### Maíz blanco híbrido — Valle del Fuerte

Es la opción por defecto y sirve para cualquier híbrido blanco de ciclo intermedio (DK-4050, Asgrow Hipopótamo, DK-5024 y similares): entre ellos cambia el rendimiento, no el tiempo de siembra a cosecha. Se calibró con la DK-4050 y con lo que se ve en campo. Si la etiqueta de la semilla dice *precoz* o *tardío*, ajusta los °D a madurez (una o dos semanas de diferencia). Usa los valores de abajo y mueve la espiga (VT) a una semana antes del jilote: con la tabla del INIFAP salía tres semanas antes. La emergencia queda en 90 °D (unos 5 días en siembras de principios de noviembre y 7 a finales); en todos los maíces la emergencia ya no se estira con los °D a madurez, porque depende del suelo y no de lo largo del ciclo. La ficha de Dekalb para la región Pacífico da floración a los 94-96 días y cosecha a los 185-195; en campo, floración cerca de los 90 días. *Maíz — tabla INIFAP sin ajustar* conserva la tabla original del INIFAP.

### Valores de fábrica para maíz

| Campo | Valor | De dónde sale |
|---|---|---|
| Madurez fisiológica para etapas y riegos | 2080 °D INIFAP | Cuatro ciclos del Valle del Fuerte con el clima de Open-Meteo (ver abajo): la cosecha que mejor cuadra es 2350 °D, y con la proporción del INIFAP la madurez es 2350 × 1451/1641 |
| GDU a madurez fisiológica | 2015 GDU °C | Lo mismo en el método de la gráfica (0.97 de los °D INIFAP). En maíz no se captura aparte: sale solo de los °D INIFAP, para que no haya dos números de madurez distintos |
| Secado en campo | automático | Hasta juntar 13 % más °D que a madurez (1641 contra 1451 en el INIFAP): unos 15 a 20 días en abril y mayo. Se puede poner un número fijo de días |
| Suelo | franco arcilloso, 150 mm/m | Humedad aprovechable del Valle del Fuerte en el artículo del INIFAP (15 % en volumen) |
| Eficiencia del riego rodado | 60 % | La del calendario de riego por gravedad del artículo |
| Lámina bruta (gravedad) | 160 mm | 16 cm por riego de auxilio en el Cuadro 8 del artículo |

**Calibración con cuatro ciclos.** Lo normal en el valle es sembrar a principios de noviembre y cosechar a mediados o finales de mayo; en 2025-26, con un invierno 2 a 3 °C más caliente que los anteriores en todas las fuentes de Open-Meteo, la siembra del 3 de noviembre se empezó a cosechar el 1 de mayo. El número de °D a cosecha que mejor cuadra con los cuatro ciclos es 2350:

| Ciclo | Siembra | Cosecha | Con 2350 °D |
|---|---|---|---|
| 2022-23 | ~4 nov | ~22 may | 30 may (+8 días) |
| 2023-24 | ~4 nov | ~22 may | 24 may (+2) |
| 2024-25 | ~4 nov | ~22 may | 22 may (0) |
| 2025-26 | 3 nov | 1 may | 22 abr (−9) |

Antes la página usaba 2000 °D a madurez y 30 días fijos de secado, y luego 2230 °D calibrados solo con el invierno caliente de 2025-26, que en los años normales daba cosechas en junio. Los datos guardados en el teléfono con valores de fábrica de antes se cambian solos a los nuevos.

Las fichas de semilla traen los GDU en °F. Para pasarlos a °C se divide entre 1.8 (sin restar 32): 2500 °F ≈ 1390 °C. Ese número es de híbridos y veranos del Medio Oeste de EE. UU.; para maíz blanco de invierno en Sinaloa, con los datos de Open-Meteo, hacen falta unos 2100 GDU hasta la madurez fisiológica.

---

## Cómo calcula

### Grados día (pantalla principal)

```
GDU = ( mín(Tmáx, tope) + máx(Tmín, base) ) / 2 − base      (nunca negativo)
```

### Grados día del modelo INIFAP

El modelo de riego de maíz se calibró con grados día calculados sobre la temperatura media, sin recortar la mínima a la base. Por eso la calculadora lleva una segunda serie solo para alimentar ese modelo:

```
Tmedia ≤ 10 °C        → 0
10 < Tmedia < 30 °C   → Tmedia − 10
Tmedia ≥ 30 °C        → 20
```

Según el artículo, una variedad intermedia llega a madurez fisiológica a **1451 °D** (179 días, sembrada el 24 de noviembre de 2003) y se cosechó a **1641 °D** (190 días, grano con 13.7 % de humedad). Son grados día en °C (ecuación 3 del artículo: base 10 °C y tope 30 °C), igual que en la página; eran °D de una estación en el campo; con el clima de Open-Meteo, que sale más caliente, la página usa **2080 °D** a madurez, calibrados con cuatro ciclos (ajustable).

### Balance de agua en el suelo

```
Dr(hoy) = Dr(ayer) + ETc − lluvia aprovechada − riego
ETc     = Kc × ET0
TAW     = agua aprovechable del suelo (mm/m) × profundidad de raíz
RAW     = f × TAW                → al llegar Dr a RAW, toca regar
```

Lluvia aprovechada: se descuentan 2 mm y el 20 % que escurre. Un riego sugerido repone lo que le falta al suelo, hasta lo que admite la lámina máxima por la eficiencia del método.

### Calibración para maíz del Valle del Fuerte

Ojeda-Bustamante, Sifuentes y Unland (2006), Cuadros 1 y 4, con `x = GDA / αo`. En el artículo αo es el valor de siembra a **cosecha** (1641 °D), no el de madurez; hasta diciembre de 2026 la página dividía entre los °D a madurez, y la curva de Kc subía y bajaba antes de tiempo. Ahora `αo = madurez × 1641/1451`:

| Modelo | Ecuación | Parámetros |
|---|---|---|
| Coeficiente de cultivo | `Kc = Kmax · erfc(((x − xKmax)/α₁)²)`, mínimo `Kco` | Kmax 1.25 · xKmax 0.59 · α₁ 0.45 · Kco 0.20 |
| Profundidad de raíz | `Pr = Pro + (Prmax − Pro)(1 − exp(−GDA²/α₂²))` | Pro 0.07 m · Prmax 1.00 m · α₂ 527 |
| Factor de abatimiento | `f = α₃ − α₄ · Kc` | α₃ 0.80 gravedad, 0.60 aspersión · α₄ 0.10 |

Cuando el suelo pasa del punto de riego, la planta consume menos (`Ks = (TAW − Dr)/(TAW − RAW)`, FAO-56). Esa falta se pondera con la sensibilidad de cada etapa (Ky de FAO-33 para maíz: desarrollo 0.4, floración 1.5, llenado 0.5, final 0.2) para acomodar riegos limitados.

Con un ciclo de invierno completo el modelo da un consumo cercano a 450 mm, en línea con los 44 cm medidos en el artículo original.

### Ajuste local y cosecha

```
madurez (R6)     = día en que los °D INIFAP llegan a los °D a madurez
cosecha          = día en que llegan a madurez × 1641/1451   (o madurez + días, si se dan)
ajuste local     = °D a la cosecha real × 1451/1641          (o hasta cosecha − días)
```

Con la siembra y la cosecha reales de un ciclo pasado, la calculadora busca cuántos °D acumuló ese ciclo hasta la madurez y los pone como °D a madurez (y el GDU objetivo). Para los ciclos siguientes en la misma parcela se escriben esos valores y se deja vacía la fecha.

### Etapas fenológicas (°D acumulados, método INIFAP)

En el preajuste de maíz blanco híbrido, V10 (10 hojas) está en 440 °D de la escala de 1451 (631 con los 2080 de fábrica): en la tabla del INIFAP caía en el 70 % del camino al jilote, y en las tablas de desarrollo del maíz por grados día (Abendroth et al., Iowa State University, PMR 1009) cae cerca del 53 %. En la tabla del artículo (Cuadro 3), 8 hojas está en 502 °D y "12 hojas" en 576, con la clave V10. Entre emergencia y espiga se muestran las etapas de hojas: V1 (1 hoja verdadera), V2–V3, V5–V7, V10 y V14. No traen °D propios: se reparten parejo entre emergencia y V10, una hoja nueva cada tantos grados día. Los riegos usan la misma regla para 6, 8 y 14 hojas. En la tira de etapas cada tramo lleva el nombre de la etapa en que está la planta.

Las etapas del grano (R2 a R5) del preajuste de maíz híbrido van por los días después del jiloteo que dan Bayer y las guías de fenología del maíz: R2 unos 12 días, R3 unos 20, R4 de 26 a 30, R5 de 38 a 42 y madurez de 50 a 60. Se reparten en proporción a los °D entre jiloteo y madurez (28 y 40 de 55 para R4 y R5). Con 2080 °D a madurez, en un año normal (siembra 4 de noviembre) la espiga cae a los 108-117 días, el jiloteo a los 114-124 y la madurez a los 183-191; en el ciclo caliente de 2025-26, a los 85, 91 y 154. El INIFAP midió el jiloteo a los 125 días en una siembra del 24 de noviembre.

| Etapa | °D |
|---|---|
| VE · Emergencia | 109.4 |
| V4 · 4 hojas | 316.4 |
| V8 · 8 hojas | 502.0 |
| V10 · 10 a 12 hojas | 576.1 |
| VT · Flor masculina | 665.2 |
| R1 · Jiloteo | 823.5 |
| R2 · Grano acuoso | 978.6 |
| R3 · Grano lechoso | 1102.3 |
| R4 · Grano masoso | 1239.8 |
| R5 · Grano dentado | 1335.5 |
| R6 · Madurez fisiológica | 1451.1 |
| Cosecha | 1640.8 |

Si se cambian los °D a madurez para otra variedad, las etapas se escalan en proporción.

### Datos de clima

Todo viene de [Open-Meteo](https://open-meteo.com/), sin API key: temperatura máxima y mínima, lluvia y evapotranspiración de referencia (FAO-56). Se combinan tres fuentes:

- **Archivo histórico** para el periodo pasado.
- **Pronóstico** para los últimos 92 días (el histórico va con unos 5 días de retraso) y los próximos 16.
- Con varias parcelas, todas las coordenadas van en la misma petición (Open-Meteo acepta varias separadas por coma).
- **Promedio de los 3 años anteriores** (temperatura máxima, mínima y evapotranspiración, día por día del calendario) para todo lo que va más allá del pronóstico, hasta la cosecha. En esos días se supone que no llueve, a propósito, para no retrasar un riego.

Antes, lo que pasaba del último dato se proyectaba con el ritmo de las dos últimas semanas. En una siembra de noviembre ese ritmo es el de días todavía calientes y adelantaba la madurez a febrero o marzo; con los promedios el invierno sí cuenta.

La altitud de la parcela no hace falta: Open-Meteo ya corrige la temperatura con la altura del terreno de su modelo (13 m en el Valle del Fuerte).

---

## Limitaciones

Es una herramienta de planeación, no un sensor. El modelo no sabe si el suelo de una parcela está compactado, si el riego anterior mojó parejo o si hay capa dura; la experiencia de quien trabaja la parcela manda sobre el número.

- La calibración local existe solo para **maíz**. Los demás preajustes usan coeficientes genéricos de FAO-56, y los valores de frijol son de referencia, no de una calibración local.
- Para **goteo** en maíz no hay factor de abatimiento publicado; se usa 0.50 como extrapolación.
- Las fechas posteriores al pronóstico son estimaciones y se recorren solas conforme llegan datos reales.
- Los 2080 °D de fábrica salen de cuatro ciclos, tres de ellos con fechas aproximadas ("principios de noviembre a mediados o finales de mayo"). Un mismo número de grados día no cuadra perfecto con años calientes y fríos: el margen es de unos 9 días. Con fechas reales de más ciclos se puede afinar.
- Los 1451 °D del artículo son de una variedad intermedia; un híbrido más tardío necesita más. El secado en campo depende de la humedad a la que se coseche y del calor; el automático usa la proporción del INIFAP (11 días a fines de mayo en su parcela). Las dos cosas se corrigen de una vez con el ajuste local por fecha de cosecha.
- Las temperaturas de Open-Meteo son de un modelo con celdas de varios kilómetros, no de una estación; cerca de la costa pueden salir algo más templadas que en la parcela. El ajuste local también absorbe ese sesgo.

---

## Estructura del repositorio

```
index.html        La calculadora completa (HTML, CSS y JavaScript en un solo archivo)
README.md
consola-java/     Versión original de consola en Java (ver abajo)
```

### Versión de consola (Java)

La primera versión del proyecto: pide coordenadas y fechas por consola, consulta Open-Meteo, calcula los GDU y exporta a Excel. Solo calcula grados día; todo lo demás está en `index.html`.

Ábrela en IntelliJ IDEA desde la carpeta `consola-java` y ejecuta `Main`. Las pruebas de la fórmula de GDU corren con:

```bash
cd consola-java
gradle test
```

Requiere Java 17 o superior (por JUnit 6) y Gradle.

---

## Publicar en GitHub Pages

1. En el repositorio: **Settings → Pages**.
2. En *Source*, **Deploy from a branch**, rama `master`, carpeta `/ (root)`.
3. En uno o dos minutos queda en `https://arrivedbog593.github.io/GDU/`. Cada push actualiza la página.

---

## Referencias

- Ojeda-Bustamante, W., Sifuentes-Ibarra, E. y Unland, H. (2006). Programación integral del riego en maíz en el norte de Sinaloa, México. *Agrociencia*, 40(1), 13-25.
- Sifuentes Ibarra, E. *IrriModel: programación integral y gestión del riego a través de internet*. Manual de usuario. INIFAP, Campo Experimental Valle del Fuerte.
- Bayer Crop Science (2026). *How to determine corn growth stages*. cropscience.bayer.us.
- Abendroth, L. J., Elmore, R. W., Boyer, M. J. y Marlay, S. K. (2011). *Corn growth and development*. PMR 1009, Iowa State University Extension.
- Allen, R. G., Pereira, L. S., Raes, D. y Smith, M. (1998). *Crop evapotranspiration*. FAO Irrigation and Drainage Paper 56.
- Datos meteorológicos: [Open-Meteo.com](https://open-meteo.com/), licencia CC BY 4.0.

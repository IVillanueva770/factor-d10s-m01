# Jornadas de mentorías: los 3 minutos del M01-G01

Vie 04/12, bloque de las 21:00, cuarto y último grupo (~21:30). Meet: meet.google.com/tcd-iina-xhj. Presenta Ignacio (Jorge lo pidió; Pablo no puede a las 21). Nos pregunta el M07-G02 (Mayorga, Gutierrez Rojas, Bordón; mentor Octavio Santi Silva). Sin soporte visual obligatorio: de qué trata, resultados y aprendizajes (Luis Biedma, Slack 01/12).

## Cómo se arma (lo que pidió Noelia)

- **Hablarle a un funcionario, no a un técnico** (devolución del TP2, 09/09): "pasar de 'miren todo lo que pudimos analizar' a 'esto es lo que encontramos y esto es lo que vale la pena hacer'".
- **Conclusiones primero.** El orden: problema, qué observamos, qué encontramos, qué significa, qué podríamos hacer. Recién después, cómo lo hicimos.
- **Cada hallazgo con su fórmula:** dato, qué significa, qué hacer (feedback del video, noviembre).
- **Sin jerga en el cuerpo.** Traducir, no borrar: "pipeline con contratos" pasa a "procesamos los datos en pasos separados, con controles en cada uno". Lo técnico va al anexo, que acá son los 7 minutos de preguntas.
- **Limitaciones dichas, no escondidas:** "genera confianza en el análisis".
- **Hipótesis, nunca "sospecha"** (feedback del video).

O sea: los 3 minutos son el resumen ejecutivo. El proceso completo entra en un bloque corto y traducido; el detalle sale en las preguntas.

## Versión final, 3 minutos (04/12 ~20:30)

- **Jorge**
  - **La pregunta y lo que encontramos**
    - Queríamos saber dónde se concentra el abandono en la secundaria y si se puede ver venir
    - Encontramos que importa tanto lo que viven los chicos como la provincia donde está la escuela
    - Y que las diferencias entre provincias son tan grandes que abren una pregunta: ¿es todo abandono real o también es cómo se registra?
  - **Las fuentes**
    - Aprender 2024: lo que cuentan 540.000 chicos de 5to y 6to año (cómo les fue, cómo es su casa, si repitieron); no ve al que ya abandonó, porque no fue a rendir
    - Relevamiento Anual: lo que informa cada escuela (cuántos se inscribieron, cuántos pasaron, cuántos se fueron sin pasarse a otra, que es el abandono); no dice nada de los chicos
    - Encuesta de Hogares del INDEC: ingresos y pobreza, pero un solo número por provincia; la usamos al principio y quedó afuera del modelo
    - Las cruzamos por provincia, departamento, tipo de escuela y ciudad o campo, y pegaron el 100% de los grupos
    - "Abandono alto" es el cuarto de grupos con más chicos que se fueron sin pasarse a otra escuela
  - **Lo primero que vimos**
    - Donde hay más ingreso les va mejor en matemática, y pesa más si la escuela es estatal o privada que si está en la ciudad o en el campo
- **Ignacio**
  - **El modelo**
    - Armamos un modelo que aprende de ejemplos, lo que se llama aprendizaje supervisado
    - La prueba: le damos dos grupos de escuelas, uno con mucho abandono y otro con poco, y tiene que adivinar cuál es cuál
    - Con lo que cuentan los chicos acierta 3 de cada 4 veces; con la provincia sola, lo mismo; juntando las dos, 4 de cada 5
    - O sea, la provincia trae algo que los chicos no cuentan
  - **Qué encontramos**
    - Misiones registra 15 veces más abandono que San Luis; nuestra hipótesis es que buena parte viene de cómo carga el dato cada provincia
    - Lo que acompaña al abandono: hogares pobres, madres que no terminaron la primaria, haber repetido, escuela estatal
    - Van juntos, pero no prueba que uno cause lo otro: la escuela estatal no causa el abandono, recibe a los chicos más pobres; y coincide con lo que ya dice la investigación en Argentina
    - Dónde no llega: más o menos la mitad de los grupos con abandono alto se le escapa
    - Son estatales de ciudad, que son muchas y muy parecidas entre sí, y rurales, que son grupos chicos donde un solo chico que se va mueve la tasa, y probablemente con datos más flojos
    - Ahí el modelo no alcanza y hay que mirar de más cerca
  - **Qué proponemos**
    - Ir hacia una alerta temprana: con los datos de un año, anticipar qué escuelas van a estar en riesgo al siguiente
    - Presupuesto para las estatales, acompañamiento socioeducativo y unificar cómo registra cada provincia
  - **Para cerrar**
    - Trabajamos con grupos de escuelas porque Aprender no se publica escuela por escuela
    - El 19 de noviembre la Corte Suprema, por el pedido de un padre de Salta, ordenó entregar los resultados de Aprender de cada escuela salteña de 2016 y 2017, cuidando los datos de chicos y docentes
    - Dijo que para negar información el Estado tiene que mostrar un daño concreto, no un riesgo genérico
    - Importa porque con datos por escuela la alerta podría llegar a cada escuela, no a un grupo
    - Con datos que ya existen se puede llegar antes, antes del tiempo suplementario

Si se pasan de 3:15: Jorge corta la línea de la Encuesta de Hogares y la del cruce; Ignacio corta "van juntos, pero no prueba..." (queda para las preguntas).

Fuente del cierre: La Nación, 21/11/2026, "De la inquietud familiar a la Justicia: el padre que logró que por primera vez se publiquen..." (Rafael Argañaraz Olivero; Corte Suprema, causa FSA 517/2019/CS1, fallo del 19/11/2026, mayoría con disidencia de Rosenkrantz; confirma lo ordenado por la Cámara Federal de Salta).

## Esqueleto anterior (~3 min, una sola voz)

**1. El hallazgo, de entrada (25 s)**
- Cruzamos datos de 540.000 estudiantes de secundaria con el registro de quién abandonó en sus escuelas.
- Encontramos que para saber dónde hay más abandono importa tanto lo que viven los chicos como la provincia donde está la escuela.
- Y la diferencia entre provincias es tan grande que abre una pregunta: ¿es todo abandono real, o también es cómo se registra?

**2. El problema y qué miramos (30 s)**
- Abandono: chicos que dejan la escuela sin pasarse a otra, en los dos últimos años.
- Dos fuentes que se complementan: Aprender, lo que cuentan los chicos (su casa, si repitieron, su escuela); y el Relevamiento Anual, lo que registra la escuela (quién se fue).
- Ninguna alcanza sola: Aprender no ve al que ya se fue, porque no fue a rendir.

**3. Qué encontramos: dato y qué significa (50 s)**
- Armamos un modelo que aprende de ejemplos. Con lo que cuentan los chicos acierta 3 de cada 4; con la provincia sola, lo mismo; juntando las dos, 4 de cada 5. Significa que la provincia trae algo que los chicos no cuentan.
- Misiones registra 15 veces más abandono que San Luis. Nuestra hipótesis: buena parte viene de cómo carga el dato cada provincia. El Ministerio dice que es comparable; por eso es hipótesis, no conclusión.
- Lo que acompaña al abandono: hogares pobres, madres sin primaria completa, haber repetido, escuela estatal. Ya está documentado; acompaña, no causa, y sirve para saber dónde mirar.
- Donde el modelo no llega: estatales de ciudad y rurales.

**4. Qué proponemos (30 s)**
- Ir hacia una alerta temprana: con los datos de un año, anticipar qué escuelas van a estar en riesgo al siguiente.
- Presupuesto y calidad en las estatales.
- Acompañamiento socioeducativo, más allá de lo académico.
- Unificar cómo registra cada provincia, antes de compararlas.

**5. Cómo lo hicimos, en una pasada (30 s)**
- Procesamos los datos en pasos separados, con controles en cada uno, y cualquiera puede repetirlo y llegar a los mismos números.
- No borramos los casos raros: caen en las escuelas chicas y rurales, que son las de más riesgo. Los marcamos.
- Comparamos el modelo contra reglas simples y contra uno más complejo, que no ganó.
- Y descartamos lo que no servía: un indicador de abandono armado con la encuesta de hogares no medía nada, y lo cambiamos por el registro real.

**6. Qué nos llevamos (15 s)**
- Entender qué mide cada dato antes de modelar.
- Un modelo también sirve para auditar el dato, no solo para predecir.
- Con datos que ya existen se puede llegar antes. Antes del tiempo suplementario.

Si te pasás de 3:15: el bloque 5 baja a dos bullets (pasos con controles; descartamos lo que no medía). Lo demás sale en las preguntas.

## Datos duros (por si te trabás)

| Qué | Dato |
|---|---|
| Base | 1.174 grupos de escuelas; 540.040 estudiantes; 24 jurisdicciones. "Abandono alto" = el cuarto de grupos con más abandono (1,74% o más; 294 grupos) |
| Aciertos (AUC) | Solo Aprender 0,75; solo provincia 0,75; juntas 0,80. Boosting 0,73 (no ganó). Provincias nunca vistas: 0,68 contra 0,65 de la regla simple |
| Provincias | Salidas sin pase sobre inscriptos, dos últimos años: San Luis 0,26%, Misiones 3,89%; media nacional 0,99% |
| Buenos Aires | 22 grupos con abandono alto; el modelo detecta 1 y marca otros 17 que el registro da como bajos |
| Donde no llega | De 294 grupos con abandono alto no marca 156: 72 estatales de ciudad, 76 rurales |
| Rendimiento | Estatal urbana 62% debajo del básico en matemática vs privada urbana 38% |
| Lo que no sirvió | Proxy de abandono con la EPH: +0,16 contra el desempeño. EPH en el modelo: 0,751 contra 0,752. Edificio: 0,76 contra 0,75. Modelo por provincia: unos 12 casos por provincia, no alcanza |

## Preguntas que nos pueden hacer

- **¿Por qué grupos y no estudiantes?** Aprender se publica agregado; no hay base individual.
- **¿Por qué ese modelo y no algo más potente?** Probamos gradient boosting y no ganó: 0,73 contra 0,75 de la logística, y 0,78 contra 0,80 con provincia y perfil (`data/processed/resultados_experimentos.csv`). La logística rinde igual o mejor y se explica.
- **¿Cómo probarían la hipótesis del registro?** Comparar escuelas dentro de cada provincia y revisar cómo registra cada una antes de comparar entre provincias.
- **¿Y la EPH?** Quedó afuera del modelo: es de 2025, repite el mismo valor en toda la provincia y el indicador de abandono armado con ella no funcionó.
- **¿Qué fue lo más difícil?** Entender qué mide cada fuente: el archivo "2024" del Relevamiento trae el ciclo 2023, y Aprender no ve al que ya abandonó (por eso las inasistencias daban al revés).

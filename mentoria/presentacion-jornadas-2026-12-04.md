# Jornadas de mentorías: los 3 minutos del M01-G01

Vie 04/12, bloque de las 21:00, cuarto y último grupo (~21:30). Meet: meet.google.com/tcd-iina-xhj. Nos pregunta el M07-G02 (Mayorga, Gutierrez Rojas, Bordón). Sin soporte visual obligatorio: de qué trata, resultados y aprendizajes (Luis Biedma, Slack 01/12). Fuente de los datos: `video-final-regrabacion-2026-11-18.md` y el TP3 de este repo.

## Esqueleto (~3 min)

**1. La pregunta (20 s)**
- Somos El Factor D10S, mentora Noelia Ferrero.
- Pregunta: dónde se concentra el abandono en la secundaria argentina, y si se puede ver venir.
- Todo con datos públicos.

**2. Los datos (30 s)**
- Dos fuentes que no dicen lo mismo.
- Aprender 2024: la responde el estudiante (hogar, repitencia, escuela).
- Relevamiento Anual: la completa la escuela, y de ahí sale el abandono (salidas sin pase).
- Aprender no ve el abandono: solo ve al que fue a rendir. Por eso hubo que cruzarlas.
- Quedaron 1.174 grupos de escuelas (provincia, departamento, estatal o privada, urbana o rural).

**3. El modelo y la sorpresa (45 s)**
- Regresión logística, aprendizaje supervisado: aprende de grupos de los que ya sabíamos si tenían abandono alto.
- Le dimos dos pistas por separado.
- Lo que cuentan los chicos: acierta 3 de cada 4.
- Solo la provincia: también 3 de cada 4.
- Juntas, 4 de cada 5. O sea, la provincia trae algo que los chicos no cuentan.

**4. Qué encontramos (45 s)**
- Misiones registra unas 15 veces más abandono que San Luis.
- Nuestra hipótesis: buena parte de esa diferencia viene de cómo carga el dato cada provincia (ej. Buenos Aires: el modelo marca escuelas que deberían tener más abandono del que figura).
- Es hipótesis, no conclusión: el Ministerio dice que el dato es comparable.
- Lo que acompaña al abandono: hogares más pobres, madres sin primaria completa, haber repetido, escuela estatal. Ya está documentado; acompaña, no causa.
- Donde el modelo no llega: estatales de ciudad y rurales.

**5. Para qué sirve y qué nos llevamos (40 s)**
- Hacia una alerta temprana: con los datos de un año, anticipar qué escuelas van a estar en riesgo al siguiente.
- Tres acciones: presupuesto para las estatales, acompañamiento socioeducativo más allá de lo académico, y unificar cómo registra cada provincia.
- Aprendizaje 1: entender qué mide cada fuente antes de modelar (Aprender no ve al que se fue).
- Aprendizaje 2: un modelo también sirve para auditar el dato, no solo para predecir.
- Cierre: con datos que ya existen se puede llegar antes. Antes del tiempo suplementario.

## Datos duros (por si te trabás)

| Qué | Dato |
|---|---|
| Base | 1.174 grupos de escuelas; 540.040 estudiantes; 24 jurisdicciones. "Abandono alto" = el cuarto de grupos con más abandono |
| Aciertos | Solo Aprender 0,75; solo provincia 0,75; juntas 0,80 (AUC: de dos grupos, elige bien el de abandono alto) |
| Provincias | Salidas sin pase sobre inscriptos, dos últimos años: San Luis 0,26%, Misiones 3,89%; media nacional 0,99% |
| Buenos Aires | 22 grupos con abandono alto; el modelo detecta 1 y marca otros 17 que el registro da como bajos |
| Donde no llega | De 294 grupos con abandono alto no marca 156: 72 estatales de ciudad, 76 rurales |
| Rendimiento | Estatal urbana 62% debajo del básico en matemática vs privada urbana 38% |

## Preguntas que nos pueden hacer

- **¿Por qué grupos y no estudiantes?** Aprender se publica agregado; no hay base individual. Condiciona todo y lo decimos de entrada.
- **¿Por qué regresión logística y no algo más potente?** Probamos también gradient boosting y no ganó: 0,73 contra 0,75 de la logística en el modelo principal, y 0,78 contra 0,80 con provincia y perfil juntos (`data/processed/resultados_experimentos.csv`). Con 1.174 grupos, la logística rinde igual o mejor y además se explica: se ve qué aporta cada pista.
- **¿Cómo probarían la hipótesis de la carga del dato?** Comparar escuelas dentro de cada provincia y revisar los protocolos de registro de cada una antes de comparar entre provincias.
- **¿Y la EPH?** La usamos en las primeras entregas, pero quedó afuera del modelo: es de 2025, se repite igual en toda la provincia y el proxy de abandono no funcionó.

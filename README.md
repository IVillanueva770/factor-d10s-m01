# El Factor D10S

**¿Se puede ver venir el abandono escolar en la secundaria argentina con los datos públicos que ya existen?**

Cruzamos lo que contaron **540.040 estudiantes** en las Pruebas Aprender 2024 con lo que registraron sus escuelas en el Relevamiento Anual del Ministerio de Educación, y entrenamos un modelo para reconocer dónde se concentra el abandono.

[![Abrir el TP3 en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IVillanueva770/factor-d10s-m01/blob/master/entregas/03-machine-learning/TP3_Machine_Learning_El_Factor_D10S.ipynb)

Proyecto aplicado de la [Diplomatura en Ciencia de Datos de FAMAF (UNC)](https://diplodatos.famaf.unc.edu.ar/), edición 2026 · Mentoría M01, mentora Noelia Ferrero · **Aprobado en diciembre de 2026.**

---

## En 30 segundos

- **El problema.** Ninguna base pública dice, a la vez, quién abandona y cómo vive. Aprender describe a los chicos pero no ve al que ya se fue (no fue a rendir). El Relevamiento Anual cuenta quién se fue pero no dice nada de los chicos. Juntarlas es lo que permite hacer la pregunta.
- **Lo que encontramos.** Lo que viven los chicos y la provincia donde está la escuela aportan cada uno algo que el otro no tiene: por separado, el modelo ordena bien el riesgo 3 de cada 4 veces; juntos, 4 de cada 5.
- **Lo que no esperábamos.** Misiones registra 15 veces más abandono que San Luis. Nuestra hipótesis es que buena parte de esa distancia viene de cómo carga el dato cada provincia, no solo de cuántos chicos se van.
- **Para qué sirve.** Es el primer paso de una alerta temprana: con los datos de un año, señalar qué escuelas mirar al siguiente.
- **Por qué ahora.** Trabajamos con grupos de escuelas porque Aprender no se publica escuela por escuela. En noviembre de 2026 la Corte Suprema abrió la puerta a que eso cambie. Está explicado [más abajo](#por-qué-importa-ahora-el-fallo-de-la-corte-sobre-aprender-por-escuela).

---

## Qué encontramos

### 1. El perfil de los chicos y la provincia dicen cosas distintas

![Comparación del modelo contra reglas simples](figuras/tp3_a_modelo_vs_reglas.png)

La métrica es el **AUC**: si le damos al modelo dos grupos de escuelas, uno con abandono alto y otro sin, ¿cuántas veces le pone más riesgo al que corresponde? 0,50 es tirar una moneda; 1 es acertar siempre.

| Qué sabe el modelo | AUC |
|---|---|
| Nada (sorteo) | 0,50 |
| Regla simple: estatal o privada, ciudad o campo | 0,66 |
| Regla simple: la provincia | 0,75 |
| Modelo con lo que cuentan los chicos | 0,75 |
| **Modelo con los chicos y la provincia juntos** | **0,80** |
| Probado en provincias que nunca vio | 0,68 (contra 0,65 de la regla simple) |

Si los chicos y la provincia dijeran lo mismo, juntarlos no sumaría nada. Suma, así que la provincia trae información propia.

### 2. Las diferencias entre provincias son demasiado grandes

![Tasa de abandono por provincia](figuras/tp3_b_tasa_por_provincia.png)

De 0,26% en San Luis a 3,89% en Misiones. En Buenos Aires el modelo marca 17 grupos que, por lo que cuentan sus estudiantes, deberían tener abandono alto, y el registro dice que no. **Hipótesis, no conclusión**: el Ministerio sostiene que el dato es comparable entre provincias, y con estos datos no se puede separar el abandono real de la forma de registrarlo.

### 3. Lo que acompaña al abandono

Hogares con menos recursos, madres que no terminaron la primaria, haber repetido y escuela estatal. **Van juntos, no prueba que uno cause lo otro**: la escuela estatal no causa el abandono, recibe a los chicos de hogares más pobres. Coincide con la investigación argentina; cada asociación está respaldada con su cita en [`FUENTES-TP3.md`](entregas/03-machine-learning/FUENTES-TP3.md), separando lo documentado de lo que es hallazgo nuestro.

### 4. Dónde el modelo no llega

De los 294 grupos con abandono alto, el modelo principal deja sin marcar 156. Agrupados por perfil, casi todos caen en dos:

- **72 en el perfil de estatales de ciudad**: son muchas y muy parecidas entre sí; con lo que cuentan los chicos no alcanza para separarlas.
- **76 en los dos perfiles rurales**: grupos chicos, donde un solo chico que se va mueve la tasa, y donde los datos son más flojos (en el TP2 medimos que el clima escolar está peor relevado justo en las rurales chicas).

El modelo sirve para saber dónde mirar, no para reemplazar la mirada de cerca.

### Qué proponemos

1. Ir hacia una **alerta temprana**: con los datos de un año, anticipar qué escuelas van a estar en riesgo al siguiente.
2. **Presupuesto y acompañamiento socioeducativo** donde se concentra el riesgo: las estatales.
3. **Unificar cómo registra cada provincia** las salidas sin pase, antes de compararlas.

---

## Por qué importa ahora: el fallo de la Corte sobre Aprender por escuela

Todo este trabajo se hizo con **grupos de escuelas** (provincia, departamento, estatal o privada, ciudad o campo) porque Aprender se publica solo agregado: el Ministerio usa la agregación como forma de proteger la identidad de escuelas y estudiantes.

El **19 de noviembre de 2026**, la Corte Suprema de Justicia de la Nación resolvió el pedido que **Rafael Argañaraz Olivero**, un padre salteño, había iniciado en 2017 cuando buscaba escuela para su hija: ordenó al Estado nacional entregar los resultados de **Aprender y Enseñar 2016 y 2017 de cada establecimiento de Salta**, preservando los datos individuales de estudiantes y docentes (causa FSA 517/2019/CS1, por mayoría, con disidencia de Carlos Rosenkrantz).

El argumento central: para negar información pública **el Estado tiene que mostrar un daño concreto**; invocar de forma genérica el riesgo de rankings o de estigmatización no alcanza. Las restricciones tienen que ser excepcionales y proporcionales, y las evaluaciones son también una herramienta de control de las políticas públicas.

**La conexión con este proyecto:**

- El fallo cubre Salta y los años 2016 y 2017, no el resto del país ni Aprender 2024. Es un precedente, no un dato que ya esté disponible.
- Pero apunta justo al límite que tuvimos: con resultados por escuela, una alerta temprana como la que proponemos podría llegar **a cada escuela** y no a un grupo de escuelas.
- Y Salta no es un caso cualquiera en nuestros datos: es **la segunda provincia con más abandono registrado** (2,96%, tres veces la media nacional).

Notas:

- La Nación, 21/11/2026, Gabriela Origlia: [*De la inquietud familiar a la Justicia: el padre que logró que por primera vez se publiquen los resultados por escuela de Aprender*](https://www.lanacion.com.ar/sociedad/de-la-inquietud-familiar-a-la-justicia-el-padre-que-logro-que-por-primera-vez-se-publiquen-los-nid21112026/).
- El Tribuno, 23/11/2026, Antonio Oieni: [*Salta abre un precedente en el derecho a conocer el desempeño de todas las escuelas*](https://www.eltribuno.com/salta/2026-11-23-0-58-0-salta-abre-un-precedente-en-el-derecho-a-conocer-el-desempeno-de-todas-las-escuelas).

---

## Cómo se hizo

### Las fuentes: qué dice cada una y qué no

| Fuente | La completa | Qué nos dice | Qué no nos dice |
|---|---|---|---|
| **Pruebas Aprender 2024** (5to y 6to año) | El estudiante, el día de la prueba | Cómo le fue en lengua y matemática, cómo es su casa (nivel socioeconómico, estudios de madre y padre), si repitió, si falta, el clima de su escuela | Quién abandonó: solo ve al que fue a rendir. Y se publica agregada, no por estudiante ni por escuela |
| **Relevamiento Anual** | Cada escuela | Inscriptos, promovidos, repitentes, pases y **salidas sin pase** (el abandono); el edificio (luz, internet, biblioteca) | Nada de los chicos: ni cómo les va ni cómo viven |
| **EPH del INDEC** (3T 2025) | Hogares de las ciudades grandes | Ingresos, pobreza, hacinamiento, educación de los adultos | Nada de las escuelas; deja afuera lo rural; un solo valor por provincia |

### El cruce

Cada fila del dataset es un grupo **provincia + departamento + sector de gestión + ámbito**, no un estudiante: es la unidad mínima que publica Aprender. Las dos fuentes del Ministerio se pegaron por esa llave y **cruzaron 1.174 de 1.174 grupos** (el 100% de los 540.040 estudiantes). Todo cruce del pipeline imprime cuántas filas encontraron par: uno al 40% y uno al 98% se ven iguales en pantalla si no se cuenta.

La EPH se usó en las dos primeras entregas como contexto provincial (de ahí sale que a más ingreso familiar, menos estudiantes debajo del nivel básico en matemática: r = -0,82 sobre 24 jurisdicciones). **Quedó fuera del modelo**: era de otro año, daba un solo número por provincia y, probándola, no mejoraba nada.

### El indicador de abandono

- **Tasa**: estudiantes que dejaron la escuela sin pasarse a otra, sobre los inscriptos, en los **dos últimos años de la secundaria**. Media nacional: 0,99%.
- **Por qué los dos últimos años**: la mitad de las provincias tiene secundaria de 5 años y la otra mitad de 6, y el archivo numera los años del 1 al 12 sin decir dónde empieza la secundaria. Los dos últimos son los mismos en todas.
- **"Abandono alto"**: el cuarto de grupos con la tasa más alta (1,74% o más; 294 de 1.174). Ese sí o no es lo que el modelo aprende a reconocer.

### El modelo

Aprendizaje supervisado: una **regresión logística** que aprende de grupos de los que ya sabemos si tuvieron abandono alto, y se evalúa con validación cruzada estratificada sobre grupos que no vio al entrenar. La prueba más dura deja afuera **provincias enteras**. Toda variante se compara contra reglas simples con la misma partición y las mismas métricas: un modelo que no le gana a "mirá la provincia" no sirve.

Como segunda etapa, un análisis no supervisado (k-medias) sobre los grupos que el modelo da como de riesgo bajo, para ver qué perfiles conviven ahí.

---

## Lo que probamos y no funcionó

Esta parte vale tanto como los resultados.

| Lo que probamos | Qué pasó |
|---|---|
| Medir el abandono con la EPH (la idea original) | El indicador casi no se relacionaba con el desempeño (+0,16), que es lo que más anticipa el abandono. No medía nada; lo reemplazamos por el registro de las escuelas |
| Un modelo más complejo (gradient boosting) | No le ganó a la logística: 0,73 contra 0,75, y 0,78 contra 0,80 con la provincia. Nos quedamos con el que se explica |
| Sumar la EPH al modelo | Con la logística, lo mismo: 0,751 contra 0,752 |
| Sumar los datos del edificio | Casi nada: 0,76 contra 0,75 |
| Un modelo por provincia | Unos 49 grupos y 12 casos de abandono alto por provincia: no alcanza para entrenar ni evaluar. Se reemplazó por un modelo único con la provincia como dato |
| Definir "abandono alto" dentro de cada provincia | Peor (0,66): le saca al modelo justamente la información de la provincia |
| Cambiar el corte del cuarto por el tercio o el quinto | La conclusión se mantiene |
| Usar las inasistencias como señal de riesgo | Daban al revés: más faltas, menos abandono. Es sesgo de selección: el que más falta ya no está en la prueba |

---

## Limitaciones, dichas de frente

- **Mismo año, no futuro.** Los datos de los chicos y el abandono son del mismo período, así que esto describe perfiles asociados al abandono; todavía no predice el año siguiente. Por eso decimos "ir hacia" una alerta temprana.
- **El archivo "2024" del Relevamiento trae el ciclo 2023**: la escuela informa la trayectoria del año anterior. Lo dedujimos de la matrícula y después lo confirmamos en el cuadernillo oficial.
- **El indicador cambia de un año a otro**: solo el 53% de los grupos con abandono alto repite al año siguiente.
- **Encuentra alrededor de la mitad** de los grupos con abandono alto. No es una lista de escuelas a intervenir: es un orden de prioridades para mirar.

---

## Cómo está construido

El repositorio está pensado para que cualquiera llegue a los mismos números y para que un error no pase en silencio.

- **Un solo pipeline para las tres entregas** (`pipeline/`, de la descarga de las fuentes al PDF, en seis carpetas). Cada etapa declara qué lee y qué escribe, y ninguna sobrescribe su entrada.
- **Reproducible y verificado**: `python pipeline/correr.py --verificar` corre todo dos veces y compara el SHA-256 de cada salida. Las fuentes se bajan fijadas a un commit y con su hash.
- **Unos 80 tests de invariantes** (`tests/test_invariantes.py`): cada afirmación que el análisis hace sobre los datos es un test. Si alguien rompe algo que antes valía, falla ahí.
- **Los números del texto no se tipean**: notebooks, figuras y PDF se generan desde el código, leyendo las salidas.
- **Curación sin borrar**: los problemas de calidad se marcan con columnas nuevas en lugar de imputar o eliminar filas, porque caen sobre las escuelas chicas y rurales, que son las de más riesgo ([`docs/08_decisiones_curacion.md`](docs/08_decisiones_curacion.md)).
- **Cada decisión con su evidencia, su fecha y quién la tomó** ([`DECISIONES-TP3.md`](entregas/03-machine-learning/DECISIONES-TP3.md)).

Un ejemplo de por qué importa: una prueba "desde GitHub" daba verde y no probaba nada, porque el notebook leía los archivos ya guardados en lugar de los que generaba. Lo cazó una auditoría contra la consigna; desde entonces el notebook corta si una etapa falla. Está contado en el [`DEVLOG.md`](DEVLOG.md).

---

## Recorrido sugerido

| Si tenés... | Mirá |
|---|---|
| 2 minutos | El [resumen de una página, tipo paper](pagina/El_Factor_D10S_resumen.pdf) |
| 5 minutos | Este README y el [resumen del TP3 en PDF](entregas/03-machine-learning/TP3_Resumen_El_Factor_D10S.pdf) (5 páginas, escrito para alguien que decide, no para un técnico) |
| 30 minutos | El [notebook del TP3 en Colab](https://colab.research.google.com/github/IVillanueva770/factor-d10s-m01/blob/master/entregas/03-machine-learning/TP3_Machine_Learning_El_Factor_D10S.ipynb): se ejecuta entero y baja los datos solo |
| Interés en el diseño | [`DECISIONES-TP3.md`](entregas/03-machine-learning/DECISIONES-TP3.md), [`FUENTES-TP3.md`](entregas/03-machine-learning/FUENTES-TP3.md) y [`docs/PIPELINE.md`](docs/PIPELINE.md) |
| Las entregas anteriores | [TP1, dataset maestro](entregas/01-dataset-maestro/) y [TP2, exploración y curación](entregas/02-eda-y-curacion/) con su [informe de hallazgos](entregas/02-eda-y-curacion/TP2_Resumen_de_hallazgos_El_Factor_D10S.pdf) |

### Estructura

```
entregas/
  01-dataset-maestro/    TP1: el dataset analítico, su diccionario y el proceso
  02-eda-y-curacion/     TP2: exploración, decisiones de curación e informe
  03-machine-learning/   TP3: notebook, resumen en PDF, decisiones y fuentes
pipeline/     Las etapas, de las fuentes al PDF, compartidas por las tres entregas
tests/        Los invariantes: la red de seguridad
docs/         Pipeline, perfil de calidad, relaciones, decisiones de curación
data/
  processed/  Dataset maestro, dataset de modelado, resultados de experimentos
  raw/documentacion/  Tablas de referencia que usa el pipeline, con su fuente
figuras/      Los gráficos en PNG
exploracion/  Los scripts de medición que justificaron las decisiones del TP1
mentoria/     Material recibido de la mentoría y la exposición final
pagina/       La página de una pantalla y el resumen de una hoja tipo paper
```

### Correr el pipeline

```bash
pip install -r requirements.txt

python pipeline/correr.py              # todas las etapas, en orden
python pipeline/correr.py --listar     # qué hace cada etapa, sin correr
python pipeline/correr.py --desde 12   # desde una etapa en adelante
python pipeline/correr.py --verificar  # corre dos veces y compara los hashes
python tests/test_invariantes.py       # la red de verificación
```

Los datos crudos (unos 45 MB, públicos) no se versionan: el pipeline los baja solo.

---

## Contexto: la diplomatura y la mentoría

La [Diplomatura en Ciencia de Datos](https://diplodatos.famaf.unc.edu.ar/) de la Facultad de Matemática, Astronomía, Física y Computación (FAMAF) de la Universidad Nacional de Córdoba recorre estadística, curación de datos, aprendizaje automático supervisado y no supervisado, ética y modelos de lenguaje. Además de las materias, cada estudiante hace una **mentoría**: un proyecto aplicado de agosto a diciembre, con datos reales y una mentora que lo sigue de punta a punta.

La mentoría M01, a cargo de **Noelia Ferrero**, propuso estudiar el abandono escolar con datos abiertos argentinos. El proyecto tuvo tres entregas (dataset maestro, exploración y curación, aprendizaje automático), un video final y una exposición en las jornadas de mentorías del 4 de diciembre de 2026. **La mentoría quedó aprobada.**

Una devolución de la mentora marcó la forma de todo lo que se comunicó después: hablarle a quien decide y no a un técnico, pasar de "miren todo lo que pudimos analizar" a "esto es lo que encontramos y esto es lo que vale la pena hacer", y decir las limitaciones en voz alta, porque generan confianza en el análisis.

## Equipo

Grupo M01-G01: **Pablo Micheli, Jorge Luis Mira e Ignacio Villanueva**. Mentora: **Noelia Ferrero**.

El repositorio, el pipeline y el modelado los construyó Ignacio Villanueva; junto con Pablo y Jorge expusimos el trabajo y lo aprobamos en las jornadas de mentorías.

## Fuentes y referencias

- **Pruebas Aprender 2024**, secundaria, versión agregada. Secretaría de Educación, [datos.gob.ar](https://datos.gob.ar/dataset/aprender-2024).
- **Relevamiento Anual**, Ministerio de Educación, tomado del repositorio [agus476/radar-trayectorias-educativas-argentinas](https://github.com/agus476/radar-trayectorias-educativas-argentinas), fijado al commit `1bbaa58` y verificado por hash.
- **EPH**, 3er trimestre de 2025, bases de Hogar e Individual, [INDEC](https://www.indec.gob.ar/indec/web/Institucional-Indec-BasesDeDatos).
- Repositorio de la mentoría: [NoeliaFerrero/Proyecto_Mentoria_FAMAF_2026](https://github.com/NoeliaFerrero/Proyecto_Mentoria_FAMAF_2026).
- Cada asociación del modelo con su cita bibliográfica: [`FUENTES-TP3.md`](entregas/03-machine-learning/FUENTES-TP3.md).

---

## In English

**El Factor D10S** asks whether school dropout in Argentine secondary schools can be anticipated with public data. It joins Argentina's national student assessment (Aprender 2024, 540,040 students) with the schools' administrative census (Relevamiento Anual) at the level of school groups (province, department, public or private, urban or rural), matching 1,174 of 1,174 groups. A logistic regression ranks dropout risk with an AUC of 0.75 using either the students' profile or the province alone, and 0.80 using both, beating simple rules and a gradient boosting model. A fifteen-fold gap between provinces suggests part of the signal comes from how each province records dropout, not only from how many students leave. The pipeline is fully reproducible (hash-verified runs, around 80 invariant tests, numbers generated from code), and the repository documents what did not work as carefully as what did.

The project's main limit was that Aprender is only published aggregated. In November 2026, Argentina's Supreme Court ordered the government to release school-level Aprender 2016 and 2017 results for Salta, ruling that the State must show concrete harm to withhold public information. That precedent points to what this work could become: an early warning that reaches each school.

Applied project of the Data Science Diploma at FAMAF, Universidad Nacional de Córdoba (2026). Team: Pablo Micheli, Jorge Luis Mira and Ignacio Villanueva. Mentor: Noelia Ferrero.

# DEVLOG - El Factor D10S (mentoría M01, Diplodatos 2026)

## Estado Actual

Repo único para las tres entregas de la mentoría (abandono escolar, mentora Noelia Ferrero). TP1 (dataset maestro) aprobado, TP2 (EDA y curación) aprobado. TP3 (Machine Learning) construido el 09/10, día de la entrega: el modelado vive en `pipeline/05_modelado/` como etapas 12 a 18, con las variantes en `pipeline/modelado.py`; el notebook se genera con `pipeline/06_entrega/14_notebook_tp3.py` y el PDF corto con `15_informe_tp3.py`. Gate: `python tests/test_invariantes.py` y `python pipeline/correr.py --verificar`. Cómo se trabaja: `docs/COMO-SE-TRABAJA.md`. Decisiones del TP3: `entregas/03-machine-learning/DECISIONES-TP3.md` (sección "Vigente al 2026-10-09"). Lo que sigue: el video final del 07/11 (pitch sin código, el PDF es su base).

## Tareas Activas

- [x] TP3: entregado en el aula el 14/10 (commit `f14c657`)
- [ ] Correr `--verificar` completo y actualizar `pipeline/MANIFIESTO.json` (se cortó el 09/10 por falta de RAM)
- [ ] Relevamiento 2025 (ciclo 2024) cuando se publique, para sacar el desfase de un año
- [x] Video final entregado; jornadas de mentorías del 04/12: presentado y mentoría APROBADA

## Decisiones de Arquitectura

- El pipeline es la única forma de producir datos: cada etapa declara entradas y salidas (`pipeline/contrato.py`) y `--verificar` compara hashes de dos corridas.
- Los notebooks y PDF se generan desde código; los números del texto se leen de las salidas, nunca se escriben a mano.
- TP3: cada variante de modelado es una entrada de `EXPERIMENTOS` en `pipeline/modelado.py`, evaluada con la misma partición y las mismas métricas; no hay un script por variante.

## Sesiones

### [2026-12-07] - Sesión 5 (el repo como pieza de portfolio)
**Hecho:** README reescrito para un lector de afuera: hallazgos con las dos figuras del TP3, tabla de qué dice y qué no cada fuente, cruce, target y modelo explicados sin jerga, tabla de lo que no funcionó, limitaciones, cómo está construido, contexto de la diplo y la mentoría, equipo, y un resumen en inglés. Se conecta con el fallo de la Corte Suprema del 19/11/2026 (Aprender por escuela en Salta, 2016 y 2017; La Nación 21/11 y El Tribuno 23/11). Descripción y temas del repo en GitHub actualizados. PARA-EL-EQUIPO.md marcado como documento de agosto. Sacados los nombres de los integrantes de otro grupo de la presentación de las jornadas.
**Verificado contra los datos:** los 156 grupos de abandono alto que el modelo principal no marca se reparten por perfil k-medias (72 en el perfil estatal urbano y 76 en los dos rurales), no por sector y ámbito (por sector y ámbito son 68 estatales rurales, 72 estatales urbanos, 7 privados rurales y 9 privados urbanos). El README usa la lectura por perfil, que es la del PDF.
**También:** página de una pantalla en `pagina/index.html` (publicada como artifact privado) y hoja de una página tipo paper en `pagina/El_Factor_D10S_resumen.pdf`, generada desde `pagina/review.html` con Chrome headless (`--print-to-pdf`); entra en una hoja A4 con letra de 8 pt, si se agrega texto hay que recortar. Pensadas para pedirle a TECHO que cubra el viaje a la colación del 17/12 y para el post de LinkedIn después de la colación.
**Ojo para quien cite la EPH:** con la logística no suma (0,751 contra 0,752), pero con boosting la variante con EPH da 0,769, por encima de la logística principal. No cambia la decisión (la EPH es de otro año y da un valor por provincia), pero no conviene decir "la EPH no aporta nada" sin aclarar el modelo.

### [2026-12-04] - Sesión 4 (jornadas de mentorías)
**Hecho:** horario y emparejamientos sacados de la planilla de Luis Biedma (presentamos el 04/12 bloque 21:00; preguntamos al M17-G01 el 05/12 bloque 10:00; nos pregunta el M07-G02). Video del M17-G01 (detector de ofertas hoteleras) transcripto y preguntas armadas. Guion de 3 minutos repartido entre Jorge e Ignacio en `mentoria/presentacion-jornadas-2026-12-04.md`, con la estructura que pidió Noelia (conclusiones primero, sin jerga, dato y qué significa), datos duros y preguntas probables. Presentaron Ignacio y Jorge; **mentoría aprobada**. Pablo pregunta al M17-G01 el sábado.
**Problemas encontrados:** al armar las respuestas dije que no habíamos comparado contra un modelo más complejo; los resultados muestran que sí (boosting 0,73 contra 0,75 de la logística). Corregido contra `data/processed/resultados_experimentos.csv` antes de la exposición.
**Ideas:** el fallo de la Corte Suprema del 19/11/2026 (Aprender por escuela en Salta, 2016 y 2017) abre la puerta a una alerta temprana a nivel escuela y no de grupo; se usó como cierre.

### [2026-10-14] - Sesión 3 (TP3, iteración del PDF con Ignacio)
**Hecho:** tres tandas de correcciones de Ignacio al PDF (encabezado propio con integrantes, términos explicados al usarlos, 2 decimales, más aire, figuras legibles, una fuente por afirmación, sin nota técnica ni rutas). Dos agentes de contexto limpio: uno reabrió las 6 fuentes (corrigió autora Orlicki, E., la institución de Aprender 2024 y las fechas s/f) y otro leyó el PDF como la mentora y como alguien que decide (15 críticas). Notebook alineado con el PDF. Publicado `dfe76cb`.
**Decisiones:** la recomendación pasa a "usar el perfil dentro de cada provincia y la provincia como dato a revisar", porque ordenar por provincia contradice la hipótesis del registro (13 y 14/10, Ignacio pidió vigilar estos choques). Integrantes: Pablo Micheli, Jorge Luis Mira e Ignacio Villanueva (Lautaro Clavero no). El PDF pasa de 4 a 5 páginas: el límite de 4 era propio, no de la consigna.
**Problemas:** el lector crítico se equivocó en un número (dijo que los rurales eran "casi otro tanto"; son 76 contra 72): se usó el CSV, no su reporte.
**Falla del instrumento (no llegó):** las pruebas "desde GitHub" daban 13 de 13 celdas sin error y salidas idénticas, pero la curación fallaba al correrla sola y el notebook seguía con `!python` usando los archivos commiteados: comparábamos contra lo mismo que leíamos. Lo cazó la auditoría contra la consigna al pedir una copia con salidas. Arreglo: la curación se puede correr sola y el notebook corta si una etapa falla; verificado con un archivo que solo existe si la etapa corrió (`dataset_maestro_curado.csv`, no versionado). Los números no cambiaron.
**Fricción del flujo:** iterar el PDF barato funcionó con un renderizador de páginas a baja resolución (mirar solo lo que cambió).

### [2026-10-13] - Sesión 2 (TP3, cierre y fuentes; se entrega tarde con OK de Ignacio)
**Objetivo:** cerrar lo que el 09/10 quedó frágil y dejarlo trackeable.
**Hecho:**
- `FUENTES-TP3.md`: cada asociación con cita textual y link verificado; separa documentado, parcial y hallazgo propio. El desfase de un año del Relevamiento pasó de inferido a documentado (el cuadernillo pide la trayectoria del ciclo anterior).
- Experimentos nuevos: `provincia_y_perfil` (0,797 contra 0,746 provincia sola y 0,752 perfil solo) y cortes en el tercio y el quinto (la conclusión aguanta). La regla del nombre del target pasó a un solo lugar (`modelado.target_de`).
- Notebook y PDF reescritos con el relato nuevo por un delegado; figura 1 con el modelo combinado; 80 de 80 tests; publicado en GitHub (`5c65aae`) con el link de Colab en el PDF.
**Decisiones:** la conclusión central cambia de "casi todo lo sabe la provincia" a "provincia y perfil aportan información distinta" (Ignacio, 13/10). El registro distinto por provincia queda como hipótesis propia: la fuente oficial sostiene la comparabilidad.
**Problemas encontrados:** el texto del 09/10 daba asociaciones por "esperables" sin fuente (lo marcó Ignacio). El guardián de RAM pausó los tests 47 minutos. Git trataba los PDF como texto (arreglado con `*.pdf binary`; el PDF del TP2 en el repo puede estar alterado).
**Fricción del flujo:** el delegado de texto rindió bien con el encargo cerrado (decisiones y fuentes en archivos); la auditoría página por página la hizo el orquestador.


### [2026-10-09] - Sesión 1 (TP3, día de la entrega)
**Objetivo:** cerrar la parte de Ignacio del TP3 (nadie del grupo tenía tareas asignadas).
**Hecho:**
- Medido el Relevamiento Anual del repo de referencia (commit `1bbaa58`): cruce 1.174 de 1.174 grupos; 12 jurisdicciones son 7 + 5 y 12 son 6 + 6, por eso el target usa los índices 11 y 12 (los dos últimos años en todas).
- Etapas 12 a 18: bajar el Relevamiento con hash, target y estabilidad, dataset de modelado, experimentos (5 combinaciones, 3 reglas simples y 2 modelos, validación estratificada y por provincia), errores e interpretación por bloques, perfiles k-means de los "no alto", figuras.
- Resultado: la logística ordena 0,752 contra 0,746 de la regla "la provincia"; probando en provincias no vistas, 0,683 contra 0,651 de sector y ámbito. EPH y edificio casi no aportan.
**Decisiones:** ver DECISIONES-TP3, sección del 09/10 (año 2024, EPH en variante, sin flujos del mismo ciclo, clasificación de "abandono alto" en el cuarto superior, perfiles como segunda etapa).
**Problemas encontrados:**
- El archivo "2024" del Relevamiento parece traer el ciclo 2023 (inferido de la matrícula, no documentado).
- El target de dos años es inestable (53% de los "alto" repite de un archivo al siguiente; 70% con la secundaria entera).
- Las métricas por partición tienen que calcularse dentro de cada parte: juntando las predicciones, una regla constante dejaba de dar 0,5.
- `--verificar` y los tests quedaron pausados por el guardián de RAM (otra sesión corría whisper).
**Fricción del flujo:** con 4 horas de plazo, grill, spec y tickets se comprimieron en las cajitas y en DECISIONES-TP3; los agentes en paralelo rindieron para figuras y PDF, no para variantes (son configuración).
**Próximos pasos:** subir la entrega; `--verificar` completo; video del 07/11.

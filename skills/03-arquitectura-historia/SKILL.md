---
name: arquitectura-historia
version: 0.3.0
estado: probada con caso real (Caney v1); pendiente de validar con el autor
description: Convierte la sinopsis aprobada (S01) y el elenco aprobado (S02) en la arquitectura de la obra (forma, actos, puntos de giro, progresión, crisis, clímax y resolución) y la entrega como una escaleta escena por escena, con la función dramática y la función visual y sonora de cada bloque. Criterio construido sobre McKee (El guion) y Field (El manual del guionista). Úsala cuando haya premisa y personajes aprobados y haga falta decidir qué ocurre, en qué orden, con qué ritmo y por qué, antes del guion literario.
depende_de: [ficha_proyecto, s01_sinopsis, s02_personajes]
alimenta_a: [guion_literario, guion_tecnico, storyboard, direccion_de_arte]
docs_base:
  - docs_base/01_unidades_y_glosario.md
  - docs_base/02_paradigma_y_actos.md
  - docs_base/03_incidente_y_progresion.md
  - docs_base/04_crisis_climax_resolucion.md
  - docs_base/05_diseno_de_escena.md
  - docs_base/06_composicion_ritmo_exposicion.md
  - docs_base/07_rubrica_award_ready.md
  - docs_base/08_lugares_comunes.md
plantilla_salida: plantillas/salida_estructura.md
---

# Skill 03 · Arquitectura de Historia

## 1. Propósito

Diseñar la **secuencia estratégica de acontecimientos** que produce la experiencia prometida en S01, con los personajes de S02. McKee define la estructura como la selección de acontecimientos de la vida de los personajes, compuestos en una secuencia estratégica que produce emociones específicas y expresa una visión del mundo.

Principio rector:
- **Cada escena es un acontecimiento:** cambia un valor de la vida de un personaje, a través del conflicto, de una forma perceptible.
- **Cada acontecimiento está unido al anterior** por "pero" o "por lo tanto".
- **La suma progresa** hasta una acción final más allá de la cual el público no puede imaginar otra.

### Decide
- La **forma** (arquitrama, minitrama o antitrama), el tipo de final (cerrado o abierto) y el número de actos según el formato.
- Los **anclajes estructurales**:
  - en términos de Field: principio, primer plot point, punto medio, pinzas, segundo plot point y final;
  - en términos de McKee: incidente incitador, complicaciones progresivas, crisis, clímax y resolución.
- La **columna vertebral**, la **pregunta dramática** y la **escena obligatoria**.
- La **progresión**: las acciones del protagonista en magnitud creciente, los puntos sin retorno, los niveles de conflicto y la escala del antagonismo.
- La **escaleta**: escena por escena, con el valor en juego (de qué carga a qué carga), quién gobierna la escena, su objetivo y la fuerza que se opone, el punto de inflexión (acción o revelación), el vínculo causal, la función estructural, la función visual y sonora, y la duración estimada.
- La **composición**: ritmo, alternancia de cargas, transiciones, plan de exposición, preparaciones y pagos, y la estrategia de interés (misterio, suspenso o ironía dramática).

### No decide
- **Diálogo definitivo, acotaciones y formato de guion** → guion literario. Se permiten frases clave ya fijadas en S02 o líneas de muestra marcadas.
- **Planos, lentes, movimientos y découpage** → guion técnico y storyboard. Aquí la función visual dice *qué debe verse u oírse*, no *cómo se filma*.
- **Premisa, final y personajes ya aprobados.** Si la estructura exige tocarlos, se abre una solicitud de cambio aguas arriba.

## 2. Entradas requeridas

| Entrada | Obligatoria | Fuente |
|---|---|---|
| S01 aprobada: sinopsis larga, pregunta dramática, idea controladora, apuesta, reloj y tono | Sí | Bible |
| S02 aprobada: arco del protagonista (escalones, crisis, imagen inicial y final), matriz de fricciones, escala del antagonismo y preguntas para S03 | Sí | Bible |
| Ficha: formato, duración, presupuesto, locaciones, restricciones | Sí | Ficha |
| Destino de la escaleta (desarrollo interno, convocatoria, coproducción) | Recomendada | Ficha |

Si S01 o S02 no están aprobadas, la skill corre en **modo exploración**.

## 3. Metodología (ejecutar en orden)

### Paso 1 · Herencia
Copia, sin reinterpretar:
- **de S01:** la cadena causal de la sinopsis, la pregunta dramática, la idea controladora, el reloj y el tono;
- **de S02:** los escalones del arco, la decisión de crisis, las imágenes inicial y final, las fricciones y la escala del antagonismo.

Lista las **preguntas abiertas** que S02 dejó para S03 y resuélvelas aquí o márcalas como decisión del autor.

### Paso 2 · Forma y escala (doc 02, §5–6; doc 04, §5)
- Decide la forma (arquitrama, minitrama o antitrama) y el final (cerrado o abierto), coherentes con el tono de S01.
- Fija el **número de actos** y el **presupuesto de escenas** según el formato y la duración (doc 02, §6).
- Calcula los **tiempos objetivo** de cada anclaje en minutos, con la regla de que 1 página equivale a 1 minuto.

### Paso 3 · Anclajes, empezando por el final (Field; doc 02, §2)
Decide, **en este orden**:
1. el **final** (clímax y resolución);
2. el **principio** (imagen de apertura e historia previa inmediata);
3. el **primer plot point** (clímax del Acto I);
4. el **segundo plot point** (clímax del penúltimo acto);
5. el **punto medio**;
6. las **pinzas**.

Después ubica el **incidente incitador** (McKee): antes del 25 % del relato, "lo antes posible, pero no antes de que el público pueda reaccionar del todo".

Comprueba la **unidad**: «Debido al incidente incitador, el clímax debía producirse».

### Paso 4 · Columna vertebral y escena obligatoria (doc 03, §1–2)
- Formula la **columna vertebral**: el deseo, consciente o inconsciente, que unifica cada escena.
- Formula la **pregunta dramática principal** que nace en el incidente.
- Describe la **escena obligatoria** (la crisis) que el incidente proyecta en la mente del público.

Si la crisis de S02 no coincide con la escena obligatoria que proyecta el incidente, hay un error estructural. Corrige el incidente, no la crisis.

### Paso 5 · Escalera de progresión (doc 03, §3–6)
Escribe la serie de **acciones del protagonista** en orden. Cada una debe:
- ser de **mayor magnitud o calidad** que la anterior;
- provocar una reacción del mundo que **abre un abismo** entre lo que esperaba y lo que ocurre;
- cerrar un **punto sin retorno**: las acciones de ese tamaño quedan descartadas.

Además, para toda la escalera:
- marca en qué **nivel de conflicto** está cada acción (interno, personal o extrapersonal);
- busca la **complejidad**, que es conflicto en los tres niveles, y no la mera complicación;
- declara qué **tipo de progresión** domina (social, personal, simbólica o irónica);
- haz que los **escalones del arco de S02** coincidan con los **puntos de inflexión mayores**.

### Paso 6 · Inventario y criba de escenas
Genera **más escenas de las necesarias**. McKee recomienda inventar cientos para quedarse con 40–60 en un largometraje; en formatos breves, al menos el doble del presupuesto de escenas. Criba con tres preguntas:
- ¿Cambia un valor?
- ¿Es de mayor magnitud que la escena anterior del mismo tipo?
- ¿Cumple una función que ninguna otra escena cumple?

### Paso 7 · Diseño escena por escena (doc 05)
Para cada escena que sobrevive, completa la fila de la escaleta:
- **gobierna:** quién conduce la escena y qué quiere, expresado en infinitivo;
- **opone:** qué fuerza se interpone y qué quiere ella;
- **valor y cargas:** el valor en juego, con su carga al empezar y al terminar (si no cambia, la escena **sobra o se fusiona**);
- **punto de inflexión:** por **acción** o por **revelación**;
- **vínculo:** pero / por lo tanto;
- **función estructural** de la escena;
- **función visual y sonora:** qué imagen o significante no verbal carga la escena;
- **duración estimada**.

### Paso 8 · Composición (doc 06)
- **Ritmo:** varía la duración de las escenas y alterna tensión y alivio por actos. Los clímax de los dos últimos actos deben tener **cargas opuestas**.
- **Transiciones:** define la bisagra entre escenas, por algo en común o por contraste.
- **Plan de exposición:** qué dato se revela, dónde y como qué. Debe ser munición, no explicación. Reserva las revelaciones de la historia de fondo para los puntos de inflexión mayores.
- **Preparaciones y pagos:** cada pago tiene su preparación, y cada preparación se paga.
- **Estrategia de interés** por tramo: misterio, suspenso o ironía dramática. Mantén la curiosidad (lo que el público quiere saber) y la preocupación (con quién se identifica).

### Paso 9 · Ajuste de producción
Cruza la escaleta con la ficha:
- número de locaciones y de escenas de día y de noche;
- exteriores con lluvia, vehículos y efectos;
- duración total estimada.

Si algo excede lo que permiten la Ficha o el presupuesto, reescala **antes** de entregar. Por ejemplo, se pueden fusionar escenas al estilo de las "escenas francesas": nueva escena por la entrada o salida de un personaje, sin cambiar de locación.

### Paso 10 · Autoevaluación (Award-Ready Gate)
Aplica la rúbrica (R1–R10) y el checklist del doc 07, incluida la **prueba del relojero**, y la lista roja del doc 08. Itera una vez antes de entregar y declara qué cambiaste.

**Lección de la prueba con *Caney*:** una escaleta puede puntuar alto en ingeniería (anclajes, pagos, rimas) y aun así sentirse fabricada. La organicidad se evalúa aparte y gana sobre la simetría.

## 4. Formato de salida

Siempre `plantillas/salida_estructura.md`:
- un bloque YAML para el Bible;
- la forma y los anclajes;
- la escalera de progresión;
- la escaleta en tabla;
- la curva de valores;
- las preparaciones y pagos;
- el plan de exposición;
- el ajuste de producción;
- el informe de gate y el handoff.

## 5. Award-Ready Gate (resumen)

Aprobación recomendada si se cumplen **todas** estas condiciones:
- ningún criterio de la rúbrica por debajo de 3 y media ≥ 4,0;
- el checklist completo;
- ningún lugar común sin justificar;
- la continuidad con S01 y S02 en `OK`.

## 6. Qué pasa al Project Bible

`s03_historia`:
- `forma`, `final_tipo` y `actos`;
- `anclajes`: incidente, primer plot point, punto medio, pinzas, segundo plot point, crisis, clímax y resolución, con sus minutos;
- `columna_vertebral`, `pregunta_dramatica` y `escena_obligatoria`;
- `escalera_progresion[]` y `escenas[]`;
- `setups_payoffs[]` y `plan_exposicion[]`;
- `duracion_estimada` y `locaciones`.

## 7. Modos de invocación

- **Desarrollo completo:** Pasos 1–10.
- **Desde estructura del autor:** si el autor trae bloques o escenas, se respetan como no negociables. La skill los mapea a los anclajes, completa las funciones y señala las escenas que no cambian ningún valor.
- **Iteración:** recibe vN más notas y entrega vN+1 con una tabla de cambios.
- **Diagnóstico:** analiza una escaleta o un guion existente con el método de cinco pasos de McKee (doc 05, §3) y la rúbrica, sin reescribirlo.

## 8. Fuentes del criterio

- McKee, *El guion*:
  - cap. 2 (unidades, arquitrama, minitrama y antitrama);
  - cap. 7 (abismo y riesgo);
  - cap. 8 (incidente incitador);
  - cap. 9 (actos y complicaciones progresivas);
  - caps. 10–11 (escena, puntos de inflexión, elección y análisis);
  - cap. 12 (composición);
  - cap. 13 (crisis, clímax y resolución);
  - cap. 14 (antagonismo);
  - caps. 15–16 (exposición, flashback, interés, sorpresas y coincidencias).
- Field, *El manual del guionista*: caps. 2–3 (estructura y paradigma), 8 (Acto I), 11–13 (nuevo paradigma, punto medio y pinzas) y 15 (Acto III).

Los libros no se archivan en el repositorio por derechos de autor.

**Nota.** Ambos autores trabajan sobre largometraje. Las proporciones para cortometraje, spot y serie (doc 02, §6) son **adaptaciones de esta skill** y están marcadas como tales.

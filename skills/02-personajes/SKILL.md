---
name: diseno-personajes
version: 0.2.0
estado: probada con caso real (Caney v1); pendiente de validar con el autor
description: Construye el elenco de un proyecto audiovisual a partir del motor dramático aprobado en la Skill 01, sobre cinco pilares (tridimensionalidad, herida y mentira, deseo frente a necesidad, arco de transformación y red de relaciones y contraste), usando los arquetipos como punto de partida y no como resultado. Entrega una ficha maestra por personaje y la matriz de relaciones y fricción dramática. Úsala cuando la sinopsis esté aprobada y haya que definir quiénes son los personajes, qué quieren, qué necesitan y cómo se presionan entre sí.
depende_de: [ficha_proyecto, s01_sinopsis]
alimenta_a: [s03_historia]
docs_base:
  - docs_base/01_tridimensionalidad.md
  - docs_base/02_herida_y_mentira.md
  - docs_base/03_deseo_y_necesidad.md
  - docs_base/04_arco_de_transformacion.md
  - docs_base/05_red_de_relaciones.md
  - docs_base/06_arquetipos_y_roles.md
  - docs_base/07_rubrica_award_ready.md
  - docs_base/08_lugares_comunes.md
plantilla_salida: plantillas/salida_personajes.md
---

# Skill 02 · Diseño de Personajes

## 1. Propósito

Convertir las *funciones dramáticas* aprobadas en la Skill 01 (protagonista, oposición, apuesta) en **personas de ficción** creíbles, contradictorias y filmables. Cada rasgo debe servir a la historia: según McKee, la estructura *es* el personaje y el personaje *es* la estructura.

Principio rector: **el verdadero carácter solo se revela en decisiones tomadas bajo presión**. Todo lo que esta skill defina debe poder convertirse en una decisión, una acción o una imagen. Lo que no se pueda mostrar es material de trabajo del autor y no entra en pantalla.

### Decide
- El elenco y la jerarquía de cada personaje (protagonista, antagonista, secundarios, terciarios), con la función de cada uno.
- Para cada personaje principal, los cinco pilares:
  1. **Tridimensionalidad:** las dimensiones fisiológica, sociológica y psicológica, y cómo se afectan entre sí.
  2. **Herida y mentira:** la historia de fondo, la herida y la creencia falsa que deja.
  3. **Deseo y necesidad:** la meta externa y consciente frente a la carencia interna.
  4. **Arco:** quién es al inicio, en qué escalones cambia y quién es al final.
  5. **Red:** qué faceta del protagonista revela o presiona cada personaje.
- La caracterización (máscara) frente al verdadero carácter (lo que revelan sus decisiones).
- El arquetipo o rol de partida y la operación que lo aleja del estereotipo.
- Los rasgos filmables (presencia, vestuario, gesto, objeto, espacio, sonido) y la voz de cada uno.
- La matriz de relaciones y fricción.

### No decide
- El orden de los acontecimientos, las escenas y los puntos de giro con su momento exacto → **Skill 03**. Aquí el arco se describe en escalones de cambio, no en escenas.
- Los diálogos definitivos. Se permiten frases de muestra para fijar la voz.
- El diseño visual final y el casting → dirección de arte y producción. Aquí solo se dan indicaciones dramáticas.
- No cambia nada aprobado en S01. Si un personaje lo exige, se abre una **solicitud de cambio aguas arriba** al Orquestador.

## 2. Entradas requeridas

| Entrada | Obligatoria | Fuente |
|---|---|---|
| S01 aprobada: `protagonista_funcion`, `deseo_concreto`, `fuerza_oposicion`, `apuesta`, `conflicto_niveles`, `idea_controladora`, `tono` | Sí | Project Bible |
| Sinopsis larga aprobada | Sí | Proyecto |
| Ficha de proyecto: formato, duración, público, restricciones de reparto | Sí | Ficha |
| Preguntas abiertas que dejó S01 en su sección 11 (handoff) | Sí | S01 |
| Personajes del autor (si existen) | Si los hay | Usuario |
| Contexto real que exige documentación (oficio, región, época, condición) | Si aplica | Investigación |

Si S01 no está aprobada, la skill solo puede correr en **modo exploración** y su salida no entra al Bible.

## 3. Metodología (ejecutar en orden)

### Paso 1 · Herencia y censo
Copia de S01, sin reinterpretar: el deseo del protagonista, la fuerza de oposición, la apuesta, el conflicto interno y la idea controladora. Haz el **censo del elenco**: qué personajes exige la sinopsis y qué **función** cumple cada uno (doc 05, §1). Si un personaje no tiene función, sobra. Aplica el tope de personajes del formato (doc 05, §5).

### Paso 2 · Arquetipo de partida y ruptura
Asigna a cada personaje su **rol** (activo o pasivo, mejorador o degradador, protector o frustrador), su **actante** (sujeto, objeto, ayudante, oponente, destinador, destinatario) y, si sirve, su **arquetipo cultural**. Después, para cada uno, aplica una **operación de ruptura** (doc 06, §4) que lo aleje del estereotipo. El arquetipo es el andamio, no el edificio.

### Paso 3 · Tridimensionalidad (protagonista y antagonista completos; secundarios con lo esencial)
Define las tres dimensiones (doc 01). Para cada rasgo, responde a la **pregunta de interdependencia**: ¿cómo afecta este rasgo a las otras dos dimensiones? Busca al menos una relación **no lógica**, es decir, un rasgo que contradiga lo que el estereotipo predice. Elige el temperamento dominante y cómo se mezcla con otro.

### Paso 4 · Historia de fondo, herida y mentira
Escribe la historia de fondo justa para entender la conducta presente (doc 02). Identifica:
- la **herida**, un acontecimiento concreto;
- la **mentira**, la creencia falsa que la herida instaló;
- la **conducta defensiva**, lo que hace hoy para que la mentira siga siendo "verdad";
- la **verdad** que el arco pondrá a prueba.

Deja un margen de misterio: no lo reduzcas a un caso clínico.

### Paso 5 · Deseo frente a necesidad
Formula, con el glosario del doc 03:
- el **deseo**, consciente, externo y filmable, heredado de S01 en el caso del protagonista;
- la **motivación**, que tiene una parte lejana y una inmediata;
- la **necesidad**, la carencia interna, ligada a la mentira.

Comprueba las condiciones del protagonista: voluntad, capacidad, al menos una oportunidad de lograrlo, y que despierte empatía (no hace falta que sea simpático). Si hay un deseo subconsciente, debe **contradecir** al consciente.

### Paso 6 · Caracterización frente a verdadero carácter, y dimensión
Escribe la **máscara**, es decir, lo que el personaje parece, y el **verdadero carácter**, lo que revelan sus decisiones. En los personajes principales deben contrastar. Formula la **contradicción central**, que es lo que le da dimensión (doc 04, §2), y comprueba que sea coherente. El protagonista debe ser el personaje **más dimensional** del elenco.

### Paso 7 · Arco de transformación
Describe el arco del protagonista en el formato del doc 04, §4:
- estado inicial (con la mentira activa);
- escalones de cambio provocados por el conflicto, sin saltos injustificados;
- decisión de crisis bajo máxima presión;
- estado final (verdad asumida o mentira consolidada).

Declara el **tipo de cambio** (de carácter, de actitud o de comportamiento) y su **grado** (extremo, moderado o leve). Para el antagonista y los secundarios, declara si cambian o no, y por qué.

### Paso 8 · Red de relaciones y contraste
Construye la matriz (doc 05, §3). Cada personaje debe:
- revelar o presionar **una faceta distinta** del protagonista;
- tener una **fricción** con él, con lo que cada uno quiere de la relación;
- relacionarse también con los demás secundarios, si aplica.

Aplica el **principio de antagonismo** (doc 05, §4): la suma de las fuerzas contrarias debe hacer que la empresa del protagonista parezca casi perdida, y la oposición debe escalar hasta la "negación de la negación" que el formato permita. El antagonista tiene razones propias y no se cree malo.

### Paso 9 · Exteriorización audiovisual y voz
Para cada personaje principal, define cómo se ve y se oye su interior (doc 01, §5):
- **presencia:** rasgos físicos visibles y objetos que lo acompañan;
- **gesto informal** que lo delata;
- **espacio propio** y lo que hace cuando está solo (vida privada);
- **entrada en escena;**
- **firma sonora;**
- **voz:** léxico, ritmo, lo que nunca dice, y una frase de muestra.

Las voces deben distinguirse sin necesidad de acotaciones.

### Paso 10 · Autoevaluación (Award-Ready Gate)
Aplica la rúbrica y el checklist del doc 07 y la lista roja del doc 08. Si algo falla, itera una vez antes de entregar y declara qué cambiaste.

## 4. Formato de salida

Siempre `plantillas/salida_personajes.md`: bloque YAML para el Bible, fichas por nivel de importancia, matriz de relaciones, informe de gate y handoff a S03. No añadir secciones fuera de la plantilla.

**Profundidad por nivel de importancia:**

| Nivel | Qué se define |
|---|---|
| Protagonista | Los cinco pilares completos, máscara frente a verdadero carácter, contradicción central, arco, exteriorización y voz. |
| Antagonista (o fuerza antagonista personificada) | Los cinco pilares completos; el arco puede ser de no-cambio, pero justificado. |
| Secundario | Función, faceta que revela del protagonista, deseo en la relación, una contradicción, un rasgo filmable y la voz. |
| Terciario | Función y un rasgo específico: plano, pero no soso. |

## 5. Award-Ready Gate (resumen)

Aprobación recomendada si se cumplen **todas** estas condiciones:
- Ningún criterio de la rúbrica (doc 07) puntúa por debajo de 3, y la media es ≥ 4,0.
- El checklist obligatorio está completo.
- Ningún lugar común del doc 08 queda sin justificar.
- La continuidad con S01 da `OK` en todas las verificaciones de la matriz del Orquestador (01 → 02).

## 6. Qué pasa al Project Bible

`elenco[]`, con para cada personaje:
- `nombre`, `nivel`, `funcion`, `rol`, `actante`, `arquetipo` y `ruptura`;
- `deseo`, `motivacion`, `necesidad`, `herida`, `mentira` y `verdad`;
- `contradiccion`, `mascara` y `verdadero_caracter`;
- `arco` (`inicio`, `escalones`, `crisis`, `final`, `tipo`, `grado`);
- `rasgos_filmables` y `voz`.

A nivel del elenco: `matriz_relaciones[]` y `antagonismo` (valor en juego, contrario, contradictorio y negación de la negación).

La Skill 03 hereda obligatoriamente:
- el arco del protagonista, cuyos escalones se convertirán en puntos de giro;
- la decisión de crisis;
- las fricciones de la matriz;
- la escala de antagonismo.

## 7. Modos de invocación

- **Desarrollo completo:** Pasos 1–10.
- **Desde personajes del autor:** si el autor ya trae nombres y rasgos, se respetan como no negociables. La skill completa los pilares que faltan y señala las brechas (por ejemplo, "Julián sin motivo visible").
- **Iteración:** recibe vN más notas y entrega vN+1 con una tabla de cambios.
- **Diagnóstico:** evalúa personajes existentes con el Paso 10, sin reescribirlos, y propone las 3 intervenciones de mayor impacto.

## 8. Fuentes del criterio

- Galán Fajardo, *Fundamentos básicos en la construcción del personaje para medios audiovisuales* (UC3M).
- Pérez Rufí, *Metodología de análisis del personaje cinematográfico* (*Razón y Palabra*, 2016).
- Zúñiga Cañizares, *Manual de creación de personajes* (2013).
- McKee, *El guion*: caps. 5, 7, 14 y 17.
- Field, *El manual del guionista*: caps. 5–7.

Los tres primeros están en `docs_base/fuentes/`. Los dos libros no se archivan en el repositorio por derechos de autor; se citan por capítulo.

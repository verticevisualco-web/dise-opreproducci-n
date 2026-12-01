---
name: sinopsis-premisa
version: 0.2.0
estado: especificada — pendiente de prueba con caso real
description: Transforma una chispa, tema o brief en el núcleo dramático de un proyecto audiovisual (premisa, conflicto central, apuesta, ángulo original y tono) y entrega logline, sinopsis corta, sinopsis larga y declaración de tono con estándar de festival o producción comercial. Úsala cuando haya una idea inicial y una Ficha de Proyecto, antes de desarrollar personajes o estructura.
depende_de: [ficha_proyecto]
alimenta_a: [s02_personajes, s03_historia]
docs_base:
  - docs_base/01_motor_dramatico.md
  - docs_base/02_tono_y_formato.md
  - docs_base/03_rubrica_award_ready.md
  - docs_base/04_lugares_comunes.md
  - docs_base/05_redaccion_sinopsis.md
plantilla_salida: plantillas/salida_sinopsis.md
---

# Skill 01 · Sinopsis y Premisa

## 1. Propósito

Convertir una idea en un **motor de conflicto** que pueda sostener una obra audiovisual del formato y duración pedidos, y formular la **promesa central** (qué experiencia vivirá el espectador) de modo que todo lo posterior —personajes, estructura, arte— pueda derivarse de ella sin contradicción.

### Decide
- Pregunta dramática e idea controladora (el argumento temático).
- Motor dramático: protagonista (en su **función**), deseo concreto, fuerza de oposición, apuesta, reloj/presión.
- Conflicto en tres niveles (externo, relacional, interno) — como mínimo uno dominante, explícito.
- Gancho (ironía, contradicción o imagen de alto concepto) y ángulo original.
- Arco general y final (sinopsis larga), incluida la respuesta a la pregunta dramática.
- Tono: registro, "es / no es", comparables, imagen central.

### No decide (queda fuera de su competencia)
- Biografía, psicología detallada, voz ni diseño de personajes → **Skill 02**. Aquí el protagonista es una *función dramática* con un rasgo definitorio.
- Escaleta, número de escenas, puntos de giro con timing → **Skill 03**.
- Diálogos, planos, paleta, dirección de arte.
- Nombres definitivos (se permiten provisionales marcados `[prov.]`).

## 2. Entradas requeridas

| Entrada | Obligatoria | Fuente |
|---|---|---|
| Idea inicial / chispa | Sí | Usuario |
| Formato, duración, objetivo | Sí | Ficha de Proyecto |
| Público, tono objetivo, técnica | Sí (puede ser `supuesto`) | Ficha |
| Restricciones de producción | Recomendada | Ficha |
| Datos de marca (insight, mensaje, CTA) | Si es pieza comercial | Ficha |
| Referencias | Opcional | Usuario |
| Versión anterior + notas | Si es iteración | Proyecto |

Si falta formato, duración u objetivo: **detenerse y preguntar**. No inventar el formato.

## 3. Metodología (ejecutar en orden)

### Paso 1 · Diagnóstico de la chispa
Clasifica la idea según su origen: **imagen**, **situación**, **personaje**, **tema**, **pregunta**, **mundo**, **mensaje de marca**. Cada origen tiene un punto ciego típico (ver `01_motor_dramatico.md §6`); nómbralo y compénsalo. Extrae en una línea qué es lo *vivo* de la idea —lo que no se debe perder en ninguna versión.

### Paso 2 · Del tema a la pregunta dramática
Un tema no es una palabra ("soledad") sino una **tensión entre valores** ("¿se puede cuidar a otro sin desaparecer uno mismo?"). Formula:
- **Pregunta dramática** (trama): ¿conseguirá X lograr Y antes de Z?
- **Pregunta temática** (sentido): la tensión de valores que la trama pone a prueba.
- **Idea controladora** (respuesta que dará el final): "<valor> triunfa/fracasa cuando/porque <causa>".

### Paso 3 · Construir el motor dramático
Completa la ecuación: **Protagonista activo + deseo concreto y visible + oposición capaz de ganar + apuesta irreversible + presión temporal**. Verifica cada pieza con los tests de `01_motor_dramatico.md §2`. Define el conflicto en sus tres niveles y marca cuál domina según formato.

### Paso 4 · Gancho y ángulo
- **Gancho:** identifica la ironía o contradicción intrínseca (el personaje menos apto para la situación; el deseo que destruye lo que protege; el escenario que niega la acción). Si no la hay, constrúyela.
- **Ángulo:** busca 3 obras comparables y explica en una frase qué hace esta propuesta que ellas no. Si no puedes formularlo, el ángulo no existe todavía.

### Paso 5 · Divergencia controlada (3 premisas)
Genera tres versiones del motor que preserven lo *vivo* del Paso 1:
- **A · Fiel:** la lectura más directa de la idea, ejecutada con precisión.
- **B · Desplazada:** cambia un eje (punto de vista, género, escala o tiempo).
- **C · Radical:** invierte una premisa implícita o lleva la ironía al extremo.

Puntúa las tres con la rúbrica rápida (`03_rubrica_award_ready.md §3`) y recomienda una, explicando por qué. Si el usuario ya eligió dirección, omite B/C y profundiza.

### Paso 6 · Ajuste a formato y producción
Pasa la premisa elegida por la tabla de formato (`02_tono_y_formato.md §2`): ¿cabe en la duración? ¿respeta las restricciones? ¿se puede contar en imágenes con la técnica elegida? Recorta o reescala antes de redactar.

### Paso 7 · Redacción de entregables
Antes de redactar, arma la **cadena causal** de 5–9 puntos unidos por "pero / por lo tanto" (`05_redaccion_sinopsis.md §3`). Luego escribe, en este orden, según `plantillas/salida_sinopsis.md`:
1. **Logline** (una oración, máx. dos; 25–45 palabras).
2. **Sinopsis corta / gancho** (80–150 palabras, sin revelar el final; vende la experiencia).
3. **Sinopsis larga / arco** — **máximo una página**: 400–550 palabras en largos/series, 200–400 en cortos, 80–150 en spots. Trama completa con final; no es escaleta ni tratamiento.
4. **Declaración de tono** (registro, es/no es, comparables, imagen central, textura sonora).

Reglas de redacción de la sinopsis larga (detalle en `05_redaccion_sinopsis.md`, R1–R9 y P1–P6):
- Presente, tercera persona, **en el tono y la voz que tendrá la obra**.
- Primer párrafo: protagonista con rasgo único, qué quiere y qué hace al respecto (unidad activa).
- Cada personaje nombrado entra con rasgo único + qué quiere + por qué. Nombrar solo a quien mueve la trama.
- Causalidad explícita entre puntos; nunca "y entonces".
- Diálogo solo en ráfagas cortas (1–3 citas breves) para dar color.
- Medio con carne (~50 % de la extensión); empieza grande, termina más grande; el final se cuenta y ata los cabos.
- Sin editorializar, sin marketing, sin detalle literario, cero clichés de `04_lugares_comunes.md`.

### Paso 8 · Autoevaluación (Award-Ready Gate)
Aplica la rúbrica completa y el checklist. Reporta puntuaciones honestas; si algo no pasa, itera tú mismo una vez antes de entregar e indica qué cambiaste.

## 4. Formato de salida

Siempre la estructura de `plantillas/salida_sinopsis.md`: bloque YAML (para el Bible) + secciones fijas + informe de gate. No añadir secciones fuera de plantilla.

## 5. Award-Ready Gate (resumen)

Aprobación recomendada si **todas** se cumplen:
- Ningún criterio de la rúbrica < 3; media ≥ 4,0.
- Los 16 checks obligatorios del checklist en ✅.
- Cero lugares comunes de la lista roja sin justificación explícita.

Detalle en `docs_base/03_rubrica_award_ready.md`.

## 6. Qué pasa al Project Bible

Al aprobarse: `logline`, `pregunta_dramatica`, `idea_controladora`, `motor_dramatico.*`, `gancho_ironia`, `angulo_original`, `sinopsis_corta`, `sinopsis_larga`, `tono.*`. La Skill 02 hereda obligatoriamente `protagonista_funcion`, `deseo_concreto`, `fuerza_oposicion` y `conflicto_niveles.interno`.

## 7. Modos de invocación

- **Desarrollo completo:** Pasos 1–8.
- **Iteración:** recibe vN + notas; aplica solo los pasos afectados; entrega vN+1 con tabla "cambio → motivo".
- **Diagnóstico:** evalúa una sinopsis existente (de terceros o del autor) con el Paso 8 sin reescribirla, y propone las 3 intervenciones de mayor impacto.

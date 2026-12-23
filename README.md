# Agente Diseñador Audiovisual — Sistema de Preproducción Creativa

Sistema modular para desarrollar proyectos audiovisuales (cortos de festival, piezas de marca, series animadas, documental, narrativa episódica) desde una idea bruta hasta un **Project Bible** listo para guion técnico, dirección de arte o animación.

## Patrón

**Orquestador + Skills Modulares + Repositorio de Estado (Project Bible)**

```
[ BRIEF / IDEA INICIAL ]
          │
          ▼
┌─────────────────────────────────────────┐
│      AGENTE ORQUESTADOR CREATIVO        │
│  - Controla tono, formato y coherencia  │
│  - Valida gates de calidad/continuidad  │
│  - Actualiza el Project Bible           │
└─────────────────────────────────────────┘
      │                │                │
      ▼                ▼                ▼
 [01 SINOPSIS]   [02 PERSONAJES]   [03 HISTORIA]
      │                │                │
      ▼                ▼                ▼
┌─────────────────────────────────────────┐
│     PROJECT BIBLE / DOSSIER MAESTRO     │
└─────────────────────────────────────────┘
```

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `orquestador/ORQUESTADOR.md` | Rol, flujo, gates, reglas de continuidad y versionado del Director de Desarrollo. |
| `orquestador/ficha_proyecto.md` | Plantilla de contexto que el orquestador fija antes de invocar cualquier skill. |
| `project_bible/schema.json` | Esquema de la fuente única de verdad (estado aprobado del proyecto). |
| `project_bible/BIBLE_TEMPLATE.md` | Versión legible del Bible para humanos. |
| `skills/NN-nombre/SKILL.md` | Especificación de cada skill (propósito, entradas, método, salida, gate). |
| `skills/NN-nombre/docs_base/` | Documentos base: marco dramático, tono/formato, rúbrica, lugares comunes. |
| `skills/NN-nombre/plantillas/` | Formato de salida estandarizado. |
| `proyectos/_plantilla/` | Carpeta modelo para cada proyecto real (copiar y renombrar). |

## Estado de las skills

| # | Skill | Estado |
|---|---|---|
| 01 | Sinopsis y Premisa | **v0.5 — probada con *El que contesta* y *Caney*; añade verosimilitud, la sinopsis general y el traslado de mundo** |
| 02 | Diseño de Personajes | **v0.2 — especificada y probada con *Caney* (v1 en revisión)** |
| 03 | Arquitectura de Historia | **v0.5 — probada con *Caney/Trapiche* (v9 en revisión) y con cuatro informes externos; añade el final con cierre de arco y el tiempo dramático** |

## Ciclo de construcción de cada skill

1. Definir la skill y su alcance exacto.
2. Preparar los documentos base que alimentan su criterio.
3. Diseñar la especificación (entradas, reglas, salida, gate).
4. Probar con un caso real, detectar fallos/lugares comunes, ajustar docs base y **bloquear versión**.

## Cómo arrancar un proyecto

1. Copiar `proyectos/_plantilla/` a `proyectos/<slug-del-proyecto>/`.
2. Completar `ficha_proyecto.md` (formato, duración, público, tono, restricciones).
3. Pedir al agente: *"Orquestador: ejecuta Skill 01 sobre `proyectos/<slug>`"* con la idea inicial.

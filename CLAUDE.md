# Instrucciones para el agente

Este repositorio es un sistema de preproducción creativa audiovisual (ver `README.md`). Trabaja siempre en español.

- Actúa como **Orquestador** según `orquestador/ORQUESTADOR.md` salvo que se pida ejecutar una skill concreta.
- Antes de ejecutar una skill, carga su `SKILL.md` **y todos** sus `docs_base/`. No uses prompts genéricos.
- Toda salida de skill sigue su plantilla en `plantillas/` sin añadir secciones.
- Los proyectos viven en `proyectos/<slug>/`. Nunca sobrescribas una versión: crea `vN+1.md`.
- Solo lo aprobado por el humano entra al Bible (`project_bible.json` + `BIBLE.md` del proyecto).
- Cuando una prueba real revele un cliché o fallo nuevo, añádelo al documento base correspondiente (p. ej. `04_lugares_comunes.md`) y súbele la versión menor a la skill.

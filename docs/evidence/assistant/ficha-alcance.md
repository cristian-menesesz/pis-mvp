# Ficha de alcance

| Campo | Contenido |
|---|---|
| **MVP** | Herramienta de revisión visual para trabajadores independientes: el cliente (revisor) marca una zona de una imagen y escribe el cambio que desea; la revisión se organiza en rondas que se abren y se cierran. |
| **Funcionalidad** | Registrar un comentario anclado a una región: el sistema recibe los puntos del trazo, calcula la caja delimitadora recortada a la imagen y guarda el comentario con su ronda, ítem y versión. |
| **Requisito (RF-02)** | Solo se aceptan comentarios en una ronda abierta; en una ronda cerrada se rechaza el comentario y no se guarda nada. |
| **Regla de negocio** | Ningún comentario entra a una ronda cerrada, ni siquiera si la ronda se cierra mientras el comentario se está guardando; ningún comentario aceptado tiene una hora posterior al cierre de su ronda. |
| **Criterio de aceptación (CA-02)** | Dada una ronda cerrada, cuando un revisor envía un comentario, aunque sea válido, entonces se rechaza con 409, no se guarda nada y los comentarios existentes no cambian (`docs/requirements/criterios-aceptacion.md`). |
| **Repositorio** | <https://github.com/cristian-menesesz/pis-mvp> |
| **Versión de referencia** | Etiqueta `evidence-anchor-base`. |
| **Qué funcionaba antes** | La funcionalidad completa (Python 3.13, FastAPI, SQLite) con 51 pruebas automatizadas aprobadas: unitarias (U), de integración (I), de fallo (F) y de contrato (C). |
| **Qué se agrega** | Un asistente de verificación en un paquete aparte (`src/evidence_anchor/`), sin modificar la funcionalidad: recuperación RAG, servidor MCP y agente con un modelo local. |
| **Pregunta que responde el agente** | ¿Qué evidencia muestra que no se guarda un comentario en una ronda cerrada? |
| **Diagrama** | Informe, sección 2: agente ↔ cliente/servidor MCP ↔ recuperación RAG y pruebas del MVP, con los datos que circulan entre ellos. |
| **Fuera de alcance** | Interfaz gráfica, chatbot general, entrenamiento de modelos, servicios en la nube o de producción, herramientas que escriban o borren. |

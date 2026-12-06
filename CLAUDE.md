# IA South Content Creator

Plataforma multi-cliente, de uso interno de IA South, para crear textos e imágenes, programar, publicar y medir contenido en redes sociales con agentes de IA.

## Documentos

- `docs/PRD.md` — qué hace el producto y para quién.
- `docs/SDD.md` — cómo está diseñado el sistema.
- `docs/AGENTES.md` — especificación de cada agente.

Lee el documento que corresponda antes de cambiar algo, y actualízalo si el cambio lo contradice.

## Reglas del proyecto

- Todo dato pertenece a un cliente (`client_id`). Ninguna consulta ni llamada a un agente mezcla clientes.
- Los agentes no publican ni envían nada al exterior. Solo se publica lo que una persona ha aprobado, y lo ejecuta la cola de tareas.
- Para publicar y medir se usan únicamente las API oficiales de cada red.
- Claves y credenciales fuera del repositorio.
- Interfaz y documentación en español.

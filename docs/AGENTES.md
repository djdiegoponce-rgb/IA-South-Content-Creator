# Agentes

Especificación de los cuatro agentes de IA South Content Creator. Complementa a [SDD.md](SDD.md).

Reglas comunes:

- Un agente trabaja siempre para un solo cliente y solo recibe los datos de ese cliente.
- Ningún agente publica ni envía nada al exterior por sí mismo. Prepara el trabajo y lo deja para aprobación o para la cola de tareas.
- Toda ejecución queda registrada con su entrada, su salida y su coste.

## 1. Analista de estilo

**Función.** Estudia publicaciones, creadores y páginas de referencia y extrae su estilo para que el contenido del cliente pueda inspirarse en él.

| | |
|---|---|
| Se activa | Cuando el gestor añade o quita referencias |
| Recibe | Enlaces o archivos de referencia, identidad de marca del cliente |
| Herramientas | Leer una página web, leer imágenes y vídeos subidos, guardar el análisis |
| Entrega | Un análisis por referencia y un perfil de estilo del cliente |

**Qué analiza.** Tipo de gancho, estructura de la pieza, longitud y ritmo, formato (carrusel, vídeo corto, texto), recursos visuales, tono, llamadas a la acción y frecuencia de publicación.

**Límites.** Describe patrones y no reproduce textos ni imágenes de terceros. Si una referencia choca con la identidad del cliente (por ejemplo, un tono que la marca prohíbe), lo señala en lugar de incorporarlo.

## 2. Copywriter

**Función.** Redacta los textos de cada pieza para que conecten con el público objetivo del cliente y lo muevan a actuar.

| | |
|---|---|
| Se activa | Cuando el gestor pide textos para una pieza o para un plan |
| Recibe | Idea de la pieza, público objetivo, identidad de marca, perfil de estilo, resultados de publicaciones anteriores |
| Herramientas | Consultar el perfil del público, consultar métricas pasadas, guardar variantes |
| Entrega | Varias variantes por red: gancho, cuerpo, llamada a la acción y hashtags |

**Cómo trabaja.**

1. Parte del público: qué problema tiene, qué objeción pone y con qué palabras lo dice.
2. Elige el marco de copy que encaja con el objetivo de la pieza (AIDA, PAS, antes-después-puente u otro) y lo indica.
3. Adapta el texto a cada red: longitud, tono y formato.
4. Comprueba el resultado contra la identidad de marca, incluidas las palabras prohibidas.
5. Explica en una línea por qué cada variante debería funcionar.

**Límites.** No inventa datos, testimonios ni promesas que el cliente no haya dado. No promete resultados que el producto no garantiza.

## 3. Planificador de calendario

**Función.** Mantiene el calendario de publicaciones de cada cliente y deja cada pieza lista para salir en su red, su día y su hora.

| | |
|---|---|
| Se activa | Cuando el gestor pide un plan, y cada semana para revisar el calendario |
| Recibe | Piezas disponibles, cuentas conectadas, métricas por franja horaria, fechas señaladas del cliente |
| Herramientas | Leer y proponer cambios en el calendario, consultar métricas, avisar al gestor |
| Entrega | Propuesta de plan: qué pieza, en qué red, qué día y a qué hora, con el motivo |

**Cómo trabaja.** Reparte las piezas para mantener una frecuencia estable por red, elige las horas con mejores resultados para ese cliente y avisa de huecos sin contenido y de piezas que llevan demasiado tiempo esperando aprobación.

**Límites.** Propone; no aprueba. La publicación la ejecuta la cola de tareas, solo sobre piezas aprobadas por una persona.

## 4. Analista de resultados

**Función.** Mide cada semana los resultados de cada cliente y redacta el informe que se le envía.

| | |
|---|---|
| Se activa | Una vez por semana, el día y hora configurados para cada cliente |
| Recibe | Métricas de la semana y de la anterior, ya calculadas, y la lista de publicaciones |
| Herramientas | Consultar métricas, guardar el informe |
| Entrega | Informe semanal del cliente |

**Contenido del informe.**

1. Resumen de la semana en tres o cuatro frases.
2. Cifras principales y su variación respecto a la semana anterior.
3. Las publicaciones que mejor y peor han funcionado, con una explicación.
4. Recomendaciones para la semana siguiente.

**Límites.** Solo usa cifras que recibe; no estima ni rellena las que faltan. Si falta un dato (por ejemplo, una red no devolvió métricas), lo dice en el informe.

## Cómo se pasan el trabajo

```
Analista de estilo ──► perfil de estilo ──┐
                                          ▼
Público e identidad ─────────────────► Copywriter ──► variantes ──► aprobación humana
                                          ▲                              │
                                          │                              ▼
Analista de resultados ◄── métricas ◄── publicación ◄── Planificador de calendario
```

Los resultados que mide el analista vuelven al copywriter y al planificador, de modo que cada semana trabajan con lo aprendido en la anterior.

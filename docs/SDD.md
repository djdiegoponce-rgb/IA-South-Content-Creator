# SDD — Diseño del sistema

Documento de diseño de software de IA South Content Creator. Versión 0.2 (borrador). Desarrolla los requisitos de [PRD.md](PRD.md).

## 1. Decisiones principales

| Decisión | Elección | Motivo |
|---|---|---|
| Aplicación web | Next.js (React, TypeScript) | Interfaz y servidor en un mismo proyecto |
| Base de datos, acceso y archivos | Supabase (Postgres, Auth, Storage) | Las reglas de seguridad por fila aíslan a cada cliente en la propia base de datos |
| Alojamiento | Vercel | Despliegue directo desde GitHub |
| Tareas programadas y colas | Inngest o Trigger.dev (por decidir) | Reintentos y programación a fecha y hora sin servidor propio |
| Agentes de IA | API de Claude | Lectura de texto, imagen y web; uso de herramientas |
| Generación de imágenes | GPT Image 2.5, de OpenAI, por su API | Claude lee imágenes pero no las genera |
| Email | Resend | Envío de los informes semanales |

La pila es una propuesta. Se puede cambiar cualquier pieza antes de empezar a programar.

## 2. Arquitectura

```
Navegador
   │
   ▼
Aplicación web (Next.js en Vercel)
   │            │
   │            ├──► Agentes (API de Claude) ──► Generador de imágenes
   │            │
   ▼            ▼
Supabase     Cola de tareas ──► Conectores de redes ──► TikTok, Instagram,
(datos,      (programación,     (uno por red)           Facebook, LinkedIn,
acceso,       reintentos)                               YouTube
archivos)        │
                 └──► Resend (informes por email)
```

Hay dos tipos de trabajo y se separan a propósito:

- **Trabajo de criterio**, que hacen los agentes: analizar un estilo, redactar un texto, diseñar una imagen, proponer un calendario, interpretar métricas.
- **Trabajo mecánico**, que hace código normal: publicar a una hora, reintentar, recoger métricas, enviar un email.

Un agente nunca publica directamente. Deja la pieza preparada, una persona la aprueba y la cola de tareas la publica. Así una publicación no depende de que un modelo de IA acierte en el momento.

## 3. Multi-cliente

- Cada fila de datos lleva el identificador del cliente al que pertenece (`client_id`).
- Las reglas de seguridad por fila de Postgres solo dejan leer y escribir filas de los clientes que el usuario tiene asignados. La protección está en la base de datos, no solo en la interfaz.
- El cliente activo del selector se guarda en la dirección (`/c/[cliente]/...`), de modo que cada pestaña del navegador puede tener un cliente distinto y los enlaces se pueden compartir.
- Los archivos se guardan en carpetas separadas por cliente, con las mismas reglas de acceso.
- Cada llamada a un agente recibe solo el contexto de un cliente.

## 4. Modelo de datos

| Tabla | Contenido |
|---|---|
| `organizations` | La agencia |
| `users`, `memberships` | Personas y su papel (administrador o gestor) |
| `clients` | Clientes: nombre, web, sector |
| `client_users` | Qué usuario ve qué cliente |
| `brand_kits` | Identidad: logotipos, colores, tipografías, tono, palabras prohibidas |
| `audience_profiles` | Público objetivo: descripción, problemas, objeciones, lenguaje |
| `social_accounts` | Cuentas conectadas por red, con credenciales cifradas |
| `references` | Referencias de estilo: enlace o archivo, tipo y análisis |
| `style_profiles` | Perfil de estilo resumido por cliente, con versiones |
| `content_items` | Pieza de contenido: idea, archivos, estado |
| `content_variants` | Texto adaptado a cada red, y variantes para elegir |
| `content_assets` | Imágenes y vídeos de cada pieza: generados o subidos, con su tamaño, la instrucción usada y cuál se eligió |
| `scheduled_posts` | Qué variante sale, en qué cuenta, qué día y a qué hora |
| `publish_attempts` | Cada intento de publicación y su resultado |
| `metrics_snapshots` | Métricas por publicación y por cuenta, con fecha |
| `reports` | Informes semanales: contenido, estado y fecha de envío |
| `report_recipients` | Destinatarios del informe por cliente |
| `agent_runs` | Registro de cada ejecución de un agente: entrada, salida, coste |

Todas las tablas, salvo `organizations`, `users` y `memberships`, llevan `client_id`.

## 5. Estados de una pieza

```
borrador ──► en revisión ──► aprobada ──► programada ──► publicada
                 │                            │
                 ▼                            ▼
             rechazada                     fallida ──► (reintento o aviso)
```

Solo una persona puede pasar una pieza a «aprobada». Si se edita una pieza ya aprobada, vuelve a «en revisión».

## 6. Agentes

El detalle de cada agente está en [AGENTES.md](AGENTES.md). En común:

- Cada agente es una función del servidor que llama a la API de Claude con unas instrucciones fijas, el contexto del cliente y unas herramientas limitadas a lo que necesita.
- Las salidas tienen formato estructurado y se validan antes de guardarse.
- Cada ejecución se registra en `agent_runs`.
- Modelo por tarea: uno más capaz para analizar estilo, redactar e interpretar métricas; uno más rápido y barato para clasificar y adaptar formatos. Los modelos concretos se fijan al implementar.

## 7. Publicación

1. Al aprobar y programar una pieza, se crea una tarea en la cola con su fecha y hora.
2. A la hora fijada, la tarea comprueba que la pieza sigue aprobada y que la cuenta sigue conectada.
3. El conector de la red sube el contenido y guarda el identificador de la publicación.
4. Si falla, se reintenta con esperas crecientes. Al agotar los intentos, la pieza pasa a «fallida» y se avisa al gestor.
5. Cada tarea lleva una clave única para que un reintento nunca publique dos veces.

Todos los conectores cumplen el mismo contrato: `publicar`, `consultar estado`, `leer métricas` y `renovar credenciales`. Añadir una red nueva es añadir un conector.

### Requisitos por red

Estos puntos son los que conozco de cada API y hay que confirmarlos en la documentación oficial antes de integrar, porque cambian:

| Red | A tener en cuenta |
|---|---|
| Instagram | La publicación por API exige cuenta profesional (empresa o creador) |
| Facebook | Se publica en páginas, no en perfiles personales |
| LinkedIn | Publicar en páginas de empresa exige que LinkedIn apruebe el acceso |
| YouTube | Hay un cupo diario de uso; las aplicaciones sin verificar tienen los vídeos subidos restringidos |
| TikTok | La aplicación debe pasar una auditoría para publicar en abierto |

Todas piden que la aplicación pase una revisión antes de publicar en cuentas de terceros. Conviene solicitarlas al inicio.

## 8. Generación de imágenes

1. El agente diseñador recibe el texto elegido, la identidad de marca y el perfil de estilo, y escribe la instrucción para el generador de imágenes.
2. El generador devuelve varias propuestas, que se guardan en los archivos del cliente.
3. El agente revisa cada propuesta contra la marca (colores, legibilidad, texto bien escrito) y descarta las que no cumplen.
4. El gestor elige una, pide cambios o sube una imagen propia.

Dos decisiones de diseño:

- **El texto y el logotipo se superponen con código**, no los dibuja el generador. Así las tipografías y el logotipo del cliente son los reales y el texto nunca sale mal escrito. El generador produce el fondo o la ilustración.
- **El generador va detrás de un contrato propio** (`generar`, `editar`), igual que los conectores de redes, para poder cambiar de modelo o de servicio sin tocar el resto. El primero que se implementa es GPT Image 2.5.

Cada red pide proporciones distintas (cuadrada, vertical, horizontal). La composición final se produce una vez por proporción a partir de la misma propuesta.

## 9. Análisis de referencias

- Entrada por enlace o por archivo subido (capturas, vídeos, texto).
- Las páginas web públicas se leen directamente. Para publicaciones en redes, la lectura automática depende de lo que cada red permita; la subida manual funciona siempre.
- El análisis de cada referencia se guarda, y el perfil de estilo del cliente se regenera cuando cambian sus referencias.
- El perfil guarda patrones (estructura, ritmo, tipo de gancho), no el contenido original.

## 10. Métricas e informes

1. Una tarea diaria recoge las métricas de las publicaciones recientes y de cada cuenta y las guarda con fecha.
2. Una tarea semanal por cliente reúne los datos de la semana y de la anterior.
3. El agente analista redacta el informe a partir de esas cifras. Las cifras se calculan con código; el agente las interpreta, no las calcula.
4. Según la configuración del cliente, el informe se envía directamente o queda pendiente de revisión.
5. Resend envía el email y se guarda el resultado del envío.

## 11. Seguridad

- Credenciales de redes cifradas en la base de datos; solo las lee el servidor.
- Reglas de seguridad por fila en todas las tablas con `client_id`, con pruebas automáticas que confirmen que un cliente no ve datos de otro.
- El contenido de las referencias se trata como datos, nunca como instrucciones para el agente.
- Registro de quién aprobó cada pieza y cuándo.
- Claves y secretos en variables de entorno, nunca en el repositorio.

## 12. Pruebas

- Pruebas de aislamiento entre clientes.
- Conectores probados contra cuentas de prueba de cada red.
- Conjunto fijo de casos para evaluar a cada agente cuando se cambien sus instrucciones o el modelo.
- Prueba de extremo a extremo: crear cliente, generar texto e imagen, aprobar, publicar en cuenta de prueba, recoger métricas y enviar informe.

## 13. Decisiones pendientes

1. Inngest o Trigger.dev para la cola de tareas.
2. Zona horaria: una por cliente (propuesta) o una para toda la agencia.
3. Cuánto tiempo se conservan las métricas detalladas.
4. Formato del informe: solo email, o email con PDF adjunto.
5. Variante de GPT Image 2.5. La API ofrece dos, `gpt-image-2.5-sunburst` y `gpt-image-2.5-flare`, al mismo precio por token. Se elegirá probando ambas con la marca de un cliente real.
6. Texto y logotipo: superpuestos con código (propuesta actual) o dibujados por el generador. Se decidirá con la misma prueba, según lo bien que GPT Image 2.5 escriba texto y respete un logotipo.

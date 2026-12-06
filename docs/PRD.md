# PRD — IA South Content Creator

Documento de requisitos de producto. Versión 0.2 (borrador para revisar).

## 1. Resumen

IA South Content Creator es una plataforma web de uso interno con la que IA South gestiona el contenido en redes sociales de varios clientes desde un solo sitio. Para cada cliente guarda su identidad de marca, estudia referencias de estilo, redacta los textos, genera las imágenes, planifica y publica el contenido en cinco redes y envía un informe semanal de resultados.

El trabajo lo hacen cinco agentes de IA, cada uno con una función. Las personas de la agencia revisan y aprueban antes de que nada se publique.

## 2. Problema

Llevar las redes de varios clientes obliga hoy a saltar entre herramientas: una para diseñar, otra para programar, otra para medir, y documentos sueltos con la marca de cada cliente. Eso provoca tres problemas:

- El contenido pierde coherencia con la marca porque la identidad no está en el mismo sitio donde se crea.
- Publicar en cinco redes a mano consume horas y produce errores de fecha y formato.
- Los informes a clientes se hacen tarde o no se hacen, porque reunir los datos es tedioso.

## 3. Usuarios

| Usuario | Qué hace en la plataforma |
|---|---|
| Administrador de la agencia | Crea clientes, conecta sus redes, gestiona el equipo y los permisos. |
| Gestor de contenido | Trabaja el día a día de uno o varios clientes: pide contenido a los agentes, lo revisa, lo aprueba y lo programa. |
| Cliente final | Recibe el informe semanal por email. En una fase posterior podrá entrar a aprobar contenido. |

## 4. Objetivos y cómo se miden

| Objetivo | Indicador |
|---|---|
| Reducir el tiempo de producción por cliente | Horas semanales por cliente, antes y después |
| Publicar sin fallos | Porcentaje de publicaciones que salen a su hora (objetivo: 99 % o más) |
| Informar siempre a tiempo | Porcentaje de informes semanales enviados el día fijado (objetivo: 100 %) |
| Mantener la coherencia de marca | Porcentaje de piezas aprobadas sin cambios de marca |

Los valores de partida se medirán con los primeros clientes; hoy no hay datos.

## 5. Alcance

### 5.1 Multi-cliente

- RF-01. Un selector desplegable, visible en toda la aplicación, cambia el cliente activo.
- RF-02. Todo lo que se ve y se hace pertenece al cliente activo: marca, referencias, calendario, contenido, métricas e informes.
- RF-03. Los datos de un cliente nunca son visibles desde otro cliente.
- RF-04. Cada usuario de la agencia ve solo los clientes que tiene asignados.

### 5.2 Ficha de cliente e identidad de marca

- RF-10. Crear un cliente con nombre, web, sector y descripción.
- RF-11. Guardar su identidad: logotipos, paleta de colores, tipografías, tono de voz, palabras que usa y palabras prohibidas.
- RF-12. Rellenar un primer borrador de la identidad a partir de la web del cliente, que el gestor corrige y confirma.
- RF-13. Guardar el público objetivo: quién es, qué problemas tiene, qué objeciones pone y qué lenguaje usa.
- RF-14. Conectar las cuentas del cliente en TikTok, Instagram, Facebook, LinkedIn y YouTube.
- RF-15. Guardar los destinatarios del informe semanal y el día y hora de envío.

### 5.3 Agente analista de estilo

- RF-20. El gestor añade referencias: publicaciones, perfiles de creadores o páginas web, por enlace o subiendo capturas y vídeos.
- RF-21. El agente analiza cada referencia y extrae su estilo: estructura, ganchos, ritmo, formato, recursos visuales, tono y llamadas a la acción.
- RF-22. El agente resume las referencias de un cliente en un «perfil de estilo» reutilizable, que los demás agentes consultan.
- RF-23. El perfil describe patrones, no copia contenido. Ninguna pieza generada reproduce textos, imágenes ni vídeos de terceros.

### 5.4 Agente copywriter

- RF-30. El agente genera los textos de cada pieza: gancho, cuerpo, llamada a la acción y hashtags, adaptados a cada red.
- RF-31. Trabaja a partir del público objetivo, la identidad de marca y el perfil de estilo del cliente.
- RF-32. Aplica marcos de copy reconocidos (AIDA, PAS, antes-después-puente, entre otros) e indica cuál ha usado y por qué.
- RF-33. Entrega varias variantes por pieza para que el gestor elija.
- RF-34. Aprende de los resultados: usa las métricas de publicaciones anteriores para priorizar lo que mejor funciona con ese público.

### 5.5 Agente diseñador de imágenes

- RF-60. El agente genera las imágenes de cada pieza: imagen única, carrusel y portada de vídeo.
- RF-61. Respeta la identidad del cliente: paleta de colores, tipografías, logotipo y estilo visual.
- RF-62. Se apoya en el perfil de estilo del cliente y en el texto ya elegido para la pieza.
- RF-63. Entrega cada imagen en el tamaño y la proporción que pide cada red.
- RF-64. Entrega varias propuestas por pieza; el gestor elige una, pide cambios o sube una imagen propia en su lugar.
- RF-65. Las imágenes pasan por la misma aprobación humana que los textos.
- RF-66. No genera imágenes de personas reales ni reproduce marcas, logotipos u obras de terceros.

### 5.6 Agente de calendario y publicación

- RF-40. Un calendario por cliente muestra las piezas por día, hora y red.
- RF-41. El agente propone un plan de publicaciones para el periodo que se le pida, con las mejores fechas y horas según los datos del cliente.
- RF-42. Toda pieza pasa por estados: borrador, en revisión, aprobada, programada, publicada o fallida.
- RF-43. Solo se publica lo que una persona ha aprobado.
- RF-44. La plataforma publica cada pieza en su red a la fecha y hora fijadas, sin intervención manual.
- RF-45. Si una publicación falla, se reintenta y, si sigue fallando, se avisa al gestor con el motivo.
- RF-46. Redes: TikTok, Instagram, Facebook, LinkedIn y YouTube.

### 5.7 Agente analista de resultados

- RF-50. Cada semana recoge las métricas de las publicaciones y de las cuentas: alcance, impresiones, interacciones, seguidores, clics y reproducciones.
- RF-51. Redacta un informe por cliente: qué se publicó, qué funcionó mejor, qué funcionó peor, comparación con la semana anterior y recomendaciones.
- RF-52. Envía el informe por email a los destinatarios del cliente el día y hora configurados.
- RF-53. El gestor puede revisar el informe antes del envío o dejarlo en envío automático, a elegir por cliente.
- RF-54. Los informes anteriores se pueden consultar en la plataforma.

### 5.8 Fuera de alcance en la primera versión

- Generación de vídeos desde la plataforma. Los vídeos se suben ya hechos.
- Venta o cesión de la plataforma a otras agencias. La primera versión es para uso interno de IA South.
- Publicidad de pago.
- Responder comentarios y mensajes.
- Acceso del cliente final a la plataforma.
- Aplicación móvil.

## 6. Requisitos no funcionales

- RNF-01. Aislamiento estricto de datos entre clientes.
- RNF-02. Las credenciales de las redes se guardan cifradas y nunca se muestran.
- RNF-03. Cada acción de un agente queda registrada: qué hizo, con qué datos y cuánto costó.
- RNF-04. Interfaz en español.
- RNF-05. Cumplimiento del RGPD para los datos personales de usuarios y destinatarios.
- RNF-06. Uso exclusivo de las API oficiales de cada red para publicar y medir.

## 7. Riesgos y dependencias

| Riesgo | Efecto | Mitigación |
|---|---|---|
| Cada red exige revisar y aprobar la aplicación antes de publicar en nombre de terceros | Retrasa semanas la publicación automática | Pedir las aprobaciones al empezar el proyecto; lanzar red por red |
| Las redes limitan lo que se puede leer de perfiles ajenos | El análisis de referencias por enlace puede no funcionar en todas | Admitir siempre la subida manual de capturas y vídeos |
| Una publicación errónea daña la marca del cliente | Pérdida de confianza | Aprobación humana obligatoria |
| Las imágenes generadas no encajan con la marca o salen con texto mal escrito | Más revisión manual de la prevista | Varias propuestas por pieza, aprobación humana y opción de subir una imagen propia |
| La plataforma depende de dos proveedores de IA (Anthropic para los agentes y OpenAI para las imágenes) | Dos cuentas, dos facturas y dos posibles puntos de fallo | Registrar el coste de cada uno por separado; el generador de imágenes se puede sustituir |
| Coste de uso de la IA por cliente | Margen menor del previsto | Registrar el coste por cliente y por agente desde el primer día |

Los requisitos exactos de cada red (permisos, tipos de cuenta, límites) cambian con frecuencia y hay que comprobarlos en su documentación oficial antes de empezar cada integración.

## 8. Fases

| Fase | Contenido |
|---|---|
| 1. Base | Acceso de usuarios, clientes, selector de cliente, identidad de marca |
| 2. Creación | Agente analista de estilo, agente copywriter y agente diseñador de imágenes |
| 3. Publicación | Calendario, aprobación y publicación automática, red por red |
| 4. Medición | Recogida de métricas e informe semanal por email |
| 5. Ampliación | Acceso del cliente final para aprobar, y lo que se decida después |

## 9. Preguntas abiertas

1. ¿Cuántos clientes y cuántas publicaciones por semana se esperan el primer año?
2. ¿El informe semanal va con la marca de IA South, con la del cliente o con ambas?
3. ¿Por qué red se empieza a publicar?

## 10. Decisiones tomadas

| Decisión | Fecha |
|---|---|
| Aprobación humana obligatoria antes de publicar | 2026-12-06 |
| La primera versión genera imágenes; los vídeos se suben ya hechos | 2026-12-06 |
| Uso interno de IA South, al menos de inicio | 2026-12-06 |
| Las imágenes se generan con GPT Image 2.5, de OpenAI | 2026-12-06 |

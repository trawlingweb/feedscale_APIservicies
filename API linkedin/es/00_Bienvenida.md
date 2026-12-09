
# API de LinkedIn de Trawlingweb.com

Bienvenido a la documentación de la API de LinkedIn de Trawlingweb.com. Nuestra API proporciona acceso al repositorio de datos estructurados de **publicaciones públicas de perfiles y páginas de empresa de LinkedIn**. Nuestros sistemas capturan, procesan y estructuran esta información para su consulta bajo demanda, ofreciendo una solución eficaz y personalizada para el monitoreo de la presencia pública en LinkedIn.

## Características Principales:

- **Contratación mediante Planes de créditos**: Contratación del servicio basada en planes de créditos canjeables en número de palabras clave, donde 1 crédito = 1 palabra clave. El cliente escoge la cantidad de créditos que desea contratar, los cuales le permiten crear y monitorear palabras clave dentro de LinkedIn.

* **Palabras clave**: Una Palabra Clave es un término de búsqueda configurado dentro de un "worker". La cantidad de Palabras Clave que puedes registrar depende de los créditos contratados (1 crédito = 1 Palabra Clave). En LinkedIn, las palabras clave son principalmente **identificadores (slugs) de perfil o de página de empresa**, tal y como aparecen en la URL pública (`linkedin.com/in/<slug>` o `linkedin.com/company/<slug>`). Los "workers" usan estas palabras clave para realizar búsquedas sobre las publicaciones indexadas y estructurar datos derivados, que están disponibles para consulta y descarga a través de API REST. Por lo tanto, los workers funcionan como una lista de palabras clave.

  Ejemplos de palabras clave y créditos necesarios para su creación:

| Palabra          | Número de elementos | Créditos necesarios (c1) | Búsqueda ejecutable                                                      |
| ---------------- | ------------------- | ------------------------ | ------------------------------------------------------------------------ |
| itau-uruguay     | 1                   | 1                        | Publicaciones de la cuenta (o que la contienen) con ese slug             |
| ueno-paraguay    | 1                   | 1                        | Publicaciones de la cuenta (o que la contienen) con ese slug             |
| unicef           | 1                   | 1                        | Término exacto en el texto de la publicación o en el nombre de la cuenta |

<br>

- **Acceso Estructurado a Datos de LinkedIn**: Obtén publicaciones públicas de LinkedIn de forma organizada y accesible para análisis y procesamiento posterior.
- **Tecnología de Análisis Avanzada**: Utilizamos sistemas de última generación que garantizan el análisis preciso y actualizado de la información indexada.
- **Almacenamiento y Consulta Bajo Demanda**: Los datos procesados se almacenan en índices mensuales (`linkedin_YYYY_MM`) para permitir consultas rápidas y flexibles según tus necesidades.
- **Versatilidad y Optimización**: Combina la lista de palabras clave del worker con consultas booleanas / Lucene en el parámetro `q=` para refinar resultados sin consumir créditos adicionales.

### Beneficios para Empresas:

- **Monitoreo de Marca Empleadora y Corporativa**: Facilita el seguimiento de lo que publican empresas y perfiles relevantes en LinkedIn (competidores, clientes, directivos, instituciones).
- **Análisis de Sentimiento y Engagement**: Cada publicación incluye métricas de interacción (reacciones y comentarios) que permiten medir el impacto del contenido.
- **Inteligencia Competitiva**: Útil para equipos de comunicación, marketing B2B, reputación y relaciones institucionales que necesitan visibilidad sobre la comunicación profesional de su sector.

Nuestra API de LinkedIn está diseñada para ser una herramienta potente y versátil. Te invitamos a explorar la documentación y descubrir cómo aprovechar al máximo nuestras capacidades de captura y procesamiento de datos de LinkedIn.

---

# Contacto

Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios, por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Soporte Administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte Ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

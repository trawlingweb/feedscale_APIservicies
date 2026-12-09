## ¿Qué es un Worker?

Un **Worker** en TrawlingWeb es una entidad que permite a los usuarios realizar búsquedas automatizadas y específicas sobre las publicaciones indexadas de LinkedIn utilizando Palabras Clave. Estos Workers son configurados por los usuarios para monitorizar, analizar y procesar contenido en tiempo real o en intervalos establecidos.

### Funcionamiento de los Workers

- **Palabras Clave:** Cada Worker está asociado a una o más Palabras Clave. En LinkedIn son típicamente **slugs** de perfil o de página de empresa (por ejemplo `itau-uruguay`), aunque también pueden ser términos que aparezcan en el texto de las publicaciones. Antes de ejecutar la búsqueda, el sistema normaliza cada palabra: elimina `@` y `#`, quita acentos, la convierte a minúsculas y la busca como término exacto.

- **Subtipos:** Cada Worker tiene un `subtype` que indica el origen de las publicaciones que monitoriza: `profiles` (perfiles de persona) o `pages` (páginas de empresa). El subtipo se devuelve al listar los Workers.

- **Créditos:** La cantidad de Palabras Clave que un usuario puede configurar depende del número de créditos disponibles en su cuenta de TrawlingWeb. 1 crédito equivale a 1 Palabra Clave.

- **Rastreos y Resultados:** Una vez configurado, el Worker filtra el flujo continuo de publicaciones indexadas en busca de contenido que coincida con las Palabras Clave. El contenido (texto, autor, fecha, métricas de interacción, etc.) se almacena en índices mensuales `linkedin_YYYY_MM`.

- **Intervalos de Búsqueda:** Los usuarios pueden consultar sus Workers tan a menudo como necesiten, ajustando la frecuencia de las llamadas.

- **Personalización:** Los Workers permiten combinar las Palabras Clave configuradas con consultas booleanas / Lucene adicionales mediante el parámetro `q=`, así como acotar rangos temporales con `ts` y `tsi`.

### Ejemplo de Uso

Una entidad financiera quiere seguir lo que publican en LinkedIn sus competidores directos. Crea un Worker con los slugs de las páginas de empresa de esos competidores. A medida que se indexan nuevas publicaciones, el Worker las devuelve, permitiendo analizar su frecuencia, temática y nivel de interacción.

### Beneficios de Usar Workers en TrawlingWeb

- **Eficiencia:** Automatizan el proceso de búsqueda y monitoreo en LinkedIn.
- **Escalabilidad:** Se puede ajustar la cantidad de Workers y Palabras Clave según las necesidades y los créditos disponibles.
- **Precisión:** Al combinar las Palabras Clave con `q=` en cada llamada, los resultados son altamente relevantes.

# API TWITTER - Mejores Prácticas y Consejos

Para utilizar la API de Twitter, es necesario llamar a una URL de punto final con tu token de acceso privado. Puedes generar la URL de tu llamada en nuestro Testeador Visual de la API, accesible en [https://dashboard.trawlingweb.com/playground](https://dashboard.trawlingweb.com/playground).

## Ejemplo de Llamada

La llamada a la API se construye a partir de la estructura básica:

```
http://twitter.trawlingweb.com/posts/010101010101010101?token=0000000000000000000000000000&q=casa
```

Esta estructura incluye:
* **Subdominio del API de Twitter**: `http://twitter.trawlingweb.com/`
* **IDworker**: `010101010101010101`ejemplo numerico de una ID de worker necesario para el uso de palabras clave de recuperación almacenadas dentro de un worker y credas anteriormente.
* **Token de Acceso (API key)**: `token=0000000000000000000000000000` para validar el uso.
* **Consulta (Q)**: `q=casa` para ejecutar la consulta (que en este caso busca resultados que contengan la palabra casa).

Esta es la estructura mínima para acceder al API de Twitter, pero a partir de aquí pueden utilizarse los parámetros disponibles en esta documentación para precisar y optimizar las consultas según las necesidades del usuario.

## Ejemplo de Salida

A continuación se muestra un ejemplo de salida de una llamada a la API. Esta salida incluye información sobre los resultados restantes, el número total de resultados y la URL para obtener los siguientes resultados.

```
requestLeft 9999999
totalResults 295404987
restResults 295404887
next "http://twitter.trawlingweb.com/posts/010101010101010101?token=0000000000000000000000000000
```


## Uso de las Fechas `published` y `crawled`

TrawlingWeb entrega dos fechas para cada tweet: `published` (fecha de creación) y `crawled` (fecha de indexación). Esto es crucial ya que, al incorporar nuevas secciones, el sistema puede detectar como nuevos tweets que fueron publicados días o incluso meses atrás.

También puede suceder que Twitter modifique su sistema, lo que puede provocar la aparición de tweets antiguos debido a errores o estrategias de SEO. Para evitar o controlar estos sucesos, aconsejamos que los clientes implementen reglas de seguridad en sus sistemas.

### Consejos sobre reglas para garantizar el buen uso de las fechas:

* **Filtros de Fecha**: Establecer filtros para ignorar tweets con fechas de creación muy antiguas.
* **Reglas de Relevancia**: Crear criterios que determinen la relevancia de los tweets en función de su fecha de creación y la fecha de procesamiento.
* **Monitoreo de Cambios**: Supervisar los cambios en el sistema de Twitter para ajustar las reglas de indexación y procesamiento en consecuencia.
* **Alertas y Notificaciones**: Configurar alertas para detectar y notificar la aparición de tweets antiguos, permitiendo una revisión manual si es necesario.

Implementar estas medidas ayuda a nuestros clientes a mantener la integridad y relevancia de los datos procesados por TrawlingWeb.

## Paginación

Cada solicitud a la API de Twitter devuelve un máximo de 100 tweets coincidentes con su consulta. Sin embargo, pueden haber muchos más resultados que coincidan con tus parámetros de filtro. Para consumir todos los datos debes seguir realizando llamadas a la URL indicada en el parámetro **next** de la salida de cada solicitud, hasta que se agoten los resultados.

La URL "next" ya incluye los valores `&ts` y `&tsi` ajustados al punto donde terminó la página anterior. Ambos son marcas de tiempo Unix en milisegundos y se aplican sobre la fecha de indexación (`crawled`).

## Orden y rango de fechas

El orden de los resultados es **fijo**: de viejos a nuevos por fecha de indexación (`crawled`, ascendente). No existen los parámetros `sort` ni `order`; si los envías, se ignoran.

Los parámetros `ts` y `tsi` delimitan el rango sobre `crawled`:

* **`ts`** (inicio): no puede ser anterior a **90 días** respecto a la petición. Si indicas una fecha anterior, o un valor no válido, se usa ese límite de 90 días **sin devolver error**.
* **`tsi`** (fin): por defecto es el momento de la petición y no puede ser futuro.
* Si `ts` es posterior a `tsi`, la API devuelve el error `The time params is out ouf range`.

Ejemplo (tweets indexados entre dos fechas):

`https://twitter.trawlingweb.com/posts/010101010101010101?token=0000000000000000000&q=obama&ts=1719784800000&tsi=1720130400000`

Como el orden es ascendente, la primera página contiene los tweets más antiguos del rango y el "next" avanza hacia los más recientes. Si solo te interesa lo último, acota con un `ts` cercano (por ejemplo, las últimas 48 horas).

## Número de Resultados

Cada llamada devuelve por defecto 100 resultados. Para recibir menos, utiliza el parámetro `size=` con un valor **entre 1 y 99**. Cualquier otro valor (0, negativo, 100 o superior) o la ausencia del parámetro devuelve 100.

### Ejemplos:
* No uso de `size=`: devolverá como máximo 100 resultados si están disponibles.
* `size=1`: devolverá solo un resultado en cada paginación, independientemente de si hay más resultados disponibles.
* `size=20`: devolverá un máximo de 20 resultados en cada paginación, independientemente de si hay más resultados disponibles.

## Mantenimiento Periódico de Fuentes de Datos

El mantenimiento periódico de las fuentes de datos es constante y esencial en TrawlingWeb. Implica una reevaluación integral de cada fuente, lo que a menudo conlleva la incorporación de nuevas secciones para indexar contenido no indexado anteriormente. Contar con las fechas de creación (`published`) y de indexación (`crawled`) permite gestionar estas actualizaciones de manera eficiente.

Al agregar nuevas fuentes de datos a nuestra cobertura, frecuentemente incluimos su historial realizando una indexación inicial profunda de todas sus secciones. Nuevamente, las fechas de creación (`published`) y de indexación (`crawled`) facilitan este proceso.

Ciertas secciones de Twitter, además del contenido cronológico, pueden mostrar contenido no cronológico (como tweets destacados o relacionados) que también indexamos.

### Consideraciones

* **Frecuencia de Indexación**: La frecuencia de indexación de una fuente de datos se determina por las necesidades del cliente, los requisitos funcionales, la cantidad de tweets y la frecuencia de publicación de la fuente.
* **Diferenciación de Fechas**: Diferenciar claramente la fecha de indexación (`crawled`) de la fecha de creación (`published`) permite que los clientes decidan qué tweets incorporar.
* **Filosofía de análisis derivado**: Entregamos datos derivados y metadatos de todos los tweets analizados. El uso final de este análisis lo decide el cliente.

### Tweets Entregados y Descartados

- **Tweets Entregados**: Todos los tweets procesados se entregan al cliente.
- **Tweets Descartados**: Los clientes tienen la opción de descartar tweets según sus criterios y necesidades específicas.

## Sintaxis de Consultas de Lucene

Las APIs de TrawlingWeb permiten realizar consultas que pueden contener operadores booleanos basados en la sintaxis de Lucene, ofreciendo una poderosa herramienta para realizar búsquedas complejas y precisas. La sintaxis de consultas de Lucene está diseñada para ser intuitiva y expresiva.

En la sección 03_consultas encontrarás cómo usar adecuadamente expresiones booleanas y la sintaxis de Lucene.

---

# Contacto
Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios, por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://docs.trawlingweb.com)

**SAC (Soporte Administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte Ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

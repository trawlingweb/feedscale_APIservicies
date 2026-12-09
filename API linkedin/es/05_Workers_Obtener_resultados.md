# API LinkedIn - Método GET /posts

Permite obtener resultados procesados de cada Worker configurado de LinkedIn, o lanzar una búsqueda booleana sobre el conjunto de todos los Workers del cliente.
Se pueden usar delimitadores temporales para acotar el contenido devuelto y consultas booleanas adicionales mediante `q=`.

# Parámetros GET

Consulta de los resultados de un Worker:

```
https://linkedin.trawlingweb.com/posts/{WORKERID}?token={APIKEY}&ts=1518472804000&tsi=1524818189854
```

Búsqueda booleana sobre todos los Workers del cliente (`q` obligatorio):

```
https://linkedin.trawlingweb.com/posts/?token={APIKEY}&q=unicef
```

## Parámetros PATH

| Elemento  | Descripción                                                      |
| :-------- | :--------------------------------------------------------------- |
| protocolo | Puede ser tanto **http** como **https**                          |
| dominio   | Dirección de la API linkedin.trawlingweb.com                     |
| método    | posts                                                            |
| workerid  | WORKERID del Worker a consultar. Se omite en la búsqueda global. |

## Parámetros QUERY

| Parámetro | Descripción                                                     | Default                                               | Ejemplo            |
| :-------- | :-------------------------------------------------------------- | :---------------------------------------------------- | :----------------- |
| token     | APIKEY de acceso del cliente al sistema de TrawlingWeb.         | Valor obligatorio                                     | ?token={APIKEY}    |
| q         | Consulta booleana / Lucene adicional. Obligatoria sin WORKERID. | Vacío                                                 | &q=crisis          |
| ts        | Delimitador temporal inicial. Unix Time en milisegundos         | 1 mes en el pasado a partir de la petición            | &ts=1518472804000  |
| tsi       | Delimitador temporal final. Unix Time en milisegundos           | Fecha de la petición                                  | &tsi=1524818189854 |
| size      | Número máximo de resultados por respuesta                       | 500 (máximo; valores inferiores a 500 se respetan)    | &size=50           |

> Nota: `ts` y `tsi` se refieren a la fecha de captura (`crawled`) y no pueden retroceder más de 1 mes respecto a la fecha actual (si `ts` es anterior, se usa ese límite). Si `ts > tsi` la API devuelve el error `The time params is out ouf range`.

# Respuesta de salida - RESPONSE

## Datos de la publicación

| Campo                | Descripción                                                                      | Buscable | Ordenable |  Tipo   | Formato                        |
| -------------------- | -------------------------------------------------------------------------------- | :------: | :-------: | :-----: | :----------------------------: |
| id                   | Código de identificación asignado por Trawlingweb a cada publicación             |    No    |    No     | Cadena  |                                |
| post_id              | ID de la publicación en LinkedIn                                                 |    No    |    No     | Cadena  |                                |
| url                  | URL pública de la publicación                                                    |    No    |    No     | Cadena  |                                |
| text                 | Texto de la publicación                                                          |    Sí    |    No     | Cadena  |                                |
| published            | Fecha de publicación                                                             |    No    |    Sí     | Fecha   | ISO 8601-UTC                   |
| crawled              | Fecha y hora en que se indexó la publicación                                     |    No    |    Sí     | Entero  | Timestamp UNIX en milisegundos |
| type                 | Tipo de contenido: `post` o `photo`                                              |    No    |    No     | Cadena  |                                |
| media_type           | `Photo` cuando la publicación incluye imagen; `null` si no                       |    No    |    No     | Cadena  |                                |
| media_url            | URL del recurso multimedia                                                       |    No    |    No     | Cadena  |                                |
| content_type         | `post` o `article` (artículo largo)                                              |    No    |    No     | Cadena  |                                |
| text_truncated       | `true` si el texto de la publicación viene recortado                             |    No    |    No     | Booleano|                                |
| entities_url         | URLs presentes en el texto (cadena con array JSON)                               |    No    |    No     | Cadena  |                                |
| subtype              | Origen: `profiles` (persona) o `pages` (página de empresa)                       |    No    |    No     | Cadena  |                                |
| language             | Idioma (puede venir vacío; se enriquece posteriormente)                          |    No    |    No     | Cadena  |                                |

## Datos del autor

| Campo             | Descripción                                                                       | Buscable | Ordenable |  Tipo  |
| ----------------- | --------------------------------------------------------------------------------- | :------: | :-------: | :----: |
| user_name         | Identificador técnico (slug) del perfil o página, p. ej. `itau-uruguay`           |    Sí    |    No     | Cadena |
| user_screen_name  | Nombre visible del perfil o página                                                |    Sí    |    No     | Cadena |
| user_url          | URL pública del perfil o página                                                   |    No    |    No     | Cadena |
| user_icon         | URL del avatar                                                                    |    No    |    No     | Cadena |
| user_followers    | Seguidores (solo disponible en páginas de empresa; 0 en perfiles de persona)      |    No    |    No     | Entero |

## Métricas de interacción

| Campo         | Descripción                                          |  Tipo  |
| ------------- | ---------------------------------------------------- | :----: |
| reactions_num | Reacciones totales (métrica principal en LinkedIn)   | Entero |
| comments_num  | Número de comentarios                                | Entero |

> Otros contadores de interacción compartidos con el resto de redes (`likes_num`, `shares_num`, `love_num`, etc.) se devuelven siempre a 0 en LinkedIn.

## Datos de la petición

| Campo        | Descripción                                                             |  Tipo  |
| :----------- | :---------------------------------------------------------------------- | :----: |
| totalResults | Total de resultados encontrados por la consulta                         | Entero |
| restResults  | Resultados pendientes tras esta página                                  | Entero |
| next         | URL para continuar con la paginación (solo si `restResults` > 0)        | Cadena |

## Ejemplo de respuesta en formato JSON:

```json
{
  "response": {
    "data": [
      {
        "id": "...",
        "post_id": "...",
        "url": "https://www.linkedin.com/posts/...",
        "text": "...",
        "user_name": "itau-uruguay",
        "user_screen_name": "Itaú Uruguay",
        "user_url": "https://www.linkedin.com/company/itau-uruguay",
        "subtype": "pages",
        "type": "post",
        "content_type": "post",
        "text_truncated": false,
        "reactions_num": 120,
        "comments_num": 8,
        "published": "2026-09-03T11:00:04.000Z",
        "crawled": 1788433229465
      }
    ],
    "totalResults": 1234,
    "restResults": 734,
    "next": "https://linkedin.trawlingweb.com/posts/{WORKERID}?token={APIKEY}&ts=...&tsi=..."
  }
}
```

## Errores

| Respuesta                                  | Significado                                                       |
| :----------------------------------------- | :---------------------------------------------------------------- |
| `{"error": "No params"}` (400)             | Falta `token`, `WORKERID` (o `q` en la búsqueda global)           |
| `{"error": "bad_words_syntax"}`            | Las palabras del Worker no generan una consulta válida            |
| `{"error": "search_failed"}`               | Error del motor de búsqueda; reintentar más tarde                 |
| `{"error": "No valid token"}`              | Token no válido                                                   |
| `{"error": "No workers with this ID"}`     | El Worker no existe o no pertenece al token                       |

# Contacto
Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Soporte administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

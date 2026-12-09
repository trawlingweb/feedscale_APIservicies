# API Instagram - Método GET /post

Recupera una o varias **publicaciones** por su identificador, en una sola llamada. Es el complemento natural de `GET /comments`: cada comentario lleva el `parent_post_id` del post al que pertenece, y `GET /post` permite obtener esos posts sin saber qué Worker los capturó.

# Parámetros GET

Veamos la estructura de la consulta de ejemplo:

```
https://instagram.trawlingweb.com/post?token={APIKEY}&post_ids={ID1},{ID2},{ID3}
```

## Parámetros QUERY

| Parámetro | Descripción | Default | Ejemplo |
| :-------- | :---------- | :------ | :------ |
| token     | APIKEY de acceso del cliente al sistema de TrawlingWeb. | Valor obligatorio | ?token={APIKEY} |
| post_ids  | Identificadores de post separados por comas. Hasta **100** por llamada; los repetidos se cuentan una vez. Cada id solo puede contener letras, dígitos y los caracteres `_ . : -` (máx. 128). Se obtienen normalmente del campo `parent_post_id` de `GET /comments` o del campo `id` de `GET /posts`. | Valor obligatorio | &post_ids=3893360753113419201,3893360753113419202 |

No hay parámetros `ts`/`tsi`: la consulta es por identificador y no está limitada a una ventana temporal.

> **Nota — consumo**: cada llamada cuenta como una consulta en tu consumo, con independencia de cuántos ids lleve. Agrupa los ids para reducir el número de llamadas.

# Respuesta de salida - RESPONSE

| Campo        | Descripción | Tipo |
| :----------- | :---------- | :--: |
| data         | Posts encontrados, en el orden en que los pediste. Cada elemento tiene **la misma estructura** que los posts de `GET /posts/{WORKERID}` (ver [05_Workers_Obtener_resultados.md](./05_Workers_Obtener_resultados.md)). | Array |
| notFound     | Ids de la petición para los que no existe ningún post. | Array de String |
| totalResults | Número de posts devueltos en `data`. | Integer |

Un id que no existe **no es un error**: va a `notFound` y el resto se devuelven con normalidad.

## Ejemplo de respuesta en formato JSON:

```json
{
  "response": {
    "data": [
      { "id": "3893360753113419201", "post_id": "3893360753113419201", "...": "..." }
    ],
    "notFound": ["3893360753113419202"],
    "totalResults": 1
  }
}
```

## Errores

| HTTP | Significado |
| :--: | :---------- |
| 400  | Falta `token` o `post_ids`; un id con caracteres no válidos; o más de 100 ids (la respuesta incluye `max`). El mensaje va en el campo `error`. |
| 400  | `No valid token`: el token no existe o no está habilitado para la API de Instagram. |

# Contacto

Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://docs.trawlingweb.com)

**SAC (Soporte administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

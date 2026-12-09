# API LinkedIn - Mejores Prácticas y Consejos

Para utilizar la API de LinkedIn es necesario llamar a una URL de punto final con tu token de acceso privado. Puedes generar la URL de tu llamada en nuestro Testeador Visual de la API, accesible en [https://dashboard.trawlingweb.com/playground](https://dashboard.trawlingweb.com/playground).

## Ejemplo de Llamada

```
https://linkedin.trawlingweb.com/posts/010101010101010101?token=0000000000000000000000000000&q=sostenibilidad
```

* **Subdominio**: `https://linkedin.trawlingweb.com/`
* **Método**: `posts/`
* **IDworker**: `010101010101010101` (ID del worker creado anteriormente).
* **Token de Acceso (API key)**: `token=...`
* **Consulta (q)**: `q=sostenibilidad` — busca, dentro del universo del worker, publicaciones que contengan esa palabra.

A partir de aquí pueden utilizarse `ts`, `tsi` y `size` para precisar la consulta.

## Paginación

Cada solicitud devuelve como máximo `size` resultados (500 como tope). Si hay más, la respuesta incluye `restResults` > 0 y una URL en **next** para continuar. Sigue llamando a `next` hasta que no aparezca.

```
totalResults  1234
restResults   734
next          "https://linkedin.trawlingweb.com/posts/{WORKERID}?token={APIKEY}&ts=1555327617000&tsi=1554076800000"
```

Los resultados se devuelven ordenados por fecha de captura (`crawled`) ascendente; `next` avanza `ts` hasta la última captura recibida.

## Consejos

* **Slugs exactos**: usa el slug tal y como aparece en la URL de LinkedIn (`linkedin.com/company/<slug>`). Es la palabra clave más precisa.
* **Rangos cortos**: para cargas históricas divide el rango en tramos con `ts`/`tsi` en lugar de una única llamada larga. El histórico consultable es de 1 mes.
* **Texto recortado**: si `text_truncated` es `true`, el texto de la publicación está incompleto; la URL (`url`) lleva al contenido íntegro.
* **Métricas**: la métrica de interacción principal es `reactions_num`. `likes_num`, `shares_num` y las reacciones desglosadas (`love_num`, etc.) valen siempre 0.
* **Perfiles vs. páginas**: `user_followers` solo se informa para páginas de empresa (`subtype: pages`).
* **Evita palabras clave demasiado genéricas**: mínimo 4 caracteres, y sin caracteres especiales (ver [04_Workers_Creación](04_Workers_Creación.md)).

# Contacto
Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Soporte administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

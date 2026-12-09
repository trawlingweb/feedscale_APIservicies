# Uso de Consultas Booleanas Básicas en el API de LinkedIn de TrawlingWeb

Las APIs de TrawlingWeb aceptan consultas booleanas combinadas con expresiones de la sintaxis de Lucene. A continuación, mostramos ejemplos prácticos para optimizar tus búsquedas al utilizar la API de LinkedIn.

Estas expresiones solo pueden utilizarse dentro del parámetro `q=` en la llamada a la API.

## Siempre dentro de `q=`
Las consultas booleanas o los parámetros de sintaxis de Lucene siempre deben utilizarse dentro del parámetro `q=`. Los elementos dentro de `q=` constituyen toda la consulta adicional que se adjunta a la llamada a la API. El resultado es: *(palabras clave del Worker) AND (tu `q`)*.

## Operadores Booleanos esenciales AND, OR y NOT

|  Operador   | Uso                                                                                                    |        Ejemplo         |
| :---------: | :----------------------------------------------------------------------------------------------------- | :--------------------: |
| x **AND** y | "**x**" e "**y**" aparecerán en los documentos recuperados.                                            | "banca" AND "hipotecas"|
| x **OR** y  | En los documentos recuperados, aparecerá "**x**", "**y**" o ambos. Se recomienda el uso de paréntesis. | ("banca" OR "seguros") |
|  **NOT** x  | No se recuperarán los documentos que incluyan "**x**".                                                 |      NOT "hipotecas"   |

### Paréntesis

Utiliza paréntesis para encapsular declaraciones OR. Por ejemplo: _(banca OR seguros OR inversión)_

### Comillas

Las comillas deben utilizarse para buscar frases exactas de más de una palabra. Por ejemplo: _"transformación digital"_

> Las comillas se usan dentro de `q=`. En cambio, las palabras clave de un Worker (`words` en `/create`) **no admiten comillas** ni caracteres especiales: ver [04_Workers_Creación](04_Workers_Creación.md).

# Uso de Sintaxis de Consultas de Lucene

1.  **Consulta de Término**: `unicef`

2.  **Consulta de Frase**: `"transformación digital"`

3.  **Consulta con Comodines**: `?` reemplaza un carácter, `*` reemplaza cero o más.

    ```
    - banc?   : (devolvería banco o banca)
    - ciber*  : (ciberseguridad, cibernética...)
    ```

4.  **Operadores Booleanos**: `AND`, `OR`, `NOT`.

    ```
    banca AND "transformación digital"
    banca OR seguros
    banca AND NOT hipotecas
    ```

5. **Consultas Específicas de atributo**: En LinkedIn los campos buscables son `text` (texto de la publicación), `user_name` (slug del perfil o página) y `user_screen_name` (nombre visible).
   ```
   text:"inteligencia artificial"
   user_name:itau-uruguay
   user_screen_name:"Itaú Uruguay"
   ```

   ***Recuerda: las consultas booleanas o de Lucene siempre van dentro de `q=`.***

### Ejemplos útiles de agrupación

```
(banca OR seguros) AND (innovación NOT crisis)
```

### Ejemplos de consultas más utilizadas

* Publicaciones de una página concreta que mencionen "sostenibilidad":

  ```
  user_name:itau-uruguay AND text:sostenibilidad
  ```

* Publicaciones que mencionen "empleo" pero no "despidos":
  ```
  empleo NOT despidos
  ```

* Búsqueda global (sin WORKERID) acotada al universo de tus Workers:
  ```
  https://linkedin.trawlingweb.com/posts/?token={APIKEY}&q=sostenibilidad
  ```

### Caracteres reservados

> Los caracteres reservados de Lucene son: + - = & | > < ! () {} [] ^ " ~ * ? : \ /
> Si necesitas buscarlos literalmente, escápalos con `\` (por ejemplo `url:https\:\/\/www.linkedin.com`).

### Más Información

Consulta el manual de sintaxis de Lucene ([aquí](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html)), que es la base de nuestro motor de búsqueda.

---

# Contacto
Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Soporte administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

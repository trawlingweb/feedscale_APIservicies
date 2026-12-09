# API LinkedIn - Método GET /delete

Si un Worker ya no te sirve, puedes borrarlo y dejar espacio para crear uno nuevo.

# Parámetros GET

```
https://linkedin.trawlingweb.com/delete/{WORKERID}?token={APIKEY}
```

> Nota: el endpoint también admite el método HTTP **DELETE** con la misma estructura.

## Parámetros PATH:

| Elemento  | Descripción                                  |
| :-------- | :------------------------------------------- |
| protocolo | Puede ser tanto **http** como **https**      |
| dominio   | Dirección de la API linkedin.trawlingweb.com |
| método    | delete                                       |
| id        | identificador del Worker a borrar            |

## Parámetros QUERY:

| Parámetro | Descripción                                              | Default           | Ejemplo         |
| :-------- | :------------------------------------------------------- | :---------------- | :-------------- |
| token     | APIKEY de acceso del cliente al sistema de TrawlingWeb.  | Valor obligatorio | ?token={APIKEY} |

# Respuesta de salida - RESPONSE

## Status 200

| Campo  | Descripción                          |  Tipo  |
| ------ | ------------------------------------ | :----: |
| worker | Identificador del Worker borrado.    | Cadena |
| msg    | Descripción indicando acción exitosa | Cadena |

```json
{
  "response": {
    "worker": "...",
    "msg": "deleted"
  }
}
```

## Status 400

```json
{
  "error": "..."
}
```

# Edición de Workers

La API de LinkedIn no dispone de un método de edición. Para modificar las palabras de un Worker, bórralo y créalo de nuevo con [POST /create](04_Workers_Creación.md).

# Características de los Workers

Los datos indexados se almacenan en índices mensuales `linkedin_YYYY_MM`. Eliminar un Worker destruye su configuración; los resultados dejan de ser consultables a través de él. Al eliminarlo, el contador de Workers disponibles se libera para crear otro.

# Contacto
Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Soporte administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

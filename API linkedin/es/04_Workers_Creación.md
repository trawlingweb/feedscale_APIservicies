# API LinkedIn - Método POST /create

Permite crear nuevos Workers con sus palabras.

# ¿Qué es un Worker?

Un Worker en TrawlingWeb es una entidad configurada por el usuario para realizar búsquedas específicas sobre las publicaciones indexadas de LinkedIn utilizando Palabras Clave, basadas en los créditos contratados (1 crédito = 1 Palabra Clave).

## Creación y Configuración de Workers

El usuario puede crear y definir los términos de búsqueda para cada Worker directamente en el dashboard ([https://dashboard.trawlingweb.com/workers](https://dashboard.trawlingweb.com/workers)) o utilizando el método proporcionado por la API. Una vez creado un Worker, este comienza a filtrar el flujo de publicaciones indexadas según sus palabras clave.

# Parámetros POST

Veamos la estructura de la consulta de ejemplo:

```
https://linkedin.trawlingweb.com/create/?token={APIKEY}
```

## Parámetros PATH:

| Elemento  | Descripción                                  |
| :-------- | :------------------------------------------- |
| protocolo | Puede ser tanto **http** como **https**      |
| dominio   | Dirección de la API linkedin.trawlingweb.com |
| metodo    | create                                       |

## Parámetros QUERY:

| Parámetro | Descripción                                              | Default           | Ejemplo         |
| :-------- | :------------------------------------------------------- | :---------------- | :-------------- |
| token     | APIKEY de acceso del cliente al sistema de TrawlingWeb. | Valor obligatorio | ?token={APIKEY} |

## Parámetros BODY:

| Parámetro   | Descripción                            | Default           | Límites                                                   |
| :---------- | :------------------------------------- | :---------------- | :-------------------------------------------------------- |
| description | Descripción que ha de tener el Worker. | Valor obligatorio | Cadena de texto                                           |
| words       | Palabras de búsqueda.                  | Valor obligatorio | El número de palabras no ha de superar el límite acordado |

### Estructura del parámetro words

El parámetro `words` debe enviarse como un **array JSON** de cadenas de texto, donde cada elemento representa una Palabra Clave.

**Reglas de validación de cada palabra:**

* Mínimo **4 caracteres**.
* Solo se admiten letras (A-Z, a-z, ñ, ç), dígitos, espacios y los caracteres `# @ _ . -`.
* Una palabra con otros caracteres (por ejemplo comillas o paréntesis) se rechaza con error `This word contains invalid characters`.

### Ejemplo de body en formato JSON:

```json
{
    "description": "Competidores bancarios",
    "words": [
        "itau-uruguay",
        "ueno-paraguay"
    ]
}
```

En este ejemplo, el Worker se crea con 2 Palabras Clave. Cada elemento del array `words` consume 1 crédito.

# Respuesta de salida - RESPONSE

## Status 200 - Datos del retorno

| Campo  | Descripción                          |  Tipo  |
| ------ | ------------------------------------ | :----: |
| worker | Identificador del Worker creado.     | Cadena |
| msg    | Descripción indicando acción exitosa | Cadena |

```json
{
  "response": {
    "worker": "...",
    "msg": "created"
  }
}
```

## Status 400 - Datos del retorno

| Campo | Descripción           |  Tipo  |
| ----- | --------------------- | :----: |
| error | Descripción del error | Cadena |

```json
{
  "error": "..."
}
```

Errores habituales: `No params` (faltan `token`, `description` o `words`), palabra con caracteres no válidos, token no válido o límite de palabras superado.

# Contacto
Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Soporte administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

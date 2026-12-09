# API LinkedIn - Método GET /workers

Permite obtener los Workers configurados por el usuario y los datos de los mismos.

# Parámetros GET

```
https://linkedin.trawlingweb.com/workers/?token={APIKEY}
```

## Parámetros PATH:

| Elemento  | Descripción                                  |
| :-------- | :------------------------------------------- |
| protocolo | Puede ser tanto **http** como **https**      |
| dominio   | Dirección de la API linkedin.trawlingweb.com |
| metodo    | workers                                      |

## Parámetros QUERY:

| Parámetro | Descripción                                             | Default           | Ejemplo         |
| :-------- | :------------------------------------------------------ | :---------------- | :-------------- |
| token     | APIKEY de acceso del cliente al sistema de TrawlingWeb. | Valor obligatorio | ?token={APIKEY} |

# Respuesta de salida - RESPONSE

## Datos de cada Worker

| Campo       | Descripción                                                     |  Tipo  |   Formato    |
| ----------- | --------------------------------------------------------------- | :----: | :----------: |
| id          | Código de identificación del Worker                             | Cadena |              |
| type        | Tipo de Worker (`linkedin`)                                     | Cadena |              |
| subtype     | Subtipo: `profiles` (personas) o `pages` (páginas de empresa)   | Cadena |              |
| description | Descripción establecida por el usuario                          | Cadena |              |
| words       | Palabras de búsqueda (array)                                    | Array  |              |
| created_at  | Fecha de creación del Worker                                    | Fecha  | ISO 8601-UTC |
| status      | Estatus de actividad del Worker ( 1 running , 0 stopped )       | Entero |              |

## Datos generales

| Campo       | Descripción                   |  Tipo  |
| ----------- | ----------------------------- | :----: |
| workersLeft | Número de Workers disponibles | Entero |
| limit       | Número de Workers máximos     | Entero |

## Ejemplo de respuesta en formato json:

```json
{
  "response": {
    "workers": [
      {
        "id": "...",
        "type": "linkedin",
        "subtype": "pages",
        "description": "Competidores bancarios",
        "words": ["itau-uruguay", "ueno-paraguay"],
        "counter": 0,
        "created_at": "...",
        "status": 1
      }
    ],
    "workersLeft": 10,
    "limit": 20
  }
}
```

Si el token no es válido, la respuesta contiene `{"response": {"error": "No valid token"}}`.

# Contacto
Si tienes alguna pregunta, necesitas asistencia, contratar o ampliar tus servicios por favor contacta con nosotros.

**SAT (Soporte Técnico):**
* [Correo SAT](mailto:support@trawlingweb.com)
* [Documentación Oficial](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Soporte administrativo):**
* [Correo SAC](mailto:gestion@trawlingweb.com)

**Sales (Soporte ventas):**
* [Correo Ventas](mailto:sales@trawlingweb.com)

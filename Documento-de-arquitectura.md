Este documento describe la estructura y los alcances del _Chatbot Stock_ que es una aplicación web que permite a los usuarios consultar los precios de las acciones utilizando el símbolo bursátil.

## Alcances

**Backend**

* Endpoint de comunicación Chatbot-Servidor [Estructura propuesta](https://github.com/bboytoom/Chatbot-Stock/wiki/Documento-de-arquitectura/_edit#endpoint-de-comunicaci%C3%B3n-chatbot-servidor)
    - Esto implica crear un endpoint de tipo *POST* para la comunicación entre la interfaz del *chatbot* y los recursos del servidor.
    - El endpoint debe recibir el símbolo bursátil así como un identificador del usuario para tener una relación al momento de guardar la data.
    - El endpoint debe responder con la información del precio de la acción
    - El endpoint debe responder con los siguientes status HTTP
        - Si la petición de inserción es correcta debe responder con el código de HTTP *201*
        - Si el símbolo bursátil no existe debe responder con el código HTTP *204*
        - Si el identificador no existe debe de responder con el código HTTP *404*
        - Si los datos de la inserción no son correctos debe responder el código de HTTP 422
        - Si el servidor falla debe responder con el código HTTP 5xx*

* Endpoint para la gestión de la información del usuario [Estructura propuesta](https://github.com/bboytoom/Chatbot-Stock/wiki/Documento-de-arquitectura/_edit#endpoint-para-la-gesti%C3%B3n-de-la-informaci%C3%B3n-del-usuario)
    - Esto implica crear dos endpoints uno de tipo *POST* y otro de tipo *GET*
        - El endpoint de tipo *POST* debe recibir el identificador que se genera desde el navegador del usuario y así poder identificar de que usuario pertenece la data recolectada
            - El identificador se decidió que debe ser un *UUID* dado que es un identificador estándar
            - Ademas del identificador se debe enviar el nombre del usuario para empezar la interacción con el *chatbot*
                - El nombre del usuario debe ser alfanumérico sin espacios y un máximo de 25 caracteres
            - El endpoint debe de responder el estado donde se encuentra el usuario con la interacción del chatbot
            - El endpoint debe responder con los siguientes status HTTP
                - Si la petición de inserción es correcta debe responder con el código de HTTP *201*
                - Si los datos de la inserción no son correctos debe responder el código de HTTP 422
                - Si por alguna razón la interfaz web enviá un identificador repetido debe de responde con el siguiente código  HTTP *409*
        - El endpoint de tipo *GET* debe de responder el  nombre y el estado de la interacción con el usuario
            - El endpoint debe responder con los siguientes status HTTP
                - Si la petición es correcta debe responder con código  HTTP 200
                - Si el identificador no existe debe de responder con el código HTTP *404*

* Endpoint de extracción de precios almacenados por el usuario [Estructura propuesta](https://github.com/bboytoom/Chatbot-Stock/wiki/Documento-de-arquitectura/_edit#endpoint-de-extracci%C3%B3n-de-precios-almacenados-por-el-usuario)
    - Esto implica crear un endpoint de tipo GET para extraer el historial de los precios asi como tener la habilidad de poder  filtrar el historial con el símbolo bursátil
        - El endpoint debe responder con los siguientes status HTTP
            - Si la petición es correcta debe responder con código  HTTP 200
            - Si el identificador no existe debe de responder con el código HTTP *404*
    - Este endpoint es importante debido a que es necesario para generar los gráficos del usuario

* Extracción de los precios de las acciones de la fuente principal
    - Se necesita un helper para leer el CSV que se obtiene de la petición a stooq
    - Para mejorar el trato del CSV se propone pasar la información del CSV a un objeto pero facilitar el manejo



### Persistencia de datos

**Base de datos** [Diagrama entidad relación](https://github.com/bboytoom/Chatbot-Stock/wiki/Documento-de-arquitectura/_edit#esquema-de-datos)

El motor de base de datos seleccionado para implementar dentro del proyecto es *MySql* debido a su compatibilidad con *SQLAlchemy* que es nuestro herramienta que utilizaremos para acceder y gestionar a los datos de nuestro sistema, asi mismo, decidimos utilizar *MySql* por la gran cantidad de recursos que existe en internet y su estabilidad.

**Esquema de datos**

La base de datos contiene 2 tablas donde se almacenan las peticiones de diferentes usuarios

- Tabla users
    - *web_identifier:* Un identificador único de la sesión web del usuario.
        - Este identificador es proporcionado desde el navegador del usuario, debido a que no es requerido un *UUID* que se genere de forma automática en cada inserción
        - La columna  es un uuid
    - *name:* El nombre del usuario.
        - la columna es un varchar de 25 caracteres
    - *onboarding*: Es el estado que se obtiene después de la interacción con el usuario
        - La columna  es un enum
        - Datos aceptados dentro del campo
            - ONBOARDING_STEP_ONE
            - ONBOARDING_STEP_TWO
    - *status:* El estado actual que se encuentra el usuario.
        - La columna es un booleano
    - *created_at:* La fecha y hora de creación del registro.
        - La columna es datetime
    - *updated_at*: La fecha y hora de la última actualización del registro.
        - La columna es datetime

- Tabla users historical stock price
    - *uuid:* Un identificador único para cada registro de precio.
    - *web_identifier_uuid:* Referencia del userio
    - *symbol_stock:* El símbolo bursátil de la acción.
        - La columna es un varchar de 20 caracteres
    - *open_price:* El precio de apertura de la acción.
        - La columna es un flotante (4, 3)
    - *high_price:* El precio máximo alcanzado de la acción.
        - La columna es un flotante (4, 3)
    - *low_price:* El precio mínimo alcanzado de la acción.
        - La columna es un flotante (4, 3)
    - *close_price:* El precio de cierre de la acción.
        - La columna es un flotante (4, 3)
    - *date_stock:* D*ía* en la que ce cerro el mercado.
        - La columna es un flotante (4, 3)
    - *time_stock:* Hora en la que ce cerro el mercado.
        - La columna es un flotante (4, 3)
    - *created_at:* La fecha y hora de creación del registro.
        - La columna es datetime
    - *updated_at:* La fecha y hora de la última actualización del registro.
        - La columna es datetime

## Anexos

### Endpoint de comunicación Chatbot-Servidor

```
URL: POST {{base_url}}/api/v1/users/{{web_identifier}}/stock-history
```

```json
{
    "symbol_stock": "AAPL"
}
```

```json
{
    "close_price": 173.75,
    "date_stock": "2023-10-02",
    "high_price": 174.3,
    "low_price": 170.93,
    "open_price": 171.22,
    "symbol_stock": "AAPL",
    "time_stock": "22:00:13"
}
```

### Endpoint para la gestión de la información del usuario

```
URL: POST {{base_url}}/api/v1/users
```

```json
{
    "web_identifier": "7142021f-6bf4-467c-bc32-8ea258dd058f",
    "name": "blisa"
}
```

```json
{
    "onboarding": "ONBOARDING_STEP_TWO"
}
```

```
URL: GET {{base_url}}/api/v1/users/{{web_identifier}}
```

```json
{
    "name": "blisa",
    "onboarding": "ONBOARDING_STEP_ONE"
}
```

### Endpoint de extracción de precios almacenados por el usuario

```
URL: GET {{base_url}}/api/v1/users/{{web_identifier}}
URL: GET {{base_url}}/api/v1/users/{{web_identifier}}/stock-history?symbol_stock=AAPL
```

```json
{
    "data": [
        {
            "close_price": 171.21,
            "date_stock": "2023-09-29",
            "high_price": 173.07,
            "low_price": 170.341,
            "open_price": 172.02,
            "symbol_stock": "AAPL",
            "time_stock": "22:00:15"
        }
    ]
}
```

### Esquema de datos

![Esquema de datos](https://github.com/bboytoom/Chatbot-Stock/blob/master/utilities/images/data_schema.png)



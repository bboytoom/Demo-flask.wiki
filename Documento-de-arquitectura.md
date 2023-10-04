Este documento describe la estructura y los alcances del _Chatbot Stock_ que es una aplicación web que permite a los usuarios consultar los precios de las acciones utilizando el símbolo bursátil.

## Alcances

**Backend**

* Endpoint de comunicación Chatbot-Servidor [Estructura propuesta](https://github.com/bboytoom/Chatbot-Stock/wiki/Documento-de-arquitectura/_edit#anexos)
    - Esto implica crear un endpoint de tipo *POST* para la comunicación entre la interfaz del *chatbot* y los recursos del servidor.
    - El endpoint debe recibir el símbolo bursátil así como un identificador del usuario para tener una relación al momento de guardar la data.
    - El endpoint debe responder con la información del precio de la acción
        - Si la petición de inserción es correcta debe responder con el código de HTTP *201*
        - Si el símbolo bursátil no existe debe responder con el código HTTP *204*
        - Si el identificador no existe debe de responder con el código HTTP *404*
        - Si por alguna razón la interfaz web enviá un identificador repetido debe de responde con el siguiente código  HTTP *409*
        - Si el servidor falla debe responder con el código HTTP 5xx

## Anexos

**Endpoint de comunicación Chatbot-Servidor**
```
{{base_url}}/api/v1/users/{{web_identifier}}/stock-history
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
 
Chatbot Stock es un aplicación web permite a los usuarios consultar los precios de multiples acciones utilizando un símbolo bursátil.

## Requerimientos

* Obtener el precio de las acciones del mercado de valores a través de una interfaz web
    - El sistema debe ser capaz de adquirir el ultimo precio de la acción requerida utilizando su símbolo bursátil.
    - El precio de la acción se debe de obtener a través de un formulario que actuara como nuestro _chatbot_
* Generar un historial de los precios consultados por el usuario
    - El sistema debe de poder almacenar los precios de las acciones consultadas para que el usuario pueda tener un seguimiento de los variaciones en precios.
    - El sistema debe tener la habilidad filtrar los registros guardados utilizando el símbolo bursátil de la acción.
    - El sistema debe de mostrar siempre las ultimas 10 consultas realizadas por el usuario
* Gráficos de la variación de los precios
    - El sistema debe ser capaz de generar un gráfico de lineas que representen la variación del precio


## Recursos

* Stood: Es un sitio web que ofrece información financiera y datos relacionados con el mercado de valores
* Endpoints para obtener los precios de las acciones
    - [https://stooq.com/q/l/?s={STOCK_CODE}.us&f=sd2t2ohlcv&h&e=csv](https://stooq.com/q/l/?s=%7BSTOCK_CODE%7D.us&f=sd2t2ohlcv&h&e=csv)

**NOTA**: Para este proyecto vamos a utilizar el endpoint con el parámetro donde especificamos el tipo de respuesta que en este caso es CSV


## Reglas de negocio

**Obtener el precio de las acciones del mercado de valores a través de una interfaz web**

* Interfaz para la solicitud del símbolo bursátil
    - Cuando el usuario ingrese a nuestra aplicación web, se le presentará un formulario donde podrá introducir el símbolo bursátil de su preferencia.
* Primera Interacción del _Chatbot_ con el usuario:
    - En la primera interacción con el usuario, el _chatbot_ realizará dos preguntas:
        - Hola ¿Como te llamas?
        - Hola {nombre_de_usuario} ¿Que precio de acción necesitas el día de hoy?
    - Si el usuario responde a la primera pregunta, esta ya no se presentará en las interacciones siguientes, a menos que el usuario borre la caché del navegador o datos persistentes.
    - En caso de que el usuario no proporcione un nombre, el _chatbot_ no podrá continuar la interacción.
    - Si el usuario ingresa cualquier cadena de caracteres, el _chatbot_ la considerará como su nombre.
* Segunda pregunta (Una vez por sesión)
    - La segunda pregunta solo se mostrará una vez por sesión.
    - Si el usuario introduce un símbolo bursátil después de la primera pregunta del _chatbot_, la segunda pregunta no se repetirá en consultas posteriores.
    - Si el usuario ingresa un símbolo bursátil no válido, el _chatbot_ responderá con la siguiente frase: "¡Ups! No hemos encontrado la acción que buscas. Por favor, inténtalo nuevamente con otro símbolo.”
* Presentación de los precios a la solicitud del usuario
    - El _chatbot_ mostrará los precios de las acciones en el siguiente formato:
        - Símbolo bursátil + Valor de entrada + Valor alto + Valor bajo + Valor de cierre + Date time del precio
* Restricción del formulario de _chatbot_
    - El formulario solo aceptará caracteres alfanuméricos sin espacios, con una longitud mínima de 2 caracteres y una máxima de 20 caracteres.

**Generar un historial de los precios consultados por el usuario**

* Visualización del historial
    - El usuario tendrá la capacidad de ver un historial de las últimas 10 consultas realizadas. Este historial estará disponible a lado derecho del _chatbot_.
* Filtro por símbolo bursátil
    - El usuario tendrá la opción de filtrar el historial por símbolo bursátil. Esto permitirá al usuario buscar consultas específicas relacionadas con un símbolo determinado.
    - Solo se podrá insertar un símbolo bursátil a la vez para realizar el filtro
* Persistencia de datos
    - Si el usuario cierra la pestaña de la aplicación web sin borrar la información persistente del navegador, podrá acceder a su historial de consultas que a realizado
* Los campos que debe tener el historial son los siguiente
    - symbol_stock
    - open_price
    - high_price
    - low_price
    - close_price
    - date_stock
    - time_stock
* Respuesta de la búsqueda en el historial
    - Si el usuario introduce un símbolo bursátil en el campo de búsqueda del historial y no se encuentra ninguna coincidencia, el historial mostrará un mensaje de respuesta como: "¡Ups! No se encontraron registros relacionados con la búsqueda".

**Gráficos de la variación de los precios**

* Grafico de linea y pastel
    - Para poder generar un gráfico, es necesario que existan al menos 2 consultas registradas para un símbolo bursátil específico.
    - Para iniciar la generación del gráfico, el usuario deberá hacer clic en el botón denominado "Generar Gráfico".
    - Este botón estará ubicado junto al campo de búsqueda en el historial, para facilitar el acceso.
    - El grafico debe estar relacionado con la búsqueda del historial
    - El grafico de pastel se genera por default
        - Se genera con el numero de peticiones por símbolo bursátil

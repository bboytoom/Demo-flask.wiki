Chatbot Stock es un aplicación web permite a los usuarios consultar los precios de multiples acciones utilizando un símbolo bursátil.

## Requerimientos

* Obtener el precio de las acciones del mercado de valores a través de una interfaz web
    - El sistema debe ser capaz de adquirir el ultimo precio de la acción requerida utilizando su símbolo bursátil.
    - El precio de la acción se debe de obtener a través de un formulario que actuara como nuestro chatbot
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




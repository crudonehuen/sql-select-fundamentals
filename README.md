# sql-select-fundamentals

Paso 3: Documentá en README.md Tu archivo README debe responder las siguientes dos preguntas de forma clara y con ejemplos:

1 - ¿Por qué es mala práctica usar SELECT * en producción? Mencioná al menos dos razones concretas (rendimiento, mantenibilidad, seguridad).

Es una mala práctica porque, al estar en producción, SELECT * obliga al sistema a "movilizar" datos que no se utilizan en su totalidad, y lo expone a una alta vulnerabilidad en torno a posibles cambios en la base de datos en el futuro. El costo de indicarle al sistema que nos traiga todas las columnas de la tabla implica un deterioro en el rendimiento de la BD. 
En cuánto a seguridad, si "acostumbramos" a los programas que trabajan con la BD a esperar toda la información en un orden predeterminado, ante algún posible cambio, fallarán. A su vez, si quisiéramos agregar datos sensibles como contraseñas o claves, esa columna también se expondrá y viajará cuando hagamos el SELECT *.


2 - ¿Por qué son importantes los alias para un stakeholder no técnico? Explicá con un ejemplo concreto cómo un alias transforma total_amount en algo que cualquier persona del área de finanzas puede interpretar directamente.

Porque sirven para traducir el criterio de las columnas que fueron creadas por un técnico y otorga la posibilidad al no técnico de interpretar de manera más sencilla los datos que contiene esa BD.  
Si parte del staff de finanzas no posee vocabulario técnico, el data analyst puede, a través del alias, darle significado a una columna que intenta demostrar cantidades totales y está descripta como total_amount, para convertirla en cantidad_total, y ser interpretada y entendida de mejor manera. 



Challenge 1 - Telecom X
Buenas, acá les dejo lo que hice para ordenar los datos de Telecom X y entender por qué la gente se está yendo.

¿Qué le hice a los datos?
Desarmé la base de datos: La info venía toda apretada en columnas raras, así que tuve que encontrar la forma de ponerlas en columnas normales y encontré json_normalize.

Nombres faciles: Pasé todo a minúscula y cambié los puntos por guiones bajos.

Arreglé los números: Las columnas de los precios venían como texto, así que las pasé a números con pd.to_numeric para poder sacar promedios.

Limpieza: Borré los datos que estaban mal en la columna de bajas para que los gráficosno tire errores.

Lo que encontré.
Los contratos cortos: Casi el 42.7% de los que pagan mes a mes se dan de baja.

El cheque electrónico: El 45% de los que pagan así terminan cancelando el servicio

Los nuevos clientes: La mayoría de las bajas pasan cuando el cliente lleva poquito tiempo en la empresa.

Sugerencias.
Darle algun beneficio a los que pagan mes a mes para que pasen a un plan anual.

Tratar de que la gente use menos el cheque electrónico y pase a pagar por débito automático.

Prestar mas atencion a los nuevos clientes para asegurar que se queden. 

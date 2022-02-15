## Documentación para narrar a un equipo de trabajo

### Generalidades sobre la base de datos

Los datos de la base estudiada son recolectados a través de la iniciativa "Ask a Manager": https://www.askamanager.org/2021/04/how-much-money-do-you-make-4.html la cual nos habla de los sueldos que tienen profesionales en diferentes disciplinas (principalmente en Estados Unidos). Los datos resultado de dicha encuesta son alojados en un Google Sheets público que se actualiza constantemente: https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792. Dicho archivo es el que estaremos utilizando como insumo para la exploración, modelado y visualizaciones básicas.

### Variables en base de datos original

A continuación se listan las variables de la base de datos original. Se muestra el tipo de datos de cada variable y una breve descripción. 

| Nombre | Tipo | Descripción |
|---|---|---|
Timestamp | Text | Fecha y hora de registro de la encuesta |
How old are you? | Text | Rango de edad al que pertenece el encuestado |
Industry | Text | Área de la industria a la que pertenece el encuestado |
Job title | Text | Cargo que desempeña el encuestado |
Additional context on job title | Text | Información complementaria relacionada al cargo del encuestado |
Annual salary | Number | Salario anual reportado por el encuestado |
Other monetary comp | Number | Monto en concepto de compensaciones reportado por el encuestado |
Currency | Text | Moneda del salario y compensaciones reportadas |
Currency - other | Text | Información complementaria relacionada a la moneda |
Additional context on income | Text | Información complementaria relacionada a los ingresos reportados |
Country | Text | País de residencia del encuestado |
State | Text | Estado de residencia del encuestado |
City | Text | Ciudad de residencia del encuestado |
Overall years of professional experience | Text | Años de experiencia laboral totales del encuestado |
Years of experience in field | Text | Años de experiencia en el cargo reportado |
Highest level of education completed | Text | Nivel de educación más alto alcanzado por el encuestado |
Gender | Text | Género del encuestado |
Race | Text | Etnia del encuestado |

### Variables luego de modeladas
A continuación se listan las variables luego de modeladas, es decir, luego depuradas y adecuadas para realizar un mejor ejercicio exploratorio y de generación de visualizaciones.

| Nombre | Tipo | Descripción |
| --- |---|---|
Timestamp | Text | Fecha y hora de registro de la encuesta |
Age | Text | Rango de edad al que pertenece el encuestado |
Industry | Text | Área de la industria a la que pertenece el encuestado |
Job Title | Text | Cargo que desempeña el encuestado |
Job Title Context | Text | Información complementaria relacionada al cargo del encuestado |
Salary | Number | Salario anual reportado por el encuestado (en monea original). Este campo se depuró de caracteres no numéricos. |
Compensations | Number | Compensaciones reportadas por el encuestado (en moneda original). Este campo se depuró de caracteres no numéricos. |
Income Context | Text | Información complementaria relacionada a los ingresos reportados |
Country | Text | País de residencia del encuestado. Los valores de este campo fueron depurados y unificados usando expresiones regulares. |
State | Text | Estado de residencia del encuestado |
City | Text | Ciudad de residencia del encuestado |
Overall Experience | Text | Años de experiencia laboral totales del encuestado |
Field Experience | Text | Años de experiencia en el cargo reportado por el encuestado|
Education | Text | Nivel de educación más alto alcanzado por el encuestado |
Gender | Text | Género del encuestado |
Race | Text | Etnia del encuestado |
Currency | Text | Moneda de salario y compensaciones. Este campo es resultado de combinar los campos originales "Currency" y "Currency - other" depurando y unificando nombres |
TRM | Text | Tasa de cambio para convertir el salario y compensaciones a Pesos Colombianos (COP). Este campo proviene de un archivo complementario el cual se generó de manera manual.
Salary COP | Number | Salario anual convertido a COP con base en TRM |
Compensations COP | Number | Compensaciones convertida a COP con base en TRM |
Total Salary COP | Number | Salario y compensaciones en COP. Esta variable se calcula desde la visualización. |

### Descripción de pasos para actualizar los datos y aplicar el modelado diseñado

El siguiente notebook escrito en Python describe el paso a paso seguido para explorar la data original y depurarla hasta llevarla al punto deseado, es decir, hasta obtener los campos descritos en el punto anterior. La idea de elaborar un notebook es poder contar con un documento autocontenido que pueda ser compartido y evolucionado por cualquiera a través del tiempo, garantizando que toda la información relacionada a los cambios sobre la fuente de datos queda en un único lugar.

Mejoras identificadas para una segunda iteración sobre el notebook:
* Depurar y unificar los nombres de las ciudades, usando una estrategia similar a la usada para la variable Country
* Agregar un correlativo a los valores de las variables Age y Experience para que el ordenamiento sea más legible en las visualizaciones
* Cambiar los nulos (data faltante) por valores genéricos para las variables que aplique
* Ampliar la base de datos de TRM para más monedas

Enlace a notebook: https://github.com/carlitoscanas/miad-vys/blob/main/semana-2/VYS%20-%20S3%20-%20Modelado%20de%20datos.ipynb

Enlace a tabla TRM: https://github.com/carlitoscanas/miad-vys/blob/main/semana-2/TRM%20to%20COP.csv

### Dashboard exploratorio

En el siguiente enlace se encuentra un tablero con visualizaciones básicas sobre los resultados de la encuesta, con el objetivo de echar una primera mirada a los datos, que nos permita sentar las bases para poder hacer preguntas sobre el fenómeno estudiado.

Enlace a tablero: https://datastudio.google.com/reporting/c842fb55-0a3d-483b-9849-1d1d06a4b76f
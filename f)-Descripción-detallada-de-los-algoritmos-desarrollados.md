CLIENTE
-----
Para el cliente simplemente se utilizaron los comandos de consola y se hicieron consultas GET/POST/PUT al REST API.
Además se creo una lista de archivos para cada repositorio para hacer las comparaciones necesarias.


REST API
-----
El REST API se desarrollo mediante Spring con Java Maven haciendo la conexión con una base de datos de mysql.  
En esta base de datos se tienen 3 tablas:

**repositories:** id, name  
**File:** idFile, name, content, date, idCommit  
**commits:** idCommit, message, date, idRepository  
  
Como se puede observar, las tablas se relacionan, de esta manera mediante controlladores CRUD implementados mediante interfaces DAO en el REST API se maneja la base de datos.

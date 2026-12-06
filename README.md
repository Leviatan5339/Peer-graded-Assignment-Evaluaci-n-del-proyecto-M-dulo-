Red de bicicletas - Modulo 2 (MongoDB y Mongoose)

Servidor Express con un mapa de Merida, Yucatan, y una API REST para administrar bicicletas. En este modulo el modelo de bicicleta deja de vivir en memoria y se guarda en una base local de MongoDB llamada "red_bicicletas", conectada con Mongoose.

Requisitos
- Node.js 18 o superior
- MongoDB Community Server corriendo en local (mongodb://127.0.0.1:27017)
- MongoDB Compass (opcional, para ver las colecciones)

Instalacion
1. npm install

Ejecucion
- npm start        levanta el servidor con node
- npm run devstart levanta el servidor con nodemon
Al iniciar se conecta a mongodb://127.0.0.1:27017/red_bicicletas y, si la coleccion esta vacia, agrega 2 bicicletas cerca del centro del mapa.
El servidor queda en http://localhost:3000

Pruebas (Jasmine)
- npm test
Las pruebas usan una base aparte llamada "testdb" que se borra al terminar.
- spec/models/bicicleta_test.spec.js    pruebas del modelo con persistencia
- spec/api/bicicleta_api_test.spec.js   pruebas de cada operacion de la API (GET, create, update, delete)

Modelo (models/bicicleta.js)
Campos: code (numero unico), color, modelo y ubicacion ([latitud, longitud]).
Metodos: createInstance, allBicis, add, findByCode, removeByCode.

API (probar con Postman; hay una coleccion en postman/red_bicicletas.postman_collection.json)
- GET    /api/bicicletas          lista las bicicletas
- POST   /api/bicicletas/create   crea una bicicleta
- POST   /api/bicicletas/update   actualiza una bicicleta
- DELETE /api/bicicletas/delete   elimina una bicicleta

Cuerpo JSON de ejemplo para create y update:
{ "code": 3, "color": "verde", "modelo": "urbana", "lat": 20.97, "lng": -89.6 }

Cuerpo JSON de ejemplo para delete:
{ "code": 3 }

Paginas
- /               mensaje de bienvenida a Express
- /bicicletas     mapa centrado en Merida con las bicicletas y su tabla

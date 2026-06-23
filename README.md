# API de Estudiantes

API REST para gestión de estudiantes desarrollada con Express.js

## Instalación

npm init -y
npm install express

## Ejecución

node index.js

El servidor estará disponible en: http://localhost:3000

## Herramienta para probar la API

Thunder Client (extensión de VS Code)

## Endpoints

| Método | Ruta                       | Descripción                      |
|--------|----------------------------|----------------------------------|
| GET    | /                          | Mensaje de bienvenida            |
| GET    | /estudiantes               | Obtener todos los estudiantes    |
| GET    | /estudiantes/:estudianteId | Obtener estudiante por ID        |
| POST   | /estudiantes               | Crear nuevo estudiante           |
| PUT    | /estudiantes/:estudianteId | Actualizar estudiante completo   |
| PATCH  | /estudiantes/:estudianteId | Actualizar correo del estudiante |
| DELETE | /estudiantes/:estudianteId | Eliminar estudiante              |

## Ejemplos de uso con Thunder Client

### Obtener todos los estudiantes
GET http://localhost:3000/estudiantes

### Obtener estudiante por ID
GET http://localhost:3000/estudiantes/1

### Crear un estudiante
POST http://localhost:3000/estudiantes
Body (JSON):

{
  "nombre": "Zoila Quijada",
  "edad": 18,
  "correo": "zoila.quijada@email.com"
}

### Actualizar correo (PATCH)
PATCH http://localhost:3000/estudiantes/1
Body (JSON):

{
  "nuevo_correo": "zoila.nueva@email.com"
}

### Actualizar estudiante completo (PUT)
PUT http://localhost:3000/estudiantes/1
Body (JSON):

{
  "nombre": "Juana Rosca",
  "edad": 100,
  "correo": "juana.rosca@email.com"
}

### Eliminar estudiante
DELETE http://localhost:3000/estudiantes/1

## Códigos de respuesta

| Código | Descripción              |
|--------|--------------------------|
| 200    | Operación exitosa        |
| 201    | Registrado exitosamente  |
| 404    | Estudiante no encontrado |


## Checklist de Requerimientos — index.js

| Requerimiento             | Estado     | Evidencia en tu código                                          |
|---------------------------|------------|-----------------------------------------------------------------|
| Configuración de Express  | ✅ Cumple  | const express = require('express') y const app = express()     |
| Middleware JSON            | ✅ Cumple  | app.use(express.json())                                         |
| Array de estudiantes      | ✅ Cumple  | Tienes el array estudiantes con 3 objetos                       |
| GET all estudiantes       | ✅ Cumple  | app.get('/estudiantes', ...) que devuelve todos                 |
| GET by id                 | ✅ Cumple  | app.get('/estudiantes/:estudianteId', ...) con validación       |
| POST crear estudiante     | ✅ Cumple  | app.post('/estudiantes', ...) con generación de ID              |
| PUT actualizar completo   | ✅ Cumple  | app.put('/estudiantes/:estudianteId', ...) actualiza los campos |
| DELETE eliminar           | ✅ Cumple  | app.delete('/estudiantes/:estudianteId', ...) con splice        |
| Puerto 3000               | ✅ Cumple  | app.listen(3000, ...)                                           |

## Tecnologías

- Node.js
- Express.js
- Thunder Client

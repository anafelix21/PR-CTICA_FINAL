# CRUD Clientes (Node + Flask + MySQL)

Este proyecto es un ejemplo que implementa un sistema CRUD para gestionar clientes, incluyendo funcionalidad de inicio de sesión.

Estructura del proyecto:

frontend/: Servidor Node.js que usa vistas EJS y archivos estáticos.

api/: API desarrollada en Python con Flask que se conecta a una base de datos MySQL.

Requisitos previos:

Base de datos MySQL con la base y tabla clientes ya creada.

Python 3.8 o superior (las dependencias se instalan desde api/requirements.txt).

Node.js (instala dependencias con npm install dentro del directorio frontend).

Pasos para instalar y ejecutar:

(Opcional) Define las variables de entorno para la conexión a MySQL:

setx MYSQL_HOST "localhost"
setx MYSQL_USER "root"
setx MYSQL_PASSWORD "tu_password"
setx MYSQL_DB "nombre_base"


Ejecuta el backend (API Flask):

cd api
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py


Esto levantará la API en http://localhost:5000.

Ejecuta el frontend (Node.js):

cd frontend
npm install
node app.js


El frontend estará disponible en http://localhost:3000.

Descripción de archivos importantes:

api/models.py: Maneja la conexión a MySQL y asegura que la tabla usuarios exista. Usa pymysql y variables de entorno para configurar la conexión.

api/app.py: Define los endpoints JSON para:

POST /api/login — autentica usuarios con la tabla usuarios.

GET /api/clientes — devuelve la lista de clientes.

POST /api/clientes — crea un nuevo cliente.

PUT /api/clientes/<id> — actualiza un cliente.

DELETE /api/clientes/<id> — elimina un cliente.

frontend/app.js: Servidor Express que gestiona sesiones con express-session. Maneja rutas y actúa como intermediario autenticado para las operaciones CRUD hacia la API Flask.

frontend/views/*.ejs: Vistas para login y gestión de clientes.

frontend/public/crud.js: Lógica del frontend, incluye carga de datos, envío de peticiones, animaciones y validaciones simples (email, campos obligatorios).

frontend/public/estilos.css: Estilos básicos para la interfaz.

Seguridad y manejo de sesiones:

Las sesiones se gestionan en el servidor Node.js usando express-session. Tras un login exitoso contra el endpoint /api/login, se guarda la sesión del usuario (req.session.user).

Las rutas /clientes y los endpoints locales /api/* requieren que la sesión esté activa.

Importante: En este ejemplo las contraseñas están en texto plano en la base de datos para simplificar. En entornos productivos, se recomienda usar hashing seguro (werkzeug.security en Flask o bcrypt) junto con TLS.

Notas adicionales:

El sistema crea automáticamente un usuario demo llamado admin con contraseña password si no existe en la tabla usuarios.

Asegúrate que la tabla clientes tenga los campos necesarios: id, dni_ruc, nombre, telefono, correo, direccion, estado.
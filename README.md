Esta tarea es una API, que permite realizar un login de usuario utilizando FastAPI. Se valida el usuario con una lista en memoria.

Requisitos:

Python 3.10 o superior
pip

Instalación:

Crear entorno virtual
python3 -m venv venv
Activar entorno
Windows:
venv\Scripts\activate

Linux/Mac:
source venv/bin/activate

Instalar dependencias
pip install -r requirements.txt

Ejecución:
fastapi dev main.py

Uso:
Abrir en el navegador:
http://127.0.0.1:8000/docs

POST /login

Ejemplo de request:
{
"username": "admin",
"password": "admin"
}

Respuesta exitosa:
{
"message": "Login exitoso"
}

Respuesta error:
{
"message": "Credenciales incorrectas"
}
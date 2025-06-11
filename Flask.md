Reformular la idea de hello.py, usando un framework MVC como flask

**EVIDENCIA:**

![image](https://github.com/user-attachments/assets/2a417957-53cd-4729-8e69-daa5cef833fd)



-------------------------------------------------------------------------

app.py

```python
from flask import Flask, request, render_template

app = Flask(__name__)

@app.route("/", methods=["GET"])
def hello():
    name = request.args.get("name", "Invitado")
    return render_template("hello.html", name=name)

if __name__ == "__main__":
    app.run(debug=True)

```
Primero, se importa Flask para crear la aplicación, request para obtener datos enviados desde el navegador, y render_template para mostrar archivos HTML con datos.

Se crea la app con app = Flask(__name__).

Se define una ruta principal que acepta solo peticiones GET. Cuando un usuario accede a esta ruta, se ejecuta la función hello.

Dentro de la funcion hello, se obtiene el valor del parámetro name desde la URL. Si no se recibe, se usa el valor por defecto Invitado.

Finalmente, se renderiza la plantilla hello.html y se le pasa la variable name para que se muestre en la página.


```python


<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Ejemplo Flask</title>
</head>
<body>
    <h1>¡Hola, {{ name }}!</h1>
    <p>Este es un ejemplo básico de una app Flask usando MVC.</p>
    <form method="GET" action="/">
        <label for="name">Escribe tu nombre: </label>
        <input type="text" id="name" name="name">
        <input type="submit" value="Enviar">
    </form>
</body>
</html>

```

Es una página HTML en español con un título.

Hace uso del motor de plantillas Jinja2 de Flask para insertar el valor de name en el saludo: ¡Hola, {{ name }}!.

Incluye un formulario que envía una petición GET a la misma ruta.

El usuario puede escribir su nombre en un campo de texto y enviar el formulario.

Cuando el formulario se envía, la página se recarga con el nombre introducido, y el saludo cambia para mostrar ese nombre.

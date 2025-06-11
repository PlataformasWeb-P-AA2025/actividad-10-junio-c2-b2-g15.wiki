**EXPLICACION HELLO.PY**

**EVIDENCIA:**

![imagen](https://github.com/user-attachments/assets/f121f78d-804f-48c2-a236-303c30746c66)

Es la salida de un script CGI (Common Gateway Interface)
La funcion de esta pagina es la de mostrar un saludo o mensaje personalizado a un usuario.

-------------------------------------------------

Esto funciona debido a:

```python
import cgi
```
se importa el modulo cgi de python, el cual ayuda para proporcionar distintas utilidades para trabajar con scripts.


```python
form = cgi.FieldStorage()
```

Esta introduccion da inicio el proceso de recopilacion de datos enviados.

```python
name = form.getvalue('name', 'Invitado')
```

se puede acceder a un valor especifico dentro de los datos que han sido recopilados.

```python
print(f"""
<html>
<head><title>Ejemplo CGI</title></head>
<body>
    <h1>¡Hola, {name}!</h1>
    <p>Este es un ejemplo básico de un script CGI en Python.</p>
    <form method="GET" action="hello.py">
        <label for="name">Escribe tu nombre: </label>
        <input type="text" id="name" name="name">
        <input type="submit" value="Enviar">
    </form>
</body>
</html>
""")
```

Esta seccion de codigo genera una pagina html, la cual incluye un saludo personalizado con el nombre del usuario, tambien incluye un formulario el cual permite al usuario poder ingresar un nuevo nombre, cuando se reenvia este formulario la pagina recarga con el nuevo nombre ingresado








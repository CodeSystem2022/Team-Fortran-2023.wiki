# Wiki del Proyecto "Catálogo de Películas"

¡Bienvenido a la Wiki del Proyecto "Catálogo de Películas"!

## Descripción del proyecto

El proyecto "Catálogo de Películas" es una aplicación en Python que permite gestionar y administrar un catálogo de películas. El proyecto utiliza conceptos de manejo de archivos y programación orientada a objetos para realizar operaciones como agregar películas, listar películas y eliminar el catálogo.

## Clase Película

La clase `Pelicula` representa una película en el catálogo. Tiene los siguientes atributos y métodos:

```python
class Pelicula:
    def __init__(self, nombre):
        self._nombre = nombre

    def __str__(self):
        return f'Pelicula: {self._nombre}'

    @property
    def nombre(self):
        return self._nombre

    @nombre.setter
    def nombre(self, nombre):
        self._nombre = nombre
```

- Atributos:
  - `_nombre`: nombre de la película.

- Métodos:
  - `__init__(self, nombre)`: constructor que recibe el nombre de la película y lo asigna al atributo `_nombre`.
  - `__str__(self)`: devuelve una representación en cadena de la película.
  - `nombre`: propiedad que devuelve el nombre de la película.
  - `nombre.setter`: método setter para actualizar el nombre de la película.

## Clase CatalogoPeliculas

La clase `CatalogoPeliculas` es responsable de administrar el catálogo de películas. Tiene los siguientes atributos y métodos:

```python
from Dominio.pelicula import Pelicula
from Catalogo_pelicula import CatalogoPeliculas as cp

class CatalogoPeliculas:
    ruta_archivo = 'peliculas.txt'

    @classmethod
    def agregar_peliculas(cls, pelicula):
        with open(cls.ruta_archivo, 'a', encoding='utf8') as archivo:
            archivo.write(f'{pelicula.nombre}\n')

    @classmethod
    def listar_peliculas(cls):
        with open(cls.ruta_archivo, 'r', encoding='utf8') as archivo:
            print(f'Catálogo de películas'.center(50, '-'))
            print(archivo.read())

    @classmethod
    def eliminar_catalogo(cls):
        os.remove(cls.ruta_archivo)
        print(f'Archivo eliminado: {cls.ruta_archivo}')
```

- Atributos:
  - `ruta_archivo`: ruta del archivo de texto donde se almacenan las películas.

- Métodos:
  - `agregar_peliculas(cls, pelicula)`: agrega una película al catálogo. Recibe un objeto de la clase `Pelicula` y escribe su nombre en el archivo.
  - `listar_peliculas(cls)`: muestra en pantalla el contenido del catálogo de películas leyendo el archivo.
  - `eliminar_catalogo(cls)`: elimina el archivo de catálogo de películas.

## Diagrama UML

A continuación, se muestra el diagrama UML del proyecto:

![](https://i.ibb.co/RQPBwvK/UMLcatalogo-Pelicula.png)

El diagrama muestra la estructura de clases y relaciones del proyecto.
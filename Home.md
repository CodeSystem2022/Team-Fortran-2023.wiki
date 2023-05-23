# La Wiki de Team Fortran

## Descripción

¡Bienvenido a la Wiki de Team Fortran! Aquí encontrarás documentación detallada sobre nuestros proyectos y las contribuciones de cada miembro del equipo. Explora la información proporcionada para aprender más sobre los proyectos, lenguajes de programación utilizados y metodología de trabajo.

## Proyectos

- [Mundo PC](proyectos/mundo-pc.md)
- [Manejo de Archivos](proyectos/manejo-archivos.md)
- [Catálogo de Películas](proyectos/catalogo-peliculas.md)
- [Objetos](proyectos/objetos.md)
- [Sobreescritura](proyectos/sobreescritura.md)
- [Registros con PostgreSQL y Python](https://github.com/CodeSystem2022/Team-Fortran-2023/wiki/Registros-con-Postgresql-y-Python)
- [Objetos parte 2](https://github.com/CodeSystem2022/Team-Fortran-2023/wiki/Objetos-parte-2)

## Lenguajes de Programación

- Python
- Java
- JavaScript

## Integrantes del Equipo

- [Calisaya Fernando Daniel](https://avatars.githubusercontent.com/u/76882655?s=64&v=4)
- [Ruiz Paola Del Valle](https://github.com/pao2134)
- [Hidalgo Gabriel](https://github.com/HidoGG) 
- [Morales Gastón](https://avatars.githubusercontent.com/u/100379618?s=64&v=4)
- [Morales Castro Danisa](https://github.com/danisa-morales) 
- [Peña Matías Nicolas](https://avatars.githubusercontent.com/u/112669826?s=64&v=4)
- [Pereyra Facundo Ezequiel](https://avatars.githubusercontent.com/u/103546425?s=64&v=4) 
- [Vizcaino Lucas Ezequiel](https://avatars.githubusercontent.com/u/112833803?s=64&v=4)
- [Vizcaino Gisela Carina](https://avatars.githubusercontent.com/u/111472242?s=64&v=4)

## Metodología de Trabajo

En nuestro equipo utilizamos una metodología híbrida que combina SCRUM y KANBAN para gestionar nuestros proyectos. La metodología SCRUM nos permite realizar entregas iterativas en ciclos cortos llamados "sprints", mientras que KANBAN nos ayuda a visualizar y gestionar el flujo de trabajo utilizando tableros visuales. Esta combinación nos permite trabajar de manera eficiente y mantener una alta colaboración y transparencia en nuestro equipo. [Saver más.](https://github.com/CodeSystem2022/Team-Fortran-2023#raised_hands-metodolog%C3%ADa-de-trabajo)

¡Explora la wiki para obtener más detalles sobre nuestros proyectos y la documentación relacionada!
# Wiki de Mundo PC

¡Bienvenido a la Wiki de Mundo PC!

## Descripción del proyecto

Mundo PC es un sistema de gestión de computadoras desarrollado en Java. El proyecto tiene como objetivo permitir la creación, modificación y visualización de computadoras, junto con sus componentes, como monitores, teclados y ratones.

## Estructura del proyecto

El proyecto Mundo PC está estructurado en diferentes paquetes y clases. A continuación se muestra la estructura y descripción de cada una:

### Paquete `ar.com.system2023.mundopc`

- Clase `Computadora`: representa una computadora con sus atributos, como el nombre, el monitor, el teclado y el ratón. Permite crear y gestionar computadoras, así como obtener información detallada sobre ellas.
- Clase `DispositivoEntrada`: es una clase base abstracta que representa un dispositivo de entrada genérico, con atributos como el tipo de entrada y la marca. Se utiliza como superclase para las clases `Raton` y `Teclado`.
- Clase `Monitor`: representa un monitor con atributos como la marca y el tamaño. Permite crear y gestionar monitores, y proporciona métodos para obtener información sobre ellos.
- Clase `Orden`: representa una orden que contiene una lista de computadoras. Permite agregar computadoras a una orden y mostrar el contenido de la orden.
- Clase `Raton`: representa un ratón, que es un tipo de dispositivo de entrada, con atributos adicionales como el ID del ratón. Permite crear y gestionar ratones, y proporciona información detallada sobre ellos.
- Clase `Teclado`: representa un teclado, que es otro tipo de dispositivo de entrada, con atributos adicionales como el ID del teclado. Permite crear y gestionar teclados, y ofrece métodos para obtener información sobre ellos.

### Paquete `mundoPc`

- Clase `MundoPc`: es la clase principal del proyecto, donde se encuentran el método `main` y la lógica principal del programa. Aquí se crean objetos de computadoras, monitores, teclados, ratones y órdenes. Se utilizan para realizar pruebas y demostrar el funcionamiento del sistema de gestión de computadoras.

## Uso del proyecto

Para utilizar el proyecto Mundo PC, puedes seguir los siguientes pasos:

1. Importa el proyecto en tu entorno de desarrollo.
2. Ejecuta la clase `MundoPc` para probar el programa.
3. Se crearán diferentes objetos de computadoras, monitores, teclados y ratones.
4. Se crearán órdenes y se agregarán computadoras a cada orden.
5. Las órdenes se mostrarán en la consola, con información detallada sobre las computadoras y sus componentes.

¡Disfruta utilizando Mundo PC y gestionando tus computadoras de manera eficiente!


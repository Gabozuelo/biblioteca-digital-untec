# Biblioteca Digital UNTEC

Proyecto del modulo 5 del bootcamp Fullstack Java Trainee - Alkemy.

Es una aplicacion web para gestionar la biblioteca de la universidad UNTEC. Se pueden consultar libros, pedir prestamos y devolverlos.

## Que se necesita para correrlo

- JDK 17 o superior
- Eclipse IDE for Enterprise Java
- Apache Tomcat 9
- MySQL Server 8
- MySQL Connector/J 8.0.33 (ya esta en WEB-INF/lib)
- JSTL 1.2 (ya esta en WEB-INF/lib)

## Como levantar el proyecto

1. Crear la base de datos ejecutando el script que esta en la carpeta /sql/script.sql en MySQL Workbench
2. En el archivo dao/ConexionDB.java poner el usuario y contraseña de tu MySQL
3. Importar el proyecto en Eclipse como Dynamic Web Project
4. Agregar Tomcat 9 como server runtime
5. Click derecho en el proyecto > Run As > Run on Server
6. Abrir http://localhost:8080/BibliotecaUNTEC/

## Usuarios de prueba

- admin@untec.cl / admin123 (puede agregar y eliminar libros)
- juan@untec.cl / juan123
- maria@untec.cl / maria123

## Tecnologias usadas

- Java EE (Servlets, JSP, JSTL)
- JDBC con MySQL
- Patron MVC
- Patron DAO y Singleton
- Apache Tomcat 9

## Estructura del proyecto

- model/ -> clases Libro, Usuario, Prestamo
- dao/ -> ConexionDB, LibroDAO, UsuarioDAO, PrestamoDAO
- service/ -> LibroService, UsuarioService, PrestamoService
- controller/ -> LoginServlet, LibroServlet, PrestamoServlet, LogoutServlet
- webapp/ -> index.jsp, libros.jsp, prestamos.jsp, error.jsp

## Autor

Gabriel Ibacache
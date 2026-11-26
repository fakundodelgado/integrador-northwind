Este es el repositorio de la aplicación que forma parte del proyecto final.

Se trata de una aplicación hecha en Java que permite realizar altas, bajas y modificaciones sobre la tabla customers de la base de datos northwind, y además realizar consultas sobre dos vistas creadas por nosotros: una orientada a clientes y otra a órdenes. El repositorio incluye la interfaz gráfica, todas las clases necesarias para interactuar con la base de datos y los scripts .sql para crear tanto las vistas como las funciones.

Para poner en funcionamiento el proyecto hay que seguir estos pasos:

1 - Contar con una versión 21 o superior del JDK de Java y una instancia de PostgreSQL con la base de datos northwind.

2 - Importar el repositorio en un IDE con soporte para proyectos Maven (en nuestro caso Eclipse), el cual descargará automáticamente el driver JDBC necesario (postgresql-42.7.2.jar) definido en el archivo pom.xml.

3 - Ejecutar los scripts .sql incluidos sobre la base de datos northwind antes de correr el programa: primero el de las vistas (vista_clientes y vista_ordenes) y luego el de las funciones (ya que las funciones de consulta dependen de esas vistas).

4 - En la clase Conexion, configurar el nombre de la base de datos, el usuario y la contraseña de PostgreSQL (además del puerto en caso de no usar el 5432 por defecto).

5 - Ejecutar la aplicación desde la clase principal InterfaceApp.

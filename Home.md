# **Conexión base de datos relacional**
## ¿Qué es JDBC y cuáles son sus componentes?
El JDBC es un API del Java que posibilita que una aplicación construida en el lenguaje consiga introducir un banco de datos configurado local o remotamente. API es compuesta por los paquetes java.sql y javax.sql, incluidos en el JavaSE. Por medio de las clases e interfaces dados por esos dos paquetes, las personas pueden desenvolver softwares que introduzcan cualquier fuente de datos, desde bancos relacionales hasta planillas.
### Componentes
La API JDBC es compuesta por dos componentes centrales. En primer lugar, podemos hablar de los paquetes (Java.sql y Javax.sql) que contienen las clases e interfaces que padronizan la comunicación de aplicación Java con una base de datos.

Un driver JDBC es una clase que implementa la interface java.sql.Driver. Muchos drivers son totalmente desarrollados con el uso de Java, lo que colabora para ser cargados de manera dinámica.

Los drivers también pueden ser escritos de forma nativa, accesando otras bibliotecas u otros drivers del sistema que permitan acceso a una base de datos determinada.

La clase DriverManager define un conjunto básico de operaciones para la manipulacion del driver adecuado para la conección con un banco. Además de eso, ella también es responsable por realizar la conección inicial.

Hoy la arquitectura del JDBC posee cuatro tipos de drivers diferentes:

- **Tipo 1:** La JDBC-ODBC posibilita el acceso a drivers del tipo ODBC, un estándar ya consolidado para el acceso a bases de datos.
- **Tipo 2:** En este tipo de driver es implementado el protocolo del propietario del banco de datos. El transforma las llamadas JDBC en llamadas del banco con el uso de la API propietária.
- **Tipo 3:** Este tipo de driver hace la conversión de las chamadas JDBC en otras llamadas del banco de datos, que son dirigidas para una capa intermediaria de software, el middleware. Así, la llamada será convertida para el protocolo del banco.
- **Tipo 4:** Son escritos puramente en Java e implementan el protocolo propietario del banco de datos. En general, tiene desempeño superior, ya que introducen directamente el SGBD.
## Documente 2 librerías de Scala que permitan conectarse a una base de datos relacional. En una tabla resuma sus diferencias.
Dentro de Scala existen varias librerías que realizan esta función, las más conocidas para realizar este proceso son:
### **Slick**
Slick es una librería de acceso a bases de datos que permite trabajar con bases de datos relacionales de manera funcional y con un enfoque en la programación reactiva. Proporciona un lenguaje de consultas que se integra bien con Scala, permitiendo a los desarrolladores escribir consultas SQL en un estilo más idiomático de Scala.

**Características principales:**
- DSL (Domain Specific Language): Permite construir consultas SQL de manera programática.
- Integración con Futures: Soporta operaciones asíncronas utilizando Futures, facilitando la programación reactiva.
- Manejo de tipos: Utiliza las características de tipos de Scala para proporcionar una mejor seguridad en tiempo de compilación.

### **Doobie**
Doobie es otra librería para la interacción con bases de datos relacionales en Scala. Se centra en la simplicidad y la claridad, proporcionando una API que permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) de forma sencilla.
**Características principales:**
- Interfaz sencilla: Ofrece una API clara y concisa para ejecutar consultas SQL.
- Soporte para transacciones: Maneja transacciones de manera efectiva y permite el uso de recursos.
- Integración con Cats Effect: Se integra con Cats Effect para manejar efectos y concurrencia.

**Comparación**
| **Característica**       | **Slick**                                   | **Doobie**                              |
|---------------------------|---------------------------------------------|------------------------------------------|
| **Estilo de consulta**    | DSL para construir consultas SQL            | API simple para ejecutar SQL             |
| **Programación asíncrona**| Soporte nativo con Futures                  | Soporte a través de Cats Effect          |
| **Manejo de transacciones**| Soporte limitado                           | Soporte robusto                          |
| **Seguridad de tipos**    | Alta, aprovechando el sistema de tipos de Scala | Alta, pero más centrada en la claridad  |
| **Complejidad**           | Puede ser más complejo por su DSL           | Más directo y fácil de entender          |

## Documentar cómo establecer una conexión a una base de datos relacional (mysql).
### Generar Base de Datos

![image](https://github.com/user-attachments/assets/cc512ac7-9049-46c9-9219-30bfd8b6f0a3)

### Genere una tabla con datos de prueba

Se crea una tabla donde ingresaremos varios datos de prueba

![image](https://github.com/user-attachments/assets/8e5c18e1-16a6-47e4-8e9f-bce2931bdc2a)

Para presentar los datos ejecutamos la siguiente linea

![image](https://github.com/user-attachments/assets/932ed003-7149-4b5a-a66d-bea14096694a)

### Desde Scala establezca la conexión a la base datos

Para establecer una conexión es Scala vamos a ocupar la librería de JDBC con la que importamos Connection, DriverManager, ResultSet, con el fin de establecer la conexión entre la base de datos y Scala.

```Scala
package Conexion

import java.sql.{Connection, DriverManager, ResultSet}

object Main extends App {
  val url = "jdbc:mysql://localhost:3306/BasePrueba"
  val username = "root"
  val password = "UTPL"

  var connection: Connection = null

  try {
    connection = DriverManager.getConnection(url, username, password)
    println("Conexión a la base de datos:")

    val statement = connection.createStatement()
    val resultSet: ResultSet = statement.executeQuery("SELECT * FROM Tabla1")

    while (resultSet.next()) {
      val id = resultSet.getInt("id")
      val nombre = resultSet.getString("nombre")
      val email = resultSet.getString("email")
      println(s"ID: $id, Nombre: $nombre, Email: $email")
    }

  } catch {
    case e: Exception => e.printStackTrace()
  } finally {
    if (connection != null) {
      connection.close()
      println("Conexión completada.")
    }
  }
}

```

Mediante este código nos muestra la conexión y en pantalla nos va a presentar:

![image](https://github.com/user-attachments/assets/cbd1e9fc-6293-4b29-9e5c-1ed02f3cb9a1)

## Referencias Bibliográficas
- Comparison with Alternatives | Slick. (s. f.). https://scala-slick.org/docs/compare-alternatives
- doobie. (s. f.). https://typelevel.org/doobie/index.html
- Latam, A. (2021, 16 noviembre). Conociendo JDBC. Alura. https://www.aluracursos.com/blog/conociendo-el-jdbc#:~:text=El%20JDBC%20es%20un%20API,sql%20%2C%20incluidos%20en%20el%20JavaSE.
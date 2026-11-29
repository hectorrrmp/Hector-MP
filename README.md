# Proyecto Java Maven - [Aplicación/Sistema de gestión de pedidos]

Este proyecto es una plantilla base para comenzar a trabajar con aplicaciones Java utilizando Maven. Asegúrate de seguir las instrucciones para configurar tu entorno correctamente y entender cómo contribuir al proyecto.

## Tabla de Contenidos

- [Introducción](#introducción)
- [Requisitos](#requisitos)
- [Configuración del Entorno](#configuración-del-entorno)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Compilación y Ejecución](#compilación-y-ejecución)
- [Contribución](#contribución)
- [Licencia](#licencia)

---

## Introducción

Este es un proyecto base para aprender sobre el uso de **Java** y **Maven**. El objetivo familiarizarse con las buenas prácticas de desarrollo y gestionar dependencias utilizando Maven.

## Requisitos

Antes de comenzar, asegúrate de tener instalado lo siguiente en tu sistema:

- **Java 8+** (JDK) - Puedes descargarlo desde [Oracle](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) o [OpenJDK](https://openjdk.java.net/)
- **Maven** - Puedes instalar Maven siguiendo las instrucciones en su sitio oficial: [https://maven.apache.org/install.html](https://maven.apache.org/install.html)
- **IDE recomendada:** Visual Studio Code o cualquier editor de tu preferencia con soporte para Java.

## Configuración del Entorno

### 1. Instalar Java
Asegúrate de que tienes **Java 8** o una versión superior instalada. Puedes verificarlo con el siguiente comando:

```bash
java -version
```

### 2. Instalar Maven
Una vez que tengas Java instalado, puedes proceder con la instalación de Maven. Para verificar que Maven esté instalado correctamente, ejecuta el siguiente comando:

mvn -version

### 3. Configurar el IDE
Para trabajar con este proyecto, puedes usar cualquier IDE que soporte Java, como Visual Studio Code, IntelliJ IDEA, Eclipse, etc. Si estás usando Visual Studio Code, asegúrate de instalar las siguientes extensiones:

Java Extension Pack (de Microsoft)
Maven for Java

## Estructura del proyecto

```plaintext
proyecto/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── prueba1/
│   │   │           ├── Main.java
│   │   │           ├── Calculator.java
│   │   │           ├── Searcher.java
│   │   │           │
│   │   │           ├── controller/
│   │   │           │   └── OrderController.java
│   │   │           │
│   │   │           ├── model/
│   │   │           │   ├── Order.java
│   │   │           │   └── Article.java
│   │   │           │
│   │   │           ├── service/
│   │   │           │   └── ExchangeRateService.java
│   │   │           │
│   │   │           └── view/
│   │   │               └── OrderView.java
│   │   │
│   │   └── resources/
│   │       ├── orders.json
│   │       ├── app.png
│   │       └── logback.xml
│   │
│   └── test/
│       └── java/
│           ├── ArticleTest.java
│           ├── CalculatorTestCase.java
│           ├── OrderTest.java
│           └── SearcherTestCase.java
│
├── .github/
│   └── workflows/
│       └── build-and-release.yml
│
├── pom.xml
├── README.md
└── target/
```

## Arquitectura 

El proyecto sigue una estructura basada en el patrón MVC.

Model:
- Order
- Article
Representan los datos de negocio de la aplicación.

View:
- OrderView
Gestiona la interfaz gráfica desarrollada con Java Swing.

Controller:
- OrderController
Coordina la interacción entre el usuario, la vista y los modelos.

Service:
- ExchangeRateService
Gestiona la comunicación con la API Frankfurter para la obtención de tipos de cambio EUR/USD.

## Compilación y ejecución

Para compilar y ejecutar el proyecto, sigue estos pasos:

Abre una terminal en la raíz del proyecto.

Ejecuta el siguiente comando para compilar el proyecto:
```bash
mvn clean install
```
Para ejecutar la aplicación, usa el siguiente comando:
```bash
mvn exec:java
```

## Contribución

Si deseas contribuir a este proyecto, por favor sigue estos pasos:
- Haz un fork del repositorio.
- Crea una nueva rama (git checkout -b feature-nueva-funcionalidad).
- Realiza tus cambios y haz commit (git commit -am 'Agregué nueva funcionalidad').
- Empuja los cambios a tu fork (git push origin feature-nueva-funcionalidad).
- Crea un pull request.

## Licencia

Este proyecto está bajo la Licencia MIT - consulta el archivo LICENSE para más detalles.

## Nuevas funcionalidades Implementadas 

1. Consulta de tipo de cambio EUR/USD

La aplicación integra un servicio externo de consulta de divisas mediante la API de Frankfurter.

Funcionamiento:

Al buscar un pedido->

- Se obtiene el total descontado en dólares estadounidenses (USD).
- La aplicación consulta el tipo de cambio EUR/USD más reciente.
- Se calcula el importe equivalente en euros (EUR).
- Se muestran ambos importes al usuario.

Información mostrada:

- Total bruto del pedido.
- Total descontado en USD.
- Total descontado en EUR.
- Tipo de cambio utilizado.
- Fecha del tipo de cambio recibido.

Implementación->
La consulta a la API se realiza mediante la clase:

- ExchangeRateService

2. Visualización de pedidos disponibles

Al iniciar la aplicación se muestra una lista con todos los identificadores de pedidos disponibles almacenados en el sistema(esos datos se encuentran en un JSON).
De esta forma el usuario puede conocer rápidamente qué pedidos existen sin necesidad de consultar directamente el fichero JSON.
Uso:
- Iniciar la aplicación.
- Consultar la sección Available Orders.
- Introducir uno de los identificadores mostrados para consultar el detalle del pedido.

3. Creación de pedidos

Se ha incorporado un formulario de creación de pedidos accesible mediante el botón Create Order.

El formulario permite introducir:

- ID del pedido
- Nombre del artículo
- Cantidad
- Precio unitario
- Descuento

Validaciones:

- El identificador del pedido debe ser único.
- La cantidad debe ser un valor numérico.
- El precio debe ser un valor numérico.
- El descuento debe ser un valor numérico.

Funcionamiento:

Una vez creado->

- El pedido se añade a la colección cargada en memoria.
- El fichero orders.json se actualiza automáticamente.
- El nuevo pedido aparece inmediatamente en la lista de pedidos disponibles.
- El pedido seguirá existiendo tras reiniciar la aplicación ya que se ha guardado en la base de datos ( el JSON).

4. Eliminación de pedidos

Se ha implementado la funcionalidad de borrado de pedidos mediante el botón Delete Order.

Uso:
- Introducir el identificador del pedido.
- Pulsar Delete Order.
- Confirmar la eliminación.

Funcionamiento:

Cuando un pedido es eliminado->

- Se elimina de la memoria de la aplicación.
- Se elimina del fichero orders.json.
- Desaparece inmediatamente de la lista de pedidos disponibles.
- No volverá a aparecer después de reiniciar la aplicación.

5. Edición de pedidos 

Se ha añadido la posibilidad de editar artículos pertenecientes a un pedido existente mediante el botón Edit Order.

Por simplificación y siguiendo los requisitos establecidos, únicamente se pueden modificar:

- Cantidad (quantity)
- Descuento (discount)

No es posible modificar:

- ID del pedido
- Nombre del artículo
- Precio unitario

Ya que sino sería mas facil borrar el pedido entero y volverlo a crear

Uso:

- Buscar un pedido existente.
- Pulsar Edit Order.
- Seleccionar el artículo que se desea modificar.
- Elegir si se desea modificar la cantidad.
- Elegir si se desea modificar el descuento.
- Introducir los nuevos valores.

Funcionamiento:

Tras la edición->

- Los datos se actualizan en memoria.
- El fichero orders.json se actualiza automáticamente.
- Los cambios permanecen disponibles tras reiniciar la aplicación.


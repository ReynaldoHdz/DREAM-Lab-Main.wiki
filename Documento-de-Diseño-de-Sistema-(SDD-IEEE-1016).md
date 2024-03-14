## 1. Introducción

El propósito de este documento es proporcionar una explicación detallada de los diversos componentes que conforman la aplicación web del "D.R.E.A.M. Lab". Esto incluye una cobertura completa de sus funcionalidades, arquitectura, atributos de calidad, escalabilidad, entre otros aspectos importantes. Está dirigido a stakeholders y miembros del equipo de desarrollo de la consultoría CodeCraft Solutions. Por lo tanto, se incluye un lenguaje técnico acompañado de un diccionario aclaratorio para abreviaturas y tecnicismos.

### 1.1 Propósito

Describir el propósito de este documento de diseño del sistema, su alcance y a quién está destinado.

### 1.2 Alcance

Detallar el alcance del sistema o subsistema que el documento cubre.

### 1.3 Definiciones, Acrónimos y Abreviaturas

Proporcionar definiciones para todos los términos, acrónimos y abreviaturas utilizados en el documento para asegurar que todos los lectores interpreten la información de manera uniforme.

### 1.4 Referencias

Listar todos los documentos referenciados en el SDD. Incluir títulos y fechas de publicación.

### 1.5 Resumen

Ofrecer un resumen del SDD, incluyendo las principales decisiones de diseño y arquitectura que se detallarán en el documento.

## 2. Descripción General del Sistema

### 2.1 Perspectiva del Producto

Explicar cómo se integra el sistema en un entorno más amplio. Identificar los sistemas/límites de interfaz.

### 2.2 Funciones del Producto

Resumir las principales funciones que el sistema debe realizar o a las que debe contribuir.

### 2.3 Características y Restricciones del Usuario

Describir las características demográficas y las restricciones de los usuarios finales.

### 2.4 Suposiciones y Dependencias

Enumerar cualquier suposición hecha durante el diseño del sistema y cualquier dependencia externa.

## 3. Diseño de la Arquitectura

### 3.1 Representación Arquitectónica

A continuación, se muestra un diagrama que ilustra la interconexión de los distintos componentes de la aplicación web.

Diagrama de componentes

![Default View FINAL](https://github.com/ReynaldoHdz/DREAM-Lab-Main/assets/89491839/2bbad895-7a76-4f61-8f13-bd7fe0ddd626)

Descripción del diagrama: El usuario accede a la aplicación del D.R.E.A.M. Lab desde su computadora o dispositivo móvil. Una vez dentro, puede interactuar con diversas pantallas del front-end, como la de inicio de sesión, el menú de experiencias y el sistema de reservas. Cada una de estas pantallas se comunica con el backend para procesar las solicitudes del usuario. Estas solicitudes son atendidas mediante consultas a la base de datos, permitiendo al usuario visualizar información como descripciones de los espacios disponibles y horarios. 

Además, el back-end se conecta con un componente de inteligencia artificial para abordar solicitudes especiales, como la priorización de usuarios en sus procesos de reserva, y la generación de recomendaciones personalizadas.


### 3.2 Descomposición del Sistema



### 3.3 Diseño de la Interfaz

![image](https://github.com/ReynaldoHdz/DREAM-Lab-Main/assets/89491839/36185d6d-8001-4b23-aeb2-39c3d0588798)

![image](https://github.com/ReynaldoHdz/DREAM-Lab-Main/assets/89491839/d183b7ec-eb82-41fc-ad66-5d6bb59193f5)

![image](https://github.com/ReynaldoHdz/DREAM-Lab-Main/assets/89491839/088e4567-929e-4ebb-b519-ca3584f83644)

![image](https://github.com/ReynaldoHdz/DREAM-Lab-Main/assets/89491839/4b3a4772-9e21-4e9c-8620-41f995f907e9)

![image](https://github.com/ReynaldoHdz/DREAM-Lab-Main/assets/89491839/c3c6a469-074f-4243-bb92-8c7e985be32f)

### 3.4 Diseño de Datos

Detallar el diseño de la estructura de datos, incluyendo modelos de datos, diagramas de entidad-relación y cualquier consideración de persistencia de datos.

![BD_Reto-Diagrama Relacional](https://github.com/ReynaldoHdz/DREAM-Lab-Main/assets/89491839/643049bc-8fd2-40c8-aaea-ec260a925389)

## 4. Detalles del Diseño

### 4.1 Detalles de los Componentes del Sistema

Descripción de componentes:

* **Front-end:** Interfaz gráfica con la que los usuarios interactúan y realizan peticiones a la aplicación. Esta involucra aspectos visuales como son colores, animaciones, y fondos. Este está desarrollado principalmente con React debido a su estructura modular que facilita la creación y mantenimiento de componentes reutilizables. 
* **Back-end:** Aspectos lógicos que permiten que la aplicación funcione. Involucra el manejo de solicitudes, el procesamiento de información, así como la interacción con la base de datos y otros componentes. Este está basado en Node.js debido a su capacidad de manejar múltiples conexiones simultáneas de manera eficiente. 
* **Inteligencia artificial (IA):** Componente encargado de manejar el sistema de prioridad y asignación de espacios, así como la realización de recomendaciones para cada usuario, esto tanto dentro del menú de experiencias como en el módulo de asistencia con voz. El apartado de voz trabaja con el servicio de OpenAI para mejorar la interacción con el usuario y brindar una experiencia más inmersiva. 
* **Base de datos (BD):** Espacio virtual donde se almacena, maneja y accede a información de forma estructurada. Aquí se encuentran las credenciales de acceso, información de las experiencias y espacios, así como datos sobre las reservaciones y sus estados. La base de datos es de carácter relacional y está fabricada con Azure SQL.
* **Testing:** Componente para la ejecución de pruebas. Este tiene un sistema de interacción con las pantallas del front-end para examinar su correcto funcionamiento. 

### 4.2 Detalles de la Interfaz del Usuario

Describir el diseño de la interfaz de usuario, incluyendo mockups, flujos de usuario y elementos de interacción.

## 5. Atributos de Calidad del Sistema

### 5.1 Rendimiento

Describir los requisitos y estrategias de rendimiento, incluyendo tiempos de respuesta y capacidad de procesamiento.

### 5.2 Seguridad

Detallar las consideraciones y estrategias de seguridad, incluyendo autenticación, autorización y cifrado.

### 5.3 Mantenibilidad

Explicar cómo se ha diseñado el sistema para facilitar la mantenibilidad y la extensibilidad.

### 5.4 Otras Consideraciones

Discutir otros atributos de calidad relevantes, como la fiabilidad, la escalabilidad y la usabilidad.

https://iso25000.com/index.php/normas-iso-25000/iso-25010 

## 6. Otros

### 6.1 Problemas Abiertos

Identificar y discutir cualquier problema de diseño que permanezca sin resolver o que requiera decisiones futuras.

### 6.2 Riesgos y Mitigaciones

Enumerar los riesgos identificados para el proyecto de diseño y las estrategias para mitigarlos.

### 6.3 Planes Futuros

Esbozar cualquier trabajo futuro previsto para el diseño o desarrollo del sistema.

### 6.4 Apéndices

Incluir cualquier información adicional relevante, como glosarios, índices y registros de revisiones del documento.
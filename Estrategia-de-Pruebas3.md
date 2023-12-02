# Estrategia de Pruebas 

### Aplicación Bajo Pruebas 

Nombre Aplicación: Vinilos 

Versión: 3.0 

Descripción: Vinilos es una aplicación móvil que permite la interacción entre melómanos, para compartir sus álbumes, mostrar la información de artistas de las canciones, información del coleccionista dueño de dicho álbum, las canciones y comentarios de los álbumes. 

### Funcionalidades Core: 

En la opción de menú Álbumes se visualiza el listado de álbumes 

En el listado de álbumes al dar clic sobre algún álbum se puede ver el detalle del álbum seleccionado 

En la opción de menú Artistas se visualiza el listado de artistas 

En el listado de artistas al dar clic sobre algún artista se puede ver el detalle del artista seleccionado 

En la opción de crear álbum que se encuentra en el listado de álbumes, se cuenta con las características de nombre, fecha de lanzamiento y descripción para crear un álbum 

En la opción de asociar tracks que se encuentra en el listado de álbumes, se cuenta con el listado de tracks que se pueden asociar por medio de la selección de estos 

En el detalle del álbum se puede seleccionar la opción canciones para listar las canciones que se encuentran asociadas al álbum

En el detalle del álbum se puede seleccionar la opción comentarios para listar los comentarios y poder agregar mas comentarios cuando es un coleccionista.

### Diagrama Componente-Conector: 
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/ea1887e3-6f97-4335-ad58-2721b8eddd72)

### Diagrama de Contexto: 
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/5f8e89ff-0437-430d-a5f4-524233f4192a)

### Modelo de Datos: 
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/ac256960-d813-449e-a14c-e4bb7aca38b5)

### Modelo de GUI: 
https://www.figma.com/file/lB43huClncmqpuOcreZUOH/Vinilos?type=design&node-id=4-0&mode=design&t=ZhAGsc6J7EfUVexf-0

## Contexto de la estrategia de pruebas 

### Objetivos:  

Encontrar errores funcionales de la aplicación usando pruebas manuales 

Realizar pruebas exploratorias y pruebas automatizadas E2E.

Realizar pruebas de reconocimiento usando monkey y Firebase Testlab para encontrar crashes y excepciones.

Realizar pruebas para detectar defectos en las historias desarrolladas en este sprint HU008 Asociar tracks con un álbum, HU009 Comentar un álbum y HU015 Agregar un álbum a un artista.

Realizar pruebas para detectar defectos en todas las historias implementadas (HU001, HU002, HU003, HU004, HU007, HU008, HU009 y HU015) después de realizar las modificaciones del análisis de accesibilidad.

Ejecutar el **análisis de desempeño** con el fin de revisar que la aplicación hace un uso eficiente de los recursos.

Ejecutar el **análisis de accesibilidad** con el fin de revisar que la aplicación cumpla con los estándares mínimos para que sea accesible.

### Duración de la iteración de pruebas:  

4 días 

## Presupuesto de pruebas: 

### Recursos Humanos 

Se contará con 4 ingenieros automatizadores, cada uno con una disponibilidad de tiempo de 2 horas, para esto se tendrá una jornada laboral de 8 horas diarias por 4 días.  

### Recursos Computacionales 

* 1 maquina física 
Sistema operativo Windows 10 de 32 bits  
Memoria RAM 16 Gigas 
Disco 512Gb SSD 

* 1 maquina física  
Sistema operativo Windows 11 de 64 bits  
Memoria RAM 32 Gigas 
Disco 250 Gb SSD 

* 1 maquina física  
Sistema operativo Ubuntu de 64 bits 
Memoria RAM 32 Gigas 
Disco 1 Tera SSD 

* 1 maquina física  
Sistema operativo Windows 10 de 64 bits  
Memoria RAM 16 Gigas 
Disco 1 Tera SSD 

* Celular Xiaomi Redmi 8
Android 10
RAM 2GB

* Celular Xiaomi Redmi 12
Android 13
RAM 8GB

* Celular Samsung S20
Android 13
RAM 6GB

* Celular Huawei 
Emui 12
RAM 4GB

* Celular Redmi Note 8
Android 11
RAM 4GB

* Emulador Pixel 1 
Android 7.0

* Emulador Pixel 1
Android 7.1

* Emulador Pixel 5
Android 8.0

* Emulador Pixel 6
Android 8.1

* Emulador Pixel 7
Android 9.0

* Emulador Pixel 5
Android 11.0

* Emulador Nexus 6
Android 6.0

* Emulador Nexus 6
Android 13.0

### Recursos Económicos para la contratación de servicios/personal: 

No se cuenta con recursos económicos para la contratación de servicios externos 

### TNT (Técnicas, Niveles y Tipos) de pruebas: 
|Nivel| Tipo| Técnica| Objetivo|
|------------|---------|--------|---------|
|Sistema| Funcional/Positivas-Negativas| Manuales| Realizar pruebas exploratorias|
|Sistema| Funcional/Negativas| Espresso-APIs de automatización| Realizar pruebas automatizadas E2E|
|Sistema| Funcional/Negativas| Monkey| Realizar pruebas reconocimiento|
|Sistema| Funcional/Negativas| RIB| Realizar pruebas reconocimiento|
|Sistema| Técnica | Android profiler | Ejecutar **análisis de desempeño** |
|Sistema| Técnica | Test de Accesibilidad de Google | Ejecutar **análisis de accesibilidad** |

### Distribución de Esfuerzo 
| Nivel| Tiempo| Objetivo| Descripción|
|------------|---------|--------|---------|
|Sistema|2 horas persona | Realizar pruebas exploratorias|-Pruebas exploratorias con videos y reportes de issues con 1 ingeniero (2hrs/persona)|
|Sistema|4 horas máquina 8 horas Celular 22 horas persona |Realizar pruebas automatizadas E2E|-Reconocimiento con Esspreso con 4 ingenieros (2hrs/persona)|
|| ||- Ejecución de pruebas con 1 maquina (4hrs/maquina)|
|| ||- Ejecución de pruebas con 2 celulares (4hrs/celular)|
|| ||- Interpretación de los reportes de pruebas con 2 ingenieros (5hrs/persona)|
|Sistema|2 horas maquina 2 horas persona |Realizar pruebas de reconocimiento - Monkey |-Reconocimiento Monkey con 2 ingenieros |
|| ||- Ejecución de pruebas con 1 maquina (2hrs/maquina)|
|Sistema|2 horas maquina 2 horas persona |Realizar pruebas de reconocimiento - Firebase Testlab |-Reconocimiento Firebase Testlab con 2 ingenieros |
|| ||- Ejecución de pruebas con 1 maquina (2hrs/maquina)|
|Sistema|3 horas maquina 3 horas persona |Ejecutar análisis de desempeño - Android profiler |-Reconocimiento Android profiler con 2 ingenieros |
|| ||- Ejecución análisis de desempeño 1 maquina (3hrs/maquina)|
|Sistema|3 horas maquina 3 horas persona |Ejecutar análisis de accesibilidad - Test de Accesibilidad de Google |-Test de Accesibilidad de Google con 2 ingenieros |
|| ||- Ejecución Test de Accesibilidad de Google 1 maquina (3hrs/maquina)|

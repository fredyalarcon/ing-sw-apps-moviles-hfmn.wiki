# Resultados de las pruebas manuales y automatizadas

### HU008 - Asociar tracks con un álbum

1. Las pruebas manuales nos permitieron ver que la funcionalidad de asociar tracks a un álbum cumple con los criterios de aceptación definidos para la historia de usuario.
2. Las pruebas automatizadas nos permiten ejecutar rápidamente la aplicación, cuando se realizaban modificaciones para determinar si teníamos algún cambio presupuestado en la asociación de tracks a álbumes. 
3. En las ejecuciones manuales después de las micro optimizaciones y no se generan errores.
4. Se realizan la ejecución de las prueba con Esspreso y no se generan errores.
5. Se realizan las mejoras de accesibilidad y no se generan errores. 

### HU009 - Comentar un álbum
1. Las pruebas manuales nos permitieron ver que la funcionalidad de Comentar un álbum cumple con los criterios de aceptación definidos para la historia de usuario.
2. Las pruebas automatizadas nos permiten ejecutar rápidamente la aplicación, cuando se realizaban modificaciones para determinar si teníamos algún cambio presupuestado en la creación y listado de Comentario de un álbum. 
3. En las ejecuciones manuales después de las micro optimizaciones y no se generan errores.
4. Se realizan la ejecución de las prueba con Esspreso y no se generan errores.
5. Se realizan las mejoras de accesibilidad y no se generan errores.

### HU015 - Agregar un álbum a un artista
1. Las pruebas manuales nos permitieron ver que la funcionalidad de Agregar un álbum a un artista cumple con los criterios de aceptación definidos para la historia de usuario.
2. Las pruebas automatizadas nos permiten ejecutar rápidamente la aplicación, cuando se realizaban modificaciones para determinar si teníamos algún cambio presupuestado en la opción de Agregar un álbum a un artista. 
3. En las ejecuciones manuales después de las micro optimizaciones y no se generan errores.
4. Se realizan la ejecución de las prueba con Esspreso y no se generan errores. 
5. Se realizan las mejoras de accesibilidad y no se generan errores.

### HU001 - Consultar catálogo de álbumes

1. En las ejecuciones manuales después de las micro optimizaciones y no se generan errores.
2. Se realizan la ejecución de las prueba con Esspreso y no se generan errores. 

### HU002 - Consultar la información detallada de un álbum

1. En las ejecuciones manuales después de las micro optimizaciones y no se generan errores.
2. Se realizan la ejecución de las prueba con Esspreso y no se generan errores. 

### HU003 - Consultar el listado de artistas
1. En las ejecuciones manuales después de las micro optimizaciones y no se genera errores.
2. Se realizan la ejecución de las prueba con Esspreso y no se generan errores. 

### HU004 - Consultar la información detallada de un artista
1. En las ejecuciones manuales después de las micro optimizaciones y no se genera errores.
2. Se realizan la ejecución de las prueba con Esspreso y no se generan errores. 

### HU007 - Crear un álbum
1. En las ejecuciones manuales después de las micro optimizaciones y no se genera errores.
2. Se realizan la ejecución de las prueba con Esspreso y no se generan errores. 

##  Resultado pruebas Monkey

Se realiza la ejecución de la aplicación usando el Monkey:
1. Se ejecuta el Monkey para toda la aplicación, donde se evidencia la generación de un bug cuando se selecciona un artista de tipo banda se realiza la documentación correspondiente al bug y se realiza la corrección. [Bug88](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/issues/88)

Vídeo de prueba: [Monkey](https://youtu.be/a8a9ObvtZug)

##  Resultado pruebas Firebase Testlab

Se realiza la ejecución de la aplicación usando Firebase Testlab:
1. La ejecución de la aplicación se realiza de forma correcta pasando por todas las pantallas de la aplicación hasta llegar a la funcionalidad de crear un álbum donde se indica un genero que no existe. [Bug91](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/issues/91)

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/4d0761af-ee4a-4e1f-916d-48660c86b480)
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/a75cf312-47d7-4d79-ac27-85d29480513b)

Grafo generado de la exploración de la aplicación:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/40136f5a-fdba-4f8a-9b67-2cc34f7d3e17)

Se muestra el punto donde la aplicación genero el error.
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/1c06f286-9a2d-4745-9dd3-d7c5e10c5c49)

Error generado:
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/1e328f5c-0b69-40ba-9740-3db4af5868f7)

Vídeo de prueba: [Firebase Testlab](https://youtu.be/vvrWR6Quwb0)
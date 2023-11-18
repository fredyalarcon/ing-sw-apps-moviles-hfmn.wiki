# Inventario de pruebas

Aplicación bajo pruebas (APB)| Vinilos  |
-- | ------- |
Versión/Hash commit | Release 2.0 | 
Ambiente de pruebas | Celular Xiaomi Redmi 8 Android 10, Celular Xiaomi Redmi 12 Android 13, Celular Samsung S20 Android 13, Celular Huawei Emui 12, Celular Redmi Note 8 Android 11, Emulador: Android 6.0, 7.0, 7.1, 8.0, 8.1, 9.0, 11.0, 13.0 | 

## HU002 Consultar la información detallada de un álbum
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 15/11/2023 | Nilson | Detalle álbum | Funcional | Positivo | Seleccionar un álbum de la lista y en otra pantalla se muestra la información del detalle |  |
PE02| 15/11/2023 | Nilson | Detalle álbum | Funcional | Positivo | Detalle muestra el título del álbum, el genero, la imagen de la portada, la fecha de lanzamiento del álbum, el sello discográfico y una descripción. |  |
PE03| 15/11/2023 | Nilson | Detalle álbum | Funcional | Positivo | En el detalle debe mostrar el título del álbum, el genero, la imagen de la portada, la fecha de lanzamiento del álbum, el sello discográfico y una descripción. |  |
PE04| 15/11/2023 | Nilson | Detalle álbum | Funcional | Positivo | En el detalle del álbum debe tener un botón para ver las canciones del álbum. |  |
PE05| 15/11/2023 | Nilson | Detalle álbum | Funcional | Positivo | En el detalle del álbum debe tener un botón para ver los comentarios del álbum. |  |

### [Evidencia Pruebas HU001](https://youtube.com/shorts/_DnPU9D10Vw)

## HU003 Consultar el listado de artistas

Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------- |------- |
PE01| 04/11/2023 | Fredy | Listar artistas | Funcional |  Positivo | Lista de artistas con datos  |  | 
PE02| 04/11/2023 | Fredy | Listar artistas | Funcional | Positivo | Lista de artistas con un dato  |  |
PE03| 04/11/2023 | Fredy | Listar artistas | Funcional | Positivo | Lista de artistas con mas de 10 datos  |  |
PE04| 04/11/2023 | Fredy | Listar artistas | Funcional | Positivo | Lista de artistas ordenada por el nombre del artista de forma ascendente.  |  |
PE05| 04/11/2023 | Fredy | Listar artistas | Funcional | Positivo | Lista de artistas contiene el nombre del artista.  |  |
PE06| 04/11/2023 | Fredy | Listar artistas | Funcional | Positivo | Lista de artistas la imagen se genera correcctamente.  |  |
PE07| 04/11/2023 | Fredy | Listar artistas | Funcional | Negativo | Salir e ingresar a la lista de artistas que se muestre toda la información|  [Bug56](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/issues/56) |
PE08| 04/11/2023 | Fredy | Listar artistas | Funcional | Negativo |Lista de álbumes revisión de las pantallas y textos.|  [Bug59](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/issues/59) |

### [Evidencia pruebas HU003](https://youtube.com/shorts/UBCUuEWByHw)
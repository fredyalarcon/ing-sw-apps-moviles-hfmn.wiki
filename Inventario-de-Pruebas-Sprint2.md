# Inventario de pruebas

Aplicación bajo pruebas (APB)| Vinilos  |
-- | ------- |
Versión/Hash commit | Release 2.0 | 
Ambiente de pruebas | celular Android 10 RAM 4GB, celular Android 11 RAM 4GB, Emulador Android 7, Emulador Android 8.0 | 

## HU001 Consultar catálogo de álbumes
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------- |------- |
PE01| 30/10/2023 | Humberto | Listar álbumes | Funcional | Negativo | Lista de álbumes sin datos en la tabla álbumes | [Bug45](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/issues/45) |
PE02| 30/10/2023 | Humberto | Listar álbumes | Funcional | Positivo | Lista de álbumes con datos  |  |
PE03| 30/10/2023 | Humberto | Listar álbumes | Funcional | Positivo | Lista de álbumes con un dato  |  |
PE04| 30/10/2023 | Humberto | Listar álbumes | Funcional | Positivo | Lista de álbumes con mas de 10 datos  |  |
PE05| 30/10/2023 | Humberto | Listar álbumes | Funcional | Positivo | Lista de álbumes ordenada por el nombre del álbum de forma ascendente.  |  |
PE06| 30/10/2023 | Humberto | Listar álbumes | Funcional | Positivo | Lista de álbumes contiene el nombre y fecha de lanzamiento.  |  |
PE07| 30/10/2023 | Humberto | Listar álbumes | Funcional | Positivo | Lista de álbumes la fecha de lanzamiento del álbum debe mostrarse en el formato DD/MM/AAAA.  |  |
PE08| 30/10/2023 | Humberto | Listar álbumes | Funcional | Negativo |Salir e ingresar a la lista de álbumes que se muestre toda la información |  [Bug55](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/issues/55) |
PE09| 30/10/2023 | Humberto | Listar álbumes | Funcional | Negativo |Lista de álbumes revisión de las pantallas y textos.|  [Bug59](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/issues/59) |
PE10| 30/10/2023 | Humberto | Listar álbumes | Funcional | Positivo |Lista de álbumes validar que salga la imagen.|  |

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
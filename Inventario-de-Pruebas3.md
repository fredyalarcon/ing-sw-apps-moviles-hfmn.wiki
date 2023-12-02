# Inventario de pruebas

Aplicación bajo pruebas (APB)| Vinilos  |
-- | ------- |
Versión/Hash commit | Release 3.0 | 
Ambiente de pruebas | Celular Xiaomi Redmi 8 Android 10, Celular Xiaomi Redmi 12 Android 13, Celular Samsung S20 Android 13, Celular Huawei Emui 12, Celular Redmi Note 8 Android 11, Emulador: Android 6.0, 7.0, 7.1, 8.0, 8.1, 9.0, 11.0, 13.0 | 

## HU008 Asociar tracks con un álbum
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 28/11/2023 | Nilson | Asociar tracks | Funcional | Positivo | En el detalle del álbum seleccionar canciones para visualizar las que se encuentran asociadas al álbum |  |
PE02| 28/11/2023 | Nilson | Detalle álbum | Funcional | Positivo | Validar que no exista otro track con el mismo título |  |
PE03| 28/11/2023 | Nilson | Detalle álbum | Funcional | Positivo | El catalogo de canciones debe actualizar |  |
PE04| 28/11/2023 | Nilson | Detalle álbum | Funcional | Positivo | Cuando se ingresa como coleccionista debe existir la opción para asociar un track. |  |
PE05| 29/11/2023 | Fredy | Detalle álbum | Funcional | Positivo | Cuando se ingresa como visitante solamente debe mostrar el listado sin opción de asociar nuevos tracks |  |
PE06| 29/11/2023 | Fredy  | Detalle álbum  | Funcional | Positivo | Al momento de asociar debe aparecer una pantalla con el título y la duración |  |
PE07| 29/11/2023 | Fredy  | Detalle álbum  | Funcional | Positivo | Validar el cumplimiento de los criterios de aceptación |  |
PE08| 29/11/2023 | Fredy  | Detalle álbum  | Funcional | Positivo | Revisar la historia después de hacer las mejoras de accesibilidad |   |

## HU009 Comentar un álbum
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 01/12/2023 | Monica | Comentar un álbum | Funcional | Positivo | En el detalle del álbum al seleccionar comentarios se deben visualizar los que se encuentran asociados al álbum |  |
PE02| 01/12/2023 | Monica | Comentar un álbum  | Funcional | Positivo | Se debe mostrar un listado con todos los comentarios con la descripción y rating |  |
PE03| 01/12/2023 | Monica | Comentar un álbum  | Funcional | Positivo | Para el coleccionista debe existir la opción de crear comentario |  |
PE04| 01/12/2023 | Monica | Comentar un álbum   | Funcional | Positivo | La pantalla comentario debe permitir el ingreso de la descripción de comentario y el valor del raiting |  |
PE05| 01/12/2023 | Monica | Comentar un álbum    | Funcional | Positivo | Validar el cumplimiento de los criterios de aceptación |  |
PE06| 01/12/2023 | Monica | Comentar un álbum | Funcional | Positivo |  Se debe validar que el cancelar regrese a la lista de comentarios |  |
PE07| 01/12/2023 | Monica | Comentar un álbum | Funcional | Positivo |  Se debe validar que al guardar el comentario quedo correctamente almacenado |  |
PE08| 01/12/2023 | Monica | Comentar un álbum | Funcional | Positivo | Revisar la historia después de hacer las mejoras de accesibilidad |   |

## HU015 Agregar un álbum a un artista
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 25/11/2023 | Humberto | Agregar artista | Funcional | Positivo | En el detalle del artista debe existir la opción álbumes |  |
PE02| 25/11/2023 | Humberto | Agregar artista  | Funcional | Positivo | Al seleccionar la opción álbumes aparece una pantalla para agregar un álbum existente a un artista. |  |
PE03| 25/11/2023 | Humberto | Agregar artista  | Funcional | Positivo | Al seleccionar álbum se deben mostrar todos los que se han creado en la aplicación |  |
PE04| 25/11/2023 | Humberto | Agregar artista  | Funcional | Positivo | Al seleccionar cancelar debe retornar al listado de álbumes asociados al artista |  |
PE05| 25/11/2023 | Humberto | Agregar artista  | Funcional | Positivo | Validar el cumplimiento de los criterios de aceptación |  |
PE06| 25/11/2023 | Humberto | Agregar artista  | Funcional | Positivo | Revisar la historia después de hacer las mejoras de accesibilidad |   |

## HU001 Consultar catálogo de álbumes
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 30/11/2023 | Humberto | Consultar álbumes | Funcional | Positivo | Revisar la historia después de hacer las mejoras de accesibilidad |  |
PE02| 30/11/2023 | Humberto | Consultar álbumes | Funcional | Positivo | Validar el cumplimiento de los criterios de aceptación |  |

## HU002 Consultar la información detallada de un álbum
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 01/12/2023 | Fredy | Detalle álbum | Funcional | Positivo | Revisar la historia después de hacer las mejoras de accesibilidad |  |
PE02| 01/12/2023 | Fredy | Detalle álbum | Funcional | Positivo | Validar el cumplimiento de los criterios de aceptación |  |

## HU003 Consultar el listado de artistas
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 30/11/2023 | Nilson | Consultar artistas | Funcional | Positivo | Revisar la historia después de hacer las mejoras de accesibilidad |  |
PE02| 30/11/2023 | Nilson | Consultar artistas | Funcional | Positivo | Validar el cumplimiento de los criterios de aceptación |  |

## HU004 Consultar la información detallada de un artista
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 02/12/2023 | Monica | Detalle artista | Funcional | Positivo | Revisar la historia después de hacer las mejoras de accesibilidad |  |
PE02| 02/12/2023 | Monica | Detalle artista | Funcional | Positivo | Validar el cumplimiento de los criterios de aceptación |  |

## HU007 Crear un álbum
Identificador de la prueba| Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de escenario | Nombre del escenario | Errores encontrados |
-- | ------- |------- |------- |------- |------- |------------------------------- |------- |
PE01| 30/11/2023 | Fredy | Crear un álbum | Funcional | Positivo | Revisar la historia después de hacer las mejoras de accesibilidad |  |
PE02| 30/11/2023 | Fredy | Crear un álbum | Funcional | Positivo | Validar el cumplimiento de los criterios de aceptación |  |


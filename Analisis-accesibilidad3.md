# Análisis de accesibilidad

Al realizar la ejecución de Android Lint en la opción de accesibilidad se presentaron los siguientes warnings

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/0a195820-49b2-494b-9fd7-99127fe66180)

Después de realizar cada una de las correcciones la aplicación quedo con el siguiente reporte:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/34ce44a3-b216-4fb5-9819-f869c773797d)

Se realiza la ejecución con la Test Test de Accesibilidad de Google generando el siguiente reporte:

1. Este elemento tiene una altura de 24dp. ¿Por qué no la aumentas a 48dp o a un valor superior? Es posible que el contenedor principal esté procesando eventos de entrada táctil para este elemento.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/6cba74cd-5965-4fae-942a-fa2a0054de12)

Al realizar el ajuste correspondiente queda como se muestra en la siguiente imagen:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/620568f1-8b52-45d5-b6a0-1c160162d1bd)

2. Este elemento tiene una altura de 22dp. ¿Por qué no la aumentas a 48dp o a un valor superior?
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/3235e913-4178-4fd3-8056-057953cc23fe)

3. Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla.
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/6c9512d8-7395-4f7e-bfed-0cb9c0f7c8e2)

Después de los cambios:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/88027ed3-5449-42cf-8d2d-02efaeac9ee2)


4. La relación de contraste de la imagen es 1,77. Esta relación se basa en un color de primer plano estimado de #B8B8B8 y un color de fondo estimado de #F2F2F2. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?
La relación de contraste de la imagen es 2,03. Esta relación se basa en un color de primer plano estimado de #B6B6B6 y un color de fondo estimado de #FFFFFF.
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #C08B9F y un color de fondo estimado de #FFFFFF.
El texto hablado de este elemento en el que se puede hacer clic: "Caratula del album, A, 15/12/1985" es idéntico al de otros 3 elementos.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/4517e287-e573-4851-8250-c8edcaf89061)

5. Es posible que este elemento no tenga una etiqueta que pueda leer un lector de pantalla. 
El texto hablado de este elemento en el que no se puede hacer clic: "Caratula del album" es idéntico al de otros 1 elementos.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/8ea2a900-ba66-4997-9e91-581426a6d4fa)

Después de las correcciones:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/74232ae6-2476-4f8d-9fbd-9770a534f138)


6. La relación de contraste del texto del elemento es 2,68. Esta cifra se basa en una estimación del color #9E9E9E del primer plano y del color #FFFFFF del segundo plano.
La relación de contraste del texto del elemento es 3,59. Esta cifra se basa en una estimación del color #878787 del primer plano y del color #FFFFFF del segundo plano. Te recomendamos que uses colores que aumenten la relación de contraste más de 4,50 para textos de pequeño tamaño o a 3,00 para textos de gran tamaño.
El texto hablado de este elemento en el que se puede hacer clic: "0" es idéntico al de otros 1 elementos.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/4b634042-fba4-435b-86bf-002c6a33ab46)

7. La relación de contraste de la imagen es 2,03. Esta relación se basa en un color de primer plano estimado de #B6B6B6 y un color de fondo estimado de #FFFFFF.
El texto hablado de este elemento en el que se puede hacer clic: "Imagen, Andres Cepeda" es idéntico al de otros 1 elementos.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/ea8417a8-87c4-41bb-9a97-4bc8038dec5e)

8. La relación de contraste de la imagen es 2,79. Esta relación se basa en un color de primer plano estimado de #999596 y un color de fondo estimado de #F8F8F8.
La relación de contraste de la imagen es 2,34. Esta relación se basa en un color de primer plano estimado de #A9A9AC y un color de fondo estimado de #FFFFFF.
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que se puede hacer clic: "Caratula del album, Buscando América, 01/08/1984" es idéntico al de otros 1 elementos.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/2df930f0-3bed-4136-a07f-20da6176efef)

Después de los cambios:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/97cb97b5-15b7-40e8-9459-4e7036ebc952)

9. La relación de contraste de la imagen es 2,68. Esta relación se basa en un color de primer plano estimado de #9E9E9E y un color de fondo estimado de #FFFFFF. 
Posible texto detectado: Álbum
Comprueba que la etiqueta de accesibilidad de este elemento incluya su texto de forma visible.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/8dea2f2e-cfae-4d2b-90aa-0cab18d3a2fa)




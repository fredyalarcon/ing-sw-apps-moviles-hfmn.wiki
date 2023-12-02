# Micro optimizaciones

Se realiza ejecución de Android Lint con el siguiente resultado inicial:

Al realizar la ejecución de Android Lint en la opción de accesibilidad se presentaron los siguientes warnings

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/0a195820-49b2-494b-9fd7-99127fe66180)

Después de realizar cada una de las correcciones la aplicación quedo con el siguiente reporte:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/34ce44a3-b216-4fb5-9819-f869c773797d)

Validación Performance

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/a0604f05-26ab-478e-9159-b290ca1397d4)

Del resultado generado vamos a enfocarnos en la solución de las sección Performance que corresponde a 68 warnings

1. Inefficient layout weight

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/976f0e7a-c6ee-4c70-9354-cb628485c1d0)

Corrección:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/62fbf3bf-14b1-48dd-99a2-0e2d600c43cc)
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/5865af6e-4cb3-4d0d-b55d-0954075bf942)

2. Invalidating All RecyclerView Data

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/64494465-2f10-4b7b-b6e7-47c17db98fd0)

Corrección:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/3ecc6eb7-ea0d-4a20-a1f9-f17515567f86)
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/0e68e27d-13a4-4725-ac30-8993d38517ea)


3. Long vector paths

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/5c023c8e-bf0f-48ba-b81a-63bd87da39d8)

No se realiza corrección porque se requiere en el programa.

4. Obsolete layout params

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/92765dae-d6f1-454b-acca-ea6cd10f12eb)

Corrección: 

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/dfb890a3-db55-4ead-b983-3800dc885e36)

5. Obsolete SDK_INT Version Check

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/6d42a80d-9984-415e-9857-908b32953a41)

Corrección:

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/37241df3-6abf-470b-b197-0e5670f8f5b5)
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/ed74ef09-b2a5-4540-8a0d-fe1f87ff6671)

6. Unused resources

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/4fce21de-edb6-4bb3-8b96-a7ca2ef2b4ba)

Corrección:
De los 51 warnings que se encontraban quedaron 32 warnings ya que corresponden a textos que se están utilizando o se utilizaran mas adelante.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/e1c7f5fc-41bc-41c5-b902-d702ef8925bf)
![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/6f8e478d-3ce9-41db-8034-12f7b8121a49)

Se realizaron correcciones a 30 warnings, de los 38 warnings que quedaron pendientes algunos no se eliminaron porque se requieren y otros por que se usarán mas adelante en la aplicación.

![image](https://github.com/fredyalarcon/ing-sw-apps-moviles-hfmn/assets/124097969/decb2b2d-81e9-4dbf-9877-3b16275fe230)


## ASR's
* Como Empleado cuando digite el código del producto, dado que el sistema opera normalmente yo quiero obtener el detalle y las promociones de este. Y debe suceder en menos de 1000ms. (Desempeño)
* Como Empleado cuando digite el código del producto, dado que el sistema opera normalmente yo quiero obtener el detalle y las promociones de este. Y debe suceder 100% de las veces. (Disponibilidad)
* Como Empleado cuando los clientes deseen realizar una compra, dado que el sistema está en sobrecarga yo quiero realizar las transacciones con éxito. Y debe suceder en menos de 200 ms con 2000 cajas funcionando al mismo tiempo. (Escalabilidad)

*** 
## Resultados y análisis de pruebas
* ### Disponibilidad
1. [**Gráfico # de threads vs. % de error**](https://ibb.co/vm90wfv)

En el eje vertical del gráfico se puede observar la proporción de fallas sobre la cantidad de consultas totales realizadas; en el eje horizontal están ubicados la cantidad de consultas realizadas al tiempo (carga medida en número de threads). En el gráfico es posible visualizar que con una carga de 14300 consultas al tiempo la cantidad de errores crece aceleradamente y desde una carga de 16000 consultas crece desaceleradamente pero con una intensidad considerable igualmente. Previo a la carga de 14300 threads, el porcentaje de error de las pruebas es prácticamente 0%.

2. [**Error vs. # de threads** ](https://ibb.co/TtMsBSv) (siendo 0 "no hubo error" y 1 "hubo error")

3. [**Zoom a: Error vs. # de threads**  ](https://ibb.co/SKfFMz7) (siendo 0 "no hubo error" y 1 "hubo error")

En esta prueba de disponibilidad se notó que cuando el sistema presenta errores, este se recupera de manera que garantiza la disponibilidad a pesar de la cantidad de threads que están haciendo peticiones al mismo tiempo, los cuales alcanzan a llegar a los 2325.

A partir de lo anterior podemos concluir que como empleado cuando se digite el código de un producto, dado que el sistema opera normalmente, se obtendrá el detalle y las promociones de este. Hay cierto porcentaje de error debido a que el hardware en el que se está procesando la información no es suficiente. Por esto, el ASR no se cumple al 100%.


* ### Desempeño
[**Gráfico # de threads vs. % de error**](https://ibb.co/m4ZpkT6)

El tiempo promedio de respuesta por consulta cuando la cantidad de consultas empieza a elevarse es bastante volátil al principio, pero en términos generales tiene un crecimiento controlado, que inicialmente es acelerado hasta aproximadamente una carga de 900 consultas y luego crece linealmente hasta aproximadamente 2000 consultas. El punto de inflexión es 2019 consultas concurrentes. Durante todas las pruebas se cumple que bajo una operación normal del sistema se obtiene el detalle y las promociones del producto del cual se digite su código en un tiempo promedio no mayor a 1 segundo. Sin embargo, la cantidad de usuarios con los que se hicieron las pruebas son menores a los que habría normalmente, dado que, al igual que en el ASR de Disponibilidad, el hardware no fue suficiente y hubo la necesidad de disminuir los usuarios.


* ### Escalabilidad
[**Gráfico tiempo promedio vs. # de transacciones**](https://ibb.co/rdWCLTp)
Con una serie de 6000 pruebas la diferencia de desempeño entre tener una carga constante de 100 threads o 1000 threads que realizan una compra. Se puede observar que hay una mayor volatilidad y un tiempo medio mayor de compra con la carga de 1000 threads. La carga de 1000 threads igual es resoluble en menos de 1000 milisegundos. Por lo tanto, el requerimiento arquitecturalmente significativo se logra cumplir, aunque estos no serían los parámetros que esperaría el sistema de ATPos, son menores a los esperados.
***
## SAD
* [**Modelo de Dominio**](https://www.lucidchart.com/invitations/accept/26db0eb9-8794-44f4-bef9-7282a782bb09)

* [**Diagrama de Contexto**](https://www.lucidchart.com/invitations/accept/82de22bf-b86a-4bf4-b835-7a6ab6ba75cf)

* [**Modelo de Despliegue**](https://www.lucidchart.com/invitations/accept/e0b445ae-a0d9-4692-9ca2-8134acfac188)

* [**Modelo de Componentes**](https://www.lucidchart.com/invitations/accept/76730924-1332-4c2b-a606-c1a5838371e8)

***
## Link a Taiga 
[S3 Mi Favorito](https://tree.taiga.io/project/diromero1-isis2503-201910-s3-mifavorito/backlog)
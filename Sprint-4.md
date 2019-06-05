#### Líder : Diego Riveros
## ASR's
* Como Empleado cuando digite el código del producto, dado que el sistema opera normalmente yo quiero obtener el detalle y las promociones de este. Y debe suceder en menos de 1000ms. (Latencia) 

* Como desarrollador al hacer alguna actualización o modificación en el microservicio de Pay en ambiente de producción, dado que el sistema opera normalmente quiero que este funcione correctamente sin afectar otros microservicios. Y debe suceder en un tiempo máximo de 5 horas. (Mantenibilidad)

## MODELOS
* [**Modelo Microservicios**](https://www.lucidchart.com/invitations/accept/5be4ab5e-fe5d-49b9-a8c2-a93ad85c6e8f)

* [**Diagrama de Contexto**](https://www.lucidchart.com/invitations/accept/88c8638b-2a2d-4755-a7fe-134376420a94
)

* [**Modelo de Dominio**](https://www.lucidchart.com/invitations/accept/30eeb559-d136-4ae3-9725-2ec7c9cf14fa)

* [**Diagrama Entidad-Relación**](https://www.lucidchart.com/invitations/accept/91749c2d-4301-4e3d-9d87-610390a3a70e)

* [**BPMN Transacción**](https://www.lucidchart.com/invitations/accept/f4ebf9c0-3aba-47d2-91d1-b35cdabd14c2
)

* [**Modelo de Componentes**](https://www.lucidchart.com/invitations/accept/f4e617c7-f1cc-470c-b8d7-e8bac6de4370)

* [**Modelo de Despliegue**](https://www.lucidchart.com/invitations/accept/c6a538ee-921e-4fb6-9bc1-15e286725061)

***
## Link a Taiga 
[S3 Mi Favorito](https://tree.taiga.io/project/diromero1-isis2503-201910-s3-mifavorito/backlog) (ASRs con tag "sprint4")

## Modificaciones en la arquitectura
### [**Video**](https://youtu.be/s_Rj0_wj5zo)
Para poder dar cumplimiento a los ASR's planteados se hicieron las siguientes modificaciones a nivel de arquitectura:
* Tanto en el modelo de componentes como de despliegue se añadieron los _**microservicios**_ definidos: Orquestador, Transacción, Pagos, Facturas, Bodegas, Productos, Promoción y los servicios locales de Productos, Promoción y Bodega.
* Se maneja la táctica de publicador-suscriptor con un _**Broker**_, de tal manera que los servicios de Productos, Promoción y Bodega publican el el broker y los servicios locales mantienen su información consistente actualizándose de los datos dejados en el broker.

* Se incluyó una _**tabla de la dirección de los microservicios**_, de tal forma que si Eureka Server no le responde al cliente, se puede acceder a la misma. Garantizando así, la disponibilidad de los microservicios ante solicitudes así el enrutador no responda como se espera. 
  * Microservicio de Producto
    * Base de datos: Mongo
    * Se escogió debido a su _**flexibilidad**_ al tener que agregar nuevos campos (Como lo son los promedio de compras, campos para hallar promedios, entre otros) . Y, a su _**rápido acceso**_ al obtener información necesaria para una transacción(ejemplo indexar el idProducto). Además de que inserta datos de una manera más eficiente. 

  * Microservicio de Promoción
    * Base de datos: Redis
    * Se escogió por su velocidad de respuesta para hallar la promociones de un producto. Es la mejor opción para _**disminuir la latencia**_ en el microservicio. 
  * Microservicios de Pago, Factura y Transacción
    * Base de datos: Relacional (MySql)
    * Se escogió debido a que se espera que haya complejos queries que dependen de muchos joins entre tablas, por lo tanto se decidió tener bases de datos relacionales para estos microservicios. 

* Para el evento del Cashier (una de las representaciones del cliente), se tiene un **_Indexeddb_** que se encarga de guardar la información de las siguientes transacciones que se vayan a hacer cuando no hay internet y un _**Indexeddb uploader**_ se encarga de subir la información guardada cuando haya internet.

## Análisis pruebas

#### ASR Latencia
Para poder corroborar que se cumple con que se obtiene el detalle y las promociones de un producto en menos de 1 segundo, se realizó una [**prueba**](https://ibb.co/128hQ06) en la que se tenía un get de esto.

 El [**resultado de la prueba**](https://ibb.co/6rFpRj4) fue exitoso y el [**tiempo**](https://ibb.co/FHKskQ2) obtenido de respuesta fue de 0.035 segundos, tiempo que cumple con el requerimiento planteado. Se atribuye en gran medida a la base de datos escogida este tiempo tan rápido

#### ASR Mantenibilidad
Para poder corroborar que se cumple con nuestro ASR de mantenibilidad, una vez teníamos todos los microservicios funcionando e integrados, se cambió el microservicio de Pago de lenguaje de programación (Estaba en Java y se pasó a Python), cuestión que se tiene en cuenta como modificaciones en ambiente de desarrollo. Una vez se terminó esto, hacer la integración de nuevo y que el microservicio funcionara correctamente tomó 3 horas y 47 minutos cronometrados, todo esto sin afectar a ninguno de los otros microservicios que estaban en funcionamiento.

Aquí se evidencia cuando el microservicio se encontraba [**desarrollado en java**](https://ibb.co/p2RrTZ4) y [**funcionaba correctamente**](https://ibb.co/YhydrfD).

Y después de pasarlo tenemos el [**microservicio en python**](https://ibb.co/hcJVZPq) que está funcionado también [**correctamente**](https://ibb.co/Bg2Z0TB).

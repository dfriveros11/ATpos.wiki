## ASR's
* Como administrador cuando un empleado realice una transacción, dado que el sistema opera normalmente yo quiero que la información de la transacción sea consistente con la operación realizada. Y debe suceder el 100% de las veces

* Como administrador cuando un empleado haga consultas de las transacciones del negocio, dado que el sistema opera normalmente yo quiero que no tengan acceso a la información, solo que puedan crear las transacciones. Y debe suceder el 100% de las veces


## SAD
* [**Modelo de Componentes**](https://www.lucidchart.com/invitations/accept/ea4afc82-6af0-45b2-a0d3-e7829000902c)

* [**Diagrama de Contexto**](https://www.lucidchart.com/invitations/accept/82de22bf-b86a-4bf4-b835-7a6ab6ba75cf)

* [**Modelo de Dominio**](https://www.lucidchart.com/invitations/accept/26db0eb9-8794-44f4-bef9-7282a782bb09)

* [**Modelo de Despliegue**](https://www.lucidchart.com/documents/edit/f429afee-a980-4fe2-a4d6-f2ff4861dfa3/0)


***
## Link a Taiga 
[S3 Mi Favorito](https://tree.taiga.io/project/diromero1-isis2503-201910-s3-mifavorito/backlog) (ASRs con tag "sprint3")

## Modificaciones en la arquitectura
Para resolver el problema de Integridad, se implementaron nuevos componentes claves en la arquitectura, los cuales son: (1) KeyManager y (2) TrustManager, los cuales se encargan de (1) generar las llaves y (2) verificar la integridad de las transacciones enviadas respectivamente. 

Para resolver el problema de confidencialidad, se mantuvo el componente de Autenticación externa, que en nuestro caso fue Auth0 y, mediante permisos de autenticación se permite o no crear una transacción.


## Análisis pruebas
A continuación se analizarán las pruebas realizadas para corroborar el funcionamiento de la implementación de nuestra arquitectura para solucionar cada uno de los ASR's:

#### ASR Integridad
Se implementó un servidor que actúa garantizando la integridad de la información de la transacción realizada y un componente que genera las llaves y certificado que le va a dar la llave pública de la transacción a este servidor para que corrobore la integridad del mismo.

En la implementación realizada se obtuvo que el servidor identifica con éxito cuando la integridad de la transacción se ha visto alterada o no. De esta manera, se garantiza que la transacción sea consistente con la operación realizada.

Aquí se ve el [envío de la transacción con su firma](https://ibb.co/B3XXqwK)

Encontramos así:

[Verificación Integridad OK](https://ibb.co/S3GZdyg)

[Error en verificación Integridad](https://ibb.co/rsNsPpN)

[Integración](https://ibb.co/WfDz826)

#### ASR Confidencialidad
Se implementó la integración del servicio externo de _Auth0_ para que pueda validar el rol de cada persona que intente realizar acciones en las Transacciones. Estos roles fueron definidos como los _scopes_ de _readProduct_, _readProducts_, _writeProducts_ y _deleteProducts_. En donde cada uno de ellos cuenta con los permisos de: leer un producto, leer varios productos, registrar y persistir los productos y eliminar los productos respectivamente. A continuación, se muestran _screenshots_ de cada uno de los roles y sus acciones integrado en la aplicación, y la implementación de un SuperUsuario el cual puede realizar todas las acciones mencionadas anteriormente.

* [**Implementación**](https://ibb.co/Lg5Vr27)
* [**Variables de Ambiente**](https://ibb.co/RjzQ1Zz)
* [**Token del Usuario**](https://ibb.co/Rb976By)
* [**Validación del usuario**](https://ibb.co/dkdx9Jr)
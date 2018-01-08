Para el desarrollo del presente proyecto se utilizo la arquitectura de programacion por capas, la cual tiene como objetivo separar en capas, usualmente estas capas son llamadas presentacion, negocios y datos.

Capa de Presentacion: es al presentacion del software al usuario, debe cumplir con su proposito con el usuario final, tener una presentacion facil y amigable. Dicha capa esta estrechamente relacionada con la capa de negocios

Capa de logica de negocios: capa donde se procesan las peticiones del suuario, ademas de poseer las reglas de negocio de la aplicacion 

Capa de Datos: Se encarga de las transacciones con la base de datos. Contiene las cosnultas realizadas a la base de datos. Dicha capa es la encargada de transferir la informacion obtenida de la base de datos a la capa de negocios

Capa de Entidades: contiene todos los objetos que representan el negocio, dicha capa tiene comunicacion con las 3 anteriores, su objetivo principal es servir de puente para el transporte de datos

Para su eleccion el equipo de trabajo se baso en la ventajas ofrecidas por la arquitectura, ademas de ser una de las mas utilizadas en la programacion orientada a objetos, como:

-Mantenibilidad: en el caso de que exista algun cambio, éste solo necesita ser realizado en el nivel o capa que corresponda, haciendo que sea mas facil y evitando la propabilidad de dañar el codigo

-Reusabilidad: permite la reutilizacion del codigo, haciendo posible reutilizar el codigo de la capa de logica de negocios

-PERMITE MIGRAR EL MOTOR BD SIN GRANDES IMPACTOS
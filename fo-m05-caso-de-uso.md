## Modulo 5: Reservacion de las clases y evaluacion de los instructores   
*** 
### Caso de Uso: Consultar Clases
### Codigo: CU_FOM05_01
#### 1. Informacion Caracteristica 

**1.1. Precondiciones:**  
>1.1.1. Usuario debe estar registrado.   
1.1.2. Conexion de red  

**1.2. Condicion final de exito:**  
>1.2.1. Muestra la lista de clases disponibles. 
 
**1.3. Condicion final de fallo:**  
>1.3.1. Usuario no logra acceder a la lista 
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario solicite consulta de clases disponibles  

#### 2. Escenario principale de exito
>2.1. Usuario solicite consultar las clases disponibles  
2.2. Se muestra la lista de las clases 
#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificacion 
***
### Caso de Uso: Reservar Clase
### Codigo: CU_FOM05_02
#### 1. Informacion Caracteristica 

**1.1. Precondiciones:**  
>1.1.1. Usuario debe estar registrado.  
1.1.2. Conexion de red  

**1.2. Condicion final de exito:**  
>1.2.1. Reserva exitosa de la clase.  
 
**1.3. Condicion final de fallo:**  
>1.3.1. La reserva no se efectúa se forma exitosa.  
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario solicita la reserva de una clase.   

#### 2. Escenario principale de exito
>2.1. Se muestra la lista de las clases disponibles  
2.2. El Usuario selecciona la clase de su preferencia  
2.3. Selecciona el horario e instructor de su preferencia  
2.4. Se registra la reserva de la clase  
#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificacion 
***
### Caso de Uso: Eliminar Reserva
### Codigo: CU_FOM05_03
#### 1. Informacion Caracteristica 

**1.1. Precondiciones:**  
>1.1.1. Usuario debe estar registrado.  
1.1.2. Conexion de red  
1.1.3. Deben existir reservas hechas por el usuario  

**1.2. Condicion final de exito:**  
>1.2.1. Elimina la reserva del usuario  
 
**1.3. Condicion final de fallo:**  
>1.3.1. La reserva no se elimina con éxito  
  
**1.4. Actor primario:**  
>Usuario

**1.5. Disparador:**  
>1.5.1. El usuario solicita la eliminación de su reserva  

#### 2. Escenario principale de exito 
>2.1. Se muestra la lista de reservas realizadas por el usuario  
2.2. EL usuario selecciona la reserva a eliminar  
2.3. Se elimina la reserva del sistema  

#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificacion 
***
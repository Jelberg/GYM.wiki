## Modulo 5: Reservación de las clases y evaluación de los instructores   
*** 
### Caso de Uso: Consultar Clases
### Código: CU_FOM05_01
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Usuario debe estar registrado.   
1.1.2. Conexión de red  
1.2.3. Usuario debe loggearse en el sistema

**1.2. Condición final de éxito:**  
>1.2.1. Muestra la lista de clases disponibles. 
 
**1.3. Condición final de fallo:**  
>1.3.1. Usuario no logra acceder a la lista 
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario solicite consulta de clases disponibles  

#### 2. Escenario principal de éxito
>2.1. Usuario solicite consultar las clases disponibles  
2.2. Se muestra la lista de las clases 
#### 3. Extensiones 
2.2. El usuario puede regresar a la pagina principal
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Reservar Clase
### Código: CU_FOM05_02
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Usuario debe estar registrado.  
1.1.2. Conexión de red  
1.1.3. Usuario debe loggearse en sistema

**1.2. Condición final de éxito:**  
>1.2.1. Reserva exitosa de la clase.  
 
**1.3. Condición final de fallo:**  
>1.3.1. La reserva no se efectúa se forma exitosa.  
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario solicita la reserva de una clase.   

#### 2. Escenario principal de éxito
>2.1. Se muestra la lista de las clases disponibles  
2.2. El Usuario selecciona la clase, horario e instructor de su preferencia  
2.3. Se registra la reserva de la clase
2.4. Se informa al usuario que la clase ha sido registrada  
#### 3. Extensiones
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Eliminar Reserva
### Código: CU_FOM05_03
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Usuario debe estar registrado.  
1.1.2. Conexión de red  
1.1.3. Deben existir reservas hechas por el usuario  

**1.2. Condición final de éxito:**  
>1.2.1. Elimina la reserva del usuario  
 
**1.3. Condición final de fallo:**  
>1.3.1. La reserva no se elimina con éxito  
  
**1.4. Actor primario:**  
>Usuario

**1.5. Disparador:**  
>1.5.1. El usuario solicita la eliminación de su reserva  

#### 2. Escenario principal de éxito 
>2.1. Se muestra la lista de reservas realizadas por el usuario  
2.2. EL usuario selecciona la reserva a eliminar  
2.3. Se elimina la reserva del sistema  

#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Consultar Valoración
### Código: CU_FOM05_04
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Conexión de red  
1.1.2. Usuario debe estar registrado  
1.1.3. Iniciar Sesión  

**1.2. Condición final de éxito:**  
>1.2.1. El sistema mostrará una lista con la valoración obtenida en cada una de las clases. 
 
**1.3. Condición final de fallo:**  
>1.3.1. No se pudo realizar la carga de la información relacionada a la valoración obtenida.
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción Valoración en el menú de clases

#### 2. Escenario principal de éxito
>2.1. El usuario selecciona la opción "Ver Valoración" en el menú de clases  
2.2. Se muestra la valoración obtenida en cada clase.
#### 3. Extensiones 
>3.1. El usuario selecciona la opción regresar.
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Eliminar Valoración
### Código: CU_FOM05_05
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Conexión de red   
1.1.2. Usuario debe estar registrado  
1.1.3. Iniciar Sesión  
1.1.4. El usuario debe tener valoraciones  

**1.2. Condición final de éxito:**  
>1.2.1. El usuario eliminará la valoración seleccionada.
 
**1.3. Condición final de fallo:**  
>1.3.1. El sistema no logra eliminar la valoración
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción Eliminar Valoración

#### 2. Escenario principal de éxito  
>2.1. Se muestra la lista de valoraciones del usuario   
2.2. El usuario selecciona la valoración a eliminar  
2.3. Se elimina la valoración seleccionada del sistema    
#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Consultar Reserva
### Código: CU_FOM05_06
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
> 1.1.1. Conexión de red  
1.1.2. Sesión iniciada 

**1.2. Condición final de éxito:**  
>1.2.1. Lista de reservas realizadas
 
**1.3. Condición final de fallo:**  
>1.3.1. Fallo al cargar la lista de reservas
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
> 1.5.1. Usuaria solicita consultar reservas

#### 2. Escenario principal de éxito
> 2.1. Usuario solicita visualizar la lista de reservas  
2.2. Se despliega la lista de reservas hechas

#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Valorar Clase
### Código: CU_FOM05_07
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
> 1.2.1. Conexión de red  
1.2.2. Inicio de sesión  
1.2.3. Fecha de clase debe estar concluida  
1.2.4. Tener una reserva de la clase  

**1.2. Condición final de éxito:**  
>1.2.1. Se carga el comentario y valoración de la clase al sistema 

**1.3. Condición final de fallo:**  
>1.3.1. Fallo al cargar la valoración
 
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
> 1.5.1. Usuario pide realizar valoración 

#### 2. Escenario principal de éxito
> 2.1. Usuario solicita ver las reservas  
> 2.2. Usuario pide realizar valoración  
2.3. Se carga la valoración en el sistema 

#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
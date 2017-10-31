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
>1.5.1. El usuario solicita consulta de clases disponibles  

#### 2. Escenario principal de éxito
>2.1. Usuario solicita consultar las clases disponibles  
2.2. Se muestra la lista de las clases
 
#### 3. Extensiones 
>2.1. Usuario opciona botón para que se despliegue la lista 
>- Se muestra lista organizada por semana
>- Usuario puede realizar búsqueda por nombre de instructor y nombre de la clase 
>- El usuario puede regresar a la pagina principal  

#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Reservar Clase
### Código: CU_FOM05_02
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Usuario debe estar registrado.  
1.1.2. Conexión de red  
1.1.3. Usuario debe haber iniciado sesión en el sistema

**1.2. Condición final de éxito:**  
>1.2.1. Reserva exitosa de la clase.  
 
**1.3. Condición final de fallo:**  
>1.3.1. La reserva no se efectúa de forma exitosa.  
  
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
>3.1. El usuario puede acceder a Eliminar la Reserva  
3.2. Si intenta hacer dos reservas en el mismo horario arrojará un mensaje de error  

#### 4. Sub-variaciones
#### 5. Planificación 

***
### Caso de Uso: Consultar Reserva
### Código: CU_FOM05_03
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Usuario debe estar registrado.  
1.1.2. Conexión de red  
1.1.3. Usuario debe haber iniciado sesión en el sistema  

**1.2. Condición final de éxito:**  
>1.2.1. Se muestra la lista de reservas hechas  
 
**1.3. Condición final de fallo:**  
>1.3.1. No se logra mostrar la lista de reservas
  
**1.4. Actor primario:**  
>Usuario

**1.5. Disparador:**  
>1.5.1. El usuario solicita la consulta de las reservas 

#### 2. Escenario principal de éxito 
>2.1. El usuario solicita la consulta de reservas  
2.2. Se muestra una lista de las reservas hechas detalladamente  

#### 3. Extensiones 
>3.1. Hay una opción para ir al menú de consulta de clase  

#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Consultar Valoración
### Código: CU_FOM05_04
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Conexión de red  
1.1.2. Usuario debe estar registrado  
1.1.3. Usuario debe haber iniciado sesión en el sistema  

**1.2. Condición final de éxito:**  
>1.2.1. El sistema mostrará una lista con la valoración obtenida en las clases que asistió mediante reserva  
 
**1.3. Condición final de fallo:**  
>1.3.1. No se pudo realizar la carga de la información relacionada a la valoración obtenida.  
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción "Ver Valoración" en el menú de reservas de clases

#### 2. Escenario principal de éxito
>2.1. El usuario selecciona la opción "Ver Valoración" en el menú de reservas de clases  
2.2. Se muestra la valoración obtenida en cada clase  
#### 3. Extensiones 
>3.1. El usuario selecciona la opción regresar  
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Eliminar Valoración
### Código: CU_FOM05_05
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Conexión de red   
1.1.2. Usuario debe estar registrado  
1.1.3. Usuario debe haber iniciado sesión en el sistema  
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
>3.1. El usuario selecciona la opción regresar  
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Valorar Clase
### Código: CU_FOM05_06
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Conexión de red   
1.1.2. Usuario debe estar registrado  
1.1.3. Usuario debe haber iniciado sesión en el sistema  
1.1.4. El usuario debe tener reservas

**1.2. Condición final de éxito:**  
>1.2.1. El usuario valorará una clase reservada asistida
 
**1.3. Condición final de fallo:**  
>1.3.1. El sistema no logra valorar la clase reservada
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción Valorar Clase

#### 2. Escenario principal de éxito  
>2.1. El usuario selecciona la opción Valorar Clase  
2.2. Se muestra la lista de clases reservadas  
2.3. El usuario selecciona la clase reservada a valorar  
2.4. La valoración se guarda en el sistema  
#### 3. Extensiones 
>3.1. El usuario selecciona la opción regresar  
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Comentar Clase
### Código: CU_FOM05_07
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Conexión de red   
1.1.2. Usuario debe estar registrado  
1.1.3. Usuario debe haber iniciado sesión en el sistema  
1.1.4. El usuario debe tener reservas

**1.2. Condición final de éxito:**  
>1.2.1. El usuario comentará una clase reservada
 
**1.3. Condición final de fallo:**  
>1.3.1. El usuario no logra comentar la clase reservada
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción Comentar Clase

#### 2. Escenario principal de éxito  
>2.1. El usuario selecciona la opción Comentar Clase  
2.2. Se muestra la lista de clases reservadas  
2.3. El usuario selecciona la clase reservada a comentar  
2.4. El comentario se guarda en el sistema  
#### 3. Extensiones 
>3.1. El usuario selecciona la opción regresar  
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Consultar Comentario
### Código: CU_FOM05_08
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Conexión de red   
1.1.2. Usuario debe estar registrado  
1.1.3. Usuario debe haber iniciado sesión en el sistema  
1.1.4. El usuario debe tener comentarios  

**1.2. Condición final de éxito:**  
>1.2.1. El usuario consultará comentarios  
 
**1.3. Condición final de fallo:**  
>1.3.1. El usuario no logra consultar comentarios
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción Consultar Comentarios  

#### 2. Escenario principal de éxito  
>2.1. El usuario selecciona la opción Consultar Comentarios  
2.2. Se muestran los comentarios hechos por reservas  
#### 3. Extensiones 
>3.1. El usuario selecciona la opción regresar  
#### 4. Sub-variaciones
#### 5. Planificación 
***

### Caso de Uso: Eliminar Comentario
### Código: CU_FOM05_09
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Conexión de red   
1.1.2. Usuario debe estar registrado  
1.1.3. Usuario debe haber iniciado sesión en el sistema  
1.1.4. El usuario debe tener comentarios  

**1.2. Condición final de éxito:**  
>1.2.1. El usuario eliminará comentarios  
 
**1.3. Condición final de fallo:**  
>1.3.1. El usuario no logra eliminar comentarios  
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción Eliminar Comentarios  

#### 2. Escenario principal de éxito  
>2.1. El usuario selecciona la opción Eliminar Comentarios  
2.2. Se muestran los comentarios hechos por reservas  
2.3. El usuario selecciona el/los comentarios a eliminar  
2.4. Se eliminan el/los comentarios del sistema  
#### 3. Extensiones 
>3.1. El usuario selecciona la opción regresar  
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Eliminar Reserva
### Código: CU_FOM05_10
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Usuario debe estar registrado.  
1.1.2. Conexión de red  
1.1.3. Usuario debe haber iniciado sesión en el sistema  
1.1.4. Deben existir reservas hechas por el usuario  

**1.2. Condición final de éxito:**  
>1.2.1. Elimina la reserva del usuario  
 
**1.3. Condición final de fallo:**  
>1.3.1. La reserva no se elimina con éxito  
  
**1.4. Actor primario:**  
>Usuario

**1.5. Disparador:**  
>1.5.1. El usuario solicita la eliminación de su reserva  

#### 2. Escenario principal de éxito 
>2.1. Se consulta lista de reservas hechas 
2.2. EL usuario selecciona la reserva a eliminar  
2.3. Se elimina la reserva del sistema  

#### 3. Extensiones 
>3.1. Hay una opción para ir a la reserva de clases 

#### 4. Sub-variaciones
#### 5. Planificación 
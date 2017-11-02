## Módulo 6: Módulo para la reserva, evaluación y comunicación con los entrenadores   
*** 
### Caso de Uso: Reservar entrenador
### Código: CU_FOM06_01
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Usuario debe estar registrado.   
1.1.2. Conexión de red  
1.1.3. Usuario debe ingresar al sistema

**1.2. Condición final de éxito:**  
>1.2.1. Generar una reserva de forma exitosa. 
 
**1.3. Condición final de fallo:**  
>1.3.1. La reserva no se pudo crear.
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El actor le da clic al botón de reservar entrenador  

#### 2. Escenario principal de éxito
>2.1. El actor cliquea en el perfil de reserva, el botón "Reservar un entrenador".  
2.2. El sistema muestra los horarios del entrenador.
2.3 El actor elige un horario disponible y cliquea el botón "Reservar"
2.4 El sistema despliega un mensaje de confirmación.
 
#### 3. Extensiones 
>2.2.1 El sistema verifica los horarios disponibles del entrenador.
>2.3.1 El sistema genera la reserva del entrenador.
>2.3.2 El actor elige la opción "Cancelar" y es devuelto a la ventana anterior.

#### 4. Sub-variaciones
#### 5. Planificación 

*** 
### Caso de Uso: Ver reservas realizadas
### Código: CU_FOM06_02
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>1.1.1. Usuario debe estar registrado.   
1.1.2. Conexión de red  
1.1.3. Usuario debe ingresar al sistema

**1.2. Condición final de éxito:**  
>1.2.1. Se podrán observar todas las reservas realizadas por el usuario. 
 
**1.3. Condición final de fallo:**  
>1.3.1. No se pudieron mostrar las reservas.
  
**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El actor le da clic al botón de "Ver Reservas"  

#### 2. Escenario principal de éxito
>2.1. El actor cliquea en el perfil de reserva, el botón "Ver Reserva".  
2.2. El sistema muestra una tabla con las reservas realizadas.
2.3 El actor elige un horario disponible y cliquea el botón "Reservar"
2.4 El sistema despliega un mensaje de confirmación.
 
#### 3. Extensiones 
>2.2.1 El sistema verifica los horarios disponibles del entrenador.
>2.3.1 El sistema genera la reserva del entrenador.
>2.3.2 El actor elige la opción "Cancelar" y es devuelto a la ventana anterior.

#### 4. Sub-variaciones
#### 5. Planificación 
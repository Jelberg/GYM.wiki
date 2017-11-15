* * ## Modulo 1.1: Gestión de maquinas y equipos en general del gimnasio.   
*** 
### Caso de Uso: Crear maquinas y/o equipos
### Código: CU_BOM1_01
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
> el administrador debe estar conectado al back office.

**1.2. Condición final de éxito:**  
> se crea la maquina o equipo con los detalles especificados.
 
**1.3. Condición final de fallo:**  
> se presenta un error que muestre en que se fallo. 
  
**1.4. Actor primario:**  
> Administrador del gimnasio. 

**1.5. Disparador:**  
> 

#### 2. Escenario principal de éxito
* >2.1. Se presiona el botón para empezar la creación.
* >2.2. Se llena el formulario con los datos que se pidan. 
* >2.3. Se le da al botón de crear. 
* >El CU termina.
#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Modificar
### Código: CU_BOM1_02
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
> el administrador debe estar conectado al back office.
> debe existir al menos una maquina y/o equipo para ser modificado. 

**1.2. Condición final de éxito:**  
> se modificara algún atributo de la maquina y/o equipo.
 
**1.3. Condición final de fallo:**  
> se mostrara un error, que mencione en que fallo el administrador modificando el atributo.
  
**1.4. Actor primario:**  
> Administrador

**1.5. Disparador:**  
> 

#### 2. Escenario principal de éxito
* > 2.1. Se selecciona la maquina y/o equipo a modificar.
* > 2.2. Se cambia el atributo deseado.
* > 2.3. Se presiona el botón para guardar los cambios. 
* >El CU termina. 
#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Eliminar
### Código: CU_BOM1_03
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
> el administrador tiene que estar conectado al back office. 
> debe existir al menos una maquina y/o equipo para ser eliminada. 

**1.2. Condición final de éxito:**  
> la maquina y/o equipo es eliminada. 
 
**1.3. Condición final de fallo:**  
> se presenta un error describiendo por que no se pudo eliminar la maquina y/o equipo. 
  
**1.4. Actor primario:**  
> Administrador

**1.5. Disparador:**  
> 

#### 2. Escenario principal de éxito
* >2.1. Se selecciona la maquina y/o equipo a eliminar
* >2.2. Se presiona el botón para eliminar la maquina y/o equipo
* >El CU termina. 
#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
## Modulo 1.2: Gestión de ejercicios por maquinas y/o equipos.    
*** 
### Caso de Uso: Crear
### Código: CU_BOM1_04
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
> el administrador tiene que estar conectado al back office.
> debe de existir al menos una maquina y/o equipo. 

**1.2. Condición final de éxito:**  
> Se creara un ejercicio. 
 
**1.3. Condición final de fallo:**  
> Se presenta un error describiendo por que no se pudo crear el ejercicio. 
  
**1.4. Actor primario:**  
> Administrador 

**1.5. Disparador:**  
> Boton en la interfaz 

#### 2. Escenario principal de éxito
* >2.1. Se llenan los campos del ejercicio. 
* >2.2. Se presiona el boton para crear el ejercicio. 
* >El CU termina. 

#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Modificar
### Código: CU_BOM1_05
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
> El administrador tiene que estar conectado al back office.
> Al menos un ejercicio debe existir. 

**1.2. Condición final de éxito:**  
> Se modifica algun campo del ejercicio. 
 
**1.3. Condición final de fallo:**  
> Se presenta un error demostrando por que el ejercicio no pudo ser creado satisfactoriamente.
  
**1.4. Actor primario:**  
> Administrador 

**1.5. Disparador:**  
> Botón de la interfaz para modificar. 

#### 2. Escenario principal de éxito
* >2.1. Se cambian los campos deseados del ejercicio. 
* >2.2. Se presiona el botón para editar el ejercicio. 
* >El CU termina.
 
#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
### Caso de Uso: Eliminar
### Código: CU_BOM1_06
#### 1. Información Característica 

**1.1. Pre-condiciones:**  
>El administrador tiene que estar conectado al back office.
>Al menos un ejercicio debe existir. 

**1.2. Condición final de éxito:**  
>Se borra el ejercicio seleccionado con éxito. 
 
**1.3. Condición final de fallo:**  
>Se despliega un error mostrando por que no se pudo borrar el ejercicio. 
  
**1.4. Actor primario:**  
> Administrador 

**1.5. Disparador:**  
> Botón para eliminar, encontrado en la interfaz. 

#### 2. Escenario principal de éxito
* >2.1. Se presiona el botón para eliminar el ejercicio. 
* >2.2. el ejercicio es eliminado de la base de datos. 
* >El CU termina.

#### 3. Extensiones 
#### 4. Sub-variaciones
#### 5. Planificación 
***
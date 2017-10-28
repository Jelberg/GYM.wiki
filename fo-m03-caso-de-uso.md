## Modulo 3: Gestión de la rutina de ejercicios diaria del usuario

***
### Caso de Uso: Crear Rutina
### Código: CU_FOM03_01
#### 1. Información Característica

**1.1. Precondiciones:** 
>1.1.1. El usuario haya iniciado sesión 

**1.2. Condicion final de exito:**  
>1.2.1. El usuario pueda crear y visualizar la rutina

**1.3. Condicion final de fallo:**  
>1.3.1. No lograr crear la rutina

**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción de crear una rutina 

#### 2. Escenario principal de éxito
>2.1. El usuario selecciona la opción de crear rutina  
>2.2. El sistema despliega la pantalla para ingresar nombre de la rutina y día  
>2.3. El usuario introduce los datos  
>2.4. El usuario confirma presionando aceptar y se crea una rutina vacía sin ejercicios  
>2.5. Se despliega un mensaje de confirmación de rutina creada  
El CU termina 

#### 3.Extensiones
>2.3.1. Si el usuario no indicó el nombre de la rutina, el sistema bloquea el botón de aceptar hasta que los datos estén completos

***
### Caso de Uso: Modificar Rutina
### Código: CU_FOM03_02
#### 1. Información Característica

**1.1. Precondiciones:** 
>1.1.1. El usuario haya iniciado sesión  
>1.1.2. Exista una rutina creada

**1.2. Condicion final de exito:**  
>1.2.1. El usuario podrá modificar la rutina

**1.3. Condicion final de fallo:**  
>1.3.1. No lograr modificar la rutina

**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. El usuario selecciona la opción de modificar una rutina 

#### 2. Escenario principal de éxito
>2.1. El usuario selecciona una rutina de su lista  
>2.2. El usuario selecciona la opción de modificar la rutina  
>2.3. El usuario indica y cambia los campos a modificar: nombre, día.  
>2.4. El usuario confirma la modificación presionando aceptar.  
>2.5. El sistema redirige a la pantalla de la lista de rutina del usuario.  
El CU termina 

#### 3.Extensiones
>2.3.1  Si el usuario no indicó el nombre de la rutina, el sistema bloquea el botón de aceptar hasta que los datos estén completos.

***
### Caso de Uso: Eliminar Rutina
### Código: CU_FOM03_03
#### 1. Información Característica

**1.1. Precondiciones:** 
>1.1.1. El usuario haya iniciado sesión  
>1.1.2. Exista una rutina creada  

**1.2. Condicion final de exito:**  
>1.2.1. El usuario podrá eliminar la rutina  

**1.3. Condicion final de fallo:**  
>1.3.1. No lograr eliminar la rutina  

**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. Selecciona la opción de eliminar una rutina

#### 2. Escenario principal de éxito
>2.1. El usuario selecciona una rutina de su lista  
>2.2. El usuario selecciona la opción de eliminar la rutina  
>2.3. El sistema despliega un mensaje de confirmación de eliminación de la rutina  
>2.4. El usuario confirma presionando aceptar y el sistema deshabilita la rutina de la lista de rutinas del usuario  
>2.5. Se despliega un mensaje de confirmación de rutina eliminada  
El CU termina 

#### 3.Extensiones
>2.4.1  Si la rutina no posee ningún ejercicio registrado, el sistema eliminará de su base de datos toda la información relacionada a la rutina (nombre, día)  
>2.4.2 Si el usuario selecciona la opción de cancelar el sistema se devuelve a la pantalla de la lista de rutinas del usuario.  

***
### Caso de Uso: Agregar un ejercicio a una rutina
### Código: CU_FOM03_04
#### 1. Información Característica

**1.1. Precondiciones:** 
>1.1.1. El usuario haya iniciado sesión  
>1.1.2. Tener una rutina creada  

**1.2. Condicion final de exito:**  
>1.2.1. El usuario podrá agregar un ejercicio a una rutina  

**1.3. Condicion final de fallo:**  
>1.3.1. No lograr agregar un ejercicio a una rutina  

**1.4. Actor primario:**  
> Usuario

**1.5. Disparador:**  
>1.5.1. Selecciona la opción de agregar un ejercicio a la rutina  

#### 2. Escenario principal de éxito
>2.1. El sistema despliega la pantalla con las rutinas creadas por el usuario  
>2.2. El usuario selecciona una rutina  
>2.3. El sistema despliega una pantalla con los ejercicios actuales de la rutina  
>2.4. El usuario selecciona el botón de agregar ejercicio  
>2.5. El sistema muestra una ventana con la lista de ejercicios disponibles filtradas por nombre de grupo muscular.  
>2.6. El usuario selecciona un ejercicio  
>2.7. El sistema despliega un mensaje de que se ha añadido el ejercicio a la rutina  
>2.8. El sistema carga el ejercicio a la rutina con valores de series, repeticiones y descanso predeterminados  
El CU termina 

#### 3.Extensiones
>2.3.1 Si el usuario no posee ejercicios dentro de la rutina el sistema indicará con un mensaje la opción de poder agregar un ejercicio a la rutina.  

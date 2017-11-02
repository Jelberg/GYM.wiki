## Módulo 6: Módulo para la reserva, evaluación y comunicación con los entrenadores   
*** 
### Caso de Uso: Reservar entrenador
### Código: CU_FOM06_01

==Módulo 1==
=== Módulo de ingreso, seguridad y landing page===
Este módulo se encarga del del ingreso al BackOffice del sistema, asi como de su
seguridad mediante técnicas de encriptamiento y un servicio de login.

{|
!Caso de Uso
|RES_CU_BO_01_1 (Iniciar sesión)
|-
!colspan="2"|Precondiciones
|-
|colspan="2"|
# Conexión de Red.
|-
!Condición Final del Éxito
|Ingreso del Usuario al Sistema.
|-
!Condición Final de Fallo
|El usuario no logre ingresar al sistema.
|-
!Actor Primario
|*Usuario.
|-
!Disparador
|Introduce su “Usuario” y “Contraseña” y luego selecciona la opción “Aceptar”.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
# El usuario introduce su Usuario y Contraseña y luego selecciona la opción Aceptar.
# El sistema despliega el Dashboard inicial desde donde se accede a los distintos módulos. El CU termina.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
# 1-A. El Usuario o el Password introducido es incorrecto.
# 1-A1. El sistema muestra un mensaje informativo “Usuario o Contraseña Incorrecta”.
|-
|}


=='''Modulo 1: Modulo para la gestión de ingreso, recuperación de clave y dashboard landing page.'''==

==='''CU_M1_01: Ingresar al sistema'''===
{| 
!Caso de uso
|Ingresar al sistema
|- 
!Código
|CU_M1_01
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El usuario no se ha logueado en el sistema.
|-
!Condición Final del Éxito
|El usuario ingresa al sistema y obtiene sus datos.
|-
!Condición Final de Fallo
|El usuario no puede ingresar al sistema.
|-
!Actor Primario
|Usuario del sistema.
|-
!Disparador
|EL usuario entra por primera vez al sistema.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. El usuario abre la aplicación.
*2. El sistema solicita por pantalla el nombre de usuario y la clave.
*3. El usuario ingresa sus credenciales y presiona "Iniciar sesión".
*4. El sistema valida las credenciales y loguea al usuario.
*5. El caso de uso termina.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*3.1. Si el usuario no ingresa ningun valor en alguno de los campos. Se revierte la acción y se envía un mensaje.
*3.2. Si el usuario excede los intentos permitidos de acceso mediante la contraseña. Se pasa al caso de uso: Bloqueo de usuario.
*4.1. El sistema determina que las credenciales son incorrectas. El sistema revierte la acción y notifica al usuario.
|-
|-

|}
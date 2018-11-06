=='''Módulo 6: Módulo para la gestión de origen de la data (aplicaciones y archivos).'''==

==='''CU_M6_01: Ver Compania'''===
{| 
!Caso de uso
|Ver Compania
|- 
!Código
|CU_M6_01
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El usuario se encuentra logueado en el sistema.
*2. El usuario tiene privilegios de administrador
|-
!Condición Final del Éxito
|El usuario ingresa al módulo y obtiene observa la lista de aplicaciones.
|-
!Condición Final de Fallo
|El usuario no puede ingresar al módulo porque no lo visualiza.
|-
!Actor Primario
|Usuario del sistema (con privilegios de administrador).
|-
!Disparador
|EL usuario presiona el boton "Aplicaciones" en el sidebar.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. El usuario abre el módulo de Aplicaciones.
*2. El sistema muestra la ventana con la lista de aplicaciones.
*3. El caso de uso termina.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*2.1. Si el sistema no tiene ninguna aplicación almacenada, la lista saldra vacia.
|-
|-

|}
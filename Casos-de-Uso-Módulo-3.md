=='''Modulo 3: Módulo para la gestión de integradores y canales.'''==

==='''CU_M3_01: Visualizar Integradores'''===
{| 
!Caso de uso
|Visualizar Integradores
|- 
!Código
|CU_M3_01
|- 
!colspan="2"|Precondiciones
|-
|colspan="2"|
*1. El usuario esta logueado en el sistema.
|-
!Condición Final del Éxito
|El usuario logra visualizar los integradores.
|-
!Condición Final de Fallo
|El usuario no puede visualizar los integradores.
|-
!Actor Primario
|Usuario del sistema.
|-
!Disparador
|Se presiona el botón de “integradores” del menu lateral.
|-
!colspan="2"|Escenario Principal de Éxito
|-
|colspan="2"|
*1. El sistema le muestra al usuario los canales de envío.
*2. El usuario escoge el canal para ver sus integradores.
*3. El sistema despliega una lista con los integradores.
*4. El caso de uso termina.
|-
!colspan="2"|Extensiones
|-
|colspan="2"|
*2.1. El usuario escoge ver todos los integradores del sistema.
*2.1.1 El sistema muestra todos los integradores que se encuentran en el sistema independiente del canal.
*2.2. El usuario escoge ver todos los integradores del sistema por un canal en específico.
*2.2.1 El sistema muestra todos los integradores de ese canal que se encuentran en el sistema.
|-
|-

|}
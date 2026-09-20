  Documento de Diseño

   1. Descripción del problema

El programa analiza registros de acceso a un servidor. Cada evento tiene:
- Un equipo (PC-01 a PC-05)
- Un tipo de evento (Acceso_Correcto, Contrasena_Incorrecta, 
  Usuario_Inexistente, Acceso_Bloqueado)

Se construye una matriz de conteos y se aplica la regla:
"Si un equipo acumula más de X fallos (Contrasena_Incorrecta + 
Usuario_Inexistente), se marca como sospechoso."

   2. Entradas del programa

Datos hardcodeados:

- Arreglo `equipos[]`: 27 números (0=PC-01, 1=PC-02, 2=PC-03, 3=PC-04, 4=PC-05)
- Arreglo `tipos[]`: 27 números (0=Acceso_Correcto, 1=Contrasena_Incorrecta, 
  2=Usuario_Inexistente, 3=Acceso_Bloqueado)
- Constantes:
  - NUM_EQUIPOS = 5
  - NUM_EVENTOS = 27
  - X = 3

   3. Salidas del programa

1. Log de eventos: lista de todos los eventos procesados
2. Resumen por equipo: tabla con conteos y clasificación (Normal/Sospechoso)

   4. Decisión sobre X

Se usa X = 3 como valor fijo. La regla es "más de X" → "más de 3".
Esto significa que un equipo con exactamente 3 fallos NO es sospechoso.
Solo equipos con 4 o más fallos son marcados como sospechosos.

   5. Diagrama de flujo
https://lucid.app/lucidchart/c6ca9d37-ed2b-480d-bc8a-9a1edd3e56d9/edit?viewport_loc=-232%2C-1850%2C1325%2C541%2C0_0&invitationId=inv_f4bad1e6-4db4-49ab-8d8a-2bea23511811
Documento de Pruebas

Caso 1: Equipo normal

| Campo | Valor |
|-------|-------|
| Datos de entrada | PC-03 con 1 fallo (1 Contrasena_Incorrecta) |
| Resultado esperado | NO sospechoso |
| Resultado obtenido | NO sospechoso |
| Observaciones | El programa clasifica correctamente. PC-03 tiene 1 fallo, que es menor que X=3. |

Caso 2: Equipo sospechoso

| Campo | Valor |
|-------|-------|
| Datos de entrada | PC-02 con 4 fallos (2 Contrasena_Incorrecta + 2 Usuario_Inexistente) |
| Resultado esperado | SI sospechoso |
| Resultado obtenido | SI sospechoso |
| Observaciones | El programa clasifica correctamente. PC-02 tiene 4 fallos, que es mayor que X=3. |

Caso 3: Caso límite

| Campo | Valor |
|-------|-------|
| Datos de entrada | PC-01 con exactamente 3 fallos (2 Contrasena_Incorrecta + 1 Usuario_Inexistente) |
| Resultado esperado | NO sospechoso (porque "más de 3" significa > 3) |
| Resultado obtenido | NO sospechoso |
| Observaciones | Verifica que usamos > y no >=. Si hubiéramos usado >=, PC-01 sería sospechoso. |

Resumen de resultados

| Equipo | Fallos | Clasificación | ¿Correcto? |
|--------|--------|---------------|------------|
| PC-01 | 3 | NO | ✅ |
| PC-02 | 4 | SI | ✅ |
| PC-03 | 1 | NO | ✅ |
| PC-04 | 1 | NO | ✅ |
| PC-05 | 4 | SI | ✅ |

Tiempo de pruebas

| Actividad | Tiempo |
|-----------|--------|
| Ejecución de pruebas | 30 min |
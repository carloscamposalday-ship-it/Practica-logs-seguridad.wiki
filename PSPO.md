PSPO

Registro de Tiempos

| Fecha | Hora Inicio | Hora Fin | Actividad | Interrupciones | Tiempo Neto |
|-------|-------------|----------|-----------|----------------|-------------|
| 16/09/26 | 10:00 | 14:00 | Planificación y arreglos | 30 min | 240 min |
| 17/09/26 | 09:00 | 12:00 | Inicio del main | 15 min | 120 min |
| 17/09/26 | 12:00 | 15:00 | Funciones | 30 min | 180 min |
| 18/09/26 | 09:00 | 11:00 | Terminar funciones y compilar | 30 min | 120 min |
| 19/09/26 | 10:00 | 11:30 | Documentación | 15 min | 90 min |
| 19/09/26 | 11:30 | 12:00 | Pruebas | 0 min | 30 min |

Total real: 780 min

---

Resumen del Proyecto

Tamaño del programa

| | Plan | Real |
|---|---|---|
| Máximo | 120 | 244 |
| Mínimo | 80 | 200 |

Tiempo por fase

| Fase | Plan | Real |
|------|------|------|
| Planificación | 60 | 60 |
| Diseño | 120 | 90 |
| Codificación | 60 | 465 |
| Compilación | 50 | 60 |
| Pruebas | 15 | 30 |
| Postmortem | 30 | 75 |
| Total | 335 | 780 |
| Tiempo Máximo | 502 | 780 |
| Tiempo Mínimo | 268 | 780 |

Defectos inyectados

| Fase | Defectos |
|------|----------|
| Planificación | 0 |
| Diseño | 1 |
| Codificación | 2 |
| Compilación | 1 |
| Pruebas | 0 |
| Postmortem | 0 |
| Total | 4 |

Defectos removidos

| Fase | Defectos |
|------|----------|
| Planificación | 0 |
| Diseño | 1 |
| Codificación | 2 |
| Compilación | 1 |
| Pruebas | 0 |
| Postmortem | 0 |
| Total | 4 |

---

Estimación de tamaño y tiempo

Tamaño

| Función | Tipo | Tamaño | LOC |
|---------|------|--------|-----|
| main() | Configuración | VS | 3.88 |
| ObtenerIndiceTipo() | Lógico | VS | 7.55 |
| IncrementarContador() | Datos | VS | 2.60 |
| ProcesarEvento() | Datos | M | 8.84 |
| EsSospechoso() | Cálculo | VS | 2.34 |
| ImprimirLog() | I/O | M | 16.15 |
| ImprimirResumen() | I/O | M | 16.15 |
| Total | | | 57.51 |

Tiempo

| Función | Tamaño | Esfuerzo | Tiempo |
|---------|--------|----------|--------|
| main() | 3.88 | 30 | 0.13 hrs |
| ObtenerIndiceTipo() | 7.55 | 22 | 0.34 hrs |
| IncrementarContador() | 2.60 | 20 | 0.13 hrs |
| ProcesarEvento() | 8.84 | 20 | 0.44 hrs |
| EsSospechoso() | 2.34 | 25 | 0.09 hrs |
| ImprimirLog() | 16.15 | 30 | 0.54 hrs |
| ImprimirResumen() | 16.15 | 30 | 0.54 hrs |
| Total | | | 2.21 hrs |

---

Reflexión

La verdad la codificación me tomó mucho más de lo que pensé (465 min en vez de 60). El problema fue que el evento 4 tenía un tipo que no existía, "Acceso_Incorrecto", y lo tuve que cambiar a "Contraseña_Incorrecta".

También me di cuenta que perdía como 15 o 30 min por sesión en cosas ajenas al proyecto, por eso el tiempo neto es menor.

Lo que me llevo:
- Revisar bien los datos antes de codificar, porque un error en los datos te hace perder mucho tiempo después.
- El caso límite es fácil de equivocar. Yo usé ">" para que 3 fallos no contara como sospechoso, pero si hubiera usado ">=" todo cambiaba.
- Documentar al mismo tiempo que avanzas ayuda a no olvidar detalles.

Las pruebas ya salieron bien, PC-02 y PC-05 salen como sospechosos, PC-01 con 3 fallos queda como caso límite (no sospechoso), y PC-03 y PC-04 normales.
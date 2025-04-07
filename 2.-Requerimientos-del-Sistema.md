### Requerimientos Funcionales

- Lectura de tres sensores digitales (`Nivel_Bajo`, `Nivel_Medio`, `Nivel_Alto`) para determinar el nivel del líquido en el tanque.
- Categorización del nivel en cuatro estados lógicos: Vacío, Bajo, Medio y Lleno.
- Representación visual del nivel en una HMI mediante la variable `Y_Rect`, que modifica la altura de un objeto gráfico (rectángulo).
- Activación de banderas booleanas (`Estado_Bajo`, `Estado_Medio`, `Estado_Lleno`) para facilitar la verificación del estado actual.
- Detección y notificación de combinaciones de sensores inválidas (condiciones de error).
- Activación de una señal de advertencia (`H5`) en caso de error lógico (posible fallo de sensor).

### Requerimientos No Funcionales

- El programa debe responder en tiempo real, con un tiempo de ciclo inferior a 100 ms.
- La lógica debe ser modular, legible y fácilmente escalable.
- El sistema debe ser compatible con entornos de simulación y despliegue físico.
- El código debe estar libre de errores y advertencias al momento de la compilación.
- La solución debe estar alineada con el estándar IEC 61131-3 para programación de PLC.

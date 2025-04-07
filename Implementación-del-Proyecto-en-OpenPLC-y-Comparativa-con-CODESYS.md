
El sistema de monitoreo de niveles también fue implementado en el entorno **OpenPLC Editor**, como complemento a la versión desarrollada previamente en CODESYS. Esta adaptación tiene como objetivo validar la lógica funcional en una plataforma más abierta y compatible con hardware físico como Arduino.

### Tabla de Variables (OpenPLC)

| Nombre        | Tipo  | Dirección   | Descripción                                      |
|---------------|-------|-------------|--------------------------------------------------|
| `Boton_Bajo`  | BOOL  | %IX0.0      | Entrada digital correspondiente al sensor bajo  |
| `Boton_Medio` | BOOL  | %IX0.1      | Entrada digital correspondiente al sensor medio |
| `Boton_Alto`  | BOOL  | %IX0.2      | Entrada digital correspondiente al sensor alto  |
| `LED_Bajo`    | BOOL  | %QX0.0      | Salida digital para indicar nivel bajo          |
| `LED_Medio`   | BOOL  | %QX0.1      | Salida digital para indicar nivel medio         |
| `LED_Alto`    | BOOL  | %QX0.2      | Salida digital para indicar tanque lleno        |
| `LED_Error`   | BOOL  | %QX0.3      | Salida digital para indicar condición de error  |

---

### Ladder en OpenPLC

![image](https://github.com/user-attachments/assets/60de3ecf-c286-4ab6-b1c7-9faf6db2ee9c)



### Análisis Lógico de la Implementación en OpenPLC

La lógica implementada en OpenPLC mantiene el mismo principio de consistencia física que en CODESYS. Cada red Ladder evalúa combinaciones exclusivas de entradas (`Boton_*`) para determinar el estado del sistema.

#### 🔹 Bloques funcionales:

1. **Activación de LEDs de nivel:**
   - Se activan salidas (`LED_Bajo`, `LED_Medio`, `LED_Alto`) cuando se cumplen combinaciones válidas específicas.
   - Por ejemplo, el LED de nivel medio se activa cuando `Boton_Bajo` y `Boton_Medio` están activos, pero `Boton_Alto` está apagado.
   - El LED de nivel alto se enciende solo cuando los tres sensores están activos.

2. **Activación de LED de error (`LED_Error`):**
   - Al igual que en la implementación de CODESYS, se evalúan múltiples condiciones inconsistentes mediante rungs en paralelo.
   - Las combinaciones como `Boton_Alto = TRUE` y `Boton_Medio = FALSE`, o `Boton_Medio = TRUE` y `Boton_Bajo = FALSE` activan `LED_Error`.

Esta lógica permite verificar rápidamente mediante LEDs el estado del sistema y visualizar si hay errores lógicos en los sensores.


###  Conclusión

Ambas implementaciones son funcionalmente equivalentes y cumplen con los objetivos del sistema. Sin embargo:

- **CODESYS** proporciona un entorno más robusto, profesional y orientado a aplicaciones industriales reales con visualización avanzada.
- **OpenPLC** es ideal para entornos educativos o pruebas con hardware de bajo costo, y es completamente libre.

La migración entre ambas plataformas es directa en cuanto a lógica, pero las herramientas, capacidades de simulación y soporte de HMI varían considerablemente.



### Tabla de Variables

| Nombre de Variable | Tipo  | Descripción                                               |
|--------------------|-------|-----------------------------------------------------------|
| `Nivel_Bajo`       | BOOL  | Señal de entrada digital del sensor ubicado en la parte baja del tanque. |
| `Nivel_Medio`      | BOOL  | Señal de entrada digital del sensor ubicado en el nivel medio del tanque. |
| `Nivel_Alto`       | BOOL  | Señal de entrada digital del sensor ubicado en la parte superior del tanque. |
| `Estado_Bajo`      | BOOL  | Variable interna que indica que el tanque contiene solo el nivel mínimo de líquido. |
| `Estado_Medio`     | BOOL  | Variable interna que indica que el tanque ha alcanzado el nivel medio. |
| `Estado_Lleno`     | BOOL  | Variable interna que indica que el tanque está completamente lleno. |
| `Error`            | BOOL  | Variable interna que se activa cuando se detecta una combinación inválida de sensores. |

---

### Lógica Ladder

![image](https://github.com/user-attachments/assets/9069cbf9-64fa-4994-9aea-21bf54c9431f)
![image](https://github.com/user-attachments/assets/9328bd3f-7575-4a6a-af58-d8dbc39310a5)


---

### 🔍 Análisis Lógico del Programa Ladder

La lógica desarrollada en este programa Ladder tiene como objetivo principal evaluar el estado del tanque de forma coherente según las señales provenientes de tres sensores de nivel. El diseño sigue una estructura secuencial lógica y se basa en el **principio de consistencia física** entre los sensores.

El análisis se puede dividir en dos bloques funcionales:

---

#### 🔹 1. Determinación de estados válidos del tanque

Las primeras redes del Ladder están dedicadas a evaluar combinaciones específicas de sensores para identificar cuatro estados lógicos:

- **Tanque vacío:** se deduce cuando ningún sensor se encuentra activo. Esta condición es válida y no genera errores.
- **Estado bajo:** representa que solo el sensor inferior está activo. El sistema considera esta situación como indicativo de un volumen mínimo de líquido.
- **Estado medio:** se presenta cuando los sensores bajo y medio están activos, sin alcanzar el nivel alto. Es una condición coherente que representa llenado parcial.
- **Estado lleno:** implica que los tres sensores están activos simultáneamente. Este es el caso de máxima capacidad del tanque.

Cada condición es mutuamente excluyente y se activa una única bandera interna (`Estado_Bajo`, `Estado_Medio` o `Estado_Lleno`), permitiendo al sistema actuar según el nivel detectado sin ambigüedades.

---

#### 🔹 2. Validación lógica y detección de errores

El último bloque de la lógica Ladder contiene una red que agrupa una serie de condiciones que **violan el comportamiento físico esperado** de los sensores:

- Por ejemplo, si el sensor superior (`Nivel_Alto`) está activo pero el sensor medio está apagado, es una inconsistencia lógica, ya que el líquido no puede llegar al tope sin haber pasado por el medio.
- Igualmente, si el sensor medio está activo pero el sensor bajo está apagado, se deduce una posible falla en el sensor inferior.
- También se contemplan redundancias en las cuales los tres sensores se activan de forma simultánea sin transiciones coherentes previas, lo que podría representar ruido, rebote o una falla de lectura.

Cuando se detecta cualquiera de estas inconsistencias, se activa la variable `Error`, la cual puede utilizarse como señal de advertencia o para detener procesos críticos asociados al tanque, como el llenado automático.

---

En conjunto, esta implementación garantiza que el sistema opere solo bajo condiciones físicamente posibles, aumentando la seguridad y confiabilidad del monitoreo de nivel. La estructura modular del código facilita su mantenimiento, depuración y escalabilidad.

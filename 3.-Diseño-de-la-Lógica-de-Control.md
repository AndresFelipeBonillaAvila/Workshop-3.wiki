
El diseño lógico de este sistema parte de la necesidad de monitorear el nivel de líquido en un tanque a través de sensores digitales y tomar decisiones en función de las combinaciones de sus señales. Para ello, se emplean tres sensores de nivel tipo ON/OFF (contactos secos o sensores de flotador), los cuales están conectados a entradas digitales del PLC y representan distintas alturas dentro del tanque: baja, media y alta.

Cada sensor se activa (`TRUE`) cuando detecta líquido en su punto de instalación. La lógica de control interpreta estas señales para establecer el estado actual del tanque. Las combinaciones válidas de activaciones definen los estados normales del sistema; las combinaciones inconsistentes son tratadas como errores de lectura o fallas de sensores.

### Descripción de Sensores

- `Nivel_Bajo`: Sensor instalado en la parte inferior del tanque. Su activación indica la presencia mínima de líquido.
- `Nivel_Medio`: Sensor ubicado en el punto medio del tanque. Se activa cuando el nivel ha alcanzado al menos la mitad de su capacidad.
- `Nivel_Alto`: Sensor en la parte superior del tanque. Detecta si el tanque está completamente lleno.

### Estados Operativos del Sistema

El sistema identifica cuatro estados operativos válidos. Estos son inferidos por combinaciones específicas de las señales de entrada. A continuación, se presenta la tabla de verdad que define estos estados:

| Estado del Tanque | Nivel_Bajo | Nivel_Medio | Nivel_Alto | Interpretación                 |
|-------------------|------------|-------------|------------|-------------------------------|
| Vacío             | 0          | 0           | 0          | El tanque está completamente vacío. |
| Bajo              | 1          | 0           | 0          | Solo hay líquido en el fondo del tanque. |
| Medio             | 1          | 1           | 0          | El nivel ha alcanzado la mitad del tanque. |
| Lleno             | 1          | 1           | 1          | El tanque está completamente lleno. |

> **Nota técnica:** el estado `000` (ningún sensor activado) se considera una condición operativa válida que indica que el tanque está vacío, y no debe ser tratado como un error.

### Manejo de Condiciones de Error

El sistema también considera posibles combinaciones **anómalas**, es decir, aquellas que no tienen sentido físico en condiciones normales de operación. Estas combinaciones son tratadas como **errores lógicos**, ya que indican lecturas contradictorias que pueden deberse a fallas en sensores, errores de cableado o condiciones externas (como interferencia electromagnética o conexiones flotantes).

Las condiciones de error detectadas son:

| Combinación de Sensores | Interpretación Técnica                                      |
|-------------------------|--------------------------------------------------------------|
| Nivel_Alto = 1, Nivel_Medio = 0 | No puede haber líquido en el nivel alto si el medio no está cubierto. |
| Nivel_Alto = 1, Nivel_Bajo = 0  | No puede haber líquido en el nivel alto si la base del tanque está seca. |
| Nivel_Medio = 1, Nivel_Bajo = 0 | El nivel medio no puede estar lleno si el fondo del tanque está seco. |

Cada una de estas condiciones activa la variable booleana `Error`, la cual a su vez puede utilizarse para:
- Encender un testigo físico o virtual (`H5`) en la HMI.
- Detener procesos dependientes del nivel (como bombas).
- Notificar al operario de mantenimiento.

> Esta lógica de validación es esencial en sistemas industriales donde la confiabilidad y la seguridad operativa son críticas. Detectar sensores fallando puede evitar desbordamientos, funcionamiento en seco o daños en equipos.

### Consideraciones de Diseño

- Se utilizó lógica combinacional pura (sin almacenamiento ni temporización) para evaluar las condiciones.
- El sistema está pensado para operar en lazo cerrado, es decir, cada ciclo de escaneo del PLC verifica todas las condiciones en tiempo real.
- La arquitectura es modular y puede extenderse fácilmente a más sensores o integrarse con otras secciones de control (por ejemplo, llenado automático, alarmas remotas, registro de eventos).
- En un entorno físico, se recomienda filtrar señales con rebote (debounce) y validar entradas con retardo para evitar activaciones espurias.

---

Esta lógica fue posteriormente implementada en lenguaje Ladder dentro de CODESYS, usando contactos normalmente abiertos y cerrados para representar las condiciones, y bobinas para activar los estados del sistema y los flags de error. La sección siguiente describe cómo se implementó esta lógica.

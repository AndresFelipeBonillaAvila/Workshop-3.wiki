
La lógica desarrollada en CODESYS y OpenPLC fue implementada físicamente utilizando una placa **Arduino UNO** junto con una **protoboard**, botones como sensores de nivel y LEDs como indicadores visuales. Esta implementación tuvo como objetivo validar la lógica Ladder bajo condiciones reales de funcionamiento.

---

### Tabla de Componentes Utilizados

| Componente            | Cantidad | Función                                                              |
|-----------------------|----------|----------------------------------------------------------------------|
| Arduino UNO           | 1        | Unidad de control que ejecuta la lógica PLC (vía OpenPLC Runtime)    |
| Protoboard            | 1        | Plataforma para montar el circuito sin soldaduras                    |
| Pulsadores            | 3        | Simulan sensores de nivel (Bajo, Medio y Alto)                       |
| LEDs                  | 4        | Representan estados: Nivel Bajo, Medio, Alto y Error                 |
| Resistencias (~220Ω)  | 4        | Limitan corriente para proteger los LEDs                             |
| Resistencias pull-down| 3        | Aseguran señal LOW en los pulsadores cuando están libres             |
| Cables jumper         | Varios   | Conectan el Arduino a la protoboard                                  |

---

### 📷 Registro Fotográfico de la Implementación
![WhatsApp Image 2025-04-07 at 12 24 53 AM](https://github.com/user-attachments/assets/7eb9fe29-924b-431f-8f1e-c456f97c5a13)
![WhatsApp Image 2025-04-07 at 12 24 52 AM (2)](https://github.com/user-attachments/assets/ac0a2e9a-91fb-42ad-8750-07a7a8eb7033)
![WhatsApp Image 2025-04-07 at 12 24 52 AM (1)](https://github.com/user-attachments/assets/091d9554-f26c-476f-8223-2e3230be8243)
![WhatsApp Image 2025-04-07 at 12 24 52 AM](https://github.com/user-attachments/assets/84c2e109-516e-4157-9315-8a2e6564d104)



---

### Comparativa: Lógica Ladder vs Montaje Físico

| Aspecto                              | Lógica Ladder (CODESYS / OpenPLC)                              | Montaje Físico con Arduino                                       |
|--------------------------------------|------------------------------------------------------------------|------------------------------------------------------------------|
| Entradas (sensores)                  | `Nivel_Bajo`, `Nivel_Medio`, `Nivel_Alto`                       | Pulsadores conectados a entradas digitales                      |
| Salidas (indicadores)                | `Estado_Bajo`, `Estado_Medio`, `Estado_Lleno`, `Error`          | LEDs conectados a salidas digitales (verde, amarillo, rojo, blanco) |
| Activación lógica                    | Combinaciones de contactos Ladder                               | Presión manual de botones                                        |
| Validación de errores                | Condiciones OR entre entradas inconsistentes                    | LED blanco (Error) encendido al detectar fallo lógico           |
| Respuesta del sistema                | Flags booleanos y bobinas activadas                             | Encendido físico de los LEDs en tiempo real                     |
| Pruebas manuales                     | Simuladas en CODESYS / OpenPLC                                  | Botones o combinaciones reales presionadas                      |

---

### Problemas Detectados en la Implementación Física

Durante la ejecución práctica del prototipo, se identificaron diversos inconvenientes que impidieron el funcionamiento esperado del sistema:

- **Falta de respuesta del hardware a señales digitales simuladas:** a pesar de estar correctamente conectados y alimentados, algunos pulsadores no activaban sus entradas correspondientes en el sistema, lo que afectaba el encendido lógico de los LEDs.
- **Ruido eléctrico e interferencia entre líneas:** se observaron comportamientos erráticos como activación involuntaria de LEDs, posiblemente debido a cables demasiado próximos y sin apantallamiento, así como ausencia de filtros o protección contra rebote mecánico en los pulsadores.
- **Problemas de alimentación o tierra común:** el sistema pudo haber presentado diferencias de potencial entre el Arduino y la protoboard, lo que afectó el funcionamiento de las salidas digitales. Algunas conexiones presentaban falsos contactos, generando resultados intermitentes.
- **Desincronización entre lógica en OpenPLC y comportamiento físico:** aunque la lógica Ladder era coherente, las condiciones de entrada no se registraban correctamente en tiempo de ejecución, lo que sugiere una posible incompatibilidad en la lectura del estado de pines digitales o mal direccionamiento de variables `%IX` y `%QX`.

---

### Conclusión Técnica

La implementación física sirvió como una valiosa etapa de validación y diagnóstico. Si bien la lógica Ladder mostró un comportamiento correcto en simulación, **el entorno físico presentó restricciones eléctricas, mecánicas y de configuración que impidieron la validación completa**.

Se recomienda para futuros montajes:

- Incluir **resistencias pull-down o pull-up integradas** mediante software o hardware.
- Usar **filtros RC o software de debounce** para estabilizar la señal de pulsadores.
- Asegurar una **conexión de tierra común sólida** entre Arduino y protoboard.
- Verificar que las **direcciones físicas declaradas en OpenPLC coincidan con los pines físicos de Arduino**.

Estas mejoras facilitarán la transición entre entorno simulado y entorno real, permitiendo validar completamente la lógica desarrollada en Ladder.

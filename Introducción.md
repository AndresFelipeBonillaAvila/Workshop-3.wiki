# 💧 Sistema de Monitoreo de Niveles de Tanque - Proyecto PLC con CODESYS

## Introducción

Este proyecto implementa un sistema automatizado de monitoreo de niveles de tanque utilizando **controladores lógicos programables (PLC)** y el entorno de desarrollo **CODESYS**. El sistema permite detectar el nivel de líquido en un tanque a través de tres sensores digitales posicionados en diferentes alturas (`Nivel_Bajo`, `Nivel_Medio`, y `Nivel_Alto`), y representa visualmente el nivel en una interfaz HMI mediante la variable `Y_Rect`.

La lógica de control se desarrolló utilizando el lenguaje **Ladder Diagram (LD)** conforme al estándar **IEC 61131-3**, asegurando un enfoque estructurado y profesional en la automatización de procesos. Además de identificar el nivel del tanque, el sistema incorpora una lógica de **gestión de errores** para detectar combinaciones anómalas en los sensores, activando un indicador de advertencia (`H5`) en caso de fallas lógicas que podrían representar sensores defectuosos o mal conectados.

Este proyecto representa una solución educativa y funcional para entornos industriales donde se requiere supervisión continua del estado de un contenedor, ayudando a reducir desperdicio de líquido y mejorar la eficiencia del proceso mediante automatización confiable.

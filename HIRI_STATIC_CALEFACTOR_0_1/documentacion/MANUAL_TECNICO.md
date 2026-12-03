# Mantenimiento de la estación ESP32

**HIRI CAL V1.0.6 · ID 1 en el sketch distribuido · 3 de diciembre de 2026**

La estación recibe tramas Plantower por puerto serie, recibe telemetría del calefactor por UART2 y gestiona el RTC, la SD, la pantalla y el módem. El control térmico se ejecuta en el ESP8266. El [manual técnico del sistema](../../documentacion/manual_tecnico_hiri_calefactor_v2.md) contiene los pinouts, formatos de trama, umbrales y diccionarios completos de datos.

## Seguir una medición en el código

| Etapa | Implementación | Comprobación |
|---|---|---|
| Encendido | [Sketch principal](../HIRI_STATIC_CALEFACTOR_0_1.ino) | El GPIO0 alimenta I²C. Tras configurar el bus, se inicializa el RTC antes de montar la SD. |
| Adquisición | [Plantower](../PMSandSensorEXTRA.ino) y [calefactor](../heater_serial.ino) | El PMS entrega una muestra por trama con checksum válido. El calefactor envía DATA aproximadamente cada segundo. |
| Registro local | [SD](../sd_card.ino) | La misma lectura del RTC determina el archivo y el timestamp. La cabecera y la fila tienen 18 campos. |
| Agregación | [Sketch principal](../HIRI_STATIC_CALEFACTOR_0_1.ino) | Cada canal suma sus muestras finitas y lleva su propio contador durante el periodo HTTP. |
| Transmisión | [Cliente HTTP](../http.ino) | El GET contiene 16 valores. El relé, la señal y los campos GNSS reflejan el estado al cierre. |
| Configuración | [Preferencias](../config.ino) y [consola](../serial_commands.ino) | Los cambios válidos de `set` se guardan en flash. El arranque imprime el estado de verbose. |

## Verificar después de una actualización

1. Consulta `sysinfo` para identificar firmware y equipo. Revisa las conexiones en la [tabla de pines](../README.md#hardware-y-pines).
2. Con una tarjeta operativa, compara `rtc`, `sdinfo` y la fecha de una fila del CSV. Si falla el diario, busca el mensaje de respaldo y `/respaldo.csv`.
3. Con transmisión automática activa, consulta `config http` y activa `set verbose on`. Observa `n` y `promedio` en un mismo canal hasta el cierre del intervalo. El registro SD puede escribir varias filas durante ese tiempo.
4. Comprueba el calefactor en `config system`. La detección de su UART, la identificación del módulo y la recepción de datos recientes son etapas distintas.

## Referencias

- [Preparar Arduino IDE e instalar las 14 librerías](../../README.md#instalar-las-librerías-y-actualizar-el-firmware-con-arduino-ide)
- [Versión imprimible del manual técnico](../../documentacion/manual_tecnico_hiri_calefactor_v2.pdf)
- [Registro de cambios](CAMBIOS.md) · [Licencias](../../LICENSE) · [Descargo](../../DISCLAIMER.md)

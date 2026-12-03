# Operar la estación HIRI AUCA

**Equipo:** estación ESP32 CAL V1.0.6 con calefactor ESP8266 1.0.0. La configuración del código corresponde a HIRI-AUCA-1. El ID de una placa instalada se consulta con `sysinfo`.

## Al llegar a terreno

1. Conecta el USB de la estación y abre el monitor serie a **115200 baudios** con **Nueva línea**. Lee la versión en `[BOOT]` y el estado de verbose en `[CONFIG]`.
2. Envía `rtc` y contrasta la hora. El RTC determina el nombre del archivo diario y la fecha de cada fila.
3. Envía `stats` y `sdinfo`. Comprueba registro SD activo, tarjeta disponible y archivo del día. Si hay red y transmisión activa, el primer HTTP automático se intenta después de un intervalo completo.
4. Consulta `config system` para ver la conexión del calefactor y su relé. `OFF` indica relé apagado según una lectura vigente. `SIN DATOS` indica que su estado actual es desconocido.

## Leer la pantalla y usar el botón

La OLED alterna cada **10 s** entre Plantower, calefactor y sistema. Con GNSS habilitado incluye GPS y hora. Plantower muestra PM1, PM2.5, PM10 y las lecturas de temperatura y humedad que proporciona la variante compatible. La vista del calefactor muestra SHT, BME, termocupla y relé.

**B1 (GPIO39)** ejecuta una prueba conjunta: intenta transmitir la muestra puntual por HTTP, guardarla en SD y solicitar **10 s de calefacción**. La indicación `CAL:CMD` confirma el envío de la solicitud. El ESP8266 decide si activa el relé según sus protecciones. Para revisar datos de forma pasiva usa la consola. B2 está deshabilitado en esta configuración.

## Interpretar lo que se guarda

| Observación | Interpretación o comprobación |
|---|---|
| Hay filas en la SD antes del primer HTTP | Cada destino tiene su intervalo. `SIN_INTENTO` es esperable durante la primera ventana. |
| Aumenta `n` en las líneas `[PROM HTTP]` | Se incorporan muestras al promedio del canal. Se ve con `set verbose on`. |
| Aparece `respaldo.csv` | Revisa el archivo diario y su cabecera. La estación vuelve a intentar el CSV diario con la siguiente medición. |
| Falta la versión del calefactor | Comprueba `config system` y la recepción de tramas DATA. La consulta de versión es opcional. |
| No aparecen envíos | Consulta `stats`, `config http` y `netinfo`. Tras tres fallos de conexión el equipo puede quedar en modo SD. |
| El archivo tiene el año 2000 | Comprueba la conexión y alimentación del DS3231 y consulta `rtc`. |
| Se ejecutó `start` desde el monitor | Cuando reactiva una transmisión detenida, ese comando deja deshabilitado el registro SD. Verifica el estado con `stats`. |

## Consultas de campo

- [Guía rápida de hora, SD y HTTP (PDF)](../../documentacion/manual_rapido_hora_sd_http.pdf)
- [Comandos y parámetros de la consola](../../README.md#consola-usb-de-hiri)
- [Instalación con Arduino IDE](../../README.md#instalar-las-librerías-y-actualizar-el-firmware-con-arduino-ide)
- [Protecciones del calefactor y manual técnico](../../documentacion/manual_tecnico_hiri_calefactor_v2.md)
- [Licencia](../../LICENSE) y [descargo del proyecto](../../DISCLAIMER.md)

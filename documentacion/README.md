# Biblioteca HIRI AUCA

**Estación CAL V1.0.6 · Calefactor V2 1.0.0 · Revisión del 3 de diciembre de 2026**

| Tarea | Documento |
|---|---|
| Instalar Arduino IDE, librerías y firmware | [Instalación del proyecto](../README.md#instalar-las-librerías-y-actualizar-el-firmware-con-arduino-ide) · [Paquete de librerías](../librerias/librerias-arduino.zip) |
| Encender la estación e interpretar la OLED | [Manual de usuario](../HIRI_STATIC_CALEFACTOR_0_1/documentacion/MANUAL_USUARIO.md) |
| Comprobar hora, promedios HTTP y archivos SD | [Guía de terreno](manual_rapido_hora_sd_http.md) · [PDF para imprimir](manual_rapido_hora_sd_http.pdf) |
| Consultar pines, comandos, protecciones y columnas CSV | [Manual técnico del sistema](manual_tecnico_hiri_calefactor_v2.md) · [PDF de consulta](manual_tecnico_hiri_calefactor_v2.pdf) |
| Mantener el firmware ESP32 | [Guía de mantenimiento de la estación](../HIRI_STATIC_CALEFACTOR_0_1/documentacion/MANUAL_TECNICO.md) · [Historial](../HIRI_STATIC_CALEFACTOR_0_1/documentacion/CAMBIOS.md) |
| Revisar el diseño electrónico | [Planos y placas en EAGLE](../PCB/README.md) |

## Código y antecedentes

Las versiones se consultan en el [sketch ESP32](../HIRI_STATIC_CALEFACTOR_0_1/HIRI_STATIC_CALEFACTOR_0_1.ino) y en el [sketch ESP8266](../Calefactor_V2_0_0/Calefactor_V2_0_0.ino). El primero configura la estación 1. Comprueba el ID de cada unidad antes de cargar el firmware.

- [Cambios del calefactor V2](cambios_v2_0_0.md)
- [Revisión histórica del diseño con DHT22](revision_codigo.md)
- [Humedad y medición de PM2.5](humedad_pm25_literatura.md)
- [Recomendaciones de diseño](recomendaciones.md)
- [Verificación histórica de cambios en comentarios](verificacion_comentarios.json)

Autor del proyecto: Alejandro Rebolledo. [Licencias](../LICENSE) · [Descargo](../DISCLAIMER.md)

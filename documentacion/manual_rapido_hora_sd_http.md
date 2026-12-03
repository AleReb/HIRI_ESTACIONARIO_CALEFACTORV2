# Guía de terreno · HIRI AUCA

Estación CAL V1.0.6 · Calefactor V2, firmware 1.0.0 · 3 de diciembre de 2026

## Comprobar el equipo al encender

Conecta el USB del ESP32. Abre el monitor serie a **115200 baudios**, selecciona **Nueva línea** y envía un comando por línea. La primera línea de firmware identifica la versión instalada. Después de cargar las preferencias, busca `[CONFIG] Serial verbose: ON` u `OFF`.

| Envía | Qué comprobar |
|---|---|
| `sysinfo` | La versión y el ID corresponden al equipo físico. |
| `config system` | Estado del enlace con el calefactor, estado del relé y verbose USB. |
| `rtc` | La fecha y la hora son correctas antes de registrar mediciones. |
| `sdinfo` | La tarjeta está montada y el nombre del CSV corresponde al día. |
| `stats` | Streaming y registro SD están activos según la operación prevista. |

**Calefactor.** `UART lista` indica que el puerto fue inicializado. `CONECTADO` en la configuración indica datos recientes. Si el relé muestra `SIN DATOS`, comprueba alimentación, masa común y cruce de TX/RX. El aviso de versión ausente admite módulos que siguen enviando telemetría.

### Ajustar la hora

1. Consulta `rtc` y luego `modemtime`. Comprueba la fecha y la hora del módem antes de usarlas como referencia.
2. Envía `rtcsync`. El RTC se ajusta cuando la diferencia supera los 30 s. El mensaje `Within threshold; no sync needed` indica que ya estaba dentro del margen.
3. Repite `rtc` y verifica el resultado. La siguiente escritura seleccionará el CSV correspondiente a esa fecha. Si el RTC no responde en el arranque, las mediciones usan el 1 de enero de 2000.

## Guardar en SD y transmitir por HTTP

| Operación | Valor de fábrica | Qué se registra |
|---|---|---|
| SD | 180 s | Una lectura puntual de cada canal en el CSV diario de 18 columnas. |
| HTTP | 300 s | Al cierre del intervalo se envían los promedios por canal y los estados de cierre. |

Consulta los valores efectivos con `config sd` y `config http`. Para guardar cada **3 s** y transmitir cada **5 min**, si HTTP ya indica 300 s, basta con enviar `set sdsave 3`. Cada ajuste válido se guarda en flash. Para cambiar cualquiera de los dos intervalos por consola se admiten **3, 60, 600 o 1200 s**. `configreset` restablece todos los ajustes de fábrica.

### Seguir el promedio en directo

Envía `set verbose on`. Durante la transmisión automática, cada muestra incorporada muestra su lectura, número de muestras, suma y promedio. Ejemplo con dos tramas Plantower:

```text
[PROM HTTP] PM2.5_ug_m3 lectura=12.00 n=1 suma=12.00 promedio=12.00
[PROM HTTP] PM2.5_ug_m3 lectura=18.00 n=2 suma=30.00 promedio=15.00
```

Cada canal vuelve a contar desde cero en el siguiente intervalo HTTP. El guardado en SD sigue su propio reloj. Envía `set verbose off` para silenciar el diagnóstico periódico.

### Identificar el archivo correcto

| Archivo en la SD de la unidad 1 | Cuándo se escribe |
|---|---|
| `HIRI_AUCA_1_DD_MM_AAAA.csv` | Mediciones del día. El mensaje `[SD][CSV] Medicion guardada` confirma una escritura. |
| `respaldo.csv` | Alternativa si falla la apertura, validación o escritura del CSV diario. Usa sus mismas 18 columnas. |
| `failed_h1.csv` | Registra la URL de un envío HTTP fallido cuando se alcanza esa ruta y la SD está disponible. |
| `errors_h1.csv` | Eventos de diagnóstico. |

`SIN_INTENTO` en una fila indica que aún no se había intentado el primer envío HTTP. Para localizar el archivo seleccionado usa `sdinfo`; para listar el contenido de la tarjeta, `sdlist`.

# HIRI · Manual rápido de hora, guardado SD y transmisión HTTP

Conecta el computador al **puerto USB de la maleta HIRI**. En el monitor serie del IDE de Arduino, selecciona el puerto serie correspondiente a la maleta, **115200 baudios** y **«Ambos NL y CR»** o **«Nueva línea»**. Envía un comando por línea. Para consultar la ayuda, escribe `help` o `?`.

## Mostrar u ocultar los mensajes automáticos por USB

El monitor serie arranca en modo silencioso si aún no has elegido un modo. Envía `set verbose on` para ver las tramas y el diagnóstico periódico, o `set verbose off` para ocultarlos. Consulta el modo con `config system`. El cambio es inmediato y se guarda en flash. Los comandos y errores siguen visibles en ambos modos.

El calefactor lee sus sensores aproximadamente cada segundo. La maleta lee las partículas cuando recibe una trama válida del Plantower. Ambos siguen midiendo con el monitor en silencio.

## Ajustar la hora con la red celular

1. Envía `rtc` para consultar la fecha y hora del equipo.
2. Envía `modemtime` y comprueba la fecha y hora que entrega el módem. Si aún no tiene una hora válida, espera a que se registre en la red y repite la consulta.
3. Envía `rtcsync`. Si la diferencia supera los 30 segundos, el equipo ajusta el RTC y guarda la hora directamente. Si aparece `Within threshold; no sync needed`, la diferencia está dentro del margen y el RTC conserva su hora, aunque después aparezca `Sync failed`.
4. Envía `rtc` otra vez para verificar la hora.

## Cambiar los intervalos de guardado y transmisión

| Operación | Intervalo de fábrica | Ejemplo de comando | Resultado del ejemplo |
|---|---|---|---|
| Guardar CSV en la SD | 180 s (3 min) | `set sdsave 3` | Guarda cada 3 segundos con la SD operativa y el registro activo (`loggingEnabled`). |
| Enviar datos por HTTP | 300 s (5 min) | `set httpsend 60` | Envía el promedio de cada minuto con la transmisión activa (`streaming`). |

En ambos comandos puedes elegir **3, 60, 600 o 1200 segundos** (3 segundos, 1 minuto, 10 minutos o 20 minutos). El cambio se aplica al enviar el comando.

## Guardar y comprobar la configuración

**Después de cambiar los intervalos, envía `configsave` para guardar la configuración actual en memoria flash.** Por ejemplo, para guardar en la SD cada 3 segundos y transmitir cada minuto, envía estas líneas en orden, una por una:

```text
set sdsave 3
set httpsend 60
configsave
```

Luego envía `config sd` y comprueba que indique 3 segundos. Envía `config http` y comprueba que indique 60 segundos. Según el [README principal](../README.md), cada `set` válido también guarda su cambio automáticamente.

**Al reiniciar, la maleta conserva los intervalos guardados.** Compruébalos con `config sd` y `config http`. El primer HTTP automático espera un intervalo completo. La SD guarda lecturas puntuales.

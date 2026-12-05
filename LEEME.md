# NA G616 — system-patched

Ejecutar `INICIAR.cmd` desde esta carpeta. Los recursos se toman del cliente G616 de la carpeta superior.

Se reconstruyeron los cuatro módulos de esta misma build G616 desde capturas antes de sus entradas CRT. `l2.exe` es una copia idéntica del `l2.bin` reconstruido. Se recuperaron imports/IAT, relocations HIGHLOW, exports, recursos y TLS cuando corresponde. Los cuatro PE finales tienen checksum válido, no contienen secciones `.ncg*`, ni secciones simultáneamente ejecutables/escribibles, ni dependencia del auxiliar de captura.

| Módulo | Bytes | Entrada RVA | Imports | Exports |
| --- | ---: | --- | ---: | ---: |
| Core.dll | 4,329,472 | 0x4DF6C | 177 | 3315 |
| Engine.dll | 39,649,280 | 0x575BFD | 1500 | 13809 |
| NWindow.dll | 25,260,032 | 0x71C9A4 | 2411 | 8280 |
| l2.bin | 1,732,608 | 0xBEB5 | 595 | 1 |

Las tres DLL pasaron carga, inicialización y descarga en procesos x86 independientes con bases diferentes de las preferidas. El ejecutable cargó los cuatro módulos reconstruidos desde esta carpeta, alcanzó espera de mensajes, abrió una ventana de Lineage II y permaneció activo durante 92.0 segundos. El proceso de prueba se cerró al terminar la observación.

No se validó visualmente la pantalla de login, la conexión a un servidor ni una sesión dentro del juego. La configuración y los datos son los de G616; no se trasladaron los binarios, traducciones ni configuración de G294. El `system` original se conserva y los hashes de sus cuatro módulos siguen intactos.

Evidencia: `reconstruction-build.json`, `reconstruction-validation.json`, `delivery-integrity.json` y `SHA256SUMS.txt`. Fuentes de los auxiliares, scripts, originales de respaldo y capturas: `C:\rossek\tools\g616-patch`.

Las direcciones se identificaron mediante código expandido de G616 y se confirmaron en ejecución; no se reutilizaron entradas G294. Se adaptaron los auxiliares para ignorar coincidencias de dirección mientras todavía se ejecutaba código protegido. Las capturas son no atómicas y sus mapas identifican la cobertura de lectura. No se modificaron opciones de seguridad de Windows.

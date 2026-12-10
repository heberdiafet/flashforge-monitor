# Changelog — FlashForge Monitor

Formato: una línea por hito relevante. Versión actual: **0.10.3**.

- **0.10.3** — Barra de progreso con tiempos estilo Bambu Studio: transcurrido (`1h6min43s`) y filamento usado (`7.07 g`, de `cumulativeFilament`) junto al estado; restante con signo menos (`-1h5min`) junto a la capa; y bajo la barra **hora estimada de fin** (`Hora estimada de fin: 01:01`, calculada con `estimatedTime`). i18n ES/EN.

- **0.10.2** — **Wheel corregido**: el `.dist-info` ahora usa el nombre normalizado PEP 503 (`flashforgemonitor-<ver>.dist-info`); el wheel de la 0.10.1 era rechazado por `uv` (OrcaSlicer AppImage) con «invalid package format» al instalar desde el hub. Verificado con `uv pip install` + `import flashforge_monitor`; el validador gana un chequeo PEP 503 (25/25). El nombre estable del archivo no cambia (`flashforge_monitor_any.whl`).

- **0.1.0** — Base: cliente local HTTP 8898, dashboard demo y modelo de datos de la AD5X.
- **0.2.0** — Control de trabajos y archivos: pausar/reanudar/detener, listado, miniaturas y subida.
- **0.3.0** — Multi-impresora, descubrimiento UDP y configuración v2 con credenciales por impresora.
- **0.4.0** — Rediseño de interfaz estilo Bambu Studio: hero, tarjetas, popovers y temas del host.
- **0.5.0** — Control de ejes: dial XY de tres anillos, tira Z, extrusor, home y calibración.
- **0.6.0** — Layout optimizado: sensores bajo el hero, control 70/30 y IFS a ancho completo.
- **0.6.1** — Ajuste de padding/gaps de la estación de materiales y anillo de contraste.
- **0.7.0** — Homing real por `~M119` y carga/descarga de filamento por `ms_cmd`.
- **0.8.0** — Estados transitorios en el hero, notificaciones de calibración y cadencia adaptativa.
- **0.8.1** — Intención local (la AD5X solo reporta `busy`) y confirmación de fin por `/detail` + `~M119`.

## v0.8.2 (21-nov)
- Descubrimiento UDP sin bind(): el plugin ya NO abre ningún puerto local
  (solo conexiones de salida) — elimina el aviso "Ejecuta un servidor" del
  escáner de seguridad de Orca. Verificado en hardware (respuesta de la
  AD5X sin bind, 320 B).

- **0.9.0** — Tarjeta de finalización con **Confirme**/`stateCtrl_cmd` y **Volver a imprimir**; reimpresión tras `completed`/`cancel`; wheel estable `flashforge_monitor_any.whl` y rescate de config huérfana al arrancar.

- **0.10.1** — LED: el botón ya no se queda en «Apagar» cuando el firmware tarda en reflejar `lightStatus`; normalización de `open`/`close`/`on`/`off`/`1`/`0`, estado optimista del último comando y reconciliación en el siguiente sondeo. Modo demo: se desactiva solo al guardar una impresora con IP, serial y Printer ID válidos, con aviso permanente mientras siga activo. Perfil de seguridad reforzado tras la revisión automática del hub: (1) solo se aceptan IPs de red local (privada/loopback/link-local) — es imposible que el plugin contacte con internet; (2) el descubrimiento UDP fija TTL=1 (los paquetes no salen del segmento LAN) y sigue sin hacer bind; (3) ya no se leen variables de entorno; (4) la cola interna del worker ya no se llama `requests` (falso positivo de la revisión). *Reported on the Plugin Hub.*

- **0.10.0** — UI bilingüe ES/EN completa, selector Auto/Español/English, detección con `orca.host.app_language()` y config v3 (`language`). *Requested by @Meechi91 on the Plugin Hub.*

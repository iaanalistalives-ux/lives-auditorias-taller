# CLAUDE.md — Captura de Auditorías de Taller (lives-auditorias-taller)

Las reglas generales de trabajo están en el repo privado `lives-instrucciones` (CLAUDE.md). Este archivo solo describe esta herramienta.

## Qué hace
`index.html` es el **formulario para el celular** "Captura de Auditorías · Hoja + prendas observadas". Lo usa la auditora en el taller o en la planta.
- Datos de la OP:
  - La auditora pone la fecha (la semana sale sola) y elige el taller (el proceso sale solo).
  - Elige la OP del maestro; de ahí se llenan grupo, estilo, color, cliente y tela.
- Procesos con fotos:
  - Por cada proceso se elige el tipo de documento y se toman las fotos.
  - Las fotos de hojas se enderezan y se realzan en el celular. Las fotos de prendas solo se reducen.
- Medida de corte (04/12/2026, pedido de Christian): si el tipo es «MEDIDA DE CORTE», la tarjeta pide Partida y Orden de corte, elegidas de la tabla `partidas` para la OP y color (si ningún color calza, todas las de la OP con su color). Obligatorias si la OP tiene partidas; si no tiene, se envía sin ellas con un aviso. Con una sola opción se marca sola.
- Funciona sin señal: guarda una cola en IndexedDB (`lives_auditorias_fotos`) y la reenvía sola. Cada envío queda PENDIENTE, ENVIADO o ERROR.
- Un envío ya hecho se puede corregir (OP y color) o borrar.
- Antes de enviar exige fecha, taller, OP con color, al menos un proceso con foto y el tipo de documento.
- Lo capturado se ve en `lives-auditorias-visor`.

## Base de datos (Supabase lives-datos)
- `fotos_inicio`: catálogos y datos de la usuaria. Lee `cat_personal`, `cat_talleres`, `cat_clientes` y `fotos_tipos`.
- `fotos_ops`: maestro de OPs, sacado de la tabla `ops`, y desde el 04/12/2026 también `partidas` ({OP: [[color, partida, orden de corte]]}, de la tabla `partidas`). Se guarda en el celular para trabajar sin señal.
- `fotos_registros.partida` y `fotos_registros.orden_corte` (Ft01, 04/12/2026): solo en Medida de corte. `fotos_corregir` los vacía si cambia la OP o el color. Aún no se muestran en el visor.
- `fotos_sugerencias`: lo ya registrado, para contar repeticiones. Lee `fotos_registros`.
- `fotos_guardar`: guarda el envío en `fotos_registros` y `fotos_archivos`. Revisa que las fotos estén subidas, calcula el número de repetición y no duplica si se reintenta. Usa también `fotos_ajustes` y `cat_personal`.
- `fotos_corregir`: corrige OP y color en `fotos_registros` y `fotos_archivos`, y deja la constancia en `fotos_correcciones`.
- Fotos: bucket privado `fotos-taller`, con la ruta `AAAA/MM/<id>/<orden>.jpg` y su miniatura `_t.jpg`. Primero se suben las fotos y después se llama a `fotos_guardar`.

## Quién la usa
Según las entradas por el portal de los últimos 30 días al 21/10/2026: 16 personas. Son sobre todo auditoras de calidad (13) y supervisoras de calidad (2).

## Quién puede guardar
- Lo decide la base con la función de permiso `fotos_puede_capturar()`, que usa la tabla `permisos`.
- La usuaria además tiene que figurar como auditora activa en el catálogo.
- Algunas usuarias pueden elegir otra auditora (`yo.elige`), para cargar papeles antiguos. Lo devuelve la base.
- Corregir: solo quien registró el envío (`NO_ES_TUYO`).
- A Sistemas: `fotos_puede_capturar` es la pieza que reemplazan con su seguridad.

## Video de instrucciones (30/11/2026)
- Botón «▶ Instrucciones» arriba del formulario (`index.html`), en una barra propia. Abre en una ventana el video `fotos/subir_fotos.mp4` (cómo subir fotos de procesos y prendas; no muestra corregir ni borrar envíos porque no se hizo un envío de prueba).
- El video está en el almacén privado `instrucciones-videos` de Supabase; la pantalla pide un link firmado que vence en 10 minutos (bloque `lsVidCss` + `lsVidJs`, antes de lives-tema final). Sin link público ni botón de descarga.
- El video y su generador viven en `AD\entregables\Videos_Instrucciones` (nunca en GitHub: muestra datos de la empresa). Si la pantalla cambia, se regenera y se reemplaza en el almacén.

## Botones por persona (desde el 02/12/2026)
Bloque `lives-botones` (id `lsBotJs`) en `index.html`; cada pantalla declara sus botones en `window.LS_BOT`. Códigos `FOT-` en `registra_herramientas` (modo `boton`); quién los tiene, en `bot_permisos`; puerta `bot_api`. Se manejan en el Administrador de usuarios. Mientras `libre_hoy` sea verdadero solo anotan el uso, no bloquean. Es candado de pantalla: lo que guarda conserva además su permiso. Si se cambia el texto, id u `onclick` de un botón, revisar su selector.

## Se abre también desde Escaneos y Fotos (03/12/2026)
`index.html` se abre en una ventana desde `lives-auditorias-visor/escaneos.html` (botón «+ Registrar»). Expone `lsSinGuardar()` y `lsGuardados()` (solo leen). Capturar y enviar no cambió.

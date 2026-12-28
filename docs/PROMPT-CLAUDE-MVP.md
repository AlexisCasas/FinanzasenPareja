# Prompt para Claude Code — implementar el MVP

Trabaja en el repositorio AlexisCasas/FinanzasenPareja. La intención es implementar la aplicación financiera privada para Alexis y su pareja usando Google Sheets como base de datos y Google Apps Script como aplicación web.

## Antes de editar

1. Lee README.md y docs/REVISION-DATOS-LEGACY.md completos.
2. Revisa el contenido actual del repositorio y confirma su rama/estado.
3. Devuelve un resumen breve de los requisitos, riesgos y archivos que propones crear; después continúa con la implementación en una rama de trabajo, sin esperar otra aprobación para decisiones de código reversibles.
4. No cambies, borres ni reestructures la hoja histórica de Google Sheets.

## Objetivo funcional

Implementa el primer MVP para que las dos personas puedan:

- Registrar ingresos y gastos uno a uno, personales o compartidos.
- Registrar en PEN o USD, conservando el monto y moneda original. PEN será la moneda predeterminada.
- Usar un único tipo de cambio PEN por USD configurable, sin consulta a internet. No inventes un valor para el tipo de cambio inicial: si no está configurado, conserva el monto y muestra claramente que falta la conversión.
- Registrar persona, categoría, descripción, fecha y medio de pago.
- Registrar cuentas de débito/efectivo y tarjetas con titular, día de cierre y día de vencimiento.
- Registrar una compra con tarjeta y número de cuotas para proyectar las obligaciones según el ciclo configurado.
- Registrar deudas/préstamos existentes con saldo y cuotas pendientes, separando pagos de deuda de gastos para no duplicar los egresos.
- Definir presupuestos mensuales variables y gastos fijos previstos. Al confirmar el pago de un gasto fijo, registrar quién lo pagó y crear/vincular el gasto real una sola vez.
- Ver resumen por mes, persona, categoría, moneda y medio de pago, además de próximos vencimientos.
- Analizar gastos compartidos al 50/50 por defecto, conservando quién pagó realmente. La repartición proporcional y el pozo común quedan fuera del MVP y en backlog.

Ahorros, inversiones, conexión bancaria, importación automática de estados de cuenta y reportes históricos avanzados quedan fuera del primer corte funcional.

## Arquitectura y prácticas

- Usa Google Apps Script HTML Service con JavaScript, HTML y CSS responsive, adecuado para móvil y escritorio.
- Mantén el proyecto sencillo de desplegar con clasp desde este repositorio. Incluye los archivos de manifiesto/configuración no secreta y pasos claros para instalar clasp, autorizarlo, configurar el proyecto y desplegar manualmente.
- Organiza las funciones de servidor y la interfaz en archivos pequeños y con responsabilidades claras.
- Usa una pestaña por entidad, encabezados estables, IDs nuevos estables y operaciones por lotes en Sheets.
- Guarda el ID de la hoja destino, el ID de la fuente legacy y la lista de correos autorizados como propiedades privadas del proyecto. No los incluyas en el código versionado, commits, logs ni ejemplos.
- Repite las validaciones importantes en el servidor. No confíes en validación de navegador para permisos o importes.
- No publiques la app con acceso anónimo. Diseña el control de acceso para solo dos cuentas Google autorizadas y documenta la opción de ejecución elegida. Si Apps Script no puede identificar de forma confiable al usuario visitante en esa configuración, no habilites escritura y explica el bloqueo que debe resolverse antes de producción.
- Usa America/Lima para fechas de negocio. Mantén una convención explícita de fecha y evita cambios de día por conversión UTC.
- Al cambiar el tipo de cambio global, no alteres conversiones históricas: guarda la tasa aplicada al movimiento.
- La fecha de compra determina el mes de gasto; el pago futuro de tarjeta/deuda reduce el saldo adeudado y no vuelve a registrar el gasto.
- No rellenes cierres de tarjeta ni tasas con supuestos. Si falta un cierre, mostrar la tarjeta como pendiente de configuración y no inventar un vencimiento proyectado.
- Haz que la regla para compras exactamente en el día de cierre y meses cortos sea configurable o quede explícitamente pendiente de confirmación; no escondas una suposición en el cálculo.
- No incluyas información bancaria ni importes reales en datos demo, capturas, logs o fixtures.

## Migración del historial existente

La hoja anterior es solo fuente de referencia y debe permanecer intacta.

- Implementa una herramienta separada de previsualización/dry-run que lea la pestaña Transacciones desde un ID de origen provisto por propiedad privada.
- El dry-run debe reportar filas candidatas, filas vacías/incompletas, IDs legacy duplicados, fechas inválidas, categorías sin mapa y posibles conflictos; no debe escribir datos en la hoja destino.
- No ejecutes el importador ni consultes/importes datos reales durante esta tarea.
- El importador posterior debe generar IDs nuevos e idempotentes desde la fuente, pestaña y número de fila. Guarda el ID legacy aparte; los IDs antiguos se repiten.
- Preserva los porcentajes históricos de cada fila aunque el valor nuevo predeterminado sea 50/50.
- No reconstruyas planes de cuotas antiguos desde descripciones libres. Importa las filas válidas como consumos históricos y carga obligaciones todavía pendientes por separado, una vez confirmadas por Alexis.
- Si se implementa una importación futura de Liquidaciones, mantenla separada de gastos e ingresos.
- Excluye del MVP Flujos_Capital, Metas y Reporte Inversiones; no interpretes aportes de capital como ingresos salariales.
- No guardes datos de la hoja origen en GitHub. La prueba del dry-run debe usar datos ficticios generados localmente.

## Interfaz

Toma como referencia visual las capturas del chat: tema oscuro violeta, acento verde, resumen mensual y navegación sencilla. Prioriza claridad y rapidez de captura. Evita recrear en detalle la pantalla inicial de organización por repartición, porque 50/50 será la única regla activa al inicio.

La vista inicial debe mostrar, sin mezclar PEN y USD sin conversión:

- Ingresos del mes.
- Gastos reales del mes.
- Consumos por débito y crédito.
- Parte compartida y parte personal.
- Presupuesto usado versus asignado.
- Próximos pagos de tarjetas/préstamos.
- Aviso cuando falte tipo de cambio, ciclo de tarjeta o dato necesario para calcular una proyección.

## Entregables en el repositorio

1. Código fuente de Apps Script y la interfaz web.
2. Configuración de ejemplo sin secretos, archivo(s) de exclusión de credenciales y guía para preparar un proyecto Apps Script y una hoja destino nueva.
3. Esquema exacto de pestañas y columnas.
4. Guía de configuración privada de propiedades del script y acceso de las dos cuentas.
5. Descripción del mapeo legacy y procedimiento de dry-run/migración, sin incluir datos reales.
6. Lista de decisiones pendientes del usuario: correos y nombres visibles, tipo de cambio inicial, cierres/vencimientos, presupuesto por categoría, saldos/cuotas pendientes y decisión sobre importar liquidaciones históricas.

## Forma de trabajo y cierre

- Trabaja en una rama nueva; deja main intacta.
- Implementa el MVP en el repositorio, no te quedes solo en el plan ni en una maqueta estática.
- No despliegues ni conectes una hoja con datos reales.
- No ejecutes el importador ni escribas en la hoja histórica.
- No añadas ni ejecutes pruebas automatizadas en esta tarea. Al cerrar, presenta una lista breve de verificación manual para que Alexis pueda revisarla cuando corresponda.
- Al final, resume archivos creados/cambiados, supuestos visibles, pasos exactos de configuración manual y cualquier bloqueo real para que ambos usuarios puedan iniciar sesión con seguridad.

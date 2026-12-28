# Revisión de la hoja base — Finanzas en Pareja v2

Revisión de estructura y calidad de datos solicitada por Alexis. La hoja fuente se conserva de solo lectura. Este documento no copia movimientos ni montos personales al repositorio.

## Resumen ejecutivo

La hoja sirve como una base útil para el historial de gastos compartidos y la lógica de liquidación entre dos personas. No cubre por sí sola el nuevo alcance completo: no hay un registro de ingresos salariales, y la información de tarjetas no contiene fecha de cierre, por lo que no basta para proyectar correctamente el estado de cuenta futuro.

La hoja también contiene módulos de aportes, metas e inversiones. Se pueden considerar fuentes futuras, pero no deben distraer del primer MVP de ingresos, gastos, presupuestos y deuda.

## Hojas y función observada

| Hoja | Uso observado | Tratamiento sugerido |
|---|---|---|
| Guia | Explica el registro de gastos, cierre mensual y liquidaciones | Referencia de reglas existentes |
| Transacciones | Gastos compartidos: fecha de compra, quién pagó, cuenta, tipo, categoría, descripción, monto, porcentajes y fecha exigible | Fuente principal para importación histórica de gastos |
| Liquidaciones | Transferencias entre personas para regularizar deuda, con periodo de referencia | Mantener separada de gastos e ingresos |
| Cat_Personas | Catálogo de dos personas activas | Crear dos registros de personas en el nuevo sistema; no copiar correos desde la hoja |
| Cat_Cuentas | Dos medios débito y cuatro tarjetas de crédito activas | Importar alias/titulares; completar cierres antes de proyección |
| Cat_Categorias | Categorías y columna de presupuesto mensual | Reutilizar nombres como punto de partida; cargar presupuestos nuevos cuando Alexis los confirme |
| Dashboard | Resumen por periodo de compra, débito/crédito, consumo económico, deudas exigibles y liquidaciones | Usar como referencia funcional, no copiar fórmulas sin revisión |
| Flujos_Capital | Aportes/retiros por persona, bucket, categoría de destino, moneda y tipo de cambio | Fase posterior de ahorro/inversión; no es un registro de ingresos salariales |
| Reporte Inversiones, Metas | Resumen/seguimiento de inversión y metas | Fase posterior |

Hay además una segunda hoja Guia, TBMaestras y otros catálogos auxiliares. El libro tiene 12 pestañas en total.

## Hallazgos de los datos de Transacciones

Lectura de las filas con ID en la pestaña Transacciones:

- Se observaron 1,929 filas con un ID no vacío, desde 2025-04-02 hasta 2026-11-30.
- 1,670 filas tienen completos los campos mínimos fecha, pagador, cuenta, categoría y monto; son candidatas a revisión para migración, no registros todavía certificados.
- 259 filas tienen ID, pero están vacías en esos campos mínimos y muestran errores de fórmula en campos calculados. Tratarlas como filas plantilla/incompletas y excluirlas del conteo de movimientos.
- Hay 39 grupos de IDs repetidos entre filas con datos. Las filas repetidas no deben deduplicarse usando solo el ID antiguo; no se encontró coincidencia completa en los campos núcleo de esas filas.
- El monto histórico de la pestaña se presenta en soles. La nueva aplicación debe admitir PEN y USD desde el inicio, sin asumir que el historial contiene movimientos USD.
- El catálogo tiene categorías como Alimentos, Alquiler Casa, Casa, Consumo Casa, Educación, Movilidad, Otros, Salud, Salida - Comida, Salida - Entretenimiento, Servicios y Mascotas.
- El registro conserva porcentajes por persona en cada gasto; los datos históricos pueden tener repartos distintos de 50/50. La nueva aplicación empezará con 50/50 para gastos compartidos nuevos, pero el importador debe preservar los porcentajes históricos de cada fila.
- Algunas descripciones indican que son cuotas, pero el registro no contiene una relación formal de compra original, número total de cuotas ni calendario generado. No reconstruir compras/cuotas históricas basándose solo en el texto descriptivo.

Los conteos anteriores son un perfil inicial calculado desde la hoja. Antes de importar, generar un dry-run que vuelva a validar filas, IDs duplicados, montos, fechas y campos requeridos.

## Hallazgos de tarjeta, cierre y deuda

- La tabla de Transacciones separa el periodo de compra del periodo de registro/exigibilidad.
- La guía explica que un consumo con crédito se considera gasto en el mes de compra y que la deuda compartida se vuelve exigible según la fecha de pago de la tarjeta.
- Las fechas exigibles están registradas por fila, pero Cat_Cuentas solo contiene día de vencimiento para las tarjetas. No se encontró día de cierre por tarjeta.
- El modelo nuevo debe guardar fecha/día de cierre y fecha/día de vencimiento por tarjeta. No inferir los cierres desde los pagos históricos.
- Las liquidaciones son transferencias entre personas; no volver a registrarlas como gasto. El historial de liquidaciones puede importarse a una entidad de pagos/ajustes separada.
- El Dashboard existente responde cuánto se debe regularizar entre la pareja según el mes y las liquidaciones registradas. El nuevo calendario de cuotas debe resolver también la pregunta distinta de cuánto se le pagará a cada banco/tarjeta en cada mes.

## Compatibilidad y riesgos de importación

- La hoja tiene locale es_MX y zona horaria Etc/GMT. El nuevo sistema debe usar America/Lima. Leer fechas como valores nativos de Sheets siempre que sea posible; no interpretar texto DD/MM/YYYY como MM/DD/YYYY sin confirmación.
- No usar el ID legado como clave primaria. Crear ID nuevo e idempotente desde origen + pestaña + número de fila; guardar el ID antiguo solo como legacy_id.
- Guardar el número de fila y la pestaña de origen en los metadatos de migración para rastrear y evitar importar dos veces.
- Excluir filas sin los campos mínimos; dejar un reporte de exclusión y pedir revisión de filas ambiguas.
- Preservar cuenta, categoría, pagador, monto PEN, fecha, descripción, porcentajes históricos, fecha exigible y notas cuando existan.
- Mantener Liquidaciones separada para que transferencias entre la pareja no inflen ingresos/gastos.
- No generar un plan de cuotas futuro a partir de filas históricas sueltas. Las obligaciones actuales se deben cargar desde saldos/cuotas pendientes confirmadas por Alexis.
- No importar Flujos_Capital como ingreso: son aportes/retiros de capital y pertenecen a una función posterior.
- La columna Presupuesto_Mensual del catálogo está vacía en las categorías observadas. No usarla como presupuesto ya acordado.

## Flujo de migración recomendado

1. El usuario crea/configura la nueva hoja destino; la hoja fuente permanece intacta.
2. Guardar el ID de la hoja fuente en propiedad privada de Apps Script, nunca en el repositorio.
3. Ejecutar solo un dry-run: conteos, fechas, duplicados, filas incompletas, categorías sin mapa y resumen de conversión. No escribir en destino.
4. Revisar y aprobar el reporte de dry-run y el mapa de campos.
5. Importar en una pestaña de staging o equivalente, usando IDs nuevos idempotentes y conservando referencias de origen.
6. Conciliar conteos y totales por periodo/categoría antes de convertir filas staging en historial visible.
7. Mantener Liquidaciones y futura deuda bancaria en módulos separados.
8. No guardar extractos, movimientos reales, montos personales ni el ID privado de la hoja en GitHub/Claude.

## Datos que todavía debe aportar Alexis

- Nombres visibles y correos autorizados de ambas personas para la configuración privada de acceso.
- Tipo de cambio general PEN por USD que se usará inicialmente; no asumir 1.
- Día de cierre de cada tarjeta, más confirmación de cierres y vencimientos que cambian por feriados o meses cortos.
- Presupuestos por categoría y movimientos fijos que se deben crear como previsiones.
- Saldos y cuotas pendientes actuales de las tarjetas y préstamos.
- Confirmación de si las liquidaciones históricas se desean importar como historial separado.

## Referencia de la hoja original

La hoja se compartió en la conversación como “Finanzas en Pareja v2”. Su URL e ID se mantienen fuera de este repositorio por privacidad. Usar solo mediante acceso autorizado del usuario y siempre como fuente de solo lectura.

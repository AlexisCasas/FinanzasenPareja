# Finanzas en Pareja

Aplicación web privada para que Alexis y su pareja registren y revisen ingresos, gastos individuales y compartidos, presupuestos y obligaciones de tarjetas/deudas. La primera versión usa Google Sheets como almacenamiento y Google Apps Script como aplicación web.

## Objetivo del MVP

Dar una vista mensual confiable de:

- Cuánto ingresó cada persona y cuánto ingresó la pareja.
- Cuánto se gastó, por persona, categoría, moneda y medio de pago.
- Qué parte corresponde a consumos compartidos, inicialmente repartidos 50/50.
- Cuáles pagos de tarjetas y préstamos se esperan en los próximos meses.
- Qué gastos fijos estaban previstos, cuáles se pagaron y quién los pagó.

La aplicación debe permitir registrar los movimientos uno a uno. Los totales y gráficos se calculan desde esos registros; no se ingresan como totales manuales.

## Alcance por etapas

### MVP — ingresos, gastos y presupuestos

- Resumen mensual y selector de mes/año.
- Ingresos en PEN y USD, atribuibles a una de las dos personas.
- Gastos personales o compartidos, por categoría.
- Moneda original conservada; PEN es la moneda por defecto y la base para reportes convertidos.
- Medios de pago: efectivo, cuenta/débito y tarjeta de crédito.
- Presupuestos mensuales fijos y variables por categoría.
- Gastos fijos como previstos, que solo se consideran gasto real luego de confirmar el pago e indicar quién lo pagó.
- Filtros por mes, persona, categoría, moneda y medio de pago.
- Diseño adaptable a celular y escritorio, tomando las capturas compartidas como referencia visual.

### MVP — tarjetas y deudas

- Configuración por tarjeta: persona titular, nombre, moneda si aplica, día/fecha de cierre y día/fecha de pago.
- Registro de compras con tarjeta, cuotas y fecha de compra.
- Proyección de cuotas por mes y vencimiento, respetando el ciclo de cierre y pago de la tarjeta.
- Registro inicial de saldos y cuotas pendientes de tarjetas/préstamos para que la primera proyección incluya deudas ya existentes.
- Préstamos/deudas con responsable, saldo inicial vigente, cuotas pendientes, monto/moneda de cuota y fechas de pago; dejar intereses como campo configurable si se cuenta con esa información.
- Registro de pago de tarjeta/préstamo separado del gasto original para no contabilizar dos veces una compra.

### Posterior al MVP

- Modos de repartición proporcional al ingreso y pozo común.
- Ahorros, fondo de emergencia, metas e inversiones.
- Logros u otras secciones inspiradas en las capturas.
- Importación de estados de cuenta o conexión bancaria, fuera del alcance inicial.

## Decisiones confirmadas

1. **Monedas:** conservar monto original y moneda. PEN es la moneda predeterminada.
2. **Tipo de cambio:** un tipo de cambio general configurable en la aplicación, sin consulta de internet ni actualización diaria. Se recomienda guardar en cada movimiento la tasa que se aplicó al momento del registro; cambiar la tasa general afectaría movimientos nuevos, no reescribiría el historial.
3. **Tarjetas:** registrar el ciclo de cierre y pago de cada tarjeta y la cantidad de cuotas para proyectar las obligaciones.
4. **Repartición:** iniciar con 50/50 para gastos compartidos. La repartición proporcional y el pozo común quedan en backlog. Los gastos personales pertenecen a la persona que los realizó.
5. **Gastos fijos:** crear previsiones mensuales; al confirmarlas, registrar el gasto real y quién hizo el pago.
6. **Acceso:** solo Alexis y su pareja podrán usar la aplicación con sus propias cuentas Google. Los correos autorizados se configurarán fuera del código fuente y se confirmarán antes de publicar.

## Reglas contables y de cálculo

- Cada movimiento tiene un ID estable; no usar el número de fila de Sheets como ID.
- Para mostrar el equivalente PEN de un movimiento USD: monto original multiplicado por tipo de cambio PEN por USD. Para PEN, el equivalente es el mismo monto.
- Mostrar los totales en moneda original separados por moneda y, cuando corresponda, el equivalente en PEN. No sumar PEN y USD sin convertirlos.
- La compra con tarjeta se registra como gasto en la fecha de compra. Las cuotas forman el plan de pagos futuro.
- El pago de la tarjeta reduce la deuda y no vuelve a sumar el gasto ya registrado.
- Una previsión fija no entra en el gasto real hasta ser confirmada.
- Una compra compartida se reparte 50/50 para el análisis. Debe conservarse quién pagó realmente; el reporte puede mostrar cuánto pagó cada uno y la parte teórica que le corresponde.
- Las anulaciones deben conservar trazabilidad o estado; evitar borrar registros financieros silenciosamente.
- Al proyectar cuotas, definir en implementación cómo se asigna una compra hecha exactamente el día de cierre y cómo se ajustan cierres/vencimientos en meses con menos días.

## Estructura inicial sugerida de Google Sheets

Usar una pestaña por entidad, con encabezados estables y sin celdas combinadas en las tablas de datos.

| Pestaña | Contenido principal |
|---|---|
| Configuracion | Moneda base PEN, tipo de cambio PEN por USD, zona horaria America/Lima, opciones generales |
| Personas | ID, nombre visible, estado; correos autorizados gestionados como configuración privada |
| Categorias | ID, nombre, tipo ingreso/gasto, fija/variable, activa, orden |
| Cuentas | ID, persona, nombre, tipo (efectivo, cuenta/débito), moneda |
| Tarjetas | ID, titular, nombre, moneda, cierre, vencimiento, activa |
| Movimientos | ID, fecha, descripción, tipo, categoría, persona, personal/compartido, monto original, moneda, tipo de cambio aplicado, medio, cuenta/tarjeta, cuotas, estado, nota |
| CuotasTarjeta | ID de cuota, ID de compra, tarjeta, número de cuota, monto original, moneda, fecha estimada de cierre/vencimiento, estado |
| Deudas | ID, persona, entidad/tipo, saldo vigente inicial, moneda, cuotas pendientes, monto de cuota, tasa/interés si se conoce, vencimiento |
| PagosDeuda | ID, deuda/tarjeta, fecha, monto, moneda, persona que pagó, referencia |
| Presupuestos | ID, mes, categoría, monto, moneda, fijo/variable, estado previsto/pagado, movimiento asociado |
| Auditoria | Fecha, usuario identificado, acción, entidad e ID afectado, cuando sea viable |

El esquema final debe documentar nombres y tipos exactos de columnas antes de generar el código. Las cuotas pueden representarse en una pestaña propia o calcularse desde la compra, pero no deben duplicar el gasto en reportes.

## Navegación sugerida

1. **Inicio:** ingresos, gastos reales, presupuestos usados, saldo del mes y próximos pagos.
2. **Movimientos:** listado y formulario para registrar ingresos/gastos.
3. **Presupuestos:** gastos fijos y límites variables; confirmar pago de un gasto previsto.
4. **Tarjetas y deudas:** tarjetas, préstamos, saldo pendiente y calendario proyectado.
5. **Configuración:** personas, categorías, cuentas, tarjetas y tipo de cambio.

## Arquitectura y seguridad

- Interfaz: HTML, CSS y JavaScript responsive servido por Apps Script HTML Service.
- Backend: funciones de Apps Script llamadas desde la interfaz; toda validación y autorización se repite en servidor.
- Almacenamiento: Google Sheets privado; lecturas y escrituras por bloques, no celda por celda.
- Zona horaria: America/Lima; guardar fechas de movimiento con una convención consistente y probar cambios de mes/cierre.
- Acceso: no publicar acceso anónimo. Restringir a las dos cuentas Google acordadas y probar que el servidor pueda identificarlas de forma confiable antes de habilitar escritura.
- No guardar contraseñas, tokens, claves privadas, ID sensible de la hoja ni correos autorizados en el repositorio. Configurar IDs y lista de acceso en propiedades privadas del proyecto.
- No incluir montos reales ni datos bancarios en ejemplos, capturas, Issues o commits.
- Google Apps Script tiene cuotas de ejecución; mantener operaciones eficientes y mostrar errores recuperables al usuario.
- Mantener un entorno de prueba con una hoja ficticia antes de enlazar la hoja con datos reales.

## Criterios de aceptación del MVP

- Cada usuario puede crear, editar y consultar movimientos desde celular y escritorio.
- Un ingreso/gasto conserva moneda y monto originales y muestra conversión PEN según la tasa aplicada.
- Los gastos se resumen por mes, persona, categoría y medio de pago sin mezclar divisas sin conversión.
- Un gasto compartido muestra total, pago real por persona y reparto analítico 50/50.
- Los gastos fijos previstos no inflan el gasto real antes de confirmarlos.
- Una compra en cuotas aparece en la proyección de meses/vencimientos correctos.
- El pago de una tarjeta reduce la deuda sin duplicar el gasto de la compra.
- Los saldos iniciales y las cuotas por pagar permiten proyectar las obligaciones existentes.
- Una cuenta no autorizada no puede leer ni modificar los datos.
- Los errores de escritura no dejan registros duplicados ni totales inconsistentes.

## Información por completar antes de construir/publicar

- Nombres visibles de ambas personas y los dos correos Google autorizados.
- Valor inicial del tipo de cambio PEN por USD.
- Categorías y montos de gastos fijos y presupuestos variables.
- Inventario de cuentas y tarjetas: titular, moneda, día de cierre y vencimiento.
- Saldos actuales, cuotas pendientes y calendarios de préstamos/tarjetas.
- Convención de fechas: compra realizada exactamente el día de cierre y día de pago en meses cortos.
- Prueba de autenticación con las dos cuentas y modo de despliegue de Apps Script.

## Secuencia recomendada para trabajar con Claude

1. Leer este README y devolver un resumen de alcance, decisiones y supuestos antes de tocar código.
2. Proponer y revisar el esquema exacto de pestañas/columnas y las reglas de cálculo de ciclos de tarjeta.
3. Implementar solo estructura inicial de Sheets, configuración, autorización y una pantalla de movimientos con datos ficticios.
4. Añadir resúmenes y presupuestos; después proyección de tarjetas y deudas.
5. Probar los casos de aceptación con una hoja de prueba, revisar acceso desde ambas cuentas y publicar solo cuando esos casos estén claros.
6. Mantener fuera de producción todo dato financiero de ejemplo; mover los correos autorizados y el ID de hoja a propiedades privadas.

Claude debe trabajar en cambios pequeños, explicar archivos y decisiones antes de modificar el despliegue, y nunca publicar la aplicación ni cargar datos reales sin autorización explícita.

## Base histórica y documentación de arranque

La hoja anterior “Finanzas en Pareja v2” fue revisada como referencia. Su estructura y riesgos de migración están documentados en [docs/REVISION-DATOS-LEGACY.md](docs/REVISION-DATOS-LEGACY.md). No se copiaron montos ni filas personales a este repositorio.

El prompt para que Claude trabaje en esta base está en [docs/PROMPT-CLAUDE-MVP.md](docs/PROMPT-CLAUDE-MVP.md). La migración debe ejecutarse solo en modo de prueba, con la hoja origen privada y de solo lectura, y no debe importar ni publicar datos reales hasta que Alexis revise el mapeo y autorice ese paso.

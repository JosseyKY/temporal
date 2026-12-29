# Documentación de eventos — LUEGO.

## Eventos (edición 2027)
| Evento | ID | Tipo | Fechas |
|---|---|---|---|
| Un nuevo comienzo | `nuevo-comienzo` | consecutivo | 2027-01-01 a 2027-01-07 |
| San Valentín | `san-valentin` | consecutivo | 2027-02-14 a 2027-02-20 |
| Mes de las mujeres | `mes-de-las-mujeres` | mensual | 2027-03-01 a 2027-03-31 |
| Nuestro pequeño planeta | `pequeno-planeta` | mensual | 2027-04-01 a 2027-04-30 |
| Día del libro | `dia-del-libro` | consecutivo | 2027-04-23 a 2027-04-29 |
| Día de las madres | `dia-de-las-madres` | mensual | 2027-05-01 a 2027-05-31 |
| Sal de la rutina | `sal-de-la-rutina` | mensual | 2027-06-01 a 2027-06-30 |
| Mes de las aventuras | `mes-de-las-aventuras` | mensual | 2027-07-01 a 2027-07-31 |
| Mes de la creatividad | `mes-de-la-creatividad` | mensual | 2027-08-01 a 2027-08-31 |
| Amor y Amistad | `amor-y-amistad` | consecutivo | 2027-09-13 a 2027-09-19 |
| Halloween | `halloween` | mensual | 2027-10-01 a 2027-10-31 |
| Antes de cerrar el año | `antes-de-cerrar-el-ano` | mensual | 2027-11-01 a 2027-11-30 |
| Navidad | `navidad` | mensual | 2027-12-01 a 2027-12-31 |

## Identificadores y relaciones
- Misión `[evento]-m01` → sticker `[evento]-s01` → `eventos/[evento]/mision-01.png`.
- Logro `logro-[evento]` → sticker `[evento]-final` (recompensa final). No hay un recurso adicional por logro.
- Portada `[evento]-portada`. Edición anual `[evento]-[año]`.
- Total: 91 + 13 + 13 = 117 recursos, independientes de los 48 actuales.

## Funcionamiento
- Consecutivos: una misión por día. Mensuales: siete fechas fijas y reproducibles; ninguna cae en los últimos tres días del mes.
- Las misiones reveladas quedan pendientes, en cualquier orden, hasta las 23:59:59 (America/Bogota) del último día.
- Completar es una confirmación voluntaria; la app no verifica la acción.
- Cada misión desbloquea su sticker; las siete desbloquean recompensa final y logro. Lo obtenido permanece en el álbum.
- Al terminar, el evento sale de Inicio y pasa al archivo histórico.

## Tarjeta de Inicio
Datos: `titulo_tarjeta`, `nombre`, `descripcion`, completadas (de la edición), `numero_misiones`, progreso = completadas/7, fecha de finalización y acceso por `event_id`. Con dos eventos activos (23 al 29 de abril) se muestran ambos; propuesta: primero el que termina antes. En un mensual puede haber días sin misiones reveladas al inicio (progreso 0/7).

## Decisiones propuestas (confirmar)
1. Amor y Amistad va de lunes a domingo alrededor del tercer sábado.
2. La recompensa final exige las siete misiones en la misma edición; el progreso no se suma entre años.
3. Al repetir un evento, el sticker ya obtenido no se duplica.
4. El texto pide «seis archivos JSON y la documentación», pero la sección 14 lista cinco JSON y dos Markdown. Se siguió la sección 14.
5. `eventos.json` muestra las fechas de 2027; otros años salen de las reglas y `calendario-eventos.json` (incluye 2027 y 2028).

## Distribución de categorías
- `con-el-mundo`: 23
- `con-los-demas`: 23
- `contigo-mismo`: 23
- `creatividad`: 22

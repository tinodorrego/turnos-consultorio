# ADR-002 · Reservas concurrentes (RN-04 y RN-07)

**Estado:** aceptada · **Fecha:** 2026-11-26 · **Actualizada:** 2026-12-07 (RN-07)

## Contexto

Dos pacientes pueden ver el mismo horario libre y confirmarlo casi al mismo tiempo. Además, los servicios tienen duraciones distintas: un control de 30' a las 8:30 choca con una primera consulta de 60' a las 8:00 aunque empiecen a horas distintas, así que una restricción única sobre `(profesional, inicio)` no alcanza.

El máximo de turnos pendientes por paciente (RN-07) tiene el mismo problema por otro lado: dos reservas simultáneas del mismo email con profesionales distintos no comparten el bloqueo del profesional. Si cada una cuenta los turnos antes de que la otra guarde, las dos pasan y se supera el límite.

## Decisión

Dentro de la transacción de reserva:

1. `pg_advisory_xact_lock(hashtextextended(email, 0))`: serializa las reservas de **ese** email (en minúsculas). Se libera solo al terminar la transacción.
2. Se cuentan los turnos pendientes del email; si ya llegó al máximo, se rechaza.
3. `select … from profesionales where id = $1 for update`: serializa las reservas de **ese** profesional (las de otros siguen en paralelo).
4. Se **recalculan los horarios libres** con las mismas reglas que vio el paciente (franjas, anticipación, feriados y turnos tomados).
5. Si el horario pedido ya no está, se rechaza con un mensaje claro; si está, se inserta.

Los dos bloqueos se toman siempre en ese orden (email y después profesional), para que no haya interbloqueos. El conteo ve los turnos confirmados por la transacción que tenía el bloqueo porque se usa el aislamiento por defecto, `READ COMMITTED`; con `REPEATABLE READ` habría que revisarlo.

## Alternativas descartadas

- **Restricción de exclusión con `tstzrange`** (`EXCLUDE USING gist`): es la opción más robusta en PostgreSQL, pero requiere la extensión `btree_gist`, que no está disponible en PGlite. Queda como mejora para producción con PostgreSQL real.
- **`for update` sobre los turnos del email:** no bloquea filas que todavía no existen, así que no impide que dos transacciones inserten a la vez.
- **Tabla de pacientes para bloquear su fila:** funciona, pero agrega una tabla y una migración que hoy ningún otro requisito necesita.
- **Bloqueo optimista con reintentos:** más complejo de explicar al paciente y sin ventaja con este volumen.

## Consecuencias

Cubierto por los tests "si dos personas reservan el mismo horario a la vez, solo una lo consigue" (RN-04) y "RN-07 — el límite se respeta aunque reserve a la vez con profesionales distintos".

**Límite de los tests:** PGlite usa una sola conexión y ejecuta las transacciones de a una. El test de RN-07 comprueba que el conteo está dentro de la transacción, pero no ejercita los bloqueos: seguiría pasando sin el `pg_advisory_xact_lock`. Verificarlo requiere una prueba contra PostgreSQL real con varias conexiones (pendiente).

Dos emails distintos con el mismo hash solo esperarían uno al otro; no cambia el resultado.

# SPEC 01 — Keep-alive del backend en Render (`/health` + cron)

> **Estado:** implemented
> **Depende de:** ninguna
> **Fecha:** 2026-12-15
> **Objetivo:** Evitar que el backend en Render (plan Free) se duerma durante el horario de tienda, mediante un endpoint `GET /health` y un cron de GitHub Actions que lo consulte.

## Por qué existe esta spec

Render Free duerme el servicio tras ~15 min sin tráfico. El primer request posterior tarda ~1 min en despertar. Durante ese minuto el POS no carga productos ni puede registrar ventas, con un cliente esperando cambio o el cobro. La tienda opera de lunes a viernes, 09:30–14:00 (hora de centro de CDMX), y es ahí donde el servicio no debe dormirse.

## Alcance

**Dentro:**

- `GET /health` público (sin `authenticate`) que ejecuta `select 1` con `db` (`src/infrastructure/db/db.ts`).
   - DB responde: `200` con `{ "status": "ok" }`.
   - DB falla: `503` con `{ "status": "error" }`.
- Registrar la ruta en `src/web/routes/app.routes.ts` (único router montado).
- Workflow `.github/workflows/keep-alive.yml` con cron en ventana de tienda y `workflow_dispatch`.
- Secreto de repo `HEALTH_URL` en GitHub con la URL base pública del servicio en Render.
- Documentar `/health` y el workflow en `CLAUDE.md`.
- Nota para el frontend (solo documentada, ver abajo).

**Fuera de alcance (para futuras specs):**

- Cambios en el frontend/POS (otro repo).
- Pasar a un plan de pago de Render o cambiar de hosting.
- Caché de productos en IndexedDB o cola offline de ventas más allá de lo que ya existe.
- Keep-alive fuera del horario de tienda.
- Monitoreo o alertas de caída.

**Nota para el frontend (no se implementa aquí):** al abrir el POS, llamar a `GET /health` y mostrar un estado "conectando" hasta recibir `200`, para que el cajero sepa que el servidor está despertando en vez de ver una lista vacía.

## Modelo de datos

Esta feature no introduce datos nuevos: sin cambios en `src/infrastructure/db/schema.ts` ni migraciones.

Contrato de la respuesta:

```json
{ "status": "ok" }
```

```json
{ "status": "error" }
```

## Plan de implementación

1. Agregar `GET /health` en `src/web/routes/app.routes.ts`, sin `authenticate`, con `select 1` vía `db`. Prueba manual: `pnpm dev` y `curl -i localhost:$PORT/health` devuelve `200`; con `DATABASE_URL` inválida devuelve `503`. Verificar con `pnpm exec tsc --noEmit`.
2. Crear `.github/workflows/keep-alive.yml` con `workflow_dispatch` y `schedule`, que ejecuta `curl -fsS --max-time 90 --retry 3 "$HEALTH_URL/health"`. Ventana: lun–vie 09:15–14:00 CDMX (UTC-6) = 15:15–20:00 UTC, cada 5 min, con tres entradas de cron: `15-55/5 15 * * 1-5`, `*/5 16-19 * * 1-5` y `0 20 * * 1-5`.
3. Crear el secreto `HEALTH_URL` en GitHub (Settings → Secrets and variables → Actions) y lanzar el workflow manualmente.
4. Actualizar `CLAUDE.md`: ruta pública `/health`, existencia del workflow y zona horaria del cron.

## Criterios de aceptación

- [ ] `GET /health` sin token devuelve `200` y `{"status":"ok"}` con la DB disponible.
- [ ] `GET /health` devuelve `503` y `{"status":"error"}` con `DATABASE_URL` inválida.
- [ ] `pnpm exec tsc --noEmit` termina sin errores.
- [ ] El workflow, lanzado con `workflow_dispatch`, termina en verde contra la URL de Render.
- [ ] El `schedule` solo cubre lunes a viernes, 15:15–20:00 UTC (09:15–14:00 CDMX).
- [ ] Tras 20 min sin uso dentro de horario, `GET /api/products` responde en menos de 2 s.
- [ ] `CLAUDE.md` menciona `/health` y `.github/workflows/keep-alive.yml`.

## Decisiones

- **Sí:** keep-alive externo + `/health`. Costo cero y cambio mínimo en el repo.
- **No:** plan Starter de Render. Resolvería la raíz, pero tiene costo mensual; queda como salida si esto no basta.
- **No:** solo mitigación en frontend. Está en otro repo y no evita el cold start.
- **Sí:** `/health` con `select 1`. Calienta la conexión a Postgres y detecta caídas reales.
- **No:** `/health` que solo responde 200. No detecta fallos de DB.
- **Sí:** GitHub Actions cron como pinger, elegido por el usuario. Sin cuenta extra.
- **No:** cron-job.org ni UptimeRobot. Más fiables en horario, descartados por el usuario.
- **Sí:** pinger solo en horario de tienda, con 15 min de margen antes de abrir. Ahorra horas del plan Free.
- **Sí:** `/health` público. El pinger no tiene token y la respuesta no expone datos.
- **Sí:** cron en UTC fijo (CDMX es UTC-6 sin horario de verano desde 2022).

## Riesgos

| Riesgo                                                                               | Mitigación                                                                                             |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| El cron de GitHub Actions se retrasa o se salta ejecuciones bajo carga.              | Intervalo de 5 min frente a 15 min de sleep da margen. Si falla en la práctica, migrar a cron-job.org. |
| GitHub desactiva workflows programados tras 60 días sin actividad en el repo.        | Revisar periódicamente la pestaña Actions; reactivar manualmente.                                      |
| México reintroduce horario de verano y el cron queda desfasado.                      | Ajustar las horas UTC del cron.                                                                        |
| El primer request antes de las 09:15 puede ser lento si el servicio durmió de noche. | El cron arranca 15 min antes de abrir la tienda.                                                       |
| La DB también se pausa por inactividad.                                              | `select 1` la despierta; el primer `/health` puede devolver `503` una vez.                             |

## Lo que **no** entra en esta spec

- Cambios en el frontend/POS (solo la nota documentada).
- Upgrade de plan o migración de hosting.
- Caché de productos o cola offline nueva.
- Keep-alive fuera de lunes a viernes 09:15–14:00 CDMX.
- Monitoreo y alertas.

# SPEC 01 — Keep-alive del backend en Render (`/health` + pinger externo)

> **Estado:** implemented
> **Depende de:** ninguna
> **Fecha:** 2026-12-15
> **Objetivo:** Evitar que el backend en Render (plan Free) se duerma durante el horario de tienda, mediante un endpoint `GET /health` y un pinger externo (cron-job.org) que lo consulte.
> **Revisión 2026-12-17:** el cron de GitHub Actions se descartó: GitHub retrasa o descarta ejecuciones programadas (el 16-dic no corrió nada en horario de tienda). Se eliminó `.github/workflows/keep-alive.yml` y se usa cron-job.org.

## Por qué existe esta spec

Render Free duerme el servicio tras ~15 min sin tráfico. El primer request posterior tarda ~1 min en despertar. Durante ese minuto el POS no carga productos ni puede registrar ventas, con un cliente esperando cambio o el cobro. La tienda opera de lunes a viernes, 09:30–14:00 (hora de centro de CDMX), y es ahí donde el servicio no debe dormirse.

## Alcance

**Dentro:**

- `GET /health` público (sin `authenticate`) que ejecuta `select 1` con `db` (`src/infrastructure/db/db.ts`).
   - DB responde: `200` con `{ "status": "ok" }`.
   - DB falla: `503` con `{ "status": "error" }`.
- Registrar la ruta en `src/web/routes/app.routes.ts` (único router montado).
- Job en cron-job.org (configuración externa, no vive en el repo) que consulta `GET <URL de Render>/health` cada 5 min, lun–vie 09:15–14:00 CDMX.
- Documentar `/health` y el pinger en `CLAUDE.md`.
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
2. Crear un job en cron-job.org: URL `<URL de Render>/health`, cada 5 min, lun–vie, 09:15–14:00, zona horaria `America/Mexico_City`, y marcar fallo si no responde `200`.
3. Verificar con "Test run" del job que devuelve `200`.
4. Actualizar `CLAUDE.md`: ruta pública `/health` y el pinger externo.

## Criterios de aceptación

- [ ] `GET /health` sin token devuelve `200` y `{"status":"ok"}` con la DB disponible.
- [ ] `GET /health` devuelve `503` y `{"status":"error"}` con `DATABASE_URL` inválida.
- [ ] `pnpm exec tsc --noEmit` termina sin errores.
- [ ] El "Test run" del job en cron-job.org recibe `200` desde la URL de Render.
- [ ] El job solo corre lunes a viernes, 09:15–14:00 CDMX.
- [ ] Tras 20 min sin uso dentro de horario, `GET /api/products` responde en menos de 2 s.
- [ ] `CLAUDE.md` menciona `/health` y el pinger en cron-job.org.

## Decisiones

- **Sí:** keep-alive externo + `/health`. Costo cero y cambio mínimo en el repo.
- **No:** plan Starter de Render. Resolvería la raíz, pero tiene costo mensual; queda como salida si esto no basta.
- **No:** solo mitigación en frontend. Está en otro repo y no evita el cold start.
- **Sí:** `/health` con `select 1`. Calienta la conexión a Postgres y detecta caídas reales.
- **No:** `/health` que solo responde 200. No detecta fallos de DB.
- **Sí:** cron-job.org como pinger (revisión 2026-12-17). Puntual y permite limitar días y horario.
- **No:** GitHub Actions cron. Descartó ejecuciones en la práctica.
- **No:** UptimeRobot. No permite limitar horario.
- **Sí:** pinger solo en horario de tienda, con 15 min de margen antes de abrir. Ahorra horas del plan Free.
- **Sí:** `/health` público. El pinger no tiene token y la respuesta no expone datos.
- **Sí:** el job usa zona `America/Mexico_City`, sin ajustes por horario de verano.

## Riesgos

| Riesgo                                                                               | Mitigación                                                                                             |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| cron-job.org cambia su plan gratuito o deshabilita el job por fallos repetidos.        | Revisar el job periódicamente; alternativa: UptimeRobot (24 h).                                        |
| El primer request antes de las 09:15 puede ser lento si el servicio durmió de noche. | El cron arranca 15 min antes de abrir la tienda.                                                       |
| La DB también se pausa por inactividad.                                              | `select 1` la despierta; el primer `/health` puede devolver `503` una vez.                             |

## Lo que **no** entra en esta spec

- Cambios en el frontend/POS (solo la nota documentada).
- Upgrade de plan o migración de hosting.
- Caché de productos o cola offline nueva.
- Keep-alive fuera de lunes a viernes 09:15–14:00 CDMX.
- Monitoreo y alertas.

# ticketpro-uptime

Monitor de disponibilidad de la API pública de TicketPro, hecho con GitHub Actions.

## Qué hace
- Cada 5 minutos pide `GET https://api.e-ticketpro.com/health/ready`.
- Cada chequeo hace hasta 3 intentos, con 30 s entre uno y otro.
- Si los 3 intentos fallan (no hay HTTP 200), abre el issue **"API: /health/ready sin respuesta"**. Si ya hay uno abierto, no abre otro.
- Cuando vuelve a responder 200, comenta en el issue y lo cierra.
- Los avisos llegan por las notificaciones de GitHub de quienes siguen el repo (Watch).

No usa secretos. Solo usa la URL pública y el token automático del workflow, con permiso de issues.

## Probar
- **Chequeo manual:** Actions → "Uptime API" → "Run workflow", con la URL vacía.
- **Simular una caída:** "Run workflow" con una URL que no exista (por ejemplo `https://e-ticketpro.com/no-existe-uptime`). Abre el issue marcado como prueba manual. La próxima corrida normal, que puede ser manual o la programada, lo cierra.

## Ver el historial
Actions → "Uptime API": cada corrida dice "OK: HTTP 200" o el código que dio cada intento.

## Apagar
Actions → "Uptime API" → "..." → **Disable workflow**. Para volver a prenderlo: "Enable workflow".

## Límites
- GitHub puede atrasar o saltear corridas programadas cuando hay mucha carga. El intervalo real puede ser mayor a 5 minutos.
- GitHub apaga los workflows programados de un repo público después de 60 días sin actividad. Para evitarlo, un job semanal vuelve a habilitar el workflow. Si aun así se apaga, GitHub avisa por mail y se prende con "Enable workflow".
- Solo mira si la API responde y está sana: `/health/ready` da 503 si falla la base o la caché. No prueba compras ni el sitio web.

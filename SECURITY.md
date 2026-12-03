# Seguridad — libro-apuestas

Estado revisado por KAL SECURITY PRO (auditoría 2026-12-03).

## Hallazgos y cambios

- 🚨 `/api/analizar` no pedía autenticación: cualquiera podía gastar tu clave de Anthropic. Ahora exige una sesión válida de Supabase (verificada en el servidor).
- Opcional: `ALLOWED_EMAILS` en Vercel para limitarlo a tus correos.
- Cabeceras de seguridad en `vercel.json`.
- ⚠️ Repo **público**: cámbialo a privado.

## Reglas KAL SECURITY (todas las apps)

- Ningún secreto (API keys, `service_role`, tokens) se sube a Git. Solo `.env.example` sin valores.
- Las claves de pago (Anthropic, API-Football, OpenAI…) solo se usan en el servidor, nunca con prefijo `NEXT_PUBLIC_` / `VITE_`.
- Toda ruta de servidor que gaste dinero o datos exige autenticación verificada en el servidor.
- Supabase: RLS activo en todas las tablas; la `anon key` es pública por diseño.
- Cabeceras HTTP de seguridad activas (HSTS, nosniff, frame-ancestors, Referrer-Policy).
- Si una clave se filtra: **rotarla primero** (borrarla del historial no basta).
- Integración futura: SDK de **KAL SECURITY PRO** (licencias firmadas Ed25519 validadas en servidor).

## Reportar una vulnerabilidad

Avisar en privado al propietario (KAL). No abrir issues públicos con detalles.

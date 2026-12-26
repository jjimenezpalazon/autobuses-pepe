# Arquitectura

```mermaid
flowchart LR
  C["Cliente"] --> W["Web"]
  E["Equipo"] --> A["Panel"]
  W --> R["Reglas:<br/>precio, zona<br/>y aprobación"]
  A --> R
  R --> B[("Base de datos")]
  R --> M["Mapas y rutas"]
  R --> P["Pagos"]
  R -.-> I["IA: avisos<br/>para el equipo"]
  R -.-> N["Emails y avisos"]
  W -.-> X["Analítica,<br/>con permiso"]
```

Las líneas discontinuas son tareas que el cliente no espera.

## Ideas principales

- **El servidor manda.** Vuelve a calcular la ruta y el precio antes de cobrar. Si el precio ha cambiado, se avisa al cliente y no se cobra.
- **Cada función, en su sitio.** Las solicitudes, el pago o el asistente están separados, para cambiar uno sin romper los demás.
- **Las reglas no dependen de la web.** El precio y la aprobación se prueban sin abrir una pantalla.
- **Si algo externo falla, la solicitud no se pierde.** Pasa a revisión.
- **Pruebas y producción, separadas.** Cada entorno tiene su base de datos.

## Tecnologías

| Para qué | Con qué |
|---|---|
| Web | Next.js, React, TypeScript, Tailwind CSS |
| Base de datos y cuentas | Supabase (PostgreSQL) |
| Pagos | Stripe |
| Mapas, direcciones y rutas | Leaflet, Instituto Geográfico Nacional (CartoCiudad), openrouteservice |
| Inteligencia artificial | Claude, de Anthropic; Langfuse para revisar su calidad |
| Emails y avisos internos | Resend y Telegram |
| Analítica de uso | Amplitude, solo con permiso |
| Pruebas | Vitest y Playwright |
| Publicación | Vercel y GitHub |
| Desarrollo | Claude Code |

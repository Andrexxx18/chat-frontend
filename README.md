# Chat en tiempo real — Frontend (React + Vite + Tailwind CSS 4)

Cliente web del chat MVC (`../backend`). Registro e inicio de sesión por REST, historial desde PostgreSQL y mensajes en tiempo real con Socket.IO.

## Requisitos

- Bun
- Backend en marcha en `http://localhost:3000` con `CLIENT_ORIGIN=http://localhost:5173` en su `.env`

## Puesta en marcha

1. Iniciar el backend (en `../backend`):

   ```bash
   docker compose up -d
   bun install
   bun run db:generate
   bun run dev
   curl http://localhost:3000/api/health   # debe responder {"status":"ok"}
   ```

2. Iniciar el frontend (en esta carpeta):

   ```bash
   bun install
   cp .env.example .env.local      # en Windows: copy .env.example .env.local
   bun --bun run dev --host localhost --port 5173 --strictPort
   ```

3. Abrir <http://localhost:5173> en una ventana normal y en otra privada, registrar dos cuentas y crear la conversación.

## Compilar

```bash
bun --bun run build
```

## Variables de entorno

| Variable | Ejemplo | Uso |
| --- | --- | --- |
| `VITE_BACKEND_URL` | `http://localhost:3000` | URL del backend (REST en `/api`, Socket.IO en la raíz). |

`.env.local` no se sube a Git. `JWT_SECRET` y `DATABASE_URL` solo existen en el backend.

## Estructura

```text
src/
├── components/
│   ├── AuthForm.jsx             # Registro e inicio de sesión
│   ├── Chat.jsx                 # Estado y coordinación del chat
│   ├── ConversationSidebar.jsx  # Usuarios, crear chat y lista de conversaciones
│   ├── MessageList.jsx          # Historial, distingue mensajes propios
│   ├── MessageComposer.jsx      # Campo de texto y botón de envío
│   └── ConnectionBadge.jsx      # Estado del socket
├── hooks/useChatSocket.js       # Ciclo de vida de la conexión Socket.IO
├── services/api.js              # Solicitudes REST con encabezado Bearer
├── App.jsx                      # Alterna entre acceso y chat
├── main.jsx
└── index.css                    # @import "tailwindcss";
```

## Qué viaja por cada canal

- **REST:** registro, login, lista de usuarios, conversaciones, creación de chats e historial (`GET /api/conversations/:id/messages?limit=30`).
- **Socket.IO:** envío con `message:send` (con confirmación) y recepción con `message:new`. El JWT va en `auth.token`.
- **Sin duplicados:** tanto el evento como la confirmación pasan por `addMessages`, que combina los mensajes por `id`.
- **Reconexión:** al reconectar, `connectionCount` cambia y el chat abierto vuelve a pedir el historial por REST.

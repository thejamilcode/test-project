# Cursor

Project notes for this workspace: a Node.js, Express, and React app.

## Tech stack

| Layer | Technology | Role |
| --- | --- | --- |
| Runtime | Node.js | JavaScript runtime for the API and tooling |
| Backend | Express.js | REST API, middleware, routing |
| Frontend | React.js | UI and client-side state |
| Language | JavaScript | App code (frontend and backend) |

## Layout

Keep the API and UI in separate folders:

```
/
  server/     Express API (routes, middleware, controllers)
  client/     React app (components, pages, hooks)
  cursor.md   Project guidance for Cursor
```

- **server**: Express only. No React components here.
- **client**: React only. Call the API over HTTP; do not import server modules.

## Conventions

- Prefer small, focused changes.
- Match existing style once code exists.
- Do not commit unless asked.
- Backend: Express routers + middleware; keep route handlers thin.
- Frontend: functional React components; colocate component-specific styles.
- Share types or constants via a small shared module if both sides need them; otherwise keep contracts in API JSON.

## Commands (add as the project is scaffolded)

- `client`: install, start, and build from `client/`
- `server`: install and start from `server/`

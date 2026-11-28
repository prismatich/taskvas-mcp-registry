# Taskvas MCP server

[Taskvas](https://taskvas.com) organizes your projects and teams in one place and connects them to your AI assistant: what the assistant does shows up in Taskvas, and what you do in Taskvas is visible to the assistant.

This repository only holds the listing of the **remote Taskvas MCP server** for the [official MCP Registry](https://registry.modelcontextprotocol.io) (`server.json`). It contains no Taskvas source code.

## Server

| | |
| --- | --- |
| Registry name | `io.github.prismatich/taskvas` |
| URL | `https://taskvas.prismatich.com/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth (authorization code + PKCE, dynamic client registration) |

The assistant can work with tasks, task groups, sprints, documents, roadmaps, client portals, notes, tags and personal memory. Each connection only gets the permissions you approve, and you can revoke it at any time.

You need a Taskvas account: [create one at taskvas.com](https://taskvas.com).

## Connect

**Claude** (Settings → Connectors → Add custom connector)

1. URL: `https://taskvas.prismatich.com/api/mcp`.
2. Leave Client ID and Client Secret empty: the client registers itself automatically.
3. Sign in to Taskvas if asked, check the account, choose the permissions and authorize.

**Cursor and other MCP clients**

Add a remote MCP server with the same URL and start the OAuth sign-in. For clients configured with JSON:

```json
{
  "mcpServers": {
    "taskvas": {
      "url": "https://taskvas.prismatich.com/api/mcp"
    }
  }
}
```

**Revoke access:** Taskvas → Settings → MCP. OAuth connections appear as `OAuth · <client name>`.

## Links

- Website: https://taskvas.com
- Download the apps: https://taskvas.com/descargar
- Support: https://taskvas.com/soporte
- Privacy: https://taskvas.com/privacy
- Terms: https://taskvas.com/terms

---

## En español

Taskvas organiza tus proyectos y tu equipo en un solo espacio y los conecta con tu asistente de IA. Este repositorio solo contiene la ficha (`server.json`) del servidor MCP remoto de Taskvas para el registro oficial de MCP; no contiene código de Taskvas.

- URL del servidor: `https://taskvas.prismatich.com/api/mcp` (Streamable HTTP, OAuth).
- En Claude: Configuración → Conectores → Agregar conector personalizado, pega la URL, deja Client ID y Client Secret vacíos, inicia sesión en Taskvas y autoriza los permisos.
- En Cursor u otro cliente: agrega un servidor MCP remoto con la misma URL e inicia OAuth.
- Revocar: Taskvas → Configuración → MCP.
- Necesitas una cuenta de Taskvas: https://taskvas.com

## License

The files in this repository are under the [MIT License](LICENSE). The Taskvas service is governed by its [terms](https://taskvas.com/terms).

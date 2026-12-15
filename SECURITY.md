# Security

Seametric is a hosted, read-only MCP server at `https://seametric.io/mcp`. This repository holds the plugin
manifest, the connection file and the skill; the server's source code is not published here.

## How access works

- You sign in to Seametric and connect each platform with that platform's own OAuth consent. Seametric stores
  the grant encrypted and uses it only to read reports.
- Your AI app gets its own OAuth token from Seametric. It never sees a platform token, a password or an API key.
- You choose which apps, properties and ad accounts are connected. The AI app can read only those.
- No tool writes to a connected account. Seametric never changes campaigns, budgets, apps or store listings.
- You can remove an AI app's access, or disconnect any source, from the Seametric dashboard at any time.

## Reporting a vulnerability

Email **support@seametric.io** with the details and steps to reproduce. Please do not open a public issue for
security reports. We reply within two working days.

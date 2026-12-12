---
description: "Using Vysor's MCP server to let AI and automation clients screenshot, tap, swipe, type, and navigate Android and iOS devices."
---

# AI Automation (MCP)

Vysor exposes a [Model Context Protocol](https://modelcontextprotocol.io/) server that can list, open, and control the devices connected to the desktop app. Point an MCP client at it and an AI agent can inspect a device, take screenshots, and send taps, swipes, keystrokes, and text without an emulator.

MCP automation is included with [Vysor Pro](/pro) and is available in the native Vysor desktop app on Windows, macOS, and Linux. The web app does not expose an MCP server.

## Start the Server

Vysor runs one MCP server for all of your devices:

1. Open the Vysor desktop app.
2. Open **Preferences** and find the **MCP Server** row.
3. Choose **Copy Url**.

The URL looks like:

```text
http://127.0.0.1:PORT/RANDOM-PATH/mcp
```

The random path is the endpoint's secret. The same URL works for every device: the agent lists the connected devices and opens a viewer before sending input. The server listens while the Vysor desktop app is running. Use the regenerate button in Preferences to replace the URL and invalidate the old one.

## Connect an MCP Client

Add the URL to your MCP client as a Streamable HTTP server. Configuration varies by client; a typical entry looks like:

```json
{
  "mcpServers": {
    "vysor": {
      "type": "http",
      "url": "http://127.0.0.1:PORT/RANDOM-PATH/mcp"
    }
  }
}
```

Use the `127.0.0.1` URL when the MCP client runs on the same computer as Vysor. For a client on another machine, replace `127.0.0.1` with the Vysor computer's LAN address.

## Integrated Development Environments

Vysor integrates into IDEs with the [embedded viewer](/embedded-viewer): open the app with `?viewer` inside the IDE and it shows the devices shared by the Vysor Desktop app. Add the desktop app's MCP URL to the IDE's coding agent so it can screenshot and control the device while it works.

## Security

Treat the full MCP URL as a password. Anyone who can reach the endpoint and knows the random path can control your devices.

- Vysor rejects requests that include an `Origin` header, which blocks normal browser pages from calling the server.
- The server uses plain HTTP. Do not expose its port to the public internet; use a trusted local network, VPN, or SSH tunnel instead.
- The server listens only while the Vysor desktop app is running. Regenerate the URL in Preferences if it leaks.

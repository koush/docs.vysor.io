---
description: "Run Vysor as an embedded viewer inside another app: it connects to your Vysor Share server and shows the devices your desktop publishes."
---

# Embedded Viewer

Vysor can run as an embedded viewer inside another app, an IDE in-app browser, or an iframe. In viewer mode the page shows only the devices published by your own Vysor Share server, so the host app can present your desktop's devices without giving the browser direct USB access.

## Enabling Viewer Mode

Add `?viewer` to the app URL:

```
https://app.vysor.io/?viewer
```

Viewer mode needs the **Vysor Desktop app** signed in to the same account with **Share All Devices** enabled. The device list connects to that server automatically after you sign in. The device list labels this **Viewer Mode**.

## Integrated Development Environments

When you embed the viewer in an IDE, also connect the IDE's coding agent to Vysor's [MCP server](/manual/mcp). The agent can screenshot the mirrored device and send taps, swipes, keys, and text, so it can verify UI changes and operate the app it is working on.

Copy the MCP URL from the **MCP Server** section in the Vysor Desktop app and add it to the agent's MCP configuration. The endpoint runs on the desktop that shares the devices, so the agent must be able to reach that machine; use the `127.0.0.1` URL when the agent runs on the same computer as Vysor.

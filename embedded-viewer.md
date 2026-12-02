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

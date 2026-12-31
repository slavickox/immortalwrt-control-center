# ImmortalWrt Control Center

A lightweight, modern web administration UI concept for OpenWrt / ImmortalWrt routers.

## Stack

- Svelte 5 + TypeScript
- Vite
- Tailwind CSS 4
- Lucide icons
- uPlot and Zod planned for telemetry and validated settings

## Hardware target

Initial target: TP-Link Archer C2 v3 (QCA9563, 64 MB RAM, 8 MB flash).

The frontend is built on a development workstation and deployed as static assets. Node.js is not required on the router.

## Development

```bash
export PATH="$HOME/.local/bin:$PATH"
npm install
npm run dev -- --host 0.0.0.0
```

## Production build

```bash
npm run check
npm run build
```

## Status

Early UI prototype. Dashboard data is currently illustrative; Wi-Fi forms are not connected to router APIs yet. Backend integration must use authenticated ubus/rpcd or a restricted ucode API, with server-side validation and CSRF protection.

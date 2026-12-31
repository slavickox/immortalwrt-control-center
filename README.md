# ImmortalWrt Control Center

A lightweight, modern web administration UI for OpenWrt / ImmortalWrt routers.

## Stack

- Svelte 5 + TypeScript
- Vite 8
- Tailwind CSS 4
- Lucide icons
- uPlot and Zod reserved for telemetry and validated settings

## Hardware target

Initial target: TP-Link Archer C2 v3 (QCA9563, 64 MB RAM, 8 MB flash).

The frontend is built on a development workstation and deployed as static assets. Node.js is not required on the router.

## Development

```bash
export PATH="$HOME/.local/bin:$PATH"
npm install
npm run dev -- --host 0.0.0.0
```

## Validation and production build

```bash
npm run check
npm run build
```

## Current status

Version 0.1.0 is a UI prototype.

- Dashboard and Wi-Fi settings screens are visual prototypes.
- Displayed dashboard telemetry is illustrative, not live router data.
- Wi-Fi form changes are local-only and do not write to the router.
- Backend integration is not implemented yet.

Planned backend: a restricted ucode API backed by ubus and UCI. Mutating actions must validate input server-side, enforce authenticated access, use CSRF protection, and preserve a safe rollback path.

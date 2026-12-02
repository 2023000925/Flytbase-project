# FlytBase Live Incident Response Platform

A complete full-stack real-time multi-organization emergency coordination platform built for the FlytBase Hiring Assignment.

## Problem Solved

During live emergencies (such as an industrial chemical warehouse fire), drone operators, incident commanders, firefighters, police, paramedics, site security, and hazmat/utility teams must act on a **single shared live picture** without permanent account onboarding delays, stale/frozen data ambiguity, or lost post-incident history.

## Key Features

- **Zero-Account Incident Access**: Incident owners generate cryptographically random, incident-scoped invitation links. External responders join in seconds with Name, Organization, Designation, and Team—no account or installation required.
- **Interactive Shared GIS Map (Leaflet + OpenStreetMap)**: Live participant pins (browser GPS with automatic fallback to manual map pin), simulated drone markers, Danger Zones, Safe Zones, Restricted Areas, Hazards, Staging Points, and "Ask Drone to Look Here" requests synced in real time via Socket.IO.
- **Schema-Agnostic Drone Simulator Integration**: Decoupled `DroneAdapter` interface + `MockDroneSimulator` supporting multiple drones, Start/Pause/Resume/Stop, Add/Remove drones, Reposition, Battery & Low-Battery warnings, Disconnect/Restore simulation, and arbitrary dynamic telemetry fields.
- **Simulated Drone Live View**: HTML5 `<canvas>` simulated optical/thermal feed clearly watermarked as simulated, with automatic **FROZEN / STALE / DISCONNECTED** protection overlays.
- **Honest Freshness Engine**: Consistent thresholds across backend and frontend (`LIVE` ≤15s, `DELAYED` 15–45s, `STALE` >45s, `DISCONNECTED`, `UNAVAILABLE`). Old or disconnected data never looks live.
- **Weak/Unstable Network Resilience**: Socket.IO automatic reconnection, cached offline snapshot fallback, Low-Bandwidth Field Mode, and persistent `localStorage` outbound message queue that auto-flushes on reconnect.
- **Multi-Scope Real-Time Communications**: Public incident chat, Private 1:1 messages, Team Group messages, Commander Emergency Announcements with receipt confirmation, context-linked map references, and quick hands-full responder buttons.
- **2-Minute Catch-Up Brief & Read-Only Incident History**: Late joiners receive an instant situation brief; once closed by the owner, live access stops immediately and the immutable record can be filtered and exported as CSV or Printable PDF.

## Quick Start (Localhost)

### 1. Install All Dependencies
```bash
npm run install:all
```

### 2. Run Database Migrations & Seed Demo Data
```bash
npm run migrate
npm run seed
```

### 3. Start Backend & Frontend Together
```bash
npm run dev
```

- **Frontend URL**: http://localhost:5173
- **Backend API**: http://localhost:4000
- **Health Check**: http://localhost:4000/api/health

## Useful Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Starts Express/Socket.IO backend (:4000) and Vite frontend (:5173) |
| `npm run build` | Builds the production frontend bundle |
| `npm run seed` | Seeds the "Industrial Warehouse Fire" demo incident + closed history drill |
| `npm run test` | Runs backend Vitest/Supertest suite and frontend Vitest/RTL suite |
| `npm run test:e2e` | Runs Playwright end-to-end browser verification |

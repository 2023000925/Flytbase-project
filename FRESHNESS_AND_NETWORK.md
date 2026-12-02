# Freshness & Weak-Network Resilience Specification

## Freshness States & Consistent Thresholds

Defined identically in `backend/src/config/freshness.js` and `frontend/src/utils/freshness.js`:

| State | Condition | Visual Treatment |
| --- | --- | --- |
| `LIVE` | Source connected AND updated within `<= 15 seconds` | Emerald pulsing indicator + exact age (`3s ago`) |
| `DELAYED` | Source connected AND updated `> 15s` and `<= 45s` ago | Amber indicator + exact age |
| `STALE` | Updated `> 45 seconds` ago | Orange `STALE (OLD)` badge; simulated video overlays freeze warning |
| `DISCONNECTED` | Source or viewer connection lost | Rose `DISCONNECTED` badge; map marker dimmed; video blocked with offline notice |
| `UNAVAILABLE` | No GPS permission / no manual pin / sensor absent | Slate `UNAVAILABLE` badge |

## Weak / Unstable Network Handling

1. **Socket.IO Auto-Reconnect**: Configured with exponential backoff (`1s` to `8s`) and infinite retry attempts while incident is active.
2. **Offline Message Queue (`frontend/src/utils/offlineQueue.js`)**: Messages composed while offline or disconnected are saved in `localStorage` with status `QUEUED (Offline)` and automatically submitted when connectivity returns.
3. **Cached Snapshot Fallback**: Last fetched live snapshot is cached per incident so reloading in a dead spot preserves situational awareness with an explicit stale/disconnected banner.
4. **Low-Bandwidth Field Mode**: Throttles simulated canvas animation and keeps telemetry, alerts, and short responder actions responsive.

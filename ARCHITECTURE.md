# System Architecture

- **Frontend**: React 18, Vite, Tailwind CSS, React Router v6, Leaflet + OpenStreetMap, Socket.IO Client, Lucide Icons.
- **Backend**: Node.js, Express, Socket.IO, Helmet, CORS, Express Rate Limit.
- **Database**: SQLite via Prisma ORM (`Incident`, `Invitation`, `Participant`, `ParticipantLocation`, `Drone`, `DroneTelemetry`, `Message`, `Alert`, `MapAnnotation`, `IncidentEvent`, `SimulatorSession`).
- **Drone Simulator**: `DroneAdapter` interface implemented by `MockDroneSimulator` and orchestrated by `SimulatorService` with schema-free `extraTelemetry` JSON storage.
- **Security**: 256-bit random `ownerToken`, `inviteToken`, and `sessionToken`; cross-incident access isolation in `auth.js` and `incidentSocket.js`; automatic live access revocation on incident closure.

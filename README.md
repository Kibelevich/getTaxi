# GetTaxi

GetTaxi is a ride-request management application connecting passengers with available taxi drivers. It supports ride requests, driver availability, location handling, and real-time communication during request and acceptance flows.

## Key capabilities
- Passenger and driver registration and sign-in flows.
- Ride requests with pickup and destination locations.
- Retrieval of available drivers and selection of nearby candidates.
- Driver availability updates and location reporting.
- Real-time notifications for incoming requests, acceptance, rejection, and cancellation.
- Company-related API endpoints.

## Technology stack

**Client:** React 18, Vite, React Router, React Hook Form, PrimeReact, PrimeFlex, React Toastify, Google Maps integration, Socket.IO Client.

**Server:** Node.js, Express, MySQL (mysql2), Socket.IO, Joi, JSON Web Tokens, Cookie Parser, dotenv.

## Architecture
The repository contains separate client and server applications. The React client provides the user interface and communicates with the Express API over HTTP. The backend is organized into routers, controllers, and service classes, with MySQL access handled through a shared database helper. A separate Socket.IO server supports real-time events.

See [Architecture Overview](docs/ARCHITECTURE.md) for the main components and request flow.

## Running locally

### Prerequisites
- Node.js and npm
- MySQL server

### Server
1. Configure a local .env file with the database name and credentials, server ports, client origin, and required third-party settings.
2. From the server directory, run npm install.
3. Start the API with npm run server.
4. Start the real-time server in a separate terminal with npm run socket.

### Client
1. From the client directory, run npm install.
2. Start the Vite development server with npm run dev.

Keep credentials and API keys in local environment configuration; do not commit secrets.

## Repository layout
- client/ — React application
- server/ — Express API, services, database access, and Socket.IO server
- docs/ — architecture and technical documentation

# GetTaxi – Architecture Overview

## 1. System context
GetTaxi is composed of a React client and a Node.js backend. The client communicates with the backend through HTTP requests for application data and operations. A separate Socket.IO server provides real-time communication for ride-request events.

    React Client -- HTTP/REST --> Express API
                                      |
                                  Controllers
                                      |
                                   Services
                                      |
                                    MySQL

    React Client <---- Socket.IO events ----> Socket.IO Server

## 2. Client
The client is implemented with React 18 and Vite.

Main areas visible in the source:
- Main.jsx: application composition, routing, and shared user context.
- SignIn.jsx and SignUp.jsx: user access flows.
- GetTaxi.jsx: passenger ride-request experience.
- Drivers.jsx: driver availability and incoming request handling.
- ProfileMenu.jsx: profile-related UI.
- fetchFunctions.js: shared HTTP request helpers.
- functions.js: shared client utilities, including map-related helpers.

The UI uses React Hook Form, PrimeReact components and messages, React Toastify notifications, and Google Maps-related packages.

## 3. REST API backend
The Express application registers routers for orders, drivers, users, and companies. Routers delegate requests to controllers. Controllers call service classes and forward errors to middleware.

The service layer includes operations for orders, drivers, users, locations, and companies. MySQL access is centralized in a helper that uses mysql2/promise. SQL query helpers are grouped in queries.js.

## 4. Real-time communication
The Socket.IO server uses rooms and event-based communication. The source defines events for joining and leaving rooms, sending incoming ride requests, accepting and rejecting requests, and cancelling a request.

The passenger client joins the relevant order room and listens for acceptance. Driver clients join their user room to receive incoming requests and can respond through real-time events.

## 5. Main ride-request flow
1. A passenger submits pickup and destination details from the React client.
2. The client sends an HTTP request to the orders endpoint.
3. The order service stores location data, retrieves drivers, and selects candidate drivers.
4. The client receives the created order and candidate driver list.
5. The client emits a real-time request event to the candidate drivers.
6. A driver can accept or reject the request.
7. The passenger receives the acceptance event; cancellation-related events can also be propagated.

## 6. Data and external integrations
- MySQL stores application data accessed through the server-side database helper.
- Google Maps services support address/location lookup and map-related client functionality.
- Socket.IO supports real-time communication between the two application roles.

## 7. Configuration
The server reads configuration from environment variables using dotenv. Local configuration includes database settings, server ports, client origin, and required third-party keys. Keep local secrets in an untracked .env file.

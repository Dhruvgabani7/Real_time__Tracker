# Real-Time Device Tracker

A real-time location tracking application built with Node.js, Express, Socket.io, and Leaflet.js. This project demonstrates how to track and visualize user locations on a map in real-time.

## 📚 Core Concepts

### 1. Backend (Server-Side)
- **Node.js & Express**: Serves the application and static files.
- **Socket.io (Server)**: Handles real-time, bi-directional communication between the server and connected clients.
  - **Events**:
    - `connection`: Triggered when a new user visits the page.
    - `send-location`: Listens for location updates from a specific client.
    - `receive-location`: Broadcasts the received location data to *all* connected clients (including the sender).

### 2. Frontend (Client-Side)
- **Leaflet.js**: An open-source JavaScript library for interactive maps.
  - Renders the map using OpenStreetMap tiles.
  - Manages markers for each connected user.
- **Geolocation API**: Uses the browser's built-in `navigator.geolocation.watchPosition` to track the device's physical location changes.
- **Socket.io (Client)**:
  - Emits `send-location` with coordinates (latitude, longitude) whenever the device moves.
  - Listens for `receive-location` to update the map markers for all users.

## 🔄 How It Works (Data Flow)

1.  **Initialization**:
    - User opens the app.
    - Browser asks for location permissions.
    - Map loads centered on `(0, 0)` initially.

2.  **Tracking**:
    - The browser's `watchPosition` detects a location change.
    - Client emits `send-location` event to the server with `{ latitude, longitude }`.

3.  **Broadcasting**:
    - Server receives the data and adds the `socket.id` (unique user ID).
    - Server emits `receive-location` to all connected clients.

4.  **Updating UI**:
    - All clients receive the data.
    - **If a marker exists** for that `id`: Update its position.
    - **If no marker exists**: Create a new marker and add it to the map.
    - The map view centers on the latest location update.

## 🛠️ Tech Stack

-   **Backend**: Node.js, Express.js, Socket.io
-   **Frontend**: HTML5, CSS3, JavaScript (ES6+), Leaflet.js, EJS (Template Engine)

## 🚀 How to Run

1.  **Install Dependencies**:
    ```bash
    npm install
    ```

2.  **Start the Server**:
    ```bash
    node app.js
    ```

3.  **Access the App**:
    - Open your browser and go to `http://localhost:3000`.
    - Open the same URL in a different tab or device to see multiple markers.
    - Allow location access when prompted.

## 📂 Project Structure

-   `app.js`: Main server file configuring Express and Socket.io.
-   `views/index.ejs`: Main HTML template.
-   `public/js/script.js`: Client-side logic for map and socket events.
-   `public/css/style.css`: Styling for the map container.

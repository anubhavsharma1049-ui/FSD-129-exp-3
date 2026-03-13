# Progressive Web React App (PWA)

A React application converted into a fully functional Progressive Web App (PWA) with offline capabilities, built using Vite and `vite-plugin-pwa`.

## Features

- **Installable:** Includes a configured `manifest.json` with app name, standard icons (192x192, 512x512), and theme colors, allowing users to install the app on their devices.
- **Offline Capable:** Uses a Service Worker to automatically precache static assets (HTML, CSS, JS) so the UI loads instantly even without a network connection.
- **Advanced Runtime Caching:** Leverages Workbox to cache API responses (e.g., from `jsonplaceholder.typicode.com`) using a `CacheFirst` strategy. The fetched user data remains available and fully readable in complete offline mode.

## Tech Stack

- **Framework:** React + Vite
- **PWA Integration:** `vite-plugin-pwa` (Workbox)
- **Styling:** Vanilla CSS

## Getting Started

### Prerequisites

- Node.js installed

### Installation

Clone the repository and install the dependencies:

```bash
npm install
```

### Running Locally (Development)

To run the standard development server without the service worker:

```bash
npm run dev
```

### Testing the PWA (Production Build)

Service workers and standard PWA features are not fully enabled in the Vite development server. To properly test the PWA features (installation, caching, offline capability), you must build the app and preview it:

1. **Build the application:** This generates the production files along with the `manifest.webmanifest`, `sw.js` (service worker), and Workbox caching logic.

   ```bash
   npm run build
   ```

2. **Preview the built app:**

   ```bash
   npm run preview
   ```

3. **Verify Offline Capabilities:**
   - Open the preview URL (usually `http://localhost:4173`) in your browser.
   - Wait a moment for the initial data to fetch and the Service Worker to register.
   - Open your browser's **Developer Tools** (F12).
   - Go to the **Network** tab and check the **Offline** box (or toggle "No throttling" to "Offline").
   - Refresh the page. You will see that the entire React application still loads instantly, and the list of fetched users from the API is still displayed perfectly by the Workbox cache!
   - You can also check the **Application** tab in DevTools to inspect the Manifest details and see the active Service Worker.

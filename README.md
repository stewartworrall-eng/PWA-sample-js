# Express PWA Example

A minimal Progressive Web App served using Express. Simple server setup with PWA features.

## What is This?

A basic Express.js server that serves a Progressive Web App. The PWA works offline and can be installed on devices.

## Files

- `server.js` - Express server that serves static files
- `package.json` - Node.js dependencies
- `index.html` - The main page
- `style.css` - Styling
- `app.js` - Registers the service worker
- `sw.js` - Service worker for offline support
- `manifest.json` - PWA configuration

## How to Run

1. Install dependencies:
```
npm install
```

2. Start the server:
```
npm start
```

3. Open your browser to `http://localhost:3001`

## What Does It Do?

The Express server serves your static PWA files. The PWA includes:

1. Click Counter - Click the button to increase the count
2. Local Storage - Your count is saved locally
3. Works Offline - Service worker caches files
4. Installable - Can be installed on your device
5. Persistent Data - Count stays even after closing the app

The counter persists using localStorage, so your count remains even when you close and reopen the app.

## Why Express?

Express is a popular web framework for Node.js. Using Express here shows:

- How to serve static files
- How to set up a simple web server
- How PWA features work with a backend

## Production Tip

For production, use a reverse proxy like nginx or a service like Heroku. This example is for development and learning.


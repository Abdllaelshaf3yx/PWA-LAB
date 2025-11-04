# PWA Lab Assignment - Progressive Web App Implementation

## Overview
This is a vanilla JavaScript Progressive Web App (PWA) that demonstrates:
- ✅ **Installability**: Can be installed on desktop and mobile devices
- ✅ **Offline Functionality**: Works without an internet connection
- ✅ **BONUS: Cache Versioning**: Handles changes in cached files automatically

## Features Implemented

### 1. Service Worker (`sw.js`)
The service worker has been completely rewritten with:

#### Cache Versioning (BONUS Feature)
- Version-based cache naming: `pwa-cache-v1`
- When you update cached files, simply increment the `CACHE_VERSION` constant
- Old caches are automatically deleted during the activation phase

#### Install Event
- Caches all essential files for offline use:
  - All HTML pages (index.html, other.html, another.html)
  - All JavaScript files
  - All CSS stylesheets
  - Manifest and key icon files
- Uses `skipWaiting()` to activate immediately

#### Activate Event
- Cleans up old cache versions
- Uses `clients.claim()` to take control of all pages immediately

#### Fetch Event
- **Cache-first strategy**: Serves files from cache when available
- **Network fallback**: Fetches from network if not in cache
- **Runtime caching**: Caches new requests for future use
- Comprehensive error handling and logging

### 2. Manifest File (`manifest/manifest.webmanifest`)
Updated with proper PWA configuration:
- **Name**: "PWA Lab Application"
- **Display mode**: `standalone` (app-like experience)
- **Theme colors**: Matching the app's design (#72baf6)
- **Complete icon set**: All sizes from 16x16 to 512x512
- **Purpose flags**: Includes "maskable" for Android adaptive icons

### 3. HTML Files
All HTML files have been updated with:
- Theme color meta tags
- Manifest links
- Apple touch icon support (for iOS)
- Proper descriptions for SEO and sharing

## How to Test

### Testing Offline Functionality

1. **Start a local server**:
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # OR using Node.js http-server
   npx http-server -p 8000
   ```

2. **Open the app**:
   - Navigate to `http://localhost:8000` in your browser

3. **Verify Service Worker Registration**:
   - Open DevTools (F12)
   - Go to Console tab
   - You should see: `[Service Worker] Installing Service Worker...`
   - Then: `[Service Worker] Caching all files`

4. **Test Offline Mode**:
   - In Chrome DevTools, go to the **Application** tab
   - Click on **Service Workers** in the left sidebar
   - Check the **Offline** checkbox
   - Navigate through the app - it should work perfectly offline!

### Testing Installability

#### On Desktop (Chrome/Edge):
1. Open the app in browser
2. Look for the install icon (⊕) in the address bar
3. Click it to install the PWA
4. The app will open in a standalone window without browser UI

#### On Mobile (Android/iOS):
1. Open the app in mobile browser
2. **Android Chrome**: Menu → "Add to Home screen" or "Install app"
3. **iOS Safari**: Share button → "Add to Home Screen"

### Verifying Cache Changes (BONUS Feature)

1. Make any change to a cached file (e.g., modify CSS)
2. In `sw.js`, increment the version: `const CACHE_VERSION = 'v2';`
3. Reload the page
4. Check DevTools Console - you should see:
   - `[Service Worker] Removing old cache: pwa-cache-v1`
5. The old cache is deleted, and new cache with updated files is created

## Project Structure

```
Vanilla-simple-PWA-app/
├── index.html              # Main page with service worker registration
├── other.html              # Second page
├── below/
│   └── another.html        # Third page
├── js/
│   ├── main.js            # JavaScript for main page
│   ├── other.js           # JavaScript for other page
│   └── another.js         # JavaScript for another page
├── styles/
│   ├── index.css          # Styles for main page
│   ├── other.css          # Styles for other page
│   └── another.css        # Styles for another page
├── manifest/
│   ├── manifest.webmanifest  # PWA manifest file
│   └── *.png              # App icons (various sizes)
└── sw.js                  # Service Worker (rewritten)
```

## Key Implementation Details

### Service Worker Lifecycle

```javascript
// 1. INSTALL: Cache all files
self.addEventListener('install', (event) => {
    // Cache files and skipWaiting()
});

// 2. ACTIVATE: Clean old caches
self.addEventListener('activate', (event) => {
    // Delete old cache versions
    // Claim clients
});

// 3. FETCH: Serve from cache or network
self.addEventListener('fetch', (event) => {
    // Cache-first strategy
    // Network fallback with runtime caching
});
```

### Cache Versioning Strategy

To update cached files:
1. Modify your files (HTML, CSS, JS)
2. Change `CACHE_VERSION` in `sw.js` (e.g., 'v1' → 'v2')
3. Users will automatically get the new version
4. Old caches are cleaned up automatically

## PWA Checklist ✅

- [x] Service worker registered and active
- [x] All essential resources cached
- [x] App works offline
- [x] Manifest file properly configured
- [x] App is installable
- [x] Icons for all platforms
- [x] Theme colors configured
- [x] **BONUS**: Cache versioning implemented
- [x] **BONUS**: Old cache cleanup on version change

## Browser DevTools Tips

### Application Tab (Chrome):
- **Manifest**: View parsed manifest data
- **Service Workers**: See registration status, update, unregister
- **Cache Storage**: Inspect cached files
- **Offline checkbox**: Test offline functionality

### Lighthouse Audit:
1. Open DevTools → Lighthouse tab
2. Select "Progressive Web App" category
3. Click "Generate report"
4. Should score 90+ for PWA best practices

## Notes

- The service worker only works on HTTPS or localhost
- Cache updates require incrementing the version number
- All console logs are prefixed with `[Service Worker]` for easy debugging
- The app uses a cache-first strategy for optimal offline performance

## License

Copyright 2018 Google Inc. - Licensed under the Apache License, Version 2.0

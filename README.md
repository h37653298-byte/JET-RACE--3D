# Jet Race 3D — GitHub Pages Multiplayer

## Firebase configuration
This build is connected to the Firebase web app in project `jet-race-3d` and uses the Realtime Database URL `https://jet-race-3d-default-rtdb.firebaseio.com`.

## Before testing on GitHub Pages
1. Open Firebase Console → Authentication → Settings → Authorized domains.
2. Add your GitHub Pages hostname (hostname only, e.g. `h37653298-byte.github.io`). Use the actual hostname of your published game if different.
3. Confirm Anonymous Authentication is enabled.
4. Confirm Realtime Database is created and the `/rooms` rules are published.

## Publish
1. Extract this ZIP.
2. Upload `index.html` to the root of your GitHub repository.
3. GitHub → Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
4. Open the HTTPS Pages URL on two devices/browsers.
5. Select Online race. One player creates a room; the other joins with the room code.

## Security
The current rules (`auth != null` for `/rooms/$roomId`) allow any authenticated user to read/write room data. This is only a starter/testing policy, not production-grade authorization. Tighten room membership and field validation before public launch. Never publish service-account credentials or private server keys. The Firebase web config is client-side configuration; database rules enforce access.

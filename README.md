# Tesser · Social video

A React Native project that connects camera capture, a scrolling video feed, profiles and direct messages. Firebase handles the backing data and Cloud Functions maintain derived records.

## Trace a post

1. The [camera](frontend/src/screens/camera/) and [save screen](frontend/src/screens/savePost/) handle capture and preparation.
2. The [post service](frontend/src/services/posts.js) connects the [feed](frontend/src/screens/feed/) to Firebase.
3. [Cloud Functions](functions/index.js) respond to account creation and changes under a post. Check how the handlers update counters when someone comments or likes a video.
4. Follow a separate conversation through the [chat service](frontend/src/services/chat.js) and the [message hook](frontend/src/hooks/useMessages.js).

## Repository layout

| Directory | Role |
| --- | --- |
| [frontend](frontend/) | Expo application, navigation, Redux state and React Query hooks |
| [functions](functions/) | Firebase Admin and backend event handlers |
| [Root manifest](package.json) | Additional mobile dependencies used by the nested application |

## Development status

This is a source snapshot. [App.js](frontend/App.js) currently imports `configureStore` twice, and the mobile dependencies are split between two manifests. Resolve the duplicate binding, reconcile the Redux store setup and verify the Expo configuration before launching. The nested `start` script references a missing `index.js`.

For a local checkout, install the root and nested dependencies using their lockfiles. Configure a development Firebase project for the client and check the configuration access in `App.js` against your Expo runtime. Use `npx expo start` from `frontend/` after resolving the startup issues.

To inspect the backend separately, run `npm ci` and `npm run lint` in `functions/`. Use Firebase emulators and synthetic accounts for development. Keep Admin credentials out of the app and verify the selected project before any provider operation.

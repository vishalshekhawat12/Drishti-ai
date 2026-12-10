# Drishti

Drishti is a single-page placement preparation app for college students. It runs directly in a modern browser and does not require a build step or backend.

## Run

Open `index.html` in a browser. Create a local profile, then use the navigation to configure a placement drive, practice a direct interview, or review results.

## Project files

- `index.html` contains the page structure and links the app styles and script.
- `style.css` contains the responsive layout, visual tokens, and component styles.
- `script.js` contains the localStorage data layer, question banks, navigation, timers, quiz scoring, interview prompts, and device checks.

## Local data and browser features

Profile details, preferences, resume text, and attempt history are stored in this browser's `localStorage`; they are not sent to a backend. The interview uses browser speech APIs when available, with typed answers as a fallback. Camera and microphone checks require browser permission and a supported secure context, such as HTTPS or localhost.

Google Fonts, Chart.js, and the Unsplash hero images load from external CDNs, so those visual assets need an internet connection. The app itself remains build-free.

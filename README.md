# Aurex Pulse — Real-Time Behavior Tracking & Segmentation Demo

A single-page Angular storefront for a fictional premium smartwatch, wired
with a client-side, real-time event-tracking and rule-based user
segmentation engine. No backend — everything runs in the browser and
persists to `localStorage`.

## Run it

```bash
npm install
npm start
```

Then open http://localhost:4200. The floating panel in the top-right
corner is live from the moment the page loads — scroll, click around,
open the FAQ, or fill out the contact form to watch the score and segment
change in real time.

## Build

```bash
npm run build
```

Outputs to `dist/smartwatch-tracker/browser`.

## Where things live

See the "Folder structure" and "How the segmentation engine works"
sections in the chat response this project was generated from — or just
start at `src/app/services/event-tracker.service.ts` and
`src/app/services/segmentation.service.ts`, which are the heart of the
system.

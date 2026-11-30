# Ionic Photo Gallery: CS55.13 Assignment 15

A hybrid mobile app built with the Ionic Framework and React, following the
["Your First Ionic App: React"](https://ionicframework.com/docs/react/your-first-app)
tutorial (through "Adding Mobile").

- Ionic "tabs" starter, with Tab 2 turned into a **Photo Gallery** tab
- Capacitor **Camera** API takes photos (on the web through the PWA Elements camera UI)
- Capacitor **Filesystem** API saves each photo; **Preferences** API stores the photo list
- Photos reload on startup; `isPlatform('hybrid')` switches between web and native code paths
- The camera logic lives in a custom React hook: `src/hooks/usePhotoGallery.ts`

```bash
npm install
ionic build
ionic serve
```

Note: with npm 10.8, `npm install` can fail with
`Cannot read properties of null (reading 'edgesOut')`; use `npm install --legacy-peer-deps`.

# FAQ

### The contact form says it could not send the message.

The Mail app needs `REACT_APP_EMAILJS_KEY` at build time, plus an EmailJS service named `default_service` and a template named `from_website`. Without them the request fails and the error message is shown.

### The README mentions Firebase. Where is it?

`package.json` has no Firebase dependency and no source file imports it. "Firebase" appears only as a skill name in `src/utils/data/user.config.js`.

### `npm run build` fails on Windows with "INLINE_RUNTIME_CHUNK is not recognized".

The build script sets variables in POSIX shell syntax. Run it from WSL or Git Bash, or set the two variables another way before running `react-scripts build`.

### `npm test` fails right away.

`src/App.test.js` is the Create React App default test that looks for a "learn react" link. That text is not in this app, so the test fails until it is rewritten.

### How do I add or remove an app?

Edit `src/utils/data/apps.config.js`. Each entry lists the icon, the window title and the component for each tab.

### Where is the portfolio content?

In `src/utils/data/user.config.js`, `project.config.js` and the components under `src/components/applications/about/`. The CV shown in the Resume tab is `src/utils/data/cv_ver1.pdf`.

### Why do some wallpapers have no licence statement?

`CREDITS.md` says `wallpaper1-4.webp` and `lockScreenWall.webp` come from the original project and their sources are not recorded. Only `default_wallpaper.webp` (CC0) has a known source.

### Why does an old version keep showing after a deploy?

The service worker caches pages and assets. It fetches pages network-first, but if you change caching behaviour, bump `VERSION` in `public/sw.js`.

# Architecture

## Folder structure

```text
Windows-Simulaing-System-GUI/
├── public/                     # index.html (boot screen, a11y panel), manifest, pwa.js, sw.js, wallpapers, sitemap, robots.txt
├── scripts/not-found.mjs       # turns build/index.html into build/404.html after the build
└── src/
    ├── index.js / App.js       # bootstrap, Redux provider, router
    ├── fluentIcons.js          # icon paths from Fluent UI System Icons
    ├── containers/             # windows (state switch), lockScreen, desktop, shutDown, blueScreen404
    ├── components/
    │   ├── lockScreen/         # landing and sign-in screens
    │   ├── desktop/            # desktop icons and open windows
    │   ├── appComponent/       # the window frame
    │   ├── startMenu/, taskBar/, actionCenter/, contextMenu/
    │   ├── base/               # clock, calendar overlay, app icon, social block, credits
    │   └── applications/       # about/*, vscode, jiosaavn, chrome, mail, document, spreadsheet, settings/*
    ├── utils/
    │   ├── store.js            # Redux store: systemState, appState, settingsState
    │   ├── routes.js           # "/" -> Windows, anything else -> BlueScreen404
    │   ├── actions/, reducers/, documents/
    │   └── data/               # apps.config.js, user.config.js, project.config.js, settings.config.js, CV PDF
    └── theme/                  # SCSS variables and styles
```

## Main modules

- **`utils/data/apps.config.js`** is the app registry: each entry has a name, icon and one or more tabs, each mapped to a React component. Mail, Word and Spreadsheet are imported with `React.lazy`.
- **`utils/data/user.config.js` / `project.config.js`** hold the portfolio content shown in the About Me app.
- **Redux store** (`utils/store.js`) combines three reducers:
  - `systemState`: locked, shut down or on the desktop
  - `appState`: which apps are open and their window state
  - `settingsState`: settings such as the background
- **`containers/windows.container.js`** reads `systemState` and renders the lock screen, shutdown screen, desktop (lazy-loaded) or the blue-screen view.

## Flow

```mermaid
flowchart LR
  A[index.html boot screen] --> B[App: Redux store + router]
  B -->|"/"| C[Windows container]
  B -->|other path| X[BlueScreen404]
  C -->|isLocked| D[Lock screen]
  D -->|sign in| E[Desktop]
  C -->|isShutDown| F[Shutdown screen]
  E -->|open app| G[Window from apps.config.js]
  G -->|Mail app| H[EmailJS API]
```

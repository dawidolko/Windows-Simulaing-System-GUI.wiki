# Getting Started

## Prerequisites

- Node.js and npm. The README asks for Node.js 16 or newer. There is no `engines` field or `.nvmrc`.
- A POSIX shell (macOS, Linux, WSL or Git Bash) for `npm run build`, because the script sets environment variables inline.

## Clone and install

```bash
git clone https://github.com/dawidolko/Windows-Simulaing-System-GUI.git
cd Windows-Simulaing-System-GUI
npm install
```

## Optional: EmailJS key

The Mail app reads its public key from `REACT_APP_EMAILJS_KEY`. Without it the rest of the desktop works, but sending a message fails. Create a `.env.local` in the project root:

```bash
REACT_APP_EMAILJS_KEY=your-emailjs-public-key
```

## Scripts

From [`package.json`](https://github.com/dawidolko/Windows-Simulaing-System-GUI/blob/main/package.json):

```bash
npm start       # react-scripts start (http://localhost:3000)
npm run build   # production build into build/, then node scripts/not-found.mjs writes build/404.html
npm test        # react-scripts test (Jest in watch mode)
npm run eject   # Create React App eject (one-way)
```

The build runs with `INLINE_RUNTIME_CHUNK=false` and `GENERATE_SOURCEMAP=false`. See [[FAQ]] about the default test file.

<img src="https://raw.githubusercontent.com/dawidolko/Windows-Simulaing-System-GUI/main/docs/readme/mobile.webp" alt="Windows Desktop Portfolio on a phone" width="300">

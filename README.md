# RetroWeb NES

A NES emulator that runs in the browser, built on [JSNES](https://github.com/bfirsh/jsnes).

**Uruchom / Launch:** https://margib.github.io/NES-Emulator/

*Emulator konsoli NES w przeglądarce. Wczytuje plik ROM z dysku; gier w repozytorium nie ma.*

It loads a `.nes` file from your disk. No games are included.

## Controls

| NES | Keyboard |
| --- | --- |
| D-pad | Arrow keys |
| A | X |
| B | Z |
| Start | Enter |
| Select | Ctrl |

## Run locally

Built with React, TypeScript and Vite. Requires Node.js.

```bash
npm install
npm run dev
```

Optional game tips use the Gemini API. To enable them, start the app with the key in the environment: `API_KEY=your-key npm run dev`. Use the key only locally: Vite puts it into the built JavaScript, where anyone can read it.

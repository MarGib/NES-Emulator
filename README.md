# RetroWeb NES

Emulator konsoli NES w przeglądarce, oparty na [JSNES](https://github.com/bfirsh/jsnes). Wczytuje plik ROM z dysku; gier w repozytorium nie ma.

A NES emulator in the browser, built on [JSNES](https://github.com/bfirsh/jsnes). It loads a ROM file from your disk; no games are included.

## Run locally

Requires Node.js.

```bash
npm install
npm run dev
```

Built with React, TypeScript and Vite. Optional game tips use the Gemini API: set `GEMINI_API_KEY` in `.env.local`.

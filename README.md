# NEXORA AI Desktop

Premium bilingual (English/Russian) AI desktop client built with Electron, React and Vite.

## Features
- RU/EN interface
- Chat UI with local history for current session
- OpenAI-compatible API endpoint configuration
- Ollama local model endpoint support
- Model selection and attachment UI
- Dark premium NEXORA visual identity
- Windows x64 NSIS installer via GitHub Actions

## Development
Requires Node.js 20+.

```bash
npm install
npm run dev
```

## Build Windows installer

The Windows installer is built automatically on pushes to `main` and on version tags (`v*`).
```bash
npm install
npm run dist:win
```
Output is placed in `release/`.

## GitHub Actions release
Push a tag beginning with `v`, for example `v0.1.0`, to trigger a Windows build and create a GitHub Release with the installer attached.

## Current limitations
The Mesh page is a UI prototype; it is not a production P2P network. API keys are entered in app settings and should only be used with trusted endpoints. Do not expose private model endpoints to the public internet.

## License
MIT

Build workflow cache configuration corrected; Windows build will run on the next push to `main`.

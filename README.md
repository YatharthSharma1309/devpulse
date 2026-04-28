# Visual Studio Code — Build & Run Guide

**Version:** 1.117.0 (stable) | **License:** MIT

---

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| [Node.js](https://nodejs.org/) | **22.22.1** (exact) | Use [nvm](https://github.com/nvm-sh/nvm) or [nvm-windows](https://github.com/coreybutler/nvm-windows) |
| [Git](https://git-scm.com/) | Latest | — |
| **Windows only** | — | [Visual C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) + Python 3 |
| **Linux only** | — | `libx11-dev`, `libxkbfile-dev`, `libsecret-1-dev`, `libkrb5-dev` |

> Use the exact Node.js version shown above. Mismatched versions cause native module build failures.

---

## 1. Clone the Stable Release

```bash
git clone --depth 1 --branch 1.117.0 https://github.com/microsoft/vscode.git
cd vscode
```

---

## 2. Install Dependencies

```bash
npm install
```

This runs pre/post-install scripts automatically to download Electron and build native modules.

---

## 3. Compile

**One-time build:**
```bash
npm run compile
```

**Watch mode (recompiles on save — recommended for development):**
```bash
npm run watch
```

---

## 4. Run the App

**Linux / macOS:**
```bash
./scripts/code.sh
```

**Windows:**
```bat
.\scripts\code.bat
```

The first launch may take a moment while extensions initialize.

---

## 5. Run as Web App (browser, no Electron)

```bash
# Linux / macOS
./scripts/code-web.sh

# Windows
.\scripts\code-web.bat
```

Then open `http://localhost:8080` in your browser.

---

## 6. Run Tests

```bash
# Unit tests (Node)
npm run test-node

# Unit tests (browser via Playwright)
npm run test-browser

# Integration tests
./scripts/test-integration.sh      # Linux/macOS
.\scripts\test-integration.bat     # Windows
```

---

## Common Issues

| Problem | Fix |
|---------|-----|
| Native module build failure | Ensure exact Node.js `22.22.1` and C++ build tools are installed |
| `EACCES` errors on Linux | Do **not** run `npm install` as root; fix npm permissions instead |
| Electron download hangs | Set `ELECTRON_GET_USE_PROXY=true` or use a mirror via `ELECTRON_MIRROR` |
| `git` not found in scripts | Ensure Git is on your `PATH` |
| Port 8080 in use (web mode) | Set `PORT=<number>` before running the web script |

---

## Useful npm Scripts

| Command | What it does |
|---------|-------------|
| `npm run compile` | Full one-time build |
| `npm run watch` | Incremental watch build |
| `npm run watch-web` | Watch build for web target |
| `npm run check-cyclic-dependencies` | Validates no circular imports |

---

## Resources

- Official build wiki: https://github.com/microsoft/vscode/wiki/How-to-Contribute
- Issues: https://github.com/microsoft/vscode/issues
- License: [MIT](LICENSE.txt)

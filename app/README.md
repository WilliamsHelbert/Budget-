# Penge overblik (Electron-app)

- `index.html` – selve appen (samme som web-versionen, men med skrifttypen lokalt i `fonts/`)
- `main.js` – starter vinduet

## Byg
    npm install
    npx electron-builder --win portable          # dist/Penge-overblik-<version>.exe
    npx electron-builder --mac zip --arm64       # dist/Penge-overblik-Mac-AppleSilicon-<version>.zip

Kun Windows og Mac Apple Silicon. Data ligger i localStorage under `%APPDATA%\Penge overblik` (Windows).
Ændres `productName`, åbner appen tom.

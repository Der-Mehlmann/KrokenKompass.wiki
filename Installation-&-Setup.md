# Installation & Setup
Um an KrokenKompass weiterzuarbeiten oder das System lokal zu testen, befolge diese Schritte.
## Voraussetzungen
*   **Node.js & npm** (für das Backend-Skript und lokalen Webserver)
*   **Elm** (Kompiler, um `.elm` Dateien zu `.js` zu kompilieren. Installation meist via `npm install -g elm`)
## 1. Repository vorbereiten
```bash
git clone https://github.com/Der-Mehlmann/KrokenKompass.git
cd KrokenKompass
```
## 2. Graphen generieren (Backend)
Dieser Schritt ist nur nötig, wenn sich die GeoJSON-Raumdaten im Ordner `Data/` geändert haben oder das Projekt das erste Mal aufgesetzt wird.
```bash
cd Code/backend
npm install
node build_graph.js
cd ../..
```
Das Skript erstellt/überschreibt die `Code/backend/graph.json`.
## 3. Frontend kompilieren (Elm)
Wenn Änderungen in `Code/frontend/src/` vorgenommen wurden, muss der Elm-Code kompiliert werden.
```bash
cd Code/frontend
elm make src/Main.elm --output=elm.js
cd ../..
```
## 4. App lokal ausführen
Aufgrund von CORS-Richtlinien in modernen Browsern können Dateien wie `graph.json` nicht immer direkt über das `file://` Protokoll geladen werden. Nutze daher einen einfachen lokalen Webserver.
Falls du keinen Server installiert hast, lade `serve` temporär herunter:
```bash
npx serve .
```
Öffne dann in deinem Browser die angezeigte URL (meist `http://localhost:3000`).
---
**Hinweis zum Theming:** 
Die App unterstützt Dark und Light Mode. Der Umschalter in der UI togglet ein `data-theme` Attribut auf dem `<html>` Tag, was sich über CSS Variablen in `style.css` auswirkt.
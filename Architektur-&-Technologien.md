# Architektur & Technologien
KrokenKompass setzt auf eine strikte Trennung von Datenaufbereitung und Laufzeitumgebung, um ein hochperformantes Erlebnis im Browser zu garantieren.
## Tech-Stack Übersicht
### 1. Datenvorbereitung (Node.js & Turf.js)
Das reine Rohdatenformat für Indoor-Grundrisse (meist aus PostGIS, z.B. `vsp_units.sql`) besteht aus unzähligen, teils unregelmäßigen Polygonen. Die Schnittpunkt- und Distanzberechnung zwischen diesen Geometrien in Echtzeit im Browser durchzuführen, wäre viel zu langsam.
*   **Node.js**: Skriptumgebung zum Bauen des Netzwerks.
*   **Turf.js**: Eine hochentwickelte Geodaten-Bibliothek für JavaScript. Sie berechnet Buffer (Pufferzonen), Schnittpunkte (Intersections) und Distanzen zwischen den geografischen Mittelpunkten (Centroids) von Räumen.
### 2. Frontend-Logik (Elm)
Die eigentliche Zustandsverwaltung und Wegfindung liegt in **Elm**.
*   **Warum Elm?** Elm ist eine rein funktionale, statisch typisierte Sprache, die zu JavaScript kompiliert wird. Sie eliminiert Laufzeitfehler ("No Runtime Exceptions") und macht den Zustand der Anwendung extrem vorhersehbar. Dies ist ideal, um komplexe Graphendaten sicher im Browser zu verwalten.
*   **Dijkstra-Algorithmus**: Die kürzeste Wegsuche passiert lokal über eine Elm-Implementierung in `Dijkstra.elm`.
### 3. Frontend-Präsentation (Leaflet.js & HTML/CSS)
*   **Leaflet.js**: Zeigt die Grundrisse grafisch an. Über sogenannte "Ports" (eine Brücke zwischen Elm und nativem JavaScript) kommuniziert Elm mit Leaflet, um z.B. eine berechnete Route farbig auf der Karte zu zeichnen.
*   **Styling**: Plain CSS (`style.css`), optimiert für responsive Darstellung auf Mobilgeräten.
## Datenfluss
1.  **Build-Time**: `build_graph.js` analysiert Geo-JSON -> Erzeugt `graph.json`
2.  **Lade-Time (Browser)**: `Main.elm` lädt `graph.json`. `map-view.js` lädt parallel die GeoJSON-Layer (`vsp_etage_XX.json`) für Leaflet.
3.  **Laufzeit**: Nutzer wählt Ziel. Elm (`Dijkstra.elm`) berechnet in ms den Weg im geladenen Graph -> Sendet Koordinatenliste per Port an JS -> `map-view.js` zeichnet Polyline auf der Karte.
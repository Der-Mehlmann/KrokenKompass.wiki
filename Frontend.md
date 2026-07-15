# Frontend & Elm
Die Frontend-Schicht ist verantwortlich für die Anzeige der Karten, die Entgegennahme der Nutzereingabe und die tatsächliche Wegsuche.
## 1. Elm-Architektur
Die Hauptlogik liegt in `Code/frontend/src/`.
### `Main.elm`
Verwaltet den App-Zustand (Model), rendert das UI (View) und verarbeitet Ereignisse (Update).
*   **Laden des Graphen:** Beim Start fordert Elm den Graphen (`graph.json`) via HTTP an und dekodiert ihn (gesteuert durch `GraphData.elm`).
*   **Suchfelder:** Der Nutzer kann Start und Ziel in Suchfelder eingeben. Die Eingabe wird gegen die `nodeMeta` im Graphen gefiltert, um Autocomplete-Vorschläge für Räume zu generieren.
*   **Routing-Trigger:** Wird Start und Ziel festgelegt, ruft Elm den Dijkstra-Algorithmus auf.
### `Dijkstra.elm`
Eine reine Elm-Implementierung des Dijkstra-Kürzester-Pfad-Algorithmus.
*   **Input:** `Graph` (Dict aus Dicts), `Start-Knoten-ID`, `Ziel-Knoten-ID`.
*   **Ablauf:** Iteriert über die Kanten und pflegt eine Tabelle von Kosten (`initialCosts`) und Vorgänger-Knoten (`parents`). 
*   **Output:** Gibt eine Liste von Knoten-IDs zurück, die den kürzesten Pfad repräsentieren (`Maybe (List String)`).
### `GraphData.elm`
Beinhaltet Typ-Definitionen und JSON-Decoder (`decodeGraphData`) für das, was `build_graph.js` liefert. Es enthält auch die Hilfsfunktion `getBestNodeId`, um bei mehreren Treffern (z.B. wenn es für Raum A einen echten Raum und einen Türen-Knoten gibt) den idealen Einstiegspunkt in den Graphen zu wählen (Priorität: Tuer > Flur > Vertikal > Raum).
## 2. Javascript Ports & Map-View
Da Elm keinen direkten Zugriff auf das DOM (und damit auf die Leaflet.js-Kartenbibliothek) hat, müssen sogenannte **Ports** genutzt werden.
In `index.html` und `map-view.js` ist definiert:
*   `app.ports.sendRoute.subscribe(...)`
*   `app.ports.switchFloor.subscribe(...)`
### Zeichnen der Route (`map-view.js`)
Wenn Elm einen Pfad findet, sendet es eine Liste von `{ coords: [lat, lng], etage: "01", typ: "flur" }` Objekten über den Port.
1.  **Etagen trennen:** In JavaScript (`window.zeichneRoute`) wird geprüft, auf welchen Etagen die Route verläuft. Da immer nur eine Etage in Leaflet sichtbar ist, wird nur der Routen-Abschnitt gezeichnet, der zur aktuell angezeigten Etage gehört.
2.  **Polylines & Marker:** Mit `L.polyline` wird ein dicker, blauer (oder thementreuer) Strich auf die Leaflet-Karte gezeichnet. 
3.  **Etagenwechsel (Treppen/Aufzüge):** Wenn ein Wegstück die Etage wechselt (Element vom Typ `vertikal`), berechnet das System spezielle Etagen-Wechsel-Punkte ("Etage hoch", "Etage runter") und rendert dynamisch Buttons auf die Karte, auf die der Nutzer klicken kann, um visuell das Stockwerk zu wechseln.
### Rendering der Räume
Leaflet liest die GeoJSON-Dateien (`vsp_etage_XX.json`) ein. Die Funktion `gibFeatureStyle` färbt die Polygone ein, abhängig von ihrem Nutzungstyp (Flure grau, Treppenhäuser violett, Türen orange). Wenn Start und Ziel gewählt sind, werden diese Polygone speziell grün und rot hervorgehoben.
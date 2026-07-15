# Backend & Routing-Graph
Dieser Teil des Systems wandelt rohe Grundriss-Polygone in einen netzwerkartigen Graphen um. Die Kernlogik befindet sich in der Datei `Code/backend/build_graph.js`.
## Rohdaten
Die Daten stammen ursprünglich aus einer PostGIS Datenbank (`vsp_units.sql`) und liegen als GeoJSON-Dateien pro Etage vor (z.B. `vsp_etage_00.json`). Jedes Feature (Polygon) in diesen Dateien hat Metadaten:
*   `unit_id`: ID des Elements
*   `use_type`: Art der Nutzung (z.B. "Raum", "Flur", "Aufzug", "Tuer")
*   `name`: Einzigartiger Bezeichner (oft strukturiert, z.B. Gebäude_Etage_Raum)
## `build_graph.js` Workflow
### 1. Typ-Klassifizierung
Um sinnvolles Routing zu ermöglichen, müssen die `use_type`-Felder normiert werden. Die Funktion `klassifiziereTyp` filtert die Daten und ordnet sie klaren Kategorien zu:
*   `tuer`, `eingang`, `lobby`, `durchgang`
*   `vertikal` (Treppenhaus, Aufzug)
*   `flur`
*   alles andere wird als `raum` gewertet.
### 2. Knoten (Nodes) & Centroids
Aus jedem validen Feature wird das Zentrum ermittelt (`turf.centroid` oder `turf.pointOnFeature`). Dieser Mittelpunkt ist der "Knoten" im Netzwerk.
*   **Knoten-ID:** Erstellt aus Name und der GID (`erstelleKnotenId`).
### 3. Kanten (Edges) ermitteln
Hier wird bestimmt, ob und wie Knoten verbunden sind. Der Algorithmus prüft Features paarweise:
#### Same-Floor Verbindungen (Gleiche Etage)
Zwei Features auf derselben Etage werden verbunden, wenn:
1.  Ihre Verbindungstypen logisch Sinn machen (`istSameFloorVerbindungZulaessig`). Zum Beispiel darf man von einem Flur in ein Treppenhaus, aber von einer "Tür" nicht direkt "durch die Wand" in ein Treppenhaus (ohne Flur dazwischen).
2.  Die Polygone sich in der Realität berühren (`habenKontakt`). Um Ungenauigkeiten in den Zeichnungen auszugleichen, wird ein Puffer (Buffer) angewendet:
    *   Genereller Puffer: `0.1` Meter
    *   Flur-zu-Flur (Outdoor-Wege): Oft `3.0` Meter Toleranz.
#### Vertical Verbindungen (Stockwerkwechsel)
Wechsel in andere Etagen erfolgen nur durch `vertikal`-Elemente (Treppen, Aufzüge). 
Wenn zwei vertikale Elemente auf aufeinanderfolgenden Etagen direkt übereinander liegen, erhalten sie eine Kante mit einer fiktiven Distanz von 5 Metern.
### 4. Distanzen & "Strafen" (Penalties)
Die physische Distanz zwischen zwei Centroids wird via `turf.distance` ermittelt.
**Wichtige Heuristik für logische Wege:**
Ein Nutzer soll einen Flur nutzen und nicht quer durch eine Abfolge von benachbarten Büroräumen (falls diese sich berühren) laufen.
*   Daher erhalten Verbindungen in Räume hinein (oder aus Räumen heraus) eine künstliche **Straf-Distanz von +5000 Metern**.
*   Der Dijkstra-Algorithmus wird diese Wege meiden, es sei denn, es ist der einzige Start- oder Zielraum.
### 5. Output
Am Ende wird ein Dictionary in die Datei `graph.json` geschrieben:
```json
{
  "graph": { "NodeA": { "NodeB": 12.5, "NodeC": 5010.2 } },
  "centroids": { "NodeA": [51.4, 11.9], ... },
  "nodeMeta": { "NodeA": { "typ": "flur", "etage": "00" } }
}
```
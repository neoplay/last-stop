# Last Stop

Jeder Halt ist eine Wette: Mitnehmen oder durchfahren? Sammle Gruppen, halte die Kette am Laufen und überlebe die Rushhour.

Last Stop ist ein isometrisches Roguelike im Browser. Du fährst eine Tram durch eine Miniaturstadt, entscheidest an jeder Haltestelle, wen du mitnimmst, und lässt Fahrgäste mit gleichem Ziel gemeinsam aussteigen. Abgerechnet wird **Punkte × Bonus**. Zwischen den Schichten stellst du Personal an und öffnest Packs. Wer die Rushhour von Tag 7 übersteht, hat gewonnen.

## Spielen

Die Seite läuft direkt im Browser und lässt sich als App installieren (PWA). Nach dem ersten Laden funktioniert sie auch offline.

- **Computer:** ↑ / W Fahrt, ↓ / S / Leertaste bremsen, ← → Weiche, Zahlen oder Klick zum Einsteigen, Esc Pause
- **Handy und Tablet:** Weichenknöpfe links, Fahrt und Bremse rechts, Fahrgäste antippen

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | Das ganze Spiel: HTML, CSS und JavaScript in einer Datei, Grafik und Ton werden im Code erzeugt |
| `manifest.webmanifest` | App-Name, Farben und Icons für die Installation |
| `sw.js` | Service Worker für Offline-Betrieb und Updates |
| `icons/` | App-Icons, Favicon und Apple-Touch-Icon |

Es gibt keinen Build-Schritt. Zum lokalen Testen reicht ein einfacher Webserver, z. B. `python3 -m http.server`, dann `http://localhost:8000` öffnen. Der Service Worker läuft nur über `https` oder `localhost`.

Spielstand, Sammlung und Einstellungen liegen im `localStorage` des Browsers.

<div align="center">

<img src="icons/icon-192.png" width="112" alt="Last-Stop-Icon">

# Last Stop

**Jeder Halt ist eine Wette: Mitnehmen oder durchfahren?**<br>
Sammle Gruppen, halte die Kette am Laufen und überlebe die Rushhour.

[![Jetzt spielen](https://img.shields.io/badge/%E2%96%B6%20Jetzt%20spielen-neoplay.github.io%2Flast--stop-ffd166?style=for-the-badge&labelColor=0f2440)](https://neoplay.github.io/last-stop/)

<a href="https://neoplay.github.io/last-stop/"><img src="docs/gameplay.jpg" alt="Spielszene: Die Tram hält am Zoo, wartende Fahrgäste mit ihren Zielen" width="100%"></a>

</div>

## Worum geht es?

Last Stop ist ein isometrisches Roguelike im Browser. Du fährst eine Tram durch eine verschneite Miniaturstadt und entscheidest an jeder Haltestelle, wen du mitnimmst. Steigen Fahrgäste mit gleichem Ziel gemeinsam aus, wird es lukrativ: von der Einzelfahrt bis zu «Alle aussteigen!».

- 🚋 **Echtzeit statt Karten ziehen:** Fahrt, Bremse und Weichen steuerst du selbst, die Uhr läuft.
- ✖️ **Punkte × Bonus:** Jede Ablieferung wird abgerechnet, die Kette über mehrere Halte steigert den Bonus.
- 🌆 **Sieben Tage, drei Schichten:** Morgen, Mittag und als tägliche Bewährungsprobe die Rushhour mit wechselnden Ereignissen wie Nebel, Glatteis oder Streik.
- 🃏 **Schichtwechsel:** Stelle Personal mit Synergien an, öffne Packs, baue Haltestellen und Ausstiege aus.
- 🚃 **Depot:** Jeder Sieg schaltet eine neue Tram mit eigenen Stärken und Haken frei.
- 🎲 **Seeds:** Jeder Run hat einen vierstelligen Code. Gleicher Seed, gleiche Fahrgäste, gleiche Angebote.

## Eindrücke

<table>
  <tr>
    <td width="50%"><img src="docs/menu.jpg" alt="Hauptmenü"><br><sub><b>Hauptmenü</b> mit der Stadt im Hintergrund</sub></td>
    <td width="50%"><img src="docs/depot.jpg" alt="Depot mit Tramwahl"><br><sub><b>Depot:</b> Wähle deine Tram für den Run</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/abrechnung.jpg" alt="Abrechnung nach der Schicht"><br><sub><b>Abrechnung</b> nach jeder Schicht</sub></td>
    <td width="50%"><img src="docs/schichtwechsel.jpg" alt="Schichtwechsel mit Personalkarten und Packs"><br><sub><b>Schichtwechsel:</b> Personal anstellen, Packs öffnen</sub></td>
  </tr>
</table>

<img src="docs/mobile.jpg" alt="Last Stop auf dem Handy mit Touch-Steuerung" width="220" align="right">

## Spielen

Last Stop läuft direkt im Browser: **[neoplay.github.io/last-stop](https://neoplay.github.io/last-stop/)**

Das Spiel lässt sich als App installieren und funktioniert danach auch offline:

- **Computer:** Installieren-Symbol in der Adresszeile
- **Android:** Menü → «App installieren»
- **iPhone:** Teilen → «Zum Home-Bildschirm»

| | Computer | Handy und Tablet |
|---|---|---|
| Fahrt | ↑ oder W | grosser türkiser Knopf rechts |
| Bremse | ↓, S oder Leertaste | roter Knopf rechts |
| Weiche | ← → | Knöpfe links |
| Einsteigen | Zahl oder Klick | Fahrgast antippen |
| Pause | Esc | Pause-Knopf unten rechts |

<br clear="right">

## Technik

Das ganze Spiel steckt in einer einzigen HTML-Datei, ohne Bibliotheken und ohne Build-Schritt. Grafik, Musik und Geräusche werden im Code erzeugt.

| Datei | Inhalt |
|---|---|
| `index.html` | Spiel: HTML, CSS und JavaScript |
| `manifest.webmanifest` | Name, Farben und Icons für die Installation |
| `sw.js` | Service Worker für Offline-Betrieb und Updates |
| `icons/` | App-Icons, Favicon und Apple-Touch-Icon |
| `docs/` | Bilder für diese Seite |

Lokal testen: `python3 -m http.server` im Ordner starten und `http://localhost:8000` öffnen. Der Service Worker läuft nur über `https` oder `localhost`. Spielstand, Sammlung und Einstellungen liegen im `localStorage` des Browsers.

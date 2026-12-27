# mio-formulare

Klickbarer Prototyp für das Fach Digitale Intelligenz (Master Human Factors): Studierende füllen Formulare des Prüfungsamts direkt im MIO-Portal aus. Das System prüft Regeln wie Fristen und Fachnummern sofort, statt dass jede Anfrage per Mail beim Prüfungsamt landet.

Studentisches Projekt, kein offizielles Angebot der Hochschule. Alle Personen, Fächer, Nummern und Termine sind erfunden. Eingaben werden nicht gespeichert oder verschickt.

**Webseite:** https://gowshimanoharan.github.io/mio-formulare/ (sobald GitHub Pages eingeschaltet ist)

## Ablauf

Reiter „Formulare“ → Formular auswählen → ausfüllen, Fehler erscheinen direkt in der Zeile → absenden → Bestätigung mit Status je Fach

Anklickbar sind „Belegung / Prüfungsanmeldung“ und „Prüfungsabmeldung“.

## Vorführen

Die dunkle Leiste unten gehört nicht zum Portal.

- **Simulierte Zeit:** verändert die Uhrzeit, um Fristen ablaufen zu lassen
- **Beispiel-Knöpfe:** füllen das geöffnete Formular aus, z. B. „Zu spät“ oder „Falsche Fachnummer“

## Etwas ändern

Alles steht in `index.html`. Texte, Fächer und Fristen liegen im Abschnitt „1. INHALTE UND REGELN“:

| Name | Was es festlegt |
| --- | --- |
| `START_ZEIT` | Uhrzeit, mit der die Vorführung beginnt |
| `FRIST_STUNDEN` | Wie viele Stunden vor der Prüfung An- und Abmeldung enden |
| `PERSON` | Beispielperson |
| `FAECHER` | Fachnummern, Namen und Prüfungstermine |
| `angemeldet` | Prüfungen, zu denen die Beispielperson schon angemeldet ist |
| `FORMULARE` | Die acht Formulare in der Übersicht |

Ändert ihr Fachnummern oder Termine, passt auch die Beispiele in Abschnitt 5 an.

## Noch offen

- Aufbau der Prüfungsabmeldung (bisher ein Entwurf ohne Originalformular)
- Namen der sechs übrigen Formulare
- Verbucht das System gültige Anträge automatisch, oder gibt das Prüfungsamt sie frei?

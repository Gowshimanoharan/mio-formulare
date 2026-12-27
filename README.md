# mio-formulare

Klickbarer Prototyp für das Fach Digitale Intelligenz (Master Human Factors): Studierende füllen Formulare des Prüfungsamts direkt im MIO-Portal aus. Das System prüft Regeln wie Fristen und Fachnummern sofort, statt dass jede Anfrage per Mail beim Prüfungsamt landet.

Studentisches Projekt, kein offizielles Angebot der Hochschule. Alle Personen, Fächer, Nummern und Termine sind erfunden. Eingaben werden nicht gespeichert oder verschickt.

**Webseite:** https://gowshimanoharan.github.io/mio-formulare/ (sobald GitHub Pages eingeschaltet ist)

## Ablauf

1. **Studierende** füllen das Formular aus. Fehler erscheinen direkt in der Zeile, fehlerhafte Anträge werden nicht weitergeleitet.
2. Der **Studiendekan des eigenen Studiengangs** bekommt jede Belegung in seinem eigenen Bereich und unterschreibt. Das gilt ausnahmslos, auch für Fächer aus anderen Studiengängen. Prüfungsabmeldungen überspringen diesen Schritt.
3. Das **Prüfungsamt** bekommt den geprüften und unterschriebenen Antrag und bestätigt endgültig. Erst dann ist er verbucht.

Studiendekan und Prüfungsamt können einen Antrag mit Begründung zurückgeben. Studierende sehen den Stand unter „Meine Anträge“.

Ziel ist, überflüssige Mehrarbeit zu vermeiden. Die Entscheidung bleibt bei den Menschen.

Ausfüllbar sind „Belegung / Prüfungsanmeldung“ und „Prüfungsabmeldung“.

## Was das System prüft

- **Person:** Name, Matrikelnummer (6 Ziffern, passend zum MIO-Konto), Kürzel des Studiengangs, Semester
- **Fach:** Fachnummer (5 Ziffern, vorhanden), passt zum Studiengang, erlaubte Belegungsart, nicht doppelt
- **Zulässigkeit:** Frist, richtiges Semester, Prüfung wird angeboten, Voraussetzung bestanden, nicht schon angemeldet, beantragt oder bestanden
- **Termine:** keine zwei Prüfungen gleichzeitig
- **Vollständigkeit:** Pflichtangaben und Bestätigung

## Vorführen

Die dunkle Leiste unten gehört nicht zum Portal.

- **Studierende / Studiendekan / Prüfungsamt:** wechselt die Ansicht. Die Zahl zeigt, wie viele Anträge dort warten.
- **Gelber Knopf „Weiter“:** folgt dem abgesendeten Antrag zur nächsten Stelle
- **Dekan für …:** zeigt den Bereich der einzelnen Studiengänge (nur in der Ansicht Studiendekan)
- **Simulierte Zeit:** verändert die Uhrzeit, um Fristen ablaufen zu lassen
- **Beispiel-Knöpfe:** füllen das geöffnete Formular aus, z. B. „Zu spät“ oder „Falsche Matrikelnummer“
- **Neu starten:** setzt alles zurück, ebenso wie Neuladen der Seite

## Etwas ändern

Alles steht in `index.html`. Texte, Fächer und Fristen liegen im Abschnitt „1. INHALTE UND REGELN“:

| Name | Was es festlegt |
| --- | --- |
| `START_ZEIT` | Uhrzeit, mit der die Vorführung beginnt |
| `FRIST_STUNDEN` | Wie viele Stunden vor der Prüfung An- und Abmeldung enden |
| `PERSON`, `DEKANE`, `AMT` | Beispielpersonen |
| `STUDIENGAENGE` | Kürzel und Namen |
| `WEG` | Welche Stellen ein Antrag durchläuft |
| `FAECHER` | Nummer, Studiengang, Name, Prüfungsart, Belegungsarten, Termin, Voraussetzung |
| `BESTANDEN`, `ANGEMELDET` | Ausgangslage der Beispielperson |
| `FORMULARE` | Die acht Formulare in der Übersicht |

Ändert ihr Fachnummern oder Termine, passt auch die Beispiele in Abschnitt 5 an.

## Noch offen

- Aufbau der Prüfungsabmeldung (bisher ein Entwurf ohne Originalformular)
- Gehen Abmeldungen wirklich ohne Studiendekan direkt ans Prüfungsamt? (bisher ja, änderbar in `WEG`)
- Zählt für die Frist das Absenden oder die Bestätigung? (bisher das Absenden)
- Namen der sechs übrigen Formulare

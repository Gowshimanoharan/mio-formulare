# mio-formulare

Klickbarer Prototyp für das Fach Digitale Intelligenz (Master Human Factors): Studierende füllen Formulare des Prüfungsamts direkt im MIO-Portal aus. Das System prüft Regeln wie Fristen und Fachnummern sofort, statt dass jede Anfrage per Mail beim Prüfungsamt landet.

Studentisches Projekt, kein offizielles Angebot der Hochschule. Alle Personen, Fächer, Nummern und Termine sind erfunden. Eingaben werden nicht gespeichert oder verschickt.

**Webseite:** https://gowshimanoharan.github.io/mio-formulare/ (sobald GitHub Pages eingeschaltet ist)

## Ablauf

1. **Studierende** füllen das Formular aus. Fehler erscheinen direkt in der Zeile, fehlerhafte Anträge lassen sich nicht absenden.
2. Der **Studiendekan des eigenen Studiengangs** bekommt jede Belegung mit Pflicht- oder Wahlpflichtfächern und entscheidet je Fach. Zusatzfächer brauchen keine Genehmigung. Ist ein Fach nicht in Ordnung, geht das ganze Formular mit Anmerkung zurück. Prüfungsabmeldungen und Belegungen nur aus Zusatzfächern überspringen diesen Schritt.
3. Das **Prüfungsamt** bestätigt endgültig. Erst dann ist der Antrag verbucht.

Zurückgegebene Anträge lassen sich eine Woche lang ab der Rückgabe bearbeiten und erneut absenden. Schon genehmigte, unveränderte Fächer bleiben für den Dekan vorgemerkt.

Ziel ist, überflüssige Mehrarbeit zu vermeiden. Die Entscheidung bleibt bei den Menschen.

## Was das System prüft

- **Person:** Name, Matrikelnummer (6 Ziffern, passend zum MIO-Konto), Kürzel des Studiengangs, Semester
- **Belegungszeit:** eine Woche, beginnt drei Wochen nach Semesterstart (WiSe 2026/27: 19.10. bis 25.10.2026). Korrekturen zurückgegebener Anträge sind auch danach möglich, bis eine Woche nach der Rückgabe.
- **Fach:** Fachnummer vorhanden, passt zum Studiengang, nicht doppelt. Belegungs- und Prüfungsart bieten nur an, was das Fach erlaubt.
- **Zulässigkeit:** Prüfung wird angeboten, Voraussetzung bestanden, nicht schon angemeldet, beantragt oder bestanden
- **Stundenplan (nur Warnung):** Überschneiden sich zwei Vorlesungen, erscheint ein Hinweis. Belegen ist trotzdem möglich, die Entscheidung bleibt bei den Studierenden. Bei Wiederholungsprüfungen zählt die Vorlesung nicht.
- **Abmeldung:** bis 24 Stunden vor der Prüfung und nur bei erstmaliger Anmeldung. Bei Wiederholungsprüfungen ist direkter Kontakt zum Prüfungsamt nötig. Nicht mögliche Prüfungen haben ein graues Kästchen, ein Klick auf das Fach zeigt den Grund.
- **Vollständigkeit:** Pflichtangaben und Bestätigung. Ganz leere Zeilen sind in Ordnung.

## Vorführen

Die dunkle Leiste unten gehört nicht zum Portal.

- **Studierende / Studiendekan / Prüfungsamt:** wechselt die Ansicht. Die Zahl zeigt, wie viele Anträge dort warten.
- **Gelber Knopf „Weiter“:** folgt dem abgesendeten Antrag zur nächsten Stelle
- **Dekan für …:** zeigt den Bereich der einzelnen Studiengänge (nur in der Ansicht Studiendekan)
- **Belegungszeit / Prüfungszeit:** springt zum 21.10.2026 oder 25.01.2027. Das Datum lässt sich auch frei einstellen.
- **Beispiel-Knöpfe:** füllen das geöffnete Formular aus und stellen die passende Zeit ein
- **Neu starten:** setzt alles zurück, ebenso wie Neuladen der Seite

## Etwas ändern

Alles steht in `index.html`. Texte, Fächer und Fristen liegen im Abschnitt „1. INHALTE UND REGELN“:

| Name | Was es festlegt |
| --- | --- |
| `SEMESTER` | Semesterstart und Belegungszeit |
| `ABMELDUNG_STUNDEN` | Wie viele Stunden vor der Prüfung die Abmeldung endet |
| `KORREKTUR_TAGE` | Wie lange ein zurückgegebener Antrag korrigiert werden darf |
| `ZEIT` | Zeitpunkte für die Vorführung |
| `PERSON`, `DEKANE`, `AMT` | Beispielpersonen |
| `STUDIENGAENGE` | Kürzel und Namen |
| `WEG` | Welche Stellen ein Antrag durchläuft |
| `FAECHER` | Nummer, Studiengang, Name, Prüfungsarten, Belegungsarten, Vorlesungszeit, Prüfungstermin, Voraussetzung |
| `BESTANDEN`, `ANGEMELDET`, `WIEDERHOLUNG` | Ausgangslage der Beispielperson |
| `FORMULARE` | Die acht Formulare in der Übersicht |

Die Beispielanträge stehen in Abschnitt 2 unter `antraege`. Ändert ihr Fachnummern oder Termine, passt auch die Beispiele in Abschnitt 5 an.

## Bewusst nicht umgesetzt

- Teilprüfungen: Es gibt Fächer mit mehreren Teilprüfungen. Die Regel dazu steht im Hinweistext der Abmeldung, der Prototyp zeigt aber kein Beispiel.

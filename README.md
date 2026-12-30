# mio-formulare

Klickbarer Prototyp für das Fach Digitale Intelligenz (Master Human Factors): Studierende füllen Formulare des Prüfungsamts direkt im MIO-Portal aus. Das System prüft Regeln wie Fristen und Fachnummern sofort, statt dass jede Anfrage per Mail beim Prüfungsamt landet.

Studentisches Projekt, kein offizielles Angebot der Hochschule. Alle Personen, Fächer, Nummern und Termine sind erfunden. Eingaben werden nicht gespeichert oder verschickt.

**Webseite:** https://gowshimanoharan.github.io/mio-formulare/ (sobald GitHub Pages eingeschaltet ist)

## Ablauf

1. **Studierende** füllen das Formular aus. Fehler erscheinen direkt in der Zeile, fehlerhafte Anträge lassen sich nicht absenden.
2. Der **Studiendekan des eigenen Studiengangs** bekommt jede Belegung und entscheidet je Fach. Ist ein Fach nicht in Ordnung, geht das ganze Formular mit Anmerkung zurück. Prüfungsabmeldungen überspringen diesen Schritt.
3. Das **Prüfungsamt** bestätigt endgültig. Erst dann ist der Antrag verbucht.

Zurückgegebene Anträge lassen sich bearbeiten und erneut absenden. Schon genehmigte, unveränderte Fächer bleiben für den Dekan vorgemerkt.

Ziel ist, überflüssige Mehrarbeit zu vermeiden. Die Entscheidung bleibt bei den Menschen.

## Was das System prüft

- **Person:** Name, Matrikelnummer (6 Ziffern, passend zum MIO-Konto), Kürzel des Studiengangs, Semester
- **Belegungszeit:** eine Woche, beginnt drei Wochen nach Semesterstart (WiSe 2026/27: 19.10. bis 25.10.2026). Korrekturen zurückgegebener Anträge sind auch danach möglich.
- **Fach:** Fachnummer vorhanden, passt zum Studiengang, nicht doppelt. Belegungs- und Prüfungsart bieten nur an, was das Fach erlaubt.
- **Zulässigkeit:** Prüfung wird angeboten, Voraussetzung bestanden, nicht schon angemeldet, beantragt oder bestanden, keine zwei Prüfungen gleichzeitig
- **Abmeldung:** bis 24 Stunden vor der Prüfung und nur bei erstmaliger Anmeldung. Bei Wiederholungsprüfungen ist direkter Kontakt zum Prüfungsamt nötig.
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
| `ZEIT` | Zeitpunkte für die Vorführung |
| `PERSON`, `DEKANE`, `AMT` | Beispielpersonen |
| `STUDIENGAENGE` | Kürzel und Namen |
| `WEG` | Welche Stellen ein Antrag durchläuft |
| `FAECHER` | Nummer, Studiengang, Name, Prüfungsarten, Belegungsarten, Termin, Voraussetzung |
| `BESTANDEN`, `ANGEMELDET`, `WIEDERHOLUNG` | Ausgangslage der Beispielperson |
| `FORMULARE` | Die acht Formulare in der Übersicht |

Die Beispielanträge stehen in Abschnitt 2 unter `antraege`. Ändert ihr Fachnummern oder Termine, passt auch die Beispiele in Abschnitt 5 an.

## Noch offen

- Darf ein zurückgegebener Antrag nach Ende der Belegungszeit korrigiert werden? (bisher ja, ohne Enddatum)
- Stehen die Prüfungstermine in der Belegungszeit schon fest? Sonst kann das System Terminkonflikte dann noch nicht prüfen.
- Muss der Dekan auch Zusatzfächer genehmigen? (bisher ja, das Originalformular sieht dafür kein Feld vor)
- Prüfungen aus mehreren Teilprüfungen sind nur im Hinweistext erwähnt, noch nicht als Regel.

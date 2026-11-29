# Vokabeldaten

`vokabeln_greenline1.csv` ist die Master-Liste (Green Line 1, alle Units). Die App (`index.html`) bekommt ihre Vokabeln daraus.

## Spalten

| Spalte | Bedeutung |
|---|---|
| `id` | Feste Kennung, z. B. `U1.S2.door`. **Nie ändern** – daran hängt Tinos Lernstand. Bei neuen Zeilen leer lassen, sie wird automatisch vergeben. |
| `unit` | `GRS`, `U1` … `U4`, `MS1`, `AC1`, `AC2`, `TR` |
| `station` | `CI`, `S1`, `S2`, `S3`, `ST`, `UT`, `CO` (bei Zusatzteilen leer) |
| `englisch` | Wie im Buch. `(to)` = optional, `(= we are)` = Alternative, `(pl)` wird ausgeblendet. |
| `deutsch` | Bedeutungen mit `;` trennen – in der App erscheint `/`. |
| `weitere_antworten` | Zusätzlich akzeptierte Antworten, mit `\|` getrennt (z. B. `soccer\|bicycle`). |
| `quelle` | `Green Line 1`, `eigene` oder z. B. `Green Line 1 (Box Family words)` |
| `lautschrift` | Aussprache in Lautschrift, z. B. `[helˈəʊ]` (aus der Klett-Liste übernommen). Darf leer bleiben. |

## Boxen aus dem Buch

Wörter aus Buch-Boxen (z. B. „Family words“ in Unit 2), die nicht in der Klett-Liste stehen, kommen in die Station, bei der die Box abgedruckt ist. Wie im Buch enthält die Station alle Wörter der Box – auch solche, die schon in einem anderen Kapitel stehen (eigene Zeile mit eigener `id`, z. B. `U2.S2.mum`). Doppel teilen sich automatisch **einen** Lernstand (gleiches englisches Wort + gemeinsame deutsche Bedeutung; `tools/build_vocab.py` verknüpft sie, das erste Vorkommen ist der Schlüssel). So stehen sie in beiden Kapiteln, durchlaufen die 6 Phasen aber nur einmal und zählen in Tages-Herausforderung, Test und Statistik nur einfach. Den Namenszusatz der Station („Station 2 + Family words“) steuert `SECTION_LABEL_EXTRA` in `index.html`.

## Ändern / ergänzen

1. CSV auf github.com bearbeiten (geht auch am Handy) und auf `main` speichern.
2. Der Workflow „Vokabeln aktualisieren“ überträgt die Änderung automatisch in `index.html`.

Lokal geht das auch mit `python3 tools/build_vocab.py`.

Welche Units Tino gerade lernt, stellt man in der App unter **📚 Lernstoff wählen** ein (Aktiv / Wiederholen / Aus). Dafür muss nichts an der CSV geändert werden.

Das Original-PDF von Klett liegt wegen des Urheberrechts nicht im (öffentlichen) Repo, sondern auf OneDrive.

## Kapitelnamen

Die Namen der Units und Kapitel folgen dem Buch (z. B. „Unit 1 – A new school“, „Welcome to London!“). Sie stehen in `index.html` in `UNITS` (Units), `SECTION_NAMES` (eigene Kapitelüberschriften) und `SECTION_LABEL_EXTRA` (Zusatz für eingearbeitete Boxen).

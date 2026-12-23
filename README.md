# Pultwerk AG: Brauchen wir den dritten Stock noch?

<img src="assets/pultwerk_plakat.svg" alt="Plakat der Pultwerk AG: Immer ein Platz frei. Ausser am Dienstag." width="240" align="right">

Ihr seid die Assistenz der CEO der **Pultwerk AG**, eines Ingenieur- und Planungsbüros in Luzern.
240 Mitarbeitende arbeiten hybrid auf drei gemieteten Stockwerken mit 168 Arbeitsplätzen.
Feste Plätze gibt es keine: gebucht wird im Buchungstool, die Tür öffnet der Badge.

Der Mietvertrag für den 3. Stock läuft am 31. März 2027 aus. Am Freitagnachmittag sagt die CEO:

> «Bereite mir bis Montag eine Entscheidungsgrundlage vor. Eine Seite. Brauchen wir den dritten Stock noch?»

Facility sagt: «Wir sind ausgebucht.» Die CFO sagt: «Die Hälfte der Plätze steht leer.»
Die Teams sagen: «Am Dienstag findet niemand einen Platz.» Findet heraus, wer recht hat.

Das Unternehmen, alle Personen und alle Daten sind erfunden.

## Die Daten

Januar bis Mitte Dezember 2026. Alle Dateien sind CSV (Komma als Trennzeichen, UTF-8).

| Datei | Inhalt | Quellsystem |
|---|---|---|
| [teams.csv](daten/teams.csv) | Teams mit Stockwerk und Teamtag | HR |
| [mitarbeitende.csv](daten/mitarbeitende.csv) | Mitarbeitende ohne Namen: Kürzel, Team, Funktion, Pensum, Arbeitsmodell, Eintritt, Wohnort, Pendelzeit | HR |
| [arbeitsplaetze.csv](daten/arbeitsplaetze.csv) | Arbeitsplätze mit Stockwerk, Zone, Reihe, Spalte, Fenster, Bildschirme, Nähe Drucker | Facility |
| [raeume.csv](daten/raeume.csv) | Sitzungszimmer mit Plätzen und Ausstattung | Facility |
| [buchungen.csv](daten/buchungen.csv) | Platzbuchungen mit Art und Status | Buchungstool |
| [zutritte.csv](daten/zutritte.csv) | Kommen und Gehen pro Person und Tag | Badge-System |
| [raumbuchungen.csv](daten/raumbuchungen.csv) | Buchungen der Sitzungszimmer: eingeladen, vor Ort, online | Kalender |
| [tickets.csv](daten/tickets.csv) | Facility- und IT-Tickets | Ticketsystem |
| [sensoren.csv](daten/sensoren.csv) | Höchsttemperatur pro Tag und Zone | Gebäudetechnik |
| [umfrage.csv](daten/umfrage.csv) | Mitarbeitendenumfrage November 2026, anonym | Umfrage-Tool |
| [kosten.csv](daten/kosten.csv) | Fläche, Miete, Nebenkosten, Reinigung und Mietende pro Stockwerk | Finanzen |
| [kalender.csv](daten/kalender.csv) | Jeder Tag 2026: Kalenderwoche, Wochentag, Arbeitstag, Feiertag, Schulferien, Anlass | Datumstabelle |
| [orte.csv](daten/orte.csv) | Wohnorte mit PLZ, Breiten- und Längengrad | Referenzdaten |
| [kaffee.csv](daten/kaffee.csv) | Bezüge pro Kaffeemaschine (eine pro Stockwerk) und Tag | Kaffeemaschinen |

Direkt laden, zum Beispiel in Databricks oder Power BI:

```text
https://raw.githubusercontent.com/stefanko-ch/pultwerk/main/daten/<datei>.csv
```

Die Feiertage stammen aus der Liste des Kantons Luzern ([gruezi.lu.ch](https://gruezi.lu.ch/gut_zu_wissen/oeffnungszeiten_feiertage)),
die Schulferien aus dem [Ferienplan der Volksschule Luzern](https://volksschulbildung.lu.ch/syst_schulen/ss_schulsystem/ss_syst_ferien)
(für das erste Halbjahr 2026 aus dem [Ferienplan der Schule Nottwil](https://www.nottwil.ch/schule-wAssets/docs/informationen/downloads/ferienplan/ferienplan-nottwil-2025-2026.pdf), ohne Fasnachtsferien),
die Koordinaten der Postleitzahlen vom Suchdienst von [geo.admin.ch](https://www.geo.admin.ch). Die Pendelzeit ist geschätzt.

Ladet keine Daten aus eurem Unternehmen in Übungskonten. Diese Daten sind nur zum Üben da.

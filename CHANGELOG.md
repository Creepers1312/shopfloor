# Changelog

Alle nennenswerten Änderungen am Shopfloor Board. Aufbau nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
Versionen nach [Semantic Versioning](https://semver.org/lang/de/): Hauptversion bei Änderungen, die ein Eingreifen
beim Update verlangen, Nebenversion für neue Funktionen, Patch für reine Fehlerbehebungen.

Die Versionsnummer steht in `backend/package.json` (erscheint unter `/api/health` und in der Checkmk-Ausgabe) und
als `SCRIPT_VERSION` in `deploy.sh`.

## [Unveröffentlicht]

## [1.11.1] – 2026-12-03

### Behoben
- **Diagramme:** Auf breiten Bildschirmen (ab 1900 Pixel Breite) erschien das Popup beim Zeigen auf einen Tag weit
  entfernt von der Maus — je weiter rechts bzw. unten, desto weiter weg. Es steht jetzt wieder direkt daneben.
  Dasselbe galt für die Namen der Reiter in der Kopfzeile.

## [1.11.0] – 2026-12-03

### Neu
- **Mengen-Toleranz:** In den Stammdaten (Karte „Grenzwerte (Ampel)“) lässt sich einstellen, wie viel Prozent die
  produzierte Menge unter der geplanten liegen darf. Innerhalb der Toleranz ist der Tag in der Produktivität gelb
  („in Toleranz“), darunter rot; nach Plan grün, mehr als geplant dunkelgrün. Gilt für Board, TV-Modus, Bilanz und
  Monatsbericht. Standard 2 % (0 % = wie bisher, jede Unterschreitung rot).

### Behoben
- **SQIDP-Board:** Dunkelgrüne („über Plan“) und gelbe („in Toleranz“) Felder an Samstagen und Sonntagen wurden
  dunkelgrau statt in ihrer Farbe angezeigt.
- **Revisionstage in den Kennzahl-Karten** (First Pass Yield, Termintreue): Mehrere Revisionstage hintereinander
  erscheinen jetzt als ein durchgehender grauer Balken mit einer Beschriftung statt als viele schmale Streifen mit
  je einem „R“. Tage ohne Wert füllen die Lücke zwischen den Nachbarpunkten. Die Beschriftung lautet immer
  „Revision“ – waagerecht bei breiten, hochkant bei schmalen Balken.
- **Diagramm-Popups** (Werte beim Darüberfahren) wurden am Rand kleiner Diagramme abgeschnitten. Sie richten sich
  jetzt am Bildschirm aus und bleiben immer ganz sichtbar.

## [1.10.0] – 2026-12-03

### Neu
- **SQIDP-Board: Dunkelgrün = mehr produziert als geplant.** Weicht Produktivität nur ab, weil mehr als geplant
  produziert wurde (keine ungeplanten Ausfälle, keine anderen Abweichungen), ist das Feld dunkelgrün mit Haken statt
  rot. Es bleibt eine Abweichung mit Begründung, zählt in der Grünquote aber als grün. Die Monatsbilanz zählt
  grün · über Plan · gelb · rot – auch im Dashboard, TV-Modus, Tagesbericht, CSV-Export und Monatsbericht. Mehr als
  geplant zusammen mit ungeplanten Ausfällen im Grenzwert ergibt gelb statt rot.

### Geändert
- **Menge gehört jetzt zu Produktivität.** Weichen geplante und produzierte Menge voneinander ab, ist das eine
  Abweichung bei **Produktivität** statt bei Qualität. Im Huddle stehen beide Mengen im Punkt Produktivität;
  Qualität bewertet nur noch Nacharbeit und Ausschuss.
- **Neue Reihenfolge S → P → Q → I → D** überall: Huddle-Agenda, SQIDP-Board, Monatsbilanz, TV-Modus,
  Tagesbericht, Exporte und Monatsbericht. Produktivität (Mengen und Ausfälle) wird damit vor Qualität besprochen.
- Bestehende Tage werden beim ersten Öffnen durch ein Konto mit Bearbeitungsrecht automatisch umgestellt:
  Begründungen und Maßnahmen zur Mengenabweichung wandern zu Produktivität, die Board-Felder Qualität und
  Produktivität dieser Tage werden nach der neuen Regel bewertet.

### Behoben
- **Revisionstage verschwanden aus den Diagrammen,** wenn der Tag danach noch einmal über das normale
  Kennzahlen-Fenster gespeichert wurde (z. B. um den Bestand zu korrigieren). Der Tag bleibt jetzt Revisionstag,
  solange keine Menge geplant oder produziert ist. Bereits betroffene Tage: im Huddle-Kalender öffnen und erneut
  „Revision“ speichern.

## [1.9.0] – 2026-12-03

### Neu
- **Neue Version wird automatisch erkannt.** Nach einem Update (`./deploy.sh`, neu gebaute Container) merken offene
  Seiten – Huddle-PC, TV, Tablets – innerhalb weniger Minuten, dass eine neue Fassung installiert ist. Es erscheint
  der Hinweis „Neue Version installiert“ mit „Jetzt neu laden“. Der TV-Modus lädt sofort selbst neu; sonst wird
  automatisch neu geladen, wenn der Tab wieder in den Vordergrund kommt oder 10 Minuten niemand etwas getan hat –
  aber nie, solange ein Fenster offen ist oder noch gespeichert wird. Strg+F5 ist danach nicht mehr nötig
  (einmalig noch nach diesem Update).

### Geändert
- **Begriffe „Maßnahme“ und „Abweichung“ getrennt:** Die PDCA-Seite heißt jetzt „Maßnahmen“ (Maßnahmen entstehen aus
  Abweichungen), der Knopf „+ Neue Maßnahme“, das Fenster „Neue Maßnahme“ bzw. „Maßnahme bearbeiten“, im
  Tagesbericht „Offene Maßnahmen“. Wo eine Abweichung von Hand erfasst wird (SQIDP-Board, Abweichungs-Tracking,
  Huddle), heißt das Fenster „Abweichung erfassen“. Anwenderdoku angepasst.
- Bilder der Anwenderdoku werden nur noch eine Stunde zwischengespeichert, damit neue Bilder nach Updates ankommen.

## [1.8.0] – 2026-12-03

### Neu
- **SQIDP-Board: Gelb = Abweichung in Toleranz.** Liegt bei Qualität nur Ausschuss innerhalb der Toleranz bzw. bei
  Produktivität nur ungeplante Ausfälle innerhalb des Grenzwerts vor (Stammdaten → Grenzwerte), ist die Zelle gelb
  statt rot. Die Monatsbilanz im Board und im Dashboard zählt grün · gelb · rot; die Grünquote bleibt der Anteil
  grüner Tage. Auch TV-Modus, Tagesbericht, CSV-Export und Monatsbericht zeigen „in Toleranz“. Gelbe Tage bleiben
  Abweichungen mit Begründungspflicht; Mengenabweichung, Nacharbeit oder von Hand erfasste Abweichungen bleiben rot.
- **Revisionstage in den Diagrammen:** Alle Verlaufsdiagramme (Kennzahl-Karten, Detail-Diagramme, eigene Widgets)
  zeigen Revisionstage als grauen Balken; aufeinanderfolgende Tage werden zusammengefasst, vorgemerkte künftige
  Revisionen sind gestrichelt. Legende „Revision“ und Hinweis im Tooltip.

### Geändert
- **Huddle-Timer:** Beim Beginn eines Huddles (Tag im Kalender gewählt) fragt ein Fenster, ob die Huddle-Zeit zu
  zählen beginnen soll — „Timer starten“ oder „Ohne Timer“. Läuft die Uhr bereits, entfällt die Frage.

## [1.7.0] – 2026-11-30

### Neu
- **Künftige Tage planen:** Im Huddle-Kalender lassen sich die nächsten drei Monate anklicken. Im Fenster „Planung“
  werden geplante Menge, geplante Stillstände je Art mit Begründung, fällige Aufträge, Inventory-Grenzwert und eine
  Notiz eingetragen oder ein Revisionstag vorgemerkt. Geplante Tage sind im Kalender gestrichelt mit „PLAN“ markiert.
  Am Tag selbst ist das Kennzahlen-Fenster mit den Planwerten vorausgefüllt, die Begründungen geplanter Stillstände
  werden übernommen, und bei einem vorgemerkten Revisionstag wird gleich die Revisions-Erfassung angeboten.
  Planwerte zählen nicht in Kennzahlen, Grünquoten, Abweichungen, Board, Monatsbericht oder TV-Modus.
- Die Teil-Wiederherstellung übernimmt Planwerte als Teil des jeweiligen Tages; Tage nur mit Planwerten stehen in der
  Einzelauswahl als „nur Planwerte“.

## [1.6.0] – 2026-11-26

### Neu
- **Wiederherstellung mit Auswahl und einzelnen Datensätzen:** Beim Zurückspielen einer Sicherung zeigt ein Fenster,
  was sie enthält. Sie wählen ganze Teile (Tageswerte & Huddle, Abweichungen & Maßnahmen, Stammdaten, Benutzerkonten,
  Dashboards) oder über „Einzeln auswählen …“ bestimmte Tage, Abweichungen, Konten und Dashboards — z. B. nur eine
  versehentlich gelöschte Maßnahme. Eine Vorschau zeigt vorher, was ersetzt, neu angelegt oder entfernt wird, und
  weist auf Zusammenhänge hin; erst danach lässt sich wiederherstellen. Konflikte (z. B. Kontoname schon vergeben)
  brechen ohne Änderung ab. Vorher wird wie bisher automatisch der aktuelle Stand gesichert.
- **Monatsbericht per E-Mail (automatisch):** Unter Einstellungen → E-Mail-Versand lässt sich ein Monatsbericht
  einrichten. Der Server schickt am eingestellten Tag (1–28, mit Uhrzeit) eine Übersicht des Vormonats an einen
  eigenen Verteiler: OEE, First Pass Yield, Termintreue mit Vormonatsvergleich, SQIDP-Grünquote, Produktion,
  Ausfälle je Art, Arbeitssicherheit und Maßnahmen — mit Ampelfarben. Mit Vorschau, „Probe an mich“, „Jetzt an
  Verteiler senden“ und Anzeige des letzten Versands; bei Fehlern stündlicher neuer Versuch.
- **Profilbild:** Unter „Mein Konto“ lässt sich ein Foto hochladen (JPEG, PNG oder WebP). Es wird im Browser
  quadratisch zugeschnitten und verkleinert und erscheint oben rechts und in der Benutzerverwaltung. Teamleitung
  und Administration können unpassende Bilder entfernen („Bild entfernen“). Profilbilder sind in den Sicherungen
  enthalten und werden beim Löschen eines Kontos mit entfernt.
- **Grenzwerte (Ampel) in den Stammdaten:** Ausschuss-Toleranz in % der produzierten Menge (Standard 2 %) und
  ungeplante Ausfälle in Stunden je Tag (Standard 1,5 h). Bis zum Grenzwert werden die Werte gelb, darüber rot
  markiert — im Dashboard, im Tagesbericht, im Kennzahlen-Fenster des Huddles und im TV-Modus.
- **SQIDP-Board: Abweichungen im Tagesfenster:** Ein Klick auf eine Zelle zeigt jetzt alle Abweichungen des Tages
  in dieser Kategorie mit Begründung (fehlende Begründungen hervorgehoben) sowie geplante Stillstände — nicht mehr
  nur die Maßnahmen.

### Geändert
- **„Mein Konto“ aufgeräumt:** Die Passwortfelder erscheinen erst nach einem Klick auf „Passwort ändern …“.
  Nach dem bisherigen Passwort wird nur gefragt, wenn E-Mail oder Passwort geändert werden; wer nur die
  Darstellung umstellt, schließt das Fenster einfach.

### Entfernt
- Tagesbericht: Knopf „Per E-Mail senden“ (Bericht als Text im eigenen E-Mail-Programm) — für den Versand gibt es
  den automatischen Monatsbericht; der Tagesbericht bleibt als Ansicht und PDF.

### Behoben
- Eigene Dashboards hängen jetzt am Anmeldenamen statt am Anzeigenamen; ändert sich der Anmeldename, ziehen die
  Dashboards automatisch mit. Vorhandene Dashboards werden beim Update automatisch umgestellt.

## [1.5.0] – 2026-11-25

### Neu
- **Messbereich selbst angeben:** Beim Bearbeiten eines Diagramms (und der Karten First Pass Yield und
  Termintreue) gibt es neben „Automatisch“ und „0–100 %“ die Option „Selbst angeben“ mit „von“ und „bis“ je
  Achse. Leere Grenzen werden automatisch bestimmt.
- **Helle oder dunkle Darstellung wählbar:** Unter „Mein Konto“ (Klick auf den eigenen Namen oben rechts) gibt es
  „Automatisch“ (wie das Gerät), „Hell“ und „Dunkel“. Die Wahl gilt sofort und wird je Konto auf dem Gerät
  gespeichert; „Mein Konto“ ist dafür jetzt auch im lokalen Testmodus erreichbar.

### Geändert
- Bei Bestandswerten (Inventory, Inventory-Grenzwert) zeigen die Diagramme keinen Durchschnitt mehr, nur den
  aktuellen Stand.

## [1.4.0] – 2026-11-24

### Neu
- **TV-Modus neu für den Hallenmonitor:** vier automatisch wechselnde Seiten in großer Schrift und
  Alltagssprache — „Auf einen Blick“ (Tage ohne Unfall, SQIDP-Status, produziert gegenüber Plan, Ausschuss,
  Stillstand, pünktliche Lieferungen), „Monat“ (SQIDP-Board), „Kennzahlen“ (mit Verlauf und Erklärung) und
  „Abweichungen & Maßnahmen“ (Begründungen, wer macht was bis wann). Hinweis auf den nächsten Huddle (blinkt
  während des Huddles), dunkle oder helle Darstellung, Vollbild-Knopf, Pause; die Bedienleiste erscheint nur bei
  Mausbewegung oder Berührung. Der Bildschirm bleibt an, und um Mitternacht aktualisiert sich die Anzeige von selbst.
- **Höhe der Diagrammachse wählbar:** Diagramme sowie die Karten First Pass Yield und Termintreue lassen sich auf
  „Automatisch“ (Achse passt sich den Werten an) oder „Fest: 0–100 %“ stellen — beim Hinzufügen oder über ✎ im
  Anpassen-Modus. Bei fester Achse beginnen andere Einheiten (t, h) bei 0.

### Geändert
- **Anwenderdoku komplett überarbeitet:** 25 Themen in fünf Gruppen (Grundlagen, Täglicher Ablauf, Auswertung,
  Regeln & Kennzahlen, Verwaltung) mit Bildschirmfotos, Prozessabläufen (z. B. Daily Huddle, Abweichung begründen,
  PDCA) und Schritt-für-Schritt-Anleitungen. Neu sind Themenliste mit Suche, Blättern zum nächsten Thema und
  Vergrößern der Bilder per Klick.
- **Dashboards übersichtlicher:** Die Dashboard-Knöpfe sind in die Kopfzeile neben „Datensicherung“,
  „CSV-Export“ und „Huddle starten“ gewandert. Ein Knopf mit dem Namen des aktuellen Dashboards öffnet ein Menü:
  oben alle Dashboards zum Wechseln (Standard, Öffentlich, Privat), darunter „Dashboard anpassen“, „Kopie
  erstellen“, „Einstellungen“ und „Neues Dashboard“. Beim Anpassen erscheint eine eigene, hervorgehobene Leiste
  mit „+ Widget hinzufügen“, „Ursprüngliches Layout“ und „Fertig“.

### Behoben
- In den Einstellungen überlagerte die Seitenleiste auf schmalen Bildschirmen beim Scrollen den Inhalt.
- Die Zeitraum-Auswahl im Dashboard ragte auf schmalen Bildschirmen (Handy) über den Rand hinaus.

## [1.3.0] – 2026-11-24

### Neu
- **Dashboard-Liste:** Auswahl mehrerer Dashboards im Dashboard. Jede Person kann eigene Dashboards anlegen —
  **privat** (nur für sich) oder **öffentlich** (für alle sichtbar) —, leer oder als Kopie eines bestehenden
  („Kopie erstellen“). Öffentliche Dashboards ändern und löschen nur Ersteller:in und Administration. Das zuletzt
  gewählte Dashboard bleibt je Konto gespeichert.
- **Versionsanzeige:** Die installierte Version steht auf der Anmeldeseite, in den Einstellungen unter „Hilfe“
  und bei „Datenbank & Sicherung“.

### Geändert
- **Standard-Dashboards:** Das bisherige Dashboard heißt „Standard“ und ist für alle gleich; anpassen dürfen es
  Teamleitung und Administration („Ursprüngliches Layout“ setzt es zurück).
- **Detaillierte Auswertung** ist jetzt ein auswählbares Standard-Dashboard statt eines eigenen Vollbilds; der
  bisherige Knopf entfällt.
- Bisherige persönliche Layouts werden beim Update automatisch als private Dashboards „Mein Dashboard“ bzw.
  „Meine Auswertung“ übernommen und vorausgewählt.
- Sicherungen enthalten zusätzlich die Dashboards.

## [1.2.0] – 2026-11-24

### Neu
- **Revisionstag im Huddle:** Knopf „Revision“ (im Huddle und im Kennzahlen-Fenster) öffnet ein vereinfachtes
  Fenster nur mit Sicherheit, Inventory und Lieferung. Geplante Produktionsausfälle werden auf 24 h gesetzt (Art
  wählbar, Begründung „Revision“ vorbelegt), alle übrigen Produktions- und Ausfallwerte auf 0. Abweichungen bei
  Sicherheit, Inventory oder Lieferung verlangen die Begründung direkt im Fenster; danach sind alle Punkte
  besprochen. Revisionstage tragen im Huddle-Kalender ein „R“.
- **Alle Huddle-Werte als Widgets:** zusätzlich Technische Anlagenverfügbarkeit, Laufzeit, Gutmenge 1. Durchlauf
  und die acht Ausfallarten (ungeplant/geplant × Personen, Technisch, Organisatorisch, Rüsten) — als Kachel und
  im Diagramm, Auswahl nach Einheiten gruppiert.
- **Multigraph mit zwei Einheiten:** bis zu fünf Werte mit linker und rechter Achse (eigene Skala und Einheit);
  Legende und Tooltip nennen die Einheit je Wert.
- `CHANGELOG.md` eingeführt; Projektnotizen für künftige Arbeiten in `CLAUDE.md`.

### Geändert
- **Dashboard-Widgets passen ihren Inhalt der Größe an:** Die Verlaufslinie der Kennzahl-Karten wird in der
  echten Fläche gezeichnet, der OEE-Ring wächst mit, Diagramme blenden bei wenig Platz erst Ø/Min/Max und dann die
  Legende aus, die Monatsbilanz bleibt eine Reihe. Kein Scrollen und kein Abschneiden mehr.
- „Besprochen“ gilt im Huddle nur noch, solange alle Abweichungen und geplanten Stillstände begründet sind.
  Punkte mit fehlender Begründung zeigen gelb „Begründung fehlt“ statt grün.
- Diagrammachsen zeigen keine negativen Werte mehr, wenn es keine negativen Werte gibt.

### Behoben
- Wurde im Huddle eine Begründung gelöscht, blieb der Punkt „✓ Besprochen“ (grün). Jetzt wird der Haken
  entfernt; nach dem Nachtragen muss der Punkt erneut abgehakt werden.
- Bei Ausfällen, die nach Art erfasst wurden, fehlten die Summen „Ungeplante/Geplante Produktionsausfälle“ in
  Diagrammen, Kacheln, TV-Modus und Tagesbericht.
- Kennzahl-Karten liefen bei breiten Widgets nach unten über (z. B. auf 1920-px-Bildschirmen); schmale
  Diagramm-Widgets wurden unten abgeschnitten; die Monatsbilanz lief in kleinen Größen über.

## [1.1.0] – 2026-11-12

### Neu
- **Konten mit Anmeldename und E-Mail;** Anmeldung mit Anmeldename oder E-Mail. Bestehende Konten erhalten beim
  Update automatisch einen Anmeldenamen aus dem Namen. (#7)
- **„Passwort vergessen“:** einmaliger Link per E-Mail (gültig `RESET_LINK_MINUTES`), ohne Mailserver eine Anfrage
  an die Administration; „Mein Konto“ für eigene E-Mail und Passwort. (#7)
- **Sicherungen:** Download in der Oberfläche, Kopie auf eine SMB-Freigabe (in der Oberfläche einstellbar,
  Passwort verschlüsselt), Dateien im Sicherungsordner erscheinen in der Liste und lassen sich wiederherstellen. (#8)
- **Checkmk-Überwachung:** Local Check mit den Diensten „Shopfloor Board“, „Shopfloor Backup“ und
  „Shopfloor Backup SMB“ (`./deploy.sh checkmk`). (#8)
- **E-Mail-Versand in der Oberfläche einstellbar** (Mailserver, Absender, verschlüsseltes Passwort, „Verbindung
  testen“, „Test-E-Mail senden“); `SMTP_*` aus der `.env` sind nur noch Startwerte. (#9)
- **Berechtigung „Teamleitung“:** Stammdaten und Benutzerverwaltung ohne Administrator-Konten; E-Mail-Versand,
  Sicherungen und Sicherheitsprotokoll bleiben der Administration vorbehalten. (#10)
- **E-Mails als HTML** mit Logo, Linienname und Textfassung. (#11)

### Geändert
- Backend aufgeteilt (`routes/`, `http.js`), gemeinsame Verschlüsselung für gespeicherte Zugangsdaten
  (`APP_SECRET`, erzeugt `deploy.sh`). (#9)
- Kopfzeile ohne „Datenbank verbunden“ — erscheint nur noch bei Speicherproblemen. (#8)

### Behoben
- Die Liste der Sicherungen blieb in der Oberfläche immer leer, daher war auch „Herunterladen“ nicht sichtbar. (#8)

## [1.0.0] – 2026-11-11

### Neu
- **Abweichungs-Tracking** mit Zeitraumfilter (Tag, Arbeitswoche, Monat, Jahr, Zeitraum), Kategorie-/Arten-Filter,
  Summen und Stichwortsuche. (#1)
- **Kennzahlen:** First Pass Yield getrennt von Nacharbeit und Ausschuss, Fakturierte Menge, Inventory-Grenzwert
  als Vorgabe in den Stammdaten. (#1)
- **Huddle:** Pause, „Huddle ENDE“ (springt ins Dashboard), geplante Stillstände begründungspflichtig,
  Sicherheitsauswahl (Kein Unfall – Beinahe-Unfall – Nicht meldepflichtiger – Meldepflichtiger Unfall),
  „Besprochen“ wird bei geänderten Werten zurückgesetzt. (#1)
- „Aktuelle Arbeitswoche“ in allen Zeitraum-Auswahlen; anpassbare Widgets auch in der Detaillierten Auswertung;
  Stichwortsuche bei den Maßnahmen. (#1)
- **Sicherheit:** Content-Security-Policy, sichere Sitzungen, Login-Bremse, Sicherheitsprotokoll, gehärtete
  Container. (#1)
- **deploy.sh** installiert Docker bei Bedarf, Betriebsarten `port` und `proxy` (Nginx Proxy Manager), `.env`
  als einzige Quelle der Einstellungen. (#1)
- Favicon aus dem Firmenlogo. (#6)

### Geändert
- Am Server startet das Board leer (Testdaten nur ohne Server). Kopfzeile anklickbar (Datum → Huddle),
  Menü mit fester Breite. (#6)

## [0.1.0] – 2026-11-06

### Neu
- Erste Version des Shopfloor Boards (SQIDP-Board, Dashboard, Maßnahmen, Huddle, Tagesbericht) und
  Docker-Compose-Stack mit API, PostgreSQL und Deploy-Skript.

[Unveröffentlicht]: https://github.com/Creepers1312/shopfloor/compare/v1.11.1...HEAD
[1.11.1]: https://github.com/Creepers1312/shopfloor/compare/v1.11.0...v1.11.1
[1.11.0]: https://github.com/Creepers1312/shopfloor/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/Creepers1312/shopfloor/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/Creepers1312/shopfloor/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/Creepers1312/shopfloor/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/Creepers1312/shopfloor/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/Creepers1312/shopfloor/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/Creepers1312/shopfloor/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/Creepers1312/shopfloor/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/Creepers1312/shopfloor/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Creepers1312/shopfloor/compare/5b2d566...v1.2.0
[1.1.0]: https://github.com/Creepers1312/shopfloor/compare/856e513...5b2d566
[1.0.0]: https://github.com/Creepers1312/shopfloor/compare/fd36899...856e513
[0.1.0]: https://github.com/Creepers1312/shopfloor/commit/fd36899

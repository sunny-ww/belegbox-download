# BelegBox

Gemeinsame Ausgaben zu zweit oder als Familie mit bis zu fünf Personen abrechnen: Belege unterwegs mit iPhone oder iPad erfassen, am Mac prüfen und abrechnen. Ohne Abo, ohne Konto, ohne Werbung.

![Übersicht](screenshots/uebersicht.png)

## Mac, iPhone und iPad Hand in Hand

1. **Unterwegs erfassen:** Beleg mit iPhone oder iPad fotografieren oder aus einer anderen App über „Teilen“ an BelegBox geben.
2. **Verschlüsselt übertragen:** Der Beleg geht über euer iCloud Drive oder eure Nextcloud an den Mac.
3. **Am Mac abrechnen:** Beleg prüfen, übernehmen und den Monat abschließen.
4. **Überall nachsehen:** iPhone und iPad zeigen gemeinsame Umsätze und wer wem wie viel schuldet.

Jede Person nutzt ihre eigenen Geräte.

**Wer sieht was:** Belege, die mehr als eine Person betreffen, sehen alle. Verborgen bleiben nur ganz private Belege, also was jemand selbst bezahlt und allein trägt. Macs mit vollem Zugang sehen alles, auch die privaten Belege aller Personen.

Die App für iPhone und iPad ist fertig und wird gerade abschließend getestet. Danach wird sie veröffentlicht. Der Mac funktioniert auch ohne sie.

## Funktionen

- Zwei bis fünf Personen, mit Anteilen als Verhältnis oder in Prozent; einzelne Ausgaben können auch nur einen Teil der Familie betreffen
- Ausgleich mit möglichst wenigen Überweisungen
- Personen kommen ab einem offenen Monat dazu oder treten aus; frühere Monate bleiben unverändert
- Eigene Farbe für jede Person, am Mac aus zehn Farben wählbar
- Ausgaben, Rückerstattungen und Stornos erfassen und nach eurer Quote aufteilen; am Monatsende steht fest, wer wem wie viel überweist
- PDF, Fotos, Bildschirmfotos aus dem Bankprogramm, CSV und Excel einlesen, mit Texterkennung auf dem Mac und Prüfung vor der Übernahme
- Hinweise auf mögliche Doppelbuchungen
- Private und gemeinsame Belege, auf Wunsch ein eingeschränkter Zugang für die Macs der anderen Personen
- Monatsabschluss, Auswertungen und Export als Excel-Datei, CSV oder Archiv
- Datenbank, Belege und Sicherungen verschlüsselt, mit Passwort und auf Wunsch Touch ID
- Abgleich zwischen Macs, iPhones und iPads über iCloud Drive oder Nextcloud, Ende zu Ende verschlüsselt

![Umsätze](screenshots/umsaetze.png)

![Auswertung](screenshots/auswertung.png)

## Installieren

Voraussetzung ist ein Mac mit Apple-Chip (M1 oder neuer) und macOS 15 oder neuer. Auf Macs mit Intel-Prozessor läuft BelegBox nicht.

1. Unter [Releases](https://github.com/sunny-ww/belegbox-download/releases/latest) die Datei `BelegBox-….dmg` laden und öffnen.
2. BelegBox nach *Programme* ziehen und von dort starten.
3. Passwort festlegen und den Wiederherstellungscode sicher aufbewahren. **Ohne Passwort und Code sind die Daten verloren**, auch der Herausgeber kann sie nicht wiederherstellen.
4. Neuen Haushalt einrichten und Namen und Aufteilung eintragen. Läuft BelegBox schon auf einem anderen Mac, stattdessen mit dem vorhandenen Haushalt verbinden.

Die App ist signiert und von Apple geprüft. Wer den Download zusätzlich selbst prüfen möchte, vergleicht die Prüfsumme aus den Versionshinweisen mit der Ausgabe dieses Befehls im Terminal:

    shasum -a 256 ~/Downloads/BelegBox-*.dmg

Alles Weitere steht im [Benutzerhandbuch](Benutzerhandbuch.md).

**Updates:** *BelegBox → Nach Updates suchen …* oder *Einstellungen → Updates*. Dort lässt sich auch eine automatische Suche einschalten (täglich, wöchentlich oder monatlich); ab Werk ist sie aus. Bei mehreren Macs bitte alle zusammen aktualisieren.

**Von 1.0 auf 1.1:** Lege vorher eine Sicherung an. Der erste Start stellt die Datenbank um, danach öffnet Version 1.0 sie nicht mehr. Bevor ihr eine dritte Person anlegt, müssen alle Geräte Version 1.1 haben und abgeglichen sein. Das lässt sich nicht rückgängig machen. Die Schritte stehen im [Benutzerhandbuch](Benutzerhandbuch.md#von-version-10-umsteigen).

## Vor dem Einsatz

- BelegBox löst keine Überweisungen aus und ist keine Buchhaltung.

## Fragen und Fehler

Fragen, Fehler und Wünsche bitte als [Issue](https://github.com/sunny-ww/belegbox-download/issues) melden. Issues sind öffentlich: bitte keine Belege, Beträge, Namen oder Kontodaten hineinschreiben und auf Bildern unkenntlich machen.

## Datenschutz

- Alle Daten liegen verschlüsselt auf deinen Geräten. Der Herausgeber erhält keine Daten: kein Konto, keine Nutzungsstatistik, keine Fehlerberichte.
- Ins Internet geht BelegBox nur dafür:
  - **Updates**, wenn du danach suchst oder die automatische Suche einschaltest: Anfrage an GitHub, das dabei deine IP-Adresse sieht.
  - **Abgleich**, wenn du ihn einrichtest: über dein iCloud Drive oder deine Nextcloud. Dort liegen nur verschlüsselte Daten; Anzahl, Größe und Zeitpunkte der Dateien bleiben für den Anbieter sichtbar.
- Exporte sind nicht verschlüsselt.

Hier liegen nur die fertigen Programme, kein Quellcode. Die Bilder zeigen Beispieldaten.

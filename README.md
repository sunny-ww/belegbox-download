# BelegBox

Gemeinsame Ausgaben zu zweit abrechnen, direkt auf dem Mac. Ohne Abo, ohne Konto, ohne Werbung.

![Übersicht](screenshots/uebersicht.png)

## Funktionen

- Ausgaben, Rückerstattungen und Stornos erfassen und nach eurer Quote aufteilen; am Monatsende steht fest, wer wem wie viel überweist
- PDF, Fotos, Bildschirmfotos aus dem Bankprogramm, CSV und Excel einlesen, mit Texterkennung auf dem Mac und Prüfung vor der Übernahme
- Hinweise auf mögliche Doppelbuchungen
- Private und gemeinsame Belege, auf Wunsch ein eingeschränkter Zugang für den Mac der anderen Person
- Monatsabschluss, Auswertungen und Export als Excel-Datei, CSV oder Archiv
- Datenbank, Belege und Sicherungen verschlüsselt, mit Passwort und auf Wunsch Touch ID
- Abgleich zwischen mehreren Macs über iCloud Drive oder Nextcloud, Ende zu Ende verschlüsselt

![Umsätze](screenshots/umsaetze.png)

![Auswertung](screenshots/auswertung.png)

## Installieren

Voraussetzung ist macOS 15 oder neuer.

1. Unter [Releases](../../releases/latest) die Datei `BelegBox-….dmg` laden und öffnen.
2. BelegBox nach *Programme* ziehen und von dort starten.
3. Passwort festlegen und den Wiederherstellungscode sicher aufbewahren. **Ohne Passwort und Code sind die Daten verloren**, auch der Herausgeber kann sie nicht wiederherstellen.
4. Namen und Aufteilung eintragen.

Die App ist signiert und von Apple geprüft. Alles Weitere steht im [Benutzerhandbuch](Benutzerhandbuch.md).

**Updates:** *BelegBox → Nach Updates suchen …* oder *Einstellungen → Updates*. Dort lässt sich auch eine automatische Suche einschalten (täglich, wöchentlich oder monatlich); ab Werk ist sie aus. Bei mehreren Macs bitte alle zusammen aktualisieren.

## Vor dem Einsatz

- BelegBox ist neu. Der Abgleich ist mit automatischen Tests geprüft, aber noch kaum mit mehreren echten Geräten und echten Cloud-Konten. Lege regelmäßig eine Sicherung an einem anderen Ort an.
- Eine App für iPhone und iPad ist in Vorbereitung.
- BelegBox löst keine Überweisungen aus und ist keine Buchhaltung.

## Datenschutz

- Alle Daten liegen verschlüsselt auf deinem Mac. Der Herausgeber erhält keine Daten: kein Konto, keine Nutzungsstatistik, keine Fehlerberichte.
- Ins Internet geht BelegBox nur dafür:
  - **Updates**, wenn du danach suchst oder die automatische Suche einschaltest: Anfrage an GitHub, das dabei deine IP-Adresse sieht.
  - **Abgleich**, wenn du ihn einrichtest: über dein iCloud Drive oder deine Nextcloud. Dort liegen nur verschlüsselte Daten; Anzahl, Größe und Zeitpunkte der Dateien bleiben für den Anbieter sichtbar.
- Exporte sind nicht verschlüsselt.

Hier liegen nur die fertigen Programme, kein Quellcode. Die Bilder zeigen Beispieldaten.

# BelegBox

[English](#english) · [Français](#français) · [Español](#español) · [Italiano](#italiano) · [Türkçe](#türkçe) · [Polski](#polski) · [Nederlands](#nederlands)

Gemeinsame Ausgaben zu zweit oder als Familie mit bis zu fünf Personen abrechnen: Belege unterwegs mit iPhone oder iPad erfassen, am Mac prüfen und abrechnen. Ohne Abo, ohne Konto, ohne Werbung.

![Übersicht](screenshots/uebersicht.png)

## Mac, iPhone und iPad Hand in Hand

1. **Unterwegs erfassen:** Beleg mit iPhone oder iPad fotografieren oder aus einer anderen App über „Teilen“ an BelegBox geben.
2. **Verschlüsselt übertragen:** Der Beleg geht über euer iCloud Drive oder eure Nextcloud an den Mac.
3. **Am Mac abrechnen:** Beleg prüfen, übernehmen und den Monat abschließen.
4. **Überall nachsehen:** iPhone und iPad zeigen gemeinsame Umsätze und wer wem wie viel schuldet.

Jede Person nutzt ihre eigenen Geräte.

**Wer sieht was:** Belege, die mehr als eine Person betreffen, sehen alle. Ganz verborgen bleiben private Belege, also was jemand selbst bezahlt und allein trägt. Ist ein Beleg nur zum Teil privat, zeigen iPhone und iPad nur den gemeinsamen Teil. Ein Mac mit eingeschränktem Zugang zeigt Händler, Datum und alle Beträge, aber nicht, was privat war, und nicht das Original. Das gilt, sobald alle Macs mit vollem Zugang Version 1.2 haben. Macs mit vollem Zugang sehen alles, auch die privaten Belege aller Personen.

Die App für iPhone und iPad ist fertig und wird gerade abschließend getestet. Danach wird sie veröffentlicht. Der Mac funktioniert auch ohne sie.

## Funktionen

- Zwei bis fünf Personen, mit Anteilen als Verhältnis oder in Prozent; einzelne Ausgaben können auch nur einen Teil der Familie betreffen
- Ausgleich mit möglichst wenigen Überweisungen, auf Wunsch mit Giro-Code für die Banking-App; BelegBox überweist nichts selbst
- Personen kommen ab einem offenen Monat dazu oder treten aus; frühere Monate bleiben unverändert
- Eigene Farbe für jede Person, am Mac aus zehn Farben wählbar
- Ausgaben, Rückerstattungen und Stornos erfassen und nach eurer Quote aufteilen; am Monatsende steht fest, wer wem wie viel überweist
- PDF, Fotos, Bildschirmfotos aus dem Bankprogramm, CSV und Excel einlesen, mit Texterkennung auf dem Mac und Prüfung vor der Übernahme; Belege in acht Sprachen, am genauesten auf Deutsch
- Kosten je Person: wer was bezahlt hat und wie viel jede Person insgesamt trägt
- Euro oder eine andere Währung mit zwei Nachkommastellen für den ganzen Haushalt; BelegBox rechnet nie um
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

Alles Weitere steht im [Benutzerhandbuch](Benutzerhandbuch.md), auch auf [Englisch](docs/en/Benutzerhandbuch.md).

**Updates:** *BelegBox → Nach Updates suchen …* oder *Einstellungen → Updates*. Dort lässt sich auch eine automatische Suche einschalten (täglich, wöchentlich oder monatlich); ab Werk ist sie aus. Bei mehreren Macs bitte alle zusammen aktualisieren.

**Auf 1.2.1:** Aktualisiert alle Macs, iPhones und iPads zusammen, sonst zeigen sie weiter verschiedene Gesamtausgaben. Aktualisiert vor allem Macs mit eingeschränktem Zugang bald: 1.2.1 schließt dort mehrere Lücken beim Schutz privater Angaben.

**Von 1.1 oder älter:** Aktualisiert alle Macs, iPhones und iPads zusammen. Legt vorher eine Sicherung an und sorgt für genügend freien Speicherplatz. Der erste Start am Mac stellt die Datenbank um, danach öffnen ältere Versionen sie nicht mehr. Hinterlegt eine IBAN erst, wenn alle Geräte 1.2 haben. Die Schritte stehen im [Benutzerhandbuch](Benutzerhandbuch.md#auf-version-12-umsteigen).

**Von 1.0:** Bevor ihr eine dritte Person anlegt, müssen alle Geräte mindestens Version 1.1 haben und abgeglichen sein. Das lässt sich nicht rückgängig machen, siehe [Benutzerhandbuch](Benutzerhandbuch.md#von-version-10-umsteigen).

## Vor dem Einsatz

- BelegBox löst keine Überweisungen aus und ist keine Buchhaltung.

## Sprachen

BelegBox gibt es auf Deutsch, Englisch, Französisch, Spanisch, Italienisch, Türkisch, Polnisch und Niederländisch. Alle Sprachen außer Deutsch wurden durch KI erzeugt und nicht von Muttersprachlern geprüft. Hast du einen Fehler gefunden? Bitte melde ihn als [Issue](https://github.com/sunny-ww/belegbox-download/issues). Issues sind öffentlich: Bitte keine echten Namen, Beträge, Belege oder Kontodaten angeben.

Umschalten: *Einstellungen → Sprache*. Dort legst du auch fest, in welchen Sprachen BelegBox Belege liest. Am genauesten ist die Erkennung bei deutschen Belegen; bei anderen prüfe bitte Betrag, Datum und Händler.

### English

**Languages:** BelegBox is available in German, English, French, Spanish, Italian, Turkish, Polish and Dutch. All languages except German were generated by AI and have not been checked by native speakers. Found a mistake? Please report it as an [issue](https://github.com/sunny-ww/belegbox-download/issues). Issues are public: please do not include real names, amounts, receipts or account details. There is also an [English user guide](docs/en/Benutzerhandbuch.md).

### Français

**Langues :** BelegBox est disponible en allemand, anglais, français, espagnol, italien, turc, polonais et néerlandais. Toutes les langues sauf l’allemand ont été générées par une IA et n’ont pas été relues par des personnes dont c’est la langue maternelle. Vous avez trouvé une erreur ? Merci de la signaler dans une [issue](https://github.com/sunny-ww/belegbox-download/issues). Les issues sont publiques : n’indiquez aucun nom, montant, justificatif ni donnée bancaire réels.

### Español

**Idiomas:** BelegBox está disponible en alemán, inglés, francés, español, italiano, turco, polaco y neerlandés. Todos los idiomas excepto el alemán se han generado con IA y no han sido revisados por hablantes nativos. ¿Has encontrado un error? Comunícalo en una [issue](https://github.com/sunny-ww/belegbox-download/issues). Las issues son públicas: no incluyas nombres, importes, recibos ni datos bancarios reales.

### Italiano

**Lingue:** BelegBox è disponibile in tedesco, inglese, francese, spagnolo, italiano, turco, polacco e olandese. Tutte le lingue tranne il tedesco sono state generate dall’IA e non sono state controllate da madrelingua. Hai trovato un errore? Segnalalo con una [issue](https://github.com/sunny-ww/belegbox-download/issues). Le issue sono pubbliche: non inserire nomi, importi, ricevute o dati bancari reali.

### Türkçe

**Diller:** BelegBox Almanca, İngilizce, Fransızca, İspanyolca, İtalyanca, Türkçe, Lehçe ve Felemenkçe olarak kullanılabilir. Almanca dışındaki tüm diller yapay zekâ ile oluşturuldu ve ana dili bu diller olan kişilerce kontrol edilmedi. Bir hata mı buldunuz? Lütfen bir [issue](https://github.com/sunny-ww/belegbox-download/issues) açarak bildirin. Issue kayıtları herkese açıktır: Lütfen gerçek ad, tutar, belge veya hesap bilgisi yazmayın.

### Polski

**Języki:** BelegBox jest dostępny po niemiecku, angielsku, francusku, hiszpańsku, włosku, turecku, polsku i niderlandzku. Wszystkie języki oprócz niemieckiego zostały wygenerowane przez AI i nie zostały sprawdzone przez rodzimych użytkowników tych języków. Widzisz błąd? Zgłoś go jako [issue](https://github.com/sunny-ww/belegbox-download/issues). Zgłoszenia są publiczne: nie podawaj prawdziwych imion i nazwisk, kwot, dowodów zakupu ani danych konta.

### Nederlands

**Talen:** BelegBox is beschikbaar in het Duits, Engels, Frans, Spaans, Italiaans, Turks, Pools en Nederlands. Alle talen behalve Duits zijn door AI gemaakt en niet door moedertaalsprekers gecontroleerd. Heb je een fout gevonden? Meld die als [issue](https://github.com/sunny-ww/belegbox-download/issues). Issues zijn openbaar: vermeld geen echte namen, bedragen, bonnen of rekeninggegevens.

## Fragen und Fehler

Fragen, Fehler und Wünsche bitte als [Issue](https://github.com/sunny-ww/belegbox-download/issues) melden. Issues sind öffentlich: bitte keine Belege, Beträge, Namen oder Kontodaten hineinschreiben und auf Bildern unkenntlich machen. Für Fehler in Übersetzungen gibt es ein eigenes [Formular](https://github.com/sunny-ww/belegbox-download/issues/new?template=uebersetzungsfehler.yml).

## Datenschutz

- Alle Daten liegen verschlüsselt auf deinen Geräten. Der Herausgeber erhält keine Daten: kein Konto, keine Nutzungsstatistik, keine Fehlerberichte.
- Ins Internet geht BelegBox nur dafür:
  - **Updates**, wenn du danach suchst oder die automatische Suche einschaltest: Anfrage an GitHub, das dabei deine IP-Adresse sieht.
  - **Abgleich**, wenn du ihn einrichtest: über dein iCloud Drive oder deine Nextcloud. Dort liegen nur verschlüsselte Daten; Anzahl, Größe und Zeitpunkte der Dateien bleiben für den Anbieter sichtbar.
- „Übersetzungsfehler melden“ in der App öffnet nur diese Seite im Browser. BelegBox übergibt dabei nichts.
- Eine hinterlegte IBAN sehen alle Personen im Haushalt. In der Cloud liegt sie nur verschlüsselt.
- Exporte sind nicht verschlüsselt.

Hier liegen nur die fertigen Programme, kein Quellcode. Die Bilder zeigen Beispieldaten.

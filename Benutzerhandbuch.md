# Benutzerhandbuch – BelegBox 1.2

English: [User guide](docs/en/Benutzerhandbuch.md)

Installation und Update stehen in der [Übersicht](README.md). Die App für iPhone und iPad ist fertig und wird nach dem abschließenden Test veröffentlicht.

> Dieses Handbuch beschreibt Version 1.2. Der Abgleich zwischen mehreren echten Geräten, die Familie mit mehr als zwei Personen und die Apps für iPhone und iPad sind noch nicht auf echten Geräten abgenommen. Lege regelmäßig eine Sicherung an einem anderen Ort an.

## Inhalt

- [So funktioniert die Abrechnung](#so-funktioniert-die-abrechnung)
- [Mac](#mac)
- [iPhone](#iphone)
- [Familie mit bis zu fünf Personen](#familie-mit-bis-zu-fünf-personen)
- [Sicherheit](#sicherheit)
- [Wenn etwas nicht klappt](#wenn-etwas-nicht-klappt)

## So funktioniert die Abrechnung

Ihr erfasst gemeinsame Ausgaben und wer sie bezahlt hat, zu zweit oder als [Familie mit bis zu fünf Personen](#familie-mit-bis-zu-fünf-personen). BelegBox teilt jede Ausgabe nach eurer Quote und zeigt am Monatsende, wer wem wie viel überweist. BelegBox löst nie selbst eine Überweisung aus.

Ein Umsatz zählt erst, wenn Betrag, Zahler und Monat feststehen und kein Verdacht auf eine Doppelbuchung offen ist. Bis dahin steht er unter „Zu prüfen“.

## Mac

### Erster Start

Auf der ersten Seite kannst du die [Sprache](#sprache) wählen. Dann das BelegBox-Passwort festlegen und den Wiederherstellungscode aufschreiben, siehe [Sicherheit](#sicherheit).

Danach fragt BelegBox, wie du beginnen möchtest:

- **Neuen Haushalt einrichten**, wenn ihr BelegBox zum ersten Mal nutzt.
- **Mit vorhandenem Haushalt verbinden**, wenn BelegBox schon auf einem anderen Mac läuft. Namen und Aufteilung fragt BelegBox dann nicht ab; sie kommen vom Haushalt, siehe [Neues Gerät freigeben](#neues-gerät-freigeben).
- **Stattdessen eine Sicherung wiederherstellen …**, siehe [Sicherung auf einem neuen Gerät öffnen](#sicherung-auf-einem-neuen-gerät-öffnen).

Für einen neuen Haushalt zwei bis fünf Namen und die Aufteilung eintragen, zum Beispiel 60 % und 40 %, und den Monat wählen, ab dem sie gilt. Mit **Einrichten** abschließen. Beides lässt sich in den Einstellungen ändern. Eine neue Aufteilung gilt ab einem Monat, frühere Monate bleiben unverändert.

Liegt auf dem Mac noch ein Bestand einer früheren Fassung, stellt BelegBox ihn nach der Codeprobe um, siehe [Vorhandene Daten umstellen](#vorhandene-daten-umstellen).

### Übersicht

Oben steht der Ausgleich des Monats. „Wie berechnet?“ zeigt den Rechenweg. **Kosten je Person** zeigt, wer was bezahlt hat und insgesamt trägt. „Davon nur …“ sind Belege, die alle sehen, die aber eine Person allein trägt. Private Belege zählen in den Gesamtausgaben nicht mit; ihre Summe siehst nur du. Jeder Beleg wird für sich auf den Cent geteilt. Bei vielen Belegen kann die Summe deshalb um einige Cent von der Teilung des Gesamtbetrags abweichen. Darunter stehen offene Prüffälle, erwartete wiederkehrende Umsätze, Verlauf, Kategorien und die letzten Umsätze.

### Belege einlesen

1. **Eingang** öffnen und PDF, Fotos, CSV oder Excel in das Fenster ziehen. Es geht auch mit ⌘O oder durch Ziehen auf das Dock-Symbol. Ein kopiertes Bild, PDF oder eine kopierte Datei fügst du mit ⌘V oder **Einfügen** ein, auch ein Bildschirmfoto aus der Zwischenablage (⌃⇧⌘4).
2. Falls nötig vorher einstellen, wer bezahlt hat, womit und für welchen Monat.
3. In der Prüfansicht jede Zeile mit dem Original vergleichen. Die Fundstelle ist markiert, unsichere Angaben sind begründet. Mehrere Zeilen lassen sich zusammen ändern.
4. **Übernehmen** wählen. Vorher ist nichts gespeichert: Wer die App während der Prüfung beendet, fügt die Dateien neu hinzu.

Bildschirmfotos aus dem Bankprogramm gehen auch: Zeigt das Bild eine Umsatzliste mit Datum, Name und Betrag, wird jede Zahlung ein eigener Umsatz. Datum und Betrag müssen mit im Bild sein.

Die Kontrollsumme vergleicht die gelesenen Beträge mit der Summe auf der Abrechnung. Bei einer Abweichung fehlt etwas oder wurde falsch gelesen.

Bei CSV und Excel zuerst die Spalten zuordnen und bestätigen. Für Dateien mit denselben Spalten schlägt BelegBox die Zuordnung wieder vor.

Salden, Summen und der Ausgleich der Kreditkarte werden nicht übernommen, weil die einzelnen Kartenumsätze schon zählen.

Ein Import lässt sich im Eingang unter „Bisherige Importe“ zurücknehmen.

### Doppelbuchungen

- Dieselbe Datei oder Buchungsnummer wird erkannt und nicht noch einmal übernommen.
- Ähnliche Umsätze zählen erst nach eurer Entscheidung:
  - **Belege verknüpfen:** Es ist derselbe Einkauf. Es bleibt ein Umsatz mit zwei Nachweisen.
  - **Beide behalten:** Es sind zwei Einkäufe. Dafür ist eine Begründung nötig.
  - **Später prüfen:** Der Umsatz bleibt offen.

Eine Verknüpfung lässt sich später lösen.

### Umsätze

⌘N legt einen Umsatz an. Unter dem Händler lässt sich ein **Artikel** eintragen, zum Beispiel was bei Amazon bestellt wurde. Das Feld ist freiwillig; BelegBox füllt es nie selbst aus. Der Artikel steht in den Umsätzen unter dem Händler, wird von der Suche gefunden und steht im Export. Beim Einlesen trägst du ihn in der Prüfansicht beim Bearbeiten der Zeile ein.

Ein Kassenbon kann mehrere Positionen haben, jede mit eigener Kategorie und Aufteilung:

| Aufteilung | Bedeutung |
|---|---|
| Gemeinsam | nach eurer Monatsquote |
| Eigene Quote, ab drei Personen „Eigene Quote oder nur einige“ | abweichende Aufteilung für diese Position, auch nur für einen Teil der Familie |
| Nur Alex, Nur Kim, Nur Mia (eure Namen) | gehört einer Person allein |
| Ignorieren | zählt nicht, mit Begründung |

Mit **Gemeinsam** oder **Privat** legst du den ganzen Beleg fest, im Umsatzformular ebenso wie in der Prüfansicht, dort auch für mehrere Zeilen zusammen. Privat gehört nur der Person, die bezahlt hat, und ändert den Ausgleich nicht. Dafür muss feststehen, wer bezahlt hat; wechselt der Zahler, gehört der Beleg der neuen Person. Sind nur einzelne Positionen privat, bleibt der Beleg gemeinsam. Wer dann was sieht, steht unter [Belege, die nur zum Teil privat sind](#belege-die-nur-zum-teil-privat-sind).

Ein Mac mit eingeschränktem Zugang bekommt gemeinsame Belege und die eigenen privaten. Von einzelnen privaten Positionen der anderen sieht er nur den Betrag. Ein Mac mit vollem Zugang sieht alles.

Womit neue Belege beginnen, stellst du unter **Einstellungen › Datenschutz** ein, am iPhone in den Einstellungen unter „Neue Belege“. Standard ist gemeinsam. Die Vorbelegung gilt nur auf diesem Gerät und ändert vorhandene Umsätze nicht. Eine Händlerregel mit eigener Aufteilung geht am Mac vor.

Der Monat ergibt sich in dieser Reihenfolge: von Hand gewählt, Wertstellung, Belegdatum, angezeigter Monat.

⌘Z macht die letzte Änderung rückgängig. Wiederholen gibt es dafür nicht. Frühere Fassungen stehen im Verlauf des Umsatzes.

### Ausgleich bezahlen

In der **Übersicht** und unter **Abschlüsse** steht neben dem offenen Betrag der Knopf **Überweisen …**. Er zeigt einen Giro-Code. Sind mehrere Überweisungen nötig, hat jede ihren eigenen Knopf. Ist nichts offen, gibt es keinen.

1. Beim ersten Mal **Bankverbindung hinterlegen …** wählen und Kontoinhaber und IBAN der Person eintragen, die das Geld bekommt. Möglich sind Konten im SEPA-Raum.
2. Den Code mit der Banking-App am Telefon scannen, die Angaben prüfen und dort freigeben. BelegBox überweist nichts selbst. Du kannst auch IBAN, Betrag und Verwendungszweck einzeln kopieren oder den Code mit **Bild sichern …** speichern.
3. Nach der Überweisung **Als bezahlt erfassen …** wählen. Von selbst gilt nichts als bezahlt.

Sind im Monat noch Umsätze offen, weist BelegBox darauf hin, dass der Betrag vorläufig ist. Der Verwendungszweck lautet zum Beispiel „BelegBox Dezember 2026“ und lässt sich ändern. Er erscheint auf beiden Kontoauszügen.

Die Bankverbindung steht auch unter **Einstellungen › Haushalt** bei jeder Person. Ändern kann sie die Person selbst an ihrem Mac oder ein Mac mit vollem Zugang. Alle Geräte des Haushalts bekommen sie verschlüsselt beim Abgleich. Dafür brauchen alle Macs, iPhones und iPads Version 1.2: Aktualisiert sie gemeinsam. Ältere Versionen halten den Abgleich an, sobald eine IBAN hinterlegt ist, und holen nach der Aktualisierung alles nach.

Hat sich die IBAN geändert, seit du auf diesem Gerät zuletzt einen Code benutzt hast, zeigt BelegBox die alte und die neue. Frage persönlich oder am Telefon nach und wähle erst dann **Neue IBAN verwenden**.

Eine Zahlung kannst du auch ohne Giro-Code erfassen: nach der Überweisung ⇧⌘N drücken, **Weiter …** und dann **Speichern** wählen. Teilbeträge sind möglich, auch nach dem Abschluss. Sind mehrere Überweisungen nötig, erfasse jede einzeln.

### Monat abschließen

1. **Abschlüsse** öffnen und die Prüfliste abarbeiten.
2. **Monat abschließen …** wählen und bestätigen. Danach sind die Umsätze des Monats geschützt.
3. Für Korrekturen den Monat mit einer Begründung wieder öffnen. Beim nächsten Abschluss entsteht eine neue Version, ältere bleiben vergleichbar. Beim Öffnen werden auch zurückgestellte Korrekturen aus dem Abgleich wirksam.

### Währung

Unter **Einstellungen › Währung** wählst du die Währung für den ganzen Haushalt. Das geht nur an einem Mac mit vollem Zugang. Gibt es schon Beträge, ändert sich nur das Zeichen, nicht die Zahl: BelegBox rechnet nie um. Nach dem ersten Abschluss oder der ersten Zahlung steht die Währung fest. Aktualisiert vorher alle Geräte auf 1.2.1, denn ältere Versionen halten nach dem Wechsel an. Den Giro-Code gibt es nur bei Euro. Belege in einer anderen Währung kommen zur Prüfung.

### Exportieren

Unter **Einstellungen › Export** wählst du einen Standardordner. „Speichern unter …“ beginnt dann dort. Die Auswahl gilt nur auf diesem Mac.

Unter **Abschlüsse** „Exportieren“ wählen und das Format bestimmen:

| Format | Inhalt |
|---|---|
| Excel (.xlsx) | vollständige Arbeitsmappe mit allen Blättern |
| CSV (.csv) | nur die Umsatzliste |
| Archiv (.zip) | Excel-Datei und Originalbelege |

Die letzte Wahl bleibt gespeichert. Vor dem Abschluss ist die Datei als Entwurf gekennzeichnet. Exporte sind nicht verschlüsselt, siehe [Unverschlüsselt exportieren](#unverschlüsselt-exportieren).

BelegBox weist bei jedem Export darauf hin und schreibt erst, wenn du **Unverschlüsselt speichern** wählst. Liegt das Ziel in einem Cloud-Ordner, steht das eigens dabei. In den Abgleichordner von BelegBox lässt sich nicht exportieren.

Auch **In anderer App öffnen** bei einem Beleg legt eine unverschlüsselte Kopie an und fragt deshalb vorher nach. BelegBox löscht sie nach etwa zehn Minuten, beim Sperren und beim Beenden. Was das andere Programm daraus speichert, bleibt. In BelegBox selbst siehst du das Original ohne diese Kopie.

### Sicherung

Jede Sicherung ist verschlüsselt, ein eigenes Passwort dafür gibt es nicht mehr. BelegBox sichert höchstens einmal täglich automatisch, zunächst in den eigenen Datenordner auf diesem Mac. Behalten werden die 14 neuesten Tage und je Monat die neueste Sicherung für zwölf Monate. Vor dem Verlust des Macs schützt der Datenordner nicht.

**Anderer Ort:** Unter **Einstellungen › Sicherung › Automatische Sicherungen** legst du mit **Ordner auswählen …** einen eigenen Ordner fest, zum Beispiel auf einem externen Laufwerk oder in einer Cloud. Nicht möglich sind der Datenordner von BelegBox und der Abgleichordner.

- Die Auswahl gilt nur für diesen Mac. BelegBox legt im Ordner einen eigenen Unterordner „BelegBox-Sicherungen …“ an. So können auch zwei Macs denselben Ordner nutzen.
- Im Unterordner liegen die Belege gesammelt unter „Originale“. Kopiere oder verschiebe deshalb immer den ganzen Unterordner.
- Ist der Ordner nicht erreichbar oder voll, sichert BelegBox im Standardordner und zeigt einen Hinweis. Sobald es wieder geht, nutzt es von selbst den gewählten Ordner.
- Beim Wechsel wird nichts verschoben oder gelöscht. Die Liste zeigt die Sicherungen im gewählten Ordner und im Standardordner.
- **Standardordner verwenden** macht die Auswahl rückgängig.
- Sicherungen vor einer Wiederherstellung oder Umstellung bleiben immer im Datenordner.
- „Daten dieses Macs entfernen“ und „Haushalt auflösen“ löschen die Sicherungen im gewählten Ordner nicht.

Unter **Einstellungen › Sicherung** zusätzlich regelmäßig mit **Sicherung erstellen …** eine Sicherung auf einem anderen Datenträger anlegen. Sie öffnet mit dem BelegBox-Passwort oder dem Wiederherstellungscode, die beim Erstellen galten. **Ohne beides ist sie nicht lesbar.**

Zum Wiederherstellen **Sicherungsdatei wählen …** und danach **Prüfen**. BelegBox zeigt, was die Datei enthält. Erst **Bestand ersetzen** tauscht den Bestand aus. Der bisherige bleibt unter „Bestand vor Wiederherstellungen“ erhalten. Ein eingeschränkter Mac entfernt ihn, sobald ein Abgleich darin enthaltene private Angaben anderer verbirgt. Sicherungen dieses Macs brauchen keine Eingabe. Ältere Sicherungen mit eigenem Passwort öffnen weiter mit diesem Passwort.

Liegen noch unverschlüsselte Sicherungen einer früheren Fassung auf dem Mac, weist BelegBox darauf hin. **Jetzt verschlüsseln** wandelt sie um. Kopien auf anderen Laufwerken und in Time Machine bleiben lesbar.

### Abgleich

Unter **Einstellungen › Abgleich** iCloud Drive oder Nextcloud einrichten. Alle Geräte verwenden denselben Dienst. In der Cloud liegen nur verschlüsselte Daten, und jedes neue Gerät braucht eine [Freigabe](#neues-gerät-freigeben). Anzahl, Größe und Zeitpunkte der Dateien bleiben für den Anbieter sichtbar. Der Stand steht unten in der Seitenleiste. Ohne Verbindung arbeitet BelegBox lokal weiter und überträgt später.

Ist eine Datei in der Cloud verändert, vertauscht oder unlesbar, hält BelegBox den Abgleich an und überschreibt nichts.

Haben zwei Macs denselben Umsatz gleichzeitig geändert, zeigt BelegBox beide Fassungen nebeneinander. Bis zur Entscheidung zählt der Umsatz nicht. „Unstimmige Fassung“ heißt: Die Angaben eines anderen Geräts passen nicht zusammen. Dann gilt weiter der bisherige Stand. Übernimmst du die andere Fassung, steht der Umsatz unter „Zu prüfen“.

Fehlen in der Cloud Daten, die schon übertragen waren, hält BelegBox den Abgleich an. Hole sie beim Anbieter aus dem Papierkorb zurück, oder wähle „Bestand ergänzen …“, um den Stand dieses Macs erneut zu übertragen.

Fehlt auf einem Mac eine Änderung, die ein anderer schon kennt, gibt er iPhones und eingeschränkten Macs keinen neuen Stand mehr. So erscheint nichts wieder, was inzwischen privat ist. Meist löst es sich mit dem nächsten Abgleich der anderen Macs. Dauert es länger als eine Stunde, meldet BelegBox es. „Bestand ergänzen …“ gibt die fehlenden Änderungen auf; wähle es erst, wenn sie auf keinem Mac und nicht im Papierkorb der Cloud zu finden sind. Prüfe danach, ob alles Private noch privat ist.

### Updates

**Einstellungen › Updates** zeigt die installierte Version. **Nach Updates suchen …** dort oder im Menü **BelegBox** zeigt neue Versionen und installiert sie nach deiner Bestätigung.

Mit **Automatisch suchen** sucht BelegBox täglich, wöchentlich oder monatlich von selbst, solange es geöffnet ist. Ab Werk steht die Auswahl auf „Nie“. Eine neue Version meldet BelegBox unten im Fenster; geladen und installiert wird sie erst, wenn du es bestätigst.

Eure Daten bleiben erhalten. In der Fassung aus dem Mac App Store fehlt der Bereich; dort kommen Updates über den App Store.

### Auf Version 1.2 umsteigen

Aktualisiert **alle Macs, iPhones und iPads zusammen**:

1. Alle Belege von den iPhones und iPads senden und alle Geräte noch einmal abgleichen.
2. Unter **Einstellungen › Sicherung** eine Sicherung auf einem anderen Datenträger anlegen.
3. Für genügend freien Speicherplatz sorgen. Vor der Umstellung kopiert BelegBox die Datenbank in den Ordner „Sicherungen“.
4. BelegBox auf allen Geräten aktualisieren. Am Mac stellt der erste Start die Datenbank um. **Danach öffnen ältere Versionen sie nicht mehr.** Zurück geht es nur mit der Sicherung von vorher.
5. Alle Geräte noch einmal abgleichen und prüfen, ob der Ausgleich stimmt.
6. Erst jetzt eine [Bankverbindung](#ausgleich-bezahlen) hinterlegen.

Bis alle Geräte aktualisiert sind, gilt:

- Private Teile gemischter Belege sind auf eingeschränkten Macs erst verborgen, wenn alle Macs mit vollem Zugang Version 1.2 haben und abgeglichen sind.
- Sobald eine Bankverbindung hinterlegt ist, halten Geräte mit einer älteren Version den Abgleich an. Nach der Aktualisierung holen sie alles nach.

Kommst du von Version 1.0, lies auch [Von Version 1.0 umsteigen](#von-version-10-umsteigen).

### Sprache

BelegBox gibt es auf Deutsch, Englisch, Französisch, Spanisch, Italienisch, Türkisch, Polnisch und Niederländisch. Wählen kannst du die Sprache beim ersten Einrichten auf der Seite für das Passwort, später am Mac unter **Einstellungen › Sprache** und am iPhone in den Einstellungen im Abschnitt **Sprache**.

- Ab Werk gilt **Wie das System**. Hat BelegBox keine der Sprachen deines Geräts, erscheint es auf Englisch.
- Hast du BelegBox schon vor Version 1.2 benutzt, bleibt es deutsch, bis du umstellst.
- Die Wahl gilt nur für dieses Gerät. Jede Person kann ihre eigene Sprache verwenden; Umsätze, Belege und Ausgleich bleiben dieselben.
- Die Oberfläche wechselt sofort. Menüs und Dialoge des Systems folgen am Mac nach **Jetzt neu starten**, am iPhone die Abfragen für Kamera und Face ID beim nächsten Start.
- Ist am Mac noch eine Eingabe oder eine Prüfung im Eingang offen, wechselt BelegBox die Sprache nicht. Schließe sie zuerst ab oder verwirf sie.

Übersetzt werden auch die mitgelieferten Kategorien und die Überschriften in neuen Exporten. Was ihr selbst schreibt, bleibt, wie es ist: Namen, Händler, Notizen und eigene Kategorien. Abgerechnet wird in jeder Sprache in Euro. Beträge erscheinen in der Schreibweise der Sprache; bei der Eingabe gehen für die Cent Komma und Punkt.

**Übersetzt durch KI:** Alle Sprachen außer Deutsch wurden durch KI erzeugt und nicht von Muttersprachlern geprüft. Mit **Übersetzungsfehler melden** unter der Sprachauswahl öffnest du im Browser die [Seite für Meldungen](https://github.com/sunny-ww/belegbox-download/issues) auf GitHub. BelegBox übergibt dabei keine Angaben. GitHub sieht deine Internetadresse, und zum Melden brauchst du dort ein Konto. Meldungen sind öffentlich: Bitte keine echten Namen, Beträge, Belege oder Kontodaten angeben.

**Belege in anderen Sprachen:** Unter **Einstellungen › Sprache** legst du bei „Sprachen der Belege“ fest, in welchen Sprachen BelegBox Belege liest. Das gilt je Gerät und unabhängig von der Sprache der Oberfläche. Am genauesten ist die Erkennung bei deutschen Belegen; prüfe bei anderen Betrag, Datum und Händler. Ist ein Datum wie 03/04/2026 nicht eindeutig, trägst du es selbst ein.

### Datenschutz und Löschen

Am Mac zeigt **Einstellungen › Datenschutz**, am iPhone **Einstellungen › Datenschutz und Löschen**, wo Daten liegen und wohin Verbindungen gehen. Vor jedem Löschen steht dort, was entfernt wird, was bleibt und welche Folgen das hat:

| Weg | Wird entfernt | Bleibt |
|---|---|---|
| Daten dieses Macs oder iPhones entfernen … | Bestand, Belege, Sicherungen im Datenordner, Verbindung, Passwort und Code | Cloud, andere Geräte, Sicherungen und Exporte an anderen Orten |
| Cloud trennen … | Verbindung und Zugangsdaten auf diesem Gerät, am iPhone auch der letzte Stand vom Mac | Daten in der Cloud; am Mac der ganze Bestand, am iPhone die erfassten Belege |
| Eigene Daten in der Cloud löschen … | eigene Einsendungen und der eigene Stand | gemeinsame Abrechnung; noch nicht übernommene Einsendungen sind verloren |
| Haushalt auflösen … (nur Mac) | alles in der Cloud und auf diesem Mac | was andere Geräte schon geladen haben |

Lege vor dem Auflösen eine Sicherung an einem anderen Ort an und beende BelegBox auf den anderen Geräten. Zur Bestätigung musst du „auflösen“ eingeben. Papierkorb und ältere Fassungen beim Cloud-Anbieter leerst du selbst.

Datenschutzerklärung und Kontakt öffnen die Download-Seite auf GitHub. Meldungen sind dort öffentlich: Gib keine echten Namen, Beträge, Belege oder Kontodaten an.

Am iPhone speichert **Daten exportieren …** im selben Bereich Belege und letzten Stand als ZIP-Datei in einen Ordner deiner Wahl. Auch diese Datei ist nicht verschlüsselt und entsteht erst nach deiner Bestätigung.

### Lizenzen

Unter **Einstellungen › Lizenzen** stehen am Mac und iPhone die Lizenztexte der verwendeten Bibliotheken GRDB, SQLCipher und SQLite.

### Tastatur

| Kürzel | Aktion |
|---|---|
| ⌘1 bis ⌘6 | Bereich wechseln |
| ⌘N | neuer Umsatz |
| ⇧⌘N | Zahlung erfassen |
| ⌘O | Belege hinzufügen |
| ⌘V | Beleg aus der Zwischenablage |
| ⌥⌘← und ⌥⌘→ | Monat wechseln |
| ⌃⌘S | Seitenleiste ein- oder ausblenden |
| ⌘L | BelegBox sperren |
| ⌘, | Einstellungen |

## iPhone

Was hier und in den anderen Kapiteln für das iPhone steht, gilt genauso für ein iPad. Das iPad geht hoch und quer und auch neben einer anderen App; ist genug Platz, stehen Inhalte in zwei Spalten. BelegBox öffnet dort nur ein Fenster.

### Einrichten

Auf der ersten Seite kannst du die [Sprache](#sprache) wählen. Dann das BelegBox-Passwort festlegen und den Wiederherstellungscode aufschreiben, siehe [Sicherheit](#sicherheit). Danach wählen, wem das iPhone gehört, und denselben Dienst wie am Mac einrichten. Das geht auch später: Belege bleiben bis dahin auf dem iPhone. Zum Schluss das iPhone am Mac [freigeben](#neues-gerät-freigeben).

Alle Geräte verwenden denselben Ordner. Gehört das iPhone einer anderen Person:

1. Gib ihr den Ordner in der Cloud frei, mit Schreibrecht.
2. Am iPhone wählt sie den Ordner aus und tippt auf **Prüfen und verbinden**. Ihren Bereich darin findet BelegBox selbst.

Person 1 und 2 sind die ersten beiden im Haushalt. Für jede weitere Person gilt außerdem:

- Lege sie zuerst [am Mac an](#person-anlegen) und gleiche dort ab.
- Am iPhone wählt sie bei **Wem gehört dieses iPhone?** die Karte **Weitere Person**.
- Sie muss sich sofort verbinden. „Später einrichten“ gibt es dafür nicht.

Fragt BelegBox **Welche Ordner gehören dir?**, steht das passende Kennzeichen am Mac unter **Einstellungen › Geräte** neben dem Namen. Gehört der gewählte Ordner jemand anderem, fragt das iPhone nach, bevor es etwas speichert.

### Belege senden

- **Beleg scannen** nimmt auch mehrere Seiten auf.
- **Foto oder PDF auswählen** nimmt vorhandene Dateien.
- **Umsatz von Hand eingeben** erfasst eine Ausgabe, zu der es keinen Beleg gibt.
- In anderen Apps **Teilen** und dann BelegBox wählen. Auch hier musst du mit Face ID, Touch ID oder dem Passwort entsperren. Der Wiederherstellungscode geht nur in der App. BelegBox muss vorher einmal eingerichtet sein.

Betrag, Händler und Datum werden vorgeschlagen. Den Artikel kannst du selbst dazuschreiben. Beim Teilen gibt es keine Vorschläge, dort liest erst der Mac den Beleg. Ob der Beleg gemeinsam oder privat ist, wählst du vor dem Senden. Wer ausgetreten ist, steht unter **Bezahlt von** nicht mehr zur Wahl. Frühere Monate bleiben, wie sie sind. Ohne Netz wird später gesendet.

Bei einem Umsatz von Hand sind Betrag, Händler und Datum nötig; als Datum steht heute da. Für eine Rückzahlung schaltest du **Gutschrift oder Erstattung** ein. BelegBox erstellt aus deinen Angaben einen **Eigenbeleg** als PDF, denn zu jedem Umsatz vom iPhone gehört ein Dokument. Er ist kein Ersatz für eine Rechnung oder einen Kassenbon. Am iPhone steht dabei „Ohne Originalbeleg“, am Mac heißt die Datei „eigenbeleg-001.pdf“. Geprüft wird der Umsatz am Mac wie ein Beleg. Gibst du denselben Kauf zweimal ein, entstehen zwei Einträge.

„In Prüfung am Mac“ heißt: angekommen, aber noch nicht entschieden. Danach steht dort „Übernommen“ oder „Abgelehnt“ mit Grund.

### Umsätze und Ausgleich

Beide Ansichten zeigen den Stand, den der Mac zuletzt gesendet hat.

- **Umsätze › Gemeinsam** zeigt oben die Gesamtausgaben, dieselbe Zahl wie am Mac, und darunter alle Umsätze, die jeder sieht. Belege, die eine Person allein trägt, sind mit „Nur für …“ gekennzeichnet. Trägst du nichts davon, steht dort zum Beispiel „Betrifft dich nicht“.
- **Umsätze › Privat** zeigt nur Belege, die ganz dir gehören. Privates von anderen siehst du nie.
- Ist ein Teil eines Belegs nur für eine Person, steht der Betrag dabei: „Darin 5,00 € nur für Mia“.
- **Ausgleich** zeigt ab drei Personen zuerst deine Überweisungen. Darunter stehen die der anderen und **Wer trägt wie viel**.
- **Ausgleich › Überweisen …** zeigt den Giro-Code für deine offene Überweisung. Liegt die Banking-App auf demselben Gerät, nimm **Code teilen …** oder kopiere IBAN, Betrag und Verwendungszweck einzeln. Bekommst du Geld, zeigt hier **Giro-Code für … zeigen** der anderen Person den Code. Bankverbindungen trägst du am Mac ein, ebenso die erledigte Zahlung.

Verwendet der Mac eine neuere Version, bleibt der letzte Stand sichtbar, bis du das iPhone aktualisierst. Fehlen deine privaten Umsätze, aktualisiere BelegBox am Mac und gleiche dort ab.

## Familie mit bis zu fünf Personen

Zu zweit bleibt alles wie bisher. Ab der dritten Person rechnet BelegBox für jede Person einen eigenen Anteil und einen eigenen Saldo.

### Von Version 1.0 umsteigen

Alle Geräte brauchen mindestens Version 1.1, **bevor** ihr eine dritte Person anlegt. Geht so vor:

1. Alle Belege von den iPhones senden und alle Geräte ein letztes Mal abgleichen.
2. BelegBox auf allen Macs, iPhones und iPads auf Version 1.2 aktualisieren, siehe [Auf Version 1.2 umsteigen](#auf-version-12-umsteigen). Am Mac stellt der erste Start die Datenbank um und legt vorher selbst eine Sicherung an. Danach öffnet Version 1.0 sie nicht mehr, auch wenn ihr zu zweit bleibt.
3. Alle Geräte noch einmal abgleichen und prüfen, ob der Ausgleich stimmt.
4. Unter **Einstellungen › Sicherung** eine Sicherung auf einem anderen Datenträger anlegen.
5. Erst jetzt die dritte Person anlegen, siehe unten.
6. Danach einmal abgleichen und noch einmal sichern. Erst dabei kommen die neuen Schlüssel in die Sicherung, siehe [Neue Schlüssel sichern](#neue-schlüssel-sichern).

**Dafür gibt es keinen Weg zurück.** Ab der dritten Person kann Version 1.0 die Daten in der Cloud nicht mehr lesen. Sie hält den Abgleich an und verlangt eine neuere Version. Das bleibt so, auch wenn später wieder nur zwei Personen übrig sind.

Solange ihr zu zweit seid und keine Bankverbindung hinterlegt habt, können Geräte mit 1.0, 1.1 und 1.2 vorübergehend nebeneinander abgleichen. Hat jemand einen Artikel eingetragen, brauchen Macs mindestens 1.0.2.

### Person anlegen

Beim ersten Start am Mac trägst du mit **Weitere Person hinzufügen** gleich alle ein, zwei bis fünf. Später geht es am Mac unter **Einstellungen › Haushalt › Person hinzufügen …**:

1. Nur bei der dritten Person: Unter „Vor der dritten Person“ auf **Jetzt sichern …** klicken und bestätigen, dass alle Geräte mindestens BelegBox 1.1 haben und abgeglichen sind. Ohne gelungene Sicherung wird niemand angelegt.
2. Den **Namen** eintragen. Jeder Name darf nur einmal vorkommen.
3. Bei **Macht mit ab** den Monat wählen. Er und alle späteren Monate müssen offen sein. Ist einer schon abgeschlossen, öffne ihn wieder oder wähle einen späteren.
4. Die neue Aufteilung für alle eintragen und auf **Person anlegen** klicken. Vorbelegt sind die Anteile, die im gewählten Monat gelten; was du selbst geändert hast, bleibt beim Wechsel des Monats stehen.

Mit eingerichtetem Abgleich lässt sich das Anlegen nicht rückgängig machen, auch nicht mit ⌘Z. Frühere Monate bleiben unverändert. Ein Haushalt hat höchstens fünf Personen. Wer ausgetreten ist, zählt bis zum Jahresende mit, außer du [entfernst die Person vorher](#ausgetretene-entfernen).

### Neue Schlüssel sichern

Kommt eine Person dazu, tritt eine aus oder wird ein Gerät entzogen, gelten in der Cloud neue Schlüssel. Ältere Sicherungen enthalten sie nicht. Geht dann dein einziger Mac mit vollem Zugang verloren, lässt sich alles Spätere in der Cloud nicht mehr lesen.

- Hast du unter **Einstellungen › Sicherung** einen eigenen Ordner für automatische Sicherungen gewählt, sichert BelegBox sofort noch einmal dorthin. Die automatische Sicherung vom selben Tag wird dabei ersetzt.
- Sonst steht unter **Haushalt** und **Geräte** ein Hinweis. Klicke auf **Jetzt sichern …** und wähle ein anderes Laufwerk. Der Hinweis verschwindet erst nach einer gelungenen Sicherung.

### Geräte der neuen Person freigeben

1. Nach dem Anlegen am Mac einmal abgleichen. Erst dann gibt es den Bereich der neuen Person in der Cloud.
2. Den Cloud-Ordner für sie freigeben, mit Schreibrecht.
3. Ihr Gerät einrichten und wie [jedes neue Gerät](#neues-gerät-freigeben) freigeben. BelegBox fragt **Wem gehört das Gerät?** Bei einem Mac wählst du auch, wie viel er sehen darf. Voller Zugang ist nie vorausgewählt.

**Offene Anfragen neu stellen:** Kommt eine Person dazu, tritt eine aus oder wird ein Gerät entzogen, gelten neue Schlüssel. Ein Vergleichscode von vorher passt dann nicht mehr. Frage auf dem Gerät neu an. Schon freigegebene Geräte sind nicht betroffen.

### Aufteilung nach Anteilen

Jede Person bekommt einen Anteil, als Verhältnis oder in Prozent. Bei 2 : 2 : 1 tragen Alex und Kim je zwei Teile und Mia einen Teil. In Prozent sind das 40, 40 und 20.

- **0** heißt: Die Person macht mit, trägt aber nichts von den gemeinsamen Ausgaben. Zahlt sie etwas, bekommt sie es zurück.
- Bei Prozent bekommt eine Person den Rest auf 100. Wechselst du zwischen Prozent und Verhältnis, rechnet BelegBox die Aufteilung um. Geht sie nicht genau auf, wie 1 : 1 : 1, zeigen die Felder gerundete Werte in Grau; genau gilt weiter 1 : 1 : 1, bis du etwas einträgst.
- Wer in der Aufteilung eines Monats fehlt, macht in diesem Monat nicht mit.
- Löschst du eine Aufteilung, sagt BelegBox vorher, wer dann nicht mehr oder wieder mitmacht. Ändert sich das, müssen die betroffenen Monate offen sein. Wessen Zugang beendet ist, kommt so nicht zurück.
- Bleibt ein Cent übrig, verteilt BelegBox ihn nach fester Regel. Die Summe stimmt immer.

### Umsatz nur für einen Teil der Familie

Betrifft ein Umsatz nicht alle, wähle bei der Aufteilung **Eigene Quote oder nur einige** und kreuze an, wer ihn trägt. Die Zahl daneben ändert das Verhältnis. Das geht auch für einzelne Positionen. Trägt ihn genau eine Person, wähle „Nur …“ mit ihrem Namen.

In der Prüfansicht teilt **Alle zu gleichen Teilen** jede Zeile unter allen auf, die in ihrem Abrechnungsmonat mitmachen. Fehlt einer Zeile der Monat, bleibt sie unverändert. Wer im Monat nicht mitmacht, steht in den Auswahllisten unten, zum Beispiel als „Mia (ausgetreten)“. Entfernte Personen fehlen dort, außer sie sind schon ausgewählt.

Beispiel: Alex kauft Kinokarten für 30 € für sich und Mia. Bei **Eigene Quote oder nur einige**: Alex 1, Mia 1. Beide tragen 15 €, Kim trägt nichts.

### Ausgleich mit wenigen Überweisungen

BelegBox rechnet für jede Person aus, was sie bezahlt hat und was sie tragen muss. Aus den Unterschieden entstehen möglichst wenige Überweisungen, bei drei Personen höchstens zwei, bei fünf höchstens vier.

Beispiel: 900 € gemeinsame Ausgaben, Aufteilung 2 : 2 : 1.

| Person | Bezahlt | Anteil | Unterschied |
|---|---|---|---|
| Alex | 600 € | 360 € | bekommt 240 € |
| Kim | 300 € | 360 € | zahlt 60 € |
| Mia | 0 € | 180 € | zahlt 180 € |

Ergebnis: Kim überweist Alex 60 €, Mia überweist Alex 180 €.

Eine Überweisung kann an jemanden gehen, mit dem du gar nichts gemeinsam gekauft hast. Das ist richtig so: Es spart Umwege, und am Ende stimmt es für alle. Erfasse jede Überweisung einzeln als Zahlung. Im Formular stehen die offenen Überweisungen zum Anklicken.

**Teilerstattungen:** Kommt das Geld für einen Einkauf in mehreren Teilen zurück, wird jeder Teil für sich gerundet. Bei einzelnen Personen können deshalb einzelne Cent abweichen. Die Summe stimmt immer. Eine Erstattung des ganzen Betrags auf einmal hebt den Einkauf für jede Person auf den Cent genau auf.

### Wer sieht was

Ganz verborgen bleibt nur ein Umsatz, den die zahlende Person allein trägt.

| Umsatz | Wer ihn sieht |
|---|---|
| Gemeinsam für alle | alle |
| Eigene Quote für einen Teil der Familie | alle, auch wer nichts davon trägt |
| Kim bezahlt etwas nur für Mia | alle |
| Kim bezahlt etwas nur für sich | nur Kim und Macs mit vollem Zugang |
| Ein Beleg, teils gemeinsam, teils nur für Kim | auf iPhone und iPad nur der gemeinsame Teil; auf einem eingeschränkten Mac der anderen alle Beträge, aber nicht, was privat war; auf Macs mit vollem Zugang alles |

- **Macs mit vollem Zugang sehen alles**, auch die privaten Belege aller Personen. Gib vollen Zugang nur, wenn das alle wollen.
- Neue Personen sehen gemeinsame Belege auch aus der Zeit, bevor sie dazukamen: am iPhone und iPad den laufenden Monat und die elf davor. Ein Mac mit eingeschränktem Zugang bekommt alle gemeinsamen Belege, auch ältere.
- Ist noch unklar, wen ein Umsatz betrifft, erscheint er auf keinem iPhone und auf keinem Mac mit eingeschränktem Zugang.
- Den Ausgleich mit allen Überweisungen und die Namen sehen alle.
- Eine eigene Quote von 100 : 0 nur zwischen den ersten beiden Personen gilt auf Macs weiter als gemeinsam, wie in Version 1.0. Soll ein Beleg verborgen sein, wähle **Privat**.

#### Belege, die nur zum Teil privat sind

Beispiel: Kim bezahlt im Supermarkt 100 €. 60 € sind gemeinsam, 40 € sind ein Geschenk und stehen als eigene Position auf „Nur Kim“.

| Gerät | Das ist zu sehen |
|---|---|
| iPhone und iPad, auch das von Kim selbst | Händler, Datum und die 60 € mit dem Hinweis „Nur der gemeinsame Teil des Belegs“. Die 40 €, Notiz und Original fehlen. Hat Kim den Beleg selbst am iPhone erfasst, steht er dort zusätzlich weiter unter **Erfassen**. |
| Mac mit eingeschränktem Zugang einer anderen Person | Händler, Datum, der Gesamtbetrag von 100 €, die 60 € mit Bezeichnung und Kategorie und die 40 € als „Privat“. Bezeichnung und Kategorie der 40 € fehlen, ebenso Artikel, Kategorie und Notiz des Belegs und das Original. |
| Mac mit eingeschränktem Zugang von Kim selbst | Alles. |
| Mac mit vollem Zugang | Alles. |

Der Ausgleich rechnet überall nur mit den 60 €. Das Formular am Mac weist auf solche Belege hin.

Gut zu wissen:

- Dasselbe gilt für ignorierte Positionen eines Belegs, den jemand anders bezahlt hat, zum Beispiel Pfand: Der Betrag bleibt sichtbar, Bezeichnung und Begründung nicht.
- Was jemand für eine andere Person auslegt, gehört zum Ausgleich und bleibt für alle lesbar.
- Am eingeschränkten Mac lassen sich die privaten Positionen, Artikel, Kategorie, Notiz, Zahler und die Wahl zwischen gemeinsam und privat bei solchen Belegen nicht ändern. Alles andere geht, und nichts Verborgenes geht dabei verloren.
- Wird der Beleg ganz gemeinsam, kommen Angaben und Original mit dem nächsten Abgleich. Wird ein gemeinsamer Beleg später zum Teil privat, verschwinden sie dort wieder, auch aus dem Verlauf.
- **Das gilt erst, wenn alle Macs mit vollem Zugang Version 1.2 haben und abgeglichen sind.** Ein älterer schreibt solche Belege weiter vollständig. Schon Geladenes wird beim ersten Abgleich danach entfernt; was jemand schon gelesen oder gesichert hat, holt das nicht zurück.

Sollen auch Händler, Datum und Betrag des Geschenks verborgen bleiben, mach zwei Umsätze daraus:

1. Den Beleg mit dem Original auf 40 € ändern und ganz auf **Privat** stellen.
2. Die 60 € als neuen gemeinsamen Umsatz erfassen, ohne das Original und ohne Hinweis auf das Geschenk.

Das hilft auch später noch: Mit dem nächsten Abgleich verschwindet der bisherige Beleg vom eingeschränkten Mac. Was die Person schon gesehen oder gesichert hat, holt das nicht zurück.

### Wenn jemand austritt

Klicke am Mac mit vollem Zugang unter **Einstellungen › Haushalt** neben der Person auf **Austritt …**. Das hat zwei Teile:

1. **Aufteilung:** Bei **Nicht mehr dabei ab** den ersten Monat ohne die Person wählen und die neue Aufteilung der übrigen eintragen. Mindestens zwei Personen müssen bleiben. Offene Beträge aus früheren Monaten gleicht ihr weiter ganz normal aus.
2. **Zugang der Geräte:** **Zugang aller Geräte sofort beenden** angekreuzt lassen. Bei einem Mac mit vollem Zugang, der schon vor der dritten Person dabei war, weiß BelegBox nicht, wem er gehört. Den musst du selbst angeben. Zum Schluss auf **Teilnahme beenden** klicken. Am eigenen Mac der Person geht das nicht. Zu zweit gibt es keinen Knopf **Austritt …**.

Öffne vorher BelegBox auf den Geräten der Person, damit alle Belege gesendet sind. BelegBox gleicht vor dem Ende des Zugangs noch einmal ab. Gelingt das nicht, erscheint eine Warnung. Wähle dann **Noch einmal abgleichen**, oder bestätige, dass Belege verloren gehen dürfen. Was zu spät ankommt, übernimmt BelegBox nicht, meldet es aber unter **Geräte** und **Abgleich**.

Bleiben die Geräte zunächst freigegeben, etwa bis alles ausgeglichen ist, beendest du sie später über **Zugang beenden**. Bis dahin kann die Person mit **Wieder dabei …** zurückkommen.

**Ohne Cloud:** Hast du die Cloud getrennt, kannst du den Zugang trotzdem beenden. Auf diesem Mac gilt es sofort, in der Cloud erst, wenn du ihn wieder mit demselben Ordner verbindest. Bis dahin können die Geräte der Person dort weiter alles lesen. Entferne deshalb sofort ihren Zugang zur Cloud.

Danach wie bei einem [verlorenen Gerät](#verlorenes-gerät-entziehen) den Zugang zur Cloud sperren und eine neue Sicherung anlegen.

**Regeln anpassen:** Händlerregeln, wiederkehrende Umsätze und Zahlungsmittel, die die Person nennen, bleiben unverändert. Der Dialog zählt sie auf; passe sie danach unter **Einstellungen** an. Trägt eine Regel die Person in einen Monat ein, in dem sie nicht mitmacht, steht der Umsatz unter „Zu prüfen“ und zählt erst, wenn du ihn geprüft hast.

Der bisherige Verlauf bleibt lesbar, samt Namen. Was die Geräte der Person schon geladen haben, lässt sich nicht zurückholen. Ist ihr Zugang einmal beendet, bekommt sie unter ihrem alten Eintrag nie wieder ein Gerät. Ihre iPhones und Macs melden **Teilnahme beendet** und fragen nicht mehr an; Belege, die dort noch nicht gesendet sind, bleiben auf dem Gerät. Kommt sie zurück, lege sie als neue Person an, wenn noch Platz ist. Auf ihrem iPhone wählt sie dann **Verbindung trennen** und richtet es neu ein. Weil jeder Name nur einmal vorkommen darf, benenne den alten Eintrag vorher um, zum Beispiel in „Mia (früher)“.

### Ausgetretene entfernen

Wer nicht mehr mitmacht oder in keiner Aufteilung steht, steht am Mac unter **Einstellungen › Haushalt** im Bereich **Frühere Personen**. Mit dem Schalter **Entfernt** machst du sofort Platz für ein neues Mitglied. Umsätze, Belege, Abschlüsse und der Name bleiben unverändert.

- Ohne den Schalter wird der Platz im neuen Jahr frei. Wer bis März 2026 dabei war, zählt also ab Januar 2027 nicht mehr mit.
- Wer in keiner Aufteilung steht und nie Zugang hatte, behält den Platz, bis du die Person entfernst oder mit **Aufnehmen …** dazunimmst. Das kann vorkommen, wenn ihr an zwei Macs gleichzeitig jemanden anlegt oder eine alte Aufteilung löscht.
- Entfernen geht erst, wenn die Person nicht mehr mitmacht und auch in keiner späteren Aufteilung steht. Haben ihre Geräte noch Zugang, wähle zuerst **Zugang beenden**. Solange der Zugang besteht, bleibt der Platz belegt, auch im neuen Jahr.
- Ist noch Geld offen, steht es dabei. Entfernen geht trotzdem, und ihr gleicht wie gewohnt aus.
- Solange ein Platz frei ist, kannst du den Schalter zurückstellen. Direkt danach geht auch ⌘Z. Einen Austritt nimmt ⌘Z nicht mehr zurück, wenn der Zugang beendet oder ein betroffener Monat abgeschlossen ist.
- In jedem Monat machen höchstens fünf mit. Nimmst du jemanden ab einem früheren Monat auf, in dem noch alle fünf dabei waren, nennt BelegBox den ersten möglichen Monat.

### Farben

Am Mac wählst du unter **Einstellungen › Haushalt** mit **Farbe ändern** für jede Person eine von zehn Farben, auch zu zweit. **Automatisch** überlässt die Wahl BelegBox.

- Ohne Wahl bleiben die ersten beiden Personen bei ihren bisherigen Farben. Wer neu dazukommt, bekommt gleich eine freie und behält sie, auch wenn später jemand austritt.
- Hat schon jemand die Farbe, fragt BelegBox nach. Ist sie dort nur automatisch vergeben, bekommt die andere Person eine neue. Sonst haben danach beide dieselbe.
- ⌘Z nimmt die Wahl zurück. Im Verlauf des Monats steht, wer welche Farbe bekommen hat.
- **Zu zweit** gilt die Wahl an diesem Mac und nach dem nächsten Abgleich auf den iPhones, aber nicht an einem zweiten Mac. Wählt dort jemand andere Farben, zeigt das iPhone die des Macs, der zuletzt abgeglichen hat. **Ab der dritten Person** gelten die Farben auf allen Geräten, auch die vorher gewählten.
- Haben zwei Macs gleichzeitig dieselbe Farbe vergeben, steht dort ein Hinweis.

### Mehr als fünf Personen

Legen zwei Macs gleichzeitig jemanden an, können es mehr als fünf werden. BelegBox zeigt dann einen Hinweis. Verloren geht nichts. Entscheidet, wer wieder austritt; bis dahin lässt sich vielleicht nicht für jede Person ein Gerät freigeben. Austreten kann auch, wer noch gar kein Gerät hat. Steht jemand danach in keiner Aufteilung, wähle **Zugang beenden**, falls es angeboten wird, und schalte dann unter **Frühere Personen** auf **Entfernt**.

Zeigt BelegBox nach gleichzeitigen Änderungen einen Konflikt, lässt sich die andere Fassung nur übernehmen, wenn dafür Platz ist. Die verwendete Fassung kannst du immer behalten.

## Sicherheit

BelegBox verschlüsselt deine Daten auf dem Gerät, in Sicherungen und in der Cloud. Lesen kann sie nur eine entsperrte BelegBox auf einem freigegebenen Gerät. Wo hier **Einstellungen › Sicherheit** steht, tippst du am iPhone dort auf „Passwort, Sperre und Code“.

Davor schützt BelegBox nicht:

- ein entsperrtes Gerät in fremden Händen oder Schadsoftware auf dem Gerät
- Dateien, die du selbst exportierst
- Daten, die ein später entzogenes Gerät schon geladen hat

### Passwort festlegen

Beim ersten Start richtest du auf jedem Gerät ein eigenes BelegBox-Passwort ein. Es gilt nur dort und wird nirgends übertragen. Gib es niemandem weiter, auch nicht den anderen im Haushalt.

1. Unter „BelegBox-Passwort festlegen“ das Passwort zweimal eingeben. Es braucht mindestens 8 Zeichen, ein längeres schützt besser. Dann **Weiter** wählen.
2. BelegBox zeigt den Wiederherstellungscode. Schreib ihn vollständig auf oder lege ihn mit **Code kopieren** in deiner Passwortverwaltung ab. Dann **Ich habe ihn notiert** wählen.
3. Den Code zur Probe eingeben und **Einrichten** wählen. Mit **Code noch einmal ansehen** kommst du zurück.

Erst danach wird verschlüsselt. Brichst du vorher ab, ist nichts gespeichert und beim nächsten Mal entsteht ein neuer Code.

### Wiederherstellungscode

Der Code öffnet BelegBox, wenn du das Passwort vergisst. Er besteht aus sieben Gruppen mit je vier Zeichen. Groß- und Kleinschreibung, Leerzeichen und Striche sind egal.

- Bewahre ihn getrennt vom Gerät auf, auf Papier oder in einer Passwortverwaltung, die du auch ohne dieses Gerät öffnen kannst. Mach kein Foto davon.
- Jedes Gerät hat einen eigenen Code. Notiere das Gerät dazu.
- Wer Code und Gerät oder Code und Sicherung hat, kann deine Daten lesen.

**Code kopieren** legt ihn nur auf diesem Gerät in die Zwischenablage. Nach 2 Minuten ist er dort wieder weg, am Mac nur, wenn BelegBox dann noch läuft. Der Vergleichscode bei der Gerätefreigabe lässt sich nicht kopieren.

Der Code ersetzt keine Sicherung: Geht ein iPhone verloren, sind noch nicht gesendete Belege trotz Code weg.

Einen neuen Code erstellst du unter **Einstellungen › Sicherheit** mit **Neuen Code erstellen …**. Er gilt, sobald du ihn zur Probe eingegeben und **Neuen Code verwenden** gewählt hast. Der bisherige öffnet dann nur noch ältere Sicherungen, am iPhone gar nichts mehr.

### Touch ID und Face ID

Unter **Einstellungen › Sicherheit** „Mit Touch ID entsperren“ oder „Mit Face ID entsperren“ einschalten. Der Schalter erscheint nur, wenn das Gerät es gerade anbietet.

Das Passwort funktioniert immer, auch ohne Netz oder wenn du die Abfrage abbrichst. Kommt ein Finger oder Gesicht dazu oder fällt eines weg, gilt die Freigabe nicht mehr. Gib dann das Passwort ein und schalte Touch ID oder Face ID neu ein.

BelegBox speichert keine Fingerabdrücke und keine Gesichtsdaten.

### Sperren

Am Mac sperrt **⌘L** oder **BelegBox › BelegBox sperren** sofort. Auf beiden Geräten geht es auch mit **Jetzt sperren** unter **Einstellungen › Sicherheit**. Außerdem ist BelegBox nach jedem Start gesperrt und sperrt, wenn du das Gerät sperrst oder eine Zeit lang nichts eingibst. Am Mac sperren auch Ruhezustand, abgeschalteter Bildschirm und Benutzerwechsel.

Die Zeit stellst du bei „Sperren nach“ ein:

| Auswahl | Wirkung |
|---|---|
| Sofort im Hintergrund | sperrt, sobald du zu einer anderen App wechselst |
| Nach 1 Minute, 5 Minuten (Vorgabe), 15 Minuten oder 1 Stunde | sperrt nach dieser Zeit ohne Eingabe |

Im App-Umschalter des iPhones ist der Inhalt verdeckt. Am Mac bleibt der Inhalt sichtbar, wenn du in ein anderes Programm wechselst. Wer das nicht möchte, schaltet **Inhalt verdecken, wenn ein anderes Programm vorne ist** ein; das gilt dann für alle Fenster und Dialoge, auch im Dock. Gesperrt wird in beiden Fällen nach der eingestellten Zeit. Kommst du vor Ablauf der Zeit zurück, geht es ohne Passwort weiter. Nicht verdeckt werden Dialoge von macOS zum Öffnen und Speichern.

**Beim Sperren gehen nicht gespeicherte Eingaben in Formularen und Dialogen verloren.** Eine offene Prüfung im Eingang bleibt dagegen samt Dateien und Entscheidungen verschlüsselt erhalten. Nach dem Entsperren findest du sie unter **Eingang** wieder; BelegBox vergleicht sie dann neu mit deinen Umsätzen. Ein laufender Export bricht ab, starte ihn neu. Gesperrt nimmt BelegBox keine Belege an und gleicht nicht ab. Der Abgleich läuft nach dem Entsperren weiter. Fertig erfasste Belege warten auf dem iPhone, bis du es wieder entsperrst.

Nach fünf falschen Eingaben musst du warten, zuerst 30 Sekunden, später bis zu 15 Minuten. Gelöscht wird dabei nichts.

### Passwort ändern

Unter **Einstellungen › Sicherheit** das bisherige und zweimal das neue Passwort eingeben und **Passwort ändern** wählen. Frühere Sicherungen öffnen weiter mit dem Passwort von damals. Kennt jemand dein altes Passwort, lege eine neue Sicherung an und lösche die alten.

### Passwort vergessen

1. Auf der Sperransicht **Passwort vergessen?** wählen.
2. Den Wiederherstellungscode dieses Geräts eingeben und **Entsperren** wählen.
3. Gleich unter **Einstellungen › Sicherheit** ein neues Passwort festlegen. Das bisherige wird jetzt nicht verlangt, aber nur bis zur nächsten Sperre.

Hast du Touch ID oder Face ID eingeschaltet, kommst du auch damit in die App. Zum Ändern des Passworts brauchst du trotzdem das bisherige oder den Code.

### Neues Gerät freigeben

Ein neues Gerät sieht zuerst nichts. Freigeben kann es nur ein entsperrter Mac mit vollem Bestand.

1. BelegBox auf dem neuen Gerät installieren, Passwort und Code einrichten.
2. Dieselbe Cloud wie auf den anderen Geräten einrichten. Danach zeigt das neue Gerät einen Vergleichscode.
   - **iPhone:** Es fragt von selbst an.
   - **Neuer Mac:** Wähle beim ersten Start **Mit vorhandenem Haushalt verbinden**. Wähle Dienst und Ordner, dann, wem der Mac gehört. Klicke auf **Freigabe anfragen**.
   - **Mac, auf dem BelegBox schon eingerichtet ist:** Richte den Ordner unter **Einstellungen › Abgleich** ein. Klicke dann unter **Einstellungen › Geräte** auf **Freigabe anfragen**.

   Zeigt der Mac keine Anfrage oder verlangt er eine Aktualisierung, läuft auf einem der beiden Geräte eine ältere Fassung: BelegBox dort aktualisieren und neu anfragen.
3. Am freigegebenen Mac **Einstellungen › Geräte** öffnen und unter „Anfragen“ **Freigeben …** wählen. Fehlt die Anfrage, hilft **Nach Anfragen suchen**.
4. Den Code eingeben, den das neue Gerät zeigt. Ab drei Personen wählst du auch, wem das Gerät gehört. Beim Mac wählst du, was er bekommt; beim iPhone nennt es der Dialog. Setze das Häkchen darunter und klicke auf **Freigeben**.

Bis zur Freigabe zeigt der neue Mac „Wartet auf Freigabe“, danach „Wartet auf den ersten Abgleich“. Sobald Namen und Aufteilung da sind, öffnet sich BelegBox von selbst. Du kannst es zwischendurch schließen.

Ein neuer Mac ändert nie Namen, Personen oder Aufteilungen des Haushalts. Hast du dort vorher schon welche eingetragen, gelten nach der Freigabe die des Haushalts. Liegen auf dem Mac schon eigene Umsätze oder Belege, legt BelegBox vor dem Zusammenführen eine Sicherung an:

- **Zu zweit** werden beide Bestände samt Namen und Aufteilungen zusammengeführt. Weichen sie voneinander ab, fragt BelegBox nach.
- **Ab drei Personen** gelten Namen und Aufteilungen des Haushalts; deine Umsätze kommen dazu. Gibt es auf dem Mac eine Person, die der Haushalt nicht kennt, lehnt BelegBox ab. Übertragen und geändert wird dann nichts.

Zeigt das neue Gerät mehrere Kennzeichen zur Auswahl, nimm das, das am freigegebenen Mac unter „Geräte“ neben der Person steht. Belege, die du vor einem Wechsel des Haushalts erfasst hast, hält das iPhone zurück und sendet sie erst nach deiner Bestätigung.

Kommt nach der Anfrage eine Person dazu, tritt eine aus oder wird ein Gerät entzogen, frage auf dem neuen Gerät neu an.

Sind die Codes verschieden, lehne ab. Prüfe dann, wer Zugang zu eurer Cloud hat.

Für einen Mac gibt es zwei Umfänge:

| Umfang | Das bekommt der Mac |
|---|---|
| Nur gemeinsame Belege und eigene private | Gemeinsame Umsätze samt Belegen und die privaten seiner Person. Für ganz private Belege der anderen fehlen ihm die Schlüssel. |
| Alles, auch die privaten Belege aller Personen | Den vollen Bestand. |

Für den eingeschränkten Mac gilt:

- Ist ein Beleg nur zum Teil privat, zeigt er alle Beträge, aber nicht die Angaben zum privaten Teil und nicht das Original. Das iPhone zeigt nur den gemeinsamen Teil, siehe [Beispiel](#belege-die-nur-zum-teil-privat-sind).
- Sein Bestand muss bei der Anfrage leer sein. Der Umfang lässt sich später nicht ändern; dafür den Zugang beenden, BelegBox dort leer einrichten und neu freigeben.
- Die ersten Daten kommen, sobald ein Mac mit vollem Zugang das nächste Mal abgeglichen hat.
- Machst du einen gemeinsamen Beleg später privat, verschwindet er dort mit dem nächsten Abgleich, samt Original. Sicherungen, Exporte und was die Person schon gesehen hat, holt das nicht zurück.
- Enthält ein Dokument auch private Zeilen einer anderen Person, etwa ein Kontoauszug, erscheinen dort nur die gemeinsamen Umsätze, ohne das Original.
- Namen, Personen, Farben und Aufteilungen ändern, Monate abschließen und wieder öffnen, Geräte freigeben und den Haushalt auflösen geht nur an einem Mac mit vollem Zugang.

**Ein Mac mit vollem Zugang sieht die privaten Belege aller Personen.** Er ist nie vorausgewählt; du musst ihn bewusst wählen. Aktualisiert zuerst alle Macs, bevor ihr einen eingeschränkt freigebt. Ein iPhone sieht nur gemeinsame Umsätze, bei teils privaten Belegen nur den gemeinsamen Teil, die ganz privaten seiner Person, den Ausgleich und die eigenen Einreichungen. Eine andere Person in den Einstellungen zu wählen, öffnet keine weiteren Daten.

### Verlorenes Gerät entziehen

1. An einem Mac mit vollem Bestand unter **Einstellungen › Geräte › Freigegebene Geräte** beim Gerät **Entziehen …** wählen. Neue Daten sind damit für das Gerät unlesbar.
2. Den Cloud-Zugang sperren. Nextcloud: das App-Passwort dieses Geräts widerrufen. iCloud Drive: das Gerät aus dem Apple-Account entfernen oder die Ordnerfreigabe beenden.
3. Das Gerät mit „Wo ist?“ sperren oder löschen.
4. Unter **Einstellungen › Sicherung** eine neue Sicherung anlegen. Ältere enthalten noch die bisherigen Schlüssel.

Was das Gerät schon geladen hat, lässt sich nicht zurückholen. Es ist dort weiter durch Gerätesperre und BelegBox-Passwort geschützt. Alte Daten in der Cloud bleiben mit den alten Schlüsseln lesbar, deshalb ist Schritt 2 wichtig.

Haben sich zwei Macs gegenseitig entzogen, hält der Abgleich auf beiden an. Wähle auf dem Mac, der weiter gelten soll, **Dieser Mac gilt weiter …** und danach auf dem anderen **Hier neu anfragen …**. Seine Umsätze und Belege bleiben erhalten. iPhones, die ihm schon gefolgt waren, brauchen eine neue Freigabe.

Ohne Netz gilt der Entzug zunächst nur auf diesem Mac. BelegBox zeigt dann „Noch nicht übertragen“ und holt es beim nächsten Abgleich nach; mit „Jetzt übertragen“ sofort. Entferne den Zugang des Geräts zur Cloud in jedem Fall gleich und prüfe danach die Liste der freigegebenen Geräte: Was du nicht kennst, entziehst du ebenfalls.

### Sicherung auf einem neuen Gerät öffnen

Das geht am Mac, zum Beispiel nach einem Verlust:

1. BelegBox installieren, Passwort und Code für diesen Mac festlegen.
2. Bei „Wie möchtest du beginnen?“ **Stattdessen eine Sicherung wiederherstellen …** wählen. Ist BelegBox schon eingerichtet: **Einstellungen › Sicherung › Sicherungsdatei wählen …**
3. Unter „Passwort oder Code“ eingeben, was beim Erstellen der Sicherung galt, und **Prüfen** wählen.
4. Die Zusammenfassung prüfen und **Bestand ersetzen** wählen.

**Ist die Sicherung älter als die letzten Schlüssel,** meldet der Abgleich, dass dieser Mac keinen Schlüssel hat. Gibt es noch einen anderen Mac mit vollem Zugang, öffne ihn und gleiche ab. Kennt die Sicherung ihn noch nicht, richte BelegBox hier ohne Sicherung neu ein und gib es dort frei. Gibt es keinen, wähle **Einstellungen › Geräte › Verlorenen Mac ersetzen …**. Der Abgleich läuft dann wieder. Was seit der Sicherung dazukam, fehlt endgültig: Umsätze, Belege, Personen und Freigaben. Lege fehlende Personen neu an und gib ihre Geräte neu frei.

Zum Entsperren gelten weiter das Passwort und der Code dieses Macs, nicht die aus der Sicherung. Danach fehlt, was seit der Sicherung dazukam. War der Abgleich eingerichtet, kommt es aus der Cloud zurück, sofern das Gerät freigegeben ist.

Am iPhone gibt es keine Sicherung. Noch nicht gesendete Belege liegen nur dort. Alles andere kommt nach einer neuen Freigabe vom Mac.

### Unverschlüsselt exportieren

Excel, CSV und Archiv sind nicht verschlüsselt. Jeder, der die Datei bekommt, kann sie lesen. Dasselbe gilt für Belege, die du in einem anderen Programm öffnest. BelegBox warnt vorher. Die Datei entsteht erst mit **Unverschlüsselt speichern**, das andere Programm startet erst mit **Öffnen**.

Speichere Exporte nicht im Cloud-Ordner von BelegBox und lösche sie, wenn du sie nicht mehr brauchst.

### Vorhandene Daten umstellen

Nutzt du BelegBox schon, verschlüsselt die neue Fassung deinen Bestand direkt nach dem Festlegen von Passwort und Code.

Vorher:

1. Alle Belege vom iPhone senden und alle Geräte ein letztes Mal abgleichen.
2. Eine Sicherung auf einem anderen Datenträger anlegen.
3. Für freien Speicherplatz sorgen: viermal die Größe der Datenbank, zweimal die der Belege und etwas Reserve. Der Datenordner muss auf einem Laufwerk im Format APFS liegen, wie es bei Macs üblich ist.
4. Zuerst BelegBox auf den iPhones aktualisieren, dann auf den Macs. Eine ältere Fassung kann den neuen Bestand nicht öffnen.

**Am Mac** zeigt „Daten werden verschlüsselt“ jeden Schritt: BelegBox prüft den Bestand, legt eine verschlüsselte Sicherung an, baut daneben einen verschlüsselten Bestand auf und vergleicht beide. Erst wenn alles stimmt, wird umgeschaltet. Bei einem Fehler, einem Abbruch oder zu wenig Speicherplatz bleibt der bisherige Bestand unverändert, und du kannst es erneut versuchen.

**Am iPhone** geschieht das beim ersten Entsperren. Sind Belege, Stand und Einstellungen verglichen, löscht das iPhone die alten, lesbaren Dateien selbst.

#### Alten Bestand am Mac löschen

**Am Mac verschwinden die alten, unverschlüsselten Daten nicht von selbst.** Du findest sie unter **Einstellungen › Sicherheit** im Abschnitt „Alter, unverschlüsselter Bestand“. Lösche sie erst, wenn BelegBox wie gewohnt läuft und du eine neue Sicherung geöffnet hast.

1. Die Liste ansehen: alte Datenbank, alte Belege, unverschlüsselte Sicherungen. **Im Finder zeigen** öffnet den Ort.
2. Steht dort „Beschädigte Belege, nicht übernommen“, vorher sichern, was du noch brauchst. Es gibt sie nur noch hier.
3. **Endgültig löschen …** wählen und bestätigen. Die Dateien landen nicht im Papierkorb und lassen sich nicht zurückholen.

BelegBox löscht nur die angezeigten Dateien und nur, wenn sich der neue Bestand öffnen lässt. Eigene Dateien in diesem Ordner bleiben liegen.

#### Cloud umstellen

1. Am ersten Mac **Einstellungen › Geräte › Verschlüsselt übernehmen …** wählen. BelegBox legt eine Sicherung an, überträgt alles verschlüsselt in neue Ordner und prüft das Ergebnis. Fassungen, die sich noch nicht umstellen lassen, halten danach an und verlangen ein Update.
2. Weitere Macs und die iPhones [freigeben](#neues-gerät-freigeben). Den Ordner für andere Personen erst freigeben, wenn der unverschlüsselte Bestand gelöscht ist.

Ein iPhone mit der alten Fassung sendet bis zum Update weiter unverschlüsselt. Der Mac holt auch diese Belege ab. Deshalb die iPhones zuerst aktualisieren.

Den alten Bestand in der Cloud zeigt **Einstellungen › Geräte › Unverschlüsselter Bestand › Suchen und anzeigen …**. Vor dem Löschen prüft BelegBox, ob alles verschlüsselt übernommen ist, und löscht genau die gezeigten Dateien. Bestätige erst, wenn alle Geräte laufen und du eine neue Sicherung geöffnet hast.

Diese Kopien erreicht BelegBox nicht oder nicht sicher. Räume sie selbst auf:

| Kopie | Was du tun kannst |
|---|---|
| Papierkorb am Mac | entleeren |
| Papierkorb der Cloud | Nextcloud: „Gelöschte Dateien“ leeren. iCloud Drive: „Zuletzt gelöscht“ leeren. Auch bei den anderen Personen nachsehen. |
| Versionsverlauf der Cloud | Nextcloud hebt ältere Fassungen auf. Dort löschen oder den Ablauf abwarten. |
| Sicherungen des Cloud-Anbieters | Den Betreiber nach der Aufbewahrung fragen. |
| Time Machine und andere Sicherungen des Macs | Alte Stände enthalten den alten Bestand. Sicherungen verschlüsseln oder die alten Stände löschen. |
| Gerätesicherungen des iPhones | Alte Sicherungen in iCloud oder am Mac löschen, sobald es eine neue gibt. |
| Alte Geräte | BelegBox samt Datenordner entfernen, vor der Weitergabe das ganze Gerät löschen. |
| Frühere Sicherungsdateien und Exporte | auf Laufwerken, in Downloads und in E-Mails suchen und löschen |

Schalte am Mac FileVault ein und sperre das iPhone mit einem Code. Auf einer SSD lassen sich einzelne Dateien nicht zuverlässig überschreiben.

### Wann Daten endgültig verloren sind

| Was du noch hast | Zugriff |
|---|---|
| Gerät und Passwort oder Code | ja |
| Sicherung und Passwort oder Code von damals | ja, auf dem Stand der Sicherung |
| Einen anderen freigegebenen Mac mit vollem Bestand | ja, auf dem Stand des letzten Abgleichs |
| Gerät oder Sicherung, aber weder Passwort noch Code | **nein** |
| Passwort und Code, aber weder Gerät noch Sicherung | **nein**, auch nicht mit dem Cloud-Ordner |
| Nur noch ein iPhone | nur, was dort zu sehen ist. Der volle Bestand ist verloren. |

Touch ID und Face ID ersetzen Passwort und Code nicht. **Niemand kann verlorene Daten zurückholen, auch nicht der Herausgeber, Apple oder der Cloud-Anbieter.** Prüfe deshalb einmal im Jahr, ob du den Code noch findest und eine Sicherung auf einem anderen Datenträger hast.

## Wenn etwas nicht klappt

| Meldung oder Problem | Lösung |
|---|---|
| Ein Umsatz zählt nicht mit | In der Übersicht „Anzeigen“ oder „Klären“ wählen. Meist fehlt der Zahler oder ein Verdacht ist offen. |
| Der Monat lässt sich nicht abschließen | Die Prüfliste nennt jedes Hindernis. Ein Klick führt dorthin. |
| Der Abgleich meldet falsche Zugangsdaten | Nextcloud: ein neues App-Passwort anlegen und in BelegBox eintragen. |
| Der iCloud-Ordner ist nicht erreichbar | In den Einstellungen den Ordner noch einmal auswählen. Am Gerät muss iCloud Drive eingeschaltet sein. |
| Mit iCloud Drive hängt der Abgleich oder es fehlen Daten | Mac: den BelegBox-Ordner im Finder mit der rechten Maustaste anklicken und **Laden und behalten** wählen. iPhone und iPad: in der App „Dateien“ lange auf den Ordner drücken und **Laden und behalten** wählen. Das auf jedem Gerät einschalten und danach erneut abgleichen. iCloud hält die Dateien dann ständig auf dem Gerät bereit. Steht dort „Wartet auf die Cloud“, lädt iCloud den Ordner noch. Der Abgleich läuft danach von selbst weiter. |
| „Zu viele Fehlversuche.“ | Die angezeigte Zeit warten. Es wird nichts gelöscht, ein Neustart verkürzt die Zeit nicht. |
| „Der Code gehört nicht zu diesem Gerät.“ | Jedes Gerät hat einen eigenen Code. Nach einem neuen Code gilt der alte nur noch für ältere Sicherungen. |
| „Fingerabdrücke oder Gesicht wurden auf diesem Gerät geändert.“ | Passwort eingeben und Touch ID oder Face ID unter Einstellungen › Sicherheit neu einschalten. |
| „Schlüsseldatei fehlt“ | BelegBox hat nichts verändert. Mac: `Schluessel.json` aus einer Kopie des Datenordners zurückholen, zum Beispiel aus Time Machine, dann **Erneut prüfen**. Geht das nicht, auf derselben Seite **Sicherung wählen …** und mit dem damaligen Passwort oder Code einsetzen. iPhone: neu starten und erneut prüfen. |
| „Löschen nicht abgeschlossen“ | **Erneut versuchen** wählen. BelegBox löscht dann den Rest. |
| „Eine andere BelegBox verwendet diesen Bestand gerade“ | Das andere BelegBox beenden und erneut versuchen. |
| „Die Schlüsseldatei dieses Geräts ist beschädigt.“ | Mac: auf der Sperrseite **Sicherung wählen …** und mit dem damaligen Passwort oder Code einsetzen. Danach gilt dieses Passwort. Den Datenordner vorher nicht löschen. |
| „Eine verschlüsselte Datei ist verändert, vertauscht oder gehört zu einem anderen Schlüssel.“ | Nichts löschen. Prüfen, wer Zugang zur Cloud hat, und die Datei dort aus dem Versionsverlauf zurückholen. |
| „In der Cloud liegen Daten einer neueren Version von BelegBox.“ | BelegBox auf diesem Mac aktualisieren. Bis dahin ruht hier der Abgleich, eigene Änderungen warten. Das passiert mit Version 1.0.0 und 1.0.1, sobald ein anderes Gerät einen Artikel eingetragen hat, mit jeder Version vor 1.1, sobald eine dritte Person angelegt ist, und mit jeder Version vor 1.2, sobald eine Bankverbindung hinterlegt ist. Verloren geht nichts. |
| Der Vergleichscode passt nicht, obwohl er richtig abgetippt ist | Seit der Anfrage kam eine Person dazu, trat eine aus oder wurde ein Gerät entzogen. Auf dem neuen Gerät neu anfragen. |
| Eine Person lässt sich nicht anlegen | Alle fünf Plätze sind belegt, der Name ist vergeben oder ein Monat ab dem Beginn ist abgeschlossen. Wer in diesem Jahr ausgetreten ist, belegt noch einen Platz. Du kannst ihn [vorher frei machen](#ausgetretene-entfernen). |
| Ihr habt plötzlich mehr als fünf Personen | Zwei Macs haben gleichzeitig jemanden angelegt. Es geht nichts verloren. Entscheidet, wer wieder austritt. |
| „In der Cloud liegen Daten, für die dieses Gerät keinen Schlüssel hat.“ | Einen anderen freigegebenen Mac öffnen und abgleichen. Stammt dieser Mac aus einer älteren Sicherung und gibt es keinen anderen: siehe [Sicherung auf einem neuen Gerät öffnen](#sicherung-auf-einem-neuen-gerät-öffnen). |
| In der Cloud fehlen Daten | Dort aus dem Papierkorb zurückholen oder am Mac „Bestand ergänzen …“ wählen. |
| „Auf diesem Mac fehlt eine Änderung, die ein anderer Mac schon kennt.“ | BelegBox auf allen anderen Macs öffnen und abgleichen. „Bestand ergänzen …“ nur, wenn die Änderung endgültig verloren ist. |
| Die Datenbank lässt sich nicht öffnen | BelegBox verändert sie nicht und zeigt den Speicherort. Dort liegt auch der Ordner „Sicherungen“. |
| Menüs oder Dialoge erscheinen noch in der alten Sprache | BelegBox beenden und wieder öffnen. |
| Das iPhone zeigt keine Daten | Am Mac den Abgleich einschalten und „Jetzt abgleichen“ wählen. |

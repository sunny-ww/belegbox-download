# Benutzerhandbuch – BelegBox 1.0

Installation und Update stehen in der [Übersicht](README.md). Die App für iPhone und iPad ist noch nicht veröffentlicht; ihre Abschnitte gelten, sobald es sie gibt.

> Der Abgleich ist bisher vor allem mit automatischen Tests geprüft. Lege regelmäßig eine Sicherung an einem anderen Ort an.

## So funktioniert die Abrechnung

Ihr erfasst gemeinsame Ausgaben und wer sie bezahlt hat. BelegBox teilt jede Ausgabe nach eurer Quote und zeigt am Monatsende, wer wem wie viel überweist. BelegBox löst nie selbst eine Überweisung aus.

Ein Umsatz zählt erst, wenn Betrag, Zahler und Monat feststehen und kein Verdacht auf eine Doppelbuchung offen ist. Bis dahin steht er unter „Zu prüfen“.

## Mac

### Erster Start

Zuerst das BelegBox-Passwort festlegen und den Wiederherstellungscode aufschreiben, siehe [Sicherheit](#sicherheit).

Danach Namen und Aufteilung eintragen, zum Beispiel 60 %, und den Monat wählen, ab dem sie gilt. Mit **Einrichten** abschließen. Beides lässt sich in den Einstellungen ändern. Eine neue Aufteilung gilt ab einem Monat, frühere Monate bleiben unverändert.

Hast du schon eine Sicherung, wähle an dieser Stelle **Stattdessen eine Sicherung wiederherstellen …**, siehe [Sicherung auf einem neuen Gerät öffnen](#sicherung-auf-einem-neuen-gerät-öffnen). Liegt auf dem Mac noch ein Bestand einer früheren Fassung, stellt BelegBox ihn nach der Codeprobe um, siehe [Vorhandene Daten umstellen](#vorhandene-daten-umstellen).

### Übersicht

Oben steht der Ausgleich des Monats. „Wie berechnet?“ zeigt den Rechenweg. Darunter stehen offene Prüffälle, erwartete wiederkehrende Umsätze, Verlauf, Kategorien und die letzten Umsätze.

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
| Eigene Quote | abweichende Aufteilung für diese Position |
| Nur Person 1, Nur Person 2 (eure Namen) | gehört einer Person allein |
| Ignorieren | zählt nicht, mit Begründung |

Mit **Gemeinsam** oder **Privat** legst du den ganzen Beleg fest, im Umsatzformular ebenso wie in der Prüfansicht, dort auch für mehrere Zeilen zusammen. Privat gehört nur der Person, die bezahlt hat, und ändert den Ausgleich nicht. Dafür muss feststehen, wer bezahlt hat; wechselt der Zahler, gehört der Beleg der neuen Person. Sind nur einzelne Positionen privat, bleibt der Beleg gemeinsam.

Ein Mac mit eingeschränktem Zugang bekommt gemeinsame Belege und die eigenen privaten. Ein Mac mit vollem Zugang sieht alles.

Womit neue Belege beginnen, stellst du unter **Einstellungen › Datenschutz** ein, am iPhone in den Einstellungen unter „Neue Belege“. Standard ist gemeinsam. Die Vorbelegung gilt nur auf diesem Gerät und ändert vorhandene Umsätze nicht. Eine Händlerregel mit eigener Aufteilung geht am Mac vor.

Der Monat ergibt sich in dieser Reihenfolge: von Hand gewählt, Wertstellung, Belegdatum, angezeigter Monat.

⌘Z macht die letzte Änderung rückgängig. Wiederholen gibt es dafür nicht. Frühere Fassungen stehen im Verlauf des Umsatzes.

### Ausgleich bezahlen

Nach der Überweisung mit ⇧⌘N die Zahlung erfassen. Teilbeträge sind möglich, auch nach dem Abschluss.

### Monat abschließen

1. **Abschlüsse** öffnen und die Prüfliste abarbeiten.
2. **Monat abschließen** wählen. Danach sind die Umsätze des Monats geschützt.
3. Für Korrekturen den Monat mit einer Begründung wieder öffnen. Beim nächsten Abschluss entsteht eine neue Version, ältere bleiben vergleichbar. Beim Öffnen werden auch zurückgestellte Korrekturen aus dem Abgleich wirksam.

### Exportieren

Unter **Abschlüsse** „Exportieren“ wählen und das Format bestimmen:

| Format | Inhalt |
|---|---|
| Excel (.xlsx) | vollständige Arbeitsmappe mit allen Blättern |
| CSV (.csv) | nur die Umsatzliste |
| Archiv (.zip) | Excel-Datei und Originalbelege |

Die letzte Wahl bleibt gespeichert. Vor dem Abschluss ist die Datei als Entwurf gekennzeichnet. Exporte sind nicht verschlüsselt, siehe [Unverschlüsselt exportieren](#unverschlüsselt-exportieren).

**Exportierte Dateien sind nicht verschlüsselt.** BelegBox weist bei jedem Export darauf hin und schreibt erst, wenn du **Unverschlüsselt speichern** wählst. Liegt das Ziel in einem Cloud-Ordner, steht das eigens dabei. In den Abgleichordner von BelegBox lässt sich nicht exportieren.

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

Zum Wiederherstellen **Sicherungsdatei wählen …** und danach **Prüfen**. BelegBox zeigt, was die Datei enthält. Erst **Bestand ersetzen** tauscht den Bestand aus. Der bisherige bleibt unter „Bestand vor Wiederherstellungen“ erhalten. Sicherungen dieses Macs brauchen keine Eingabe. Ältere Sicherungen mit eigenem Passwort öffnen weiter mit diesem Passwort.

Liegen noch unverschlüsselte Sicherungen einer früheren Fassung auf dem Mac, weist BelegBox darauf hin. **Jetzt verschlüsseln** wandelt sie um. Kopien auf anderen Laufwerken und in Time Machine bleiben lesbar.

### Abgleich

Unter **Einstellungen › Abgleich** iCloud Drive oder Nextcloud einrichten. Alle Geräte verwenden denselben Dienst. In der Cloud liegen nur verschlüsselte Daten, und jedes neue Gerät braucht eine [Freigabe](#neues-gerät-freigeben). Anzahl, Größe und Zeitpunkte der Dateien bleiben für den Anbieter sichtbar. Der Stand steht unten in der Seitenleiste. Ohne Verbindung arbeitet BelegBox lokal weiter und überträgt später.

Ist eine Datei in der Cloud verändert, vertauscht oder unlesbar, hält BelegBox den Abgleich an und überschreibt nichts.

Haben beide Macs denselben Umsatz gleichzeitig geändert, zeigt BelegBox beide Fassungen nebeneinander. Bis zur Entscheidung zählt der Umsatz nicht.

Fehlen in der Cloud Daten, die schon übertragen waren, hält BelegBox den Abgleich an. Hole sie beim Anbieter aus dem Papierkorb zurück, oder wähle „Bestand ergänzen …“, um den Stand dieses Macs erneut zu übertragen.

Fehlt auf einem Mac eine Änderung, die ein anderer schon kennt, gibt er iPhones und eingeschränkten Macs keinen neuen Stand mehr. So erscheint nichts wieder, was inzwischen privat ist. Meist löst es sich mit dem nächsten Abgleich der anderen Macs. Dauert es länger als eine Stunde, meldet BelegBox es. „Bestand ergänzen …“ gibt die fehlenden Änderungen auf; wähle es erst, wenn sie auf keinem Mac und nicht im Papierkorb der Cloud zu finden sind. Prüfe danach, ob alles Private noch privat ist.

### Updates

**Einstellungen › Updates** zeigt die installierte Version. **Nach Updates suchen …** dort oder im Menü **BelegBox** zeigt neue Versionen und installiert sie nach deiner Bestätigung.

Mit **Automatisch suchen** sucht BelegBox täglich, wöchentlich oder monatlich von selbst, solange es geöffnet ist. Ab Werk steht die Auswahl auf „Nie“. Eine neue Version meldet BelegBox unten im Fenster; geladen und installiert wird sie erst, wenn du es bestätigst.

Eure Daten bleiben erhalten. In der Fassung aus dem Mac App Store fehlt der Bereich; dort kommen Updates über den App Store.

### Datenschutz und Löschen

Am Mac **Einstellungen › Datenschutz**, am iPhone **Einstellungen › Datenschutz und Löschen** zeigt, wo Daten liegen und wohin Verbindungen gehen. Vor jedem Löschen steht dort, was entfernt wird, was bleibt und welche Folgen das hat:

| Weg | Wird entfernt | Bleibt |
|---|---|---|
| Daten dieses Macs oder iPhones entfernen … | Bestand, Belege, Sicherungen im Datenordner, Verbindung, Passwort und Code | Cloud, andere Geräte, Sicherungen und Exporte an anderen Orten |
| Cloud trennen … | Verbindung und Zugangsdaten auf diesem Gerät, am iPhone auch der letzte Stand vom Mac | Daten in der Cloud; am Mac der ganze Bestand, am iPhone die erfassten Belege |
| Eigene Daten in der Cloud löschen … | eigene Einsendungen und der eigene Stand | gemeinsame Abrechnung; noch nicht übernommene Einsendungen sind verloren |
| Haushalt auflösen … (nur Mac) | alles in der Cloud und auf diesem Mac | was andere Geräte schon geladen haben |

Lege vor dem Auflösen eine Sicherung an einem anderen Ort an und beende BelegBox auf den anderen Geräten. Zur Bestätigung musst du „auflösen“ eingeben. Papierkorb und ältere Fassungen beim Cloud-Anbieter leerst du selbst.

Herausgeber, Kontakt und Datenschutzerklärung sind dort noch nicht hinterlegt.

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

### Einrichten

Zuerst das BelegBox-Passwort festlegen und den Wiederherstellungscode aufschreiben, siehe [Sicherheit](#sicherheit). Dann wählen, wem das iPhone gehört, und denselben Dienst wie am Mac einrichten. Das geht auch später: Belege bleiben bis dahin auf dem iPhone. Zum Schluss das iPhone am Mac [freigeben](#neues-gerät-freigeben).

Alle Geräte verwenden denselben Ordner. Gehört das iPhone der zweiten Person, gib ihr den Ordner vorher in der Cloud frei, mit Schreibrecht. Am iPhone wählt sie ihn einmal aus; ihren Bereich darin findet BelegBox selbst.

### Belege senden

- **Beleg scannen** nimmt auch mehrere Seiten auf.
- **Foto oder PDF auswählen** nimmt vorhandene Dateien.
- In anderen Apps **Teilen** und dann BelegBox wählen. Auch hier musst du mit Face ID, Touch ID oder dem Passwort entsperren. Der Wiederherstellungscode geht nur in der App. BelegBox muss vorher einmal eingerichtet sein.

Betrag, Händler und Datum werden vorgeschlagen. Den Artikel kannst du selbst dazuschreiben. Beim Teilen gibt es keine Vorschläge, dort liest erst der Mac den Beleg. Ob der Beleg gemeinsam oder privat ist, wählst du vor dem Senden. Ohne Netz wird später gesendet.

„In Prüfung am Mac“ heißt: angekommen, aber noch nicht entschieden. Danach steht dort „Übernommen“ oder „Abgelehnt“ mit Grund.

### Gemeinsam und Ausgleich

Beide Ansichten zeigen den Stand, den der Mac zuletzt gesendet hat. Private Positionen der anderen Person erscheinen nicht.

## Sicherheit


BelegBox verschlüsselt deine Daten auf dem Gerät, in Sicherungen und in der Cloud. Lesen kann sie nur eine entsperrte BelegBox auf einem freigegebenen Gerät. Wo hier **Einstellungen › Sicherheit** steht, tippst du am iPhone dort auf „Passwort, Sperre und Code“.

Davor schützt BelegBox nicht:

- ein entsperrtes Gerät in fremden Händen oder Schadsoftware auf dem Gerät
- Dateien, die du selbst exportierst
- Daten, die ein später entzogenes Gerät schon geladen hat

### Passwort festlegen

Beim ersten Start richtest du auf jedem Gerät ein eigenes BelegBox-Passwort ein. Es gilt nur dort und wird nirgends übertragen. Gib es niemandem weiter, auch nicht der anderen Person im Haushalt.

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
2. Dieselbe Cloud wie auf den anderen Geräten einrichten. Ein iPhone fragt danach von selbst an, am Mac wählst du **Einstellungen › Abgleich › Freigabe anfragen**. Das neue Gerät zeigt einen Vergleichscode. Zeigt der Mac keine Anfrage oder verlangt er eine Aktualisierung, läuft auf einem der beiden Geräte eine ältere Fassung: BelegBox dort aktualisieren und neu anfragen.
3. Am freigegebenen Mac **Einstellungen › Abgleich** öffnen und unter „Anfragen“ **Freigeben …** wählen. Fehlt die Anfrage, hilft **Nach Anfragen suchen**.
4. Den Code eingeben, den das neue Gerät zeigt. Beim Mac wählst du, was er bekommt; beim iPhone nennt es der Dialog. Dann **Freigeben**.

Zeigt das iPhone mehrere Kennzeichen zur Auswahl, nimm das, das am Mac neben der Person steht. Belege, die du vor einem Wechsel des Haushalts erfasst hast, hält das iPhone zurück und sendet sie erst nach deiner Bestätigung.

Sind die Codes verschieden, lehne ab. Prüfe dann, wer Zugang zu eurer Cloud hat.

Für einen Mac gibt es zwei Umfänge:

| Umfang | Das bekommt der Mac |
|---|---|
| Nur gemeinsame Belege und eigene private | Gemeinsame Umsätze samt Belegen und die privaten seiner Person. Für private Belege der anderen fehlen ihm die Schlüssel. |
| Alles, auch private Belege beider Personen | Den vollen Bestand. |

Für den eingeschränkten Mac gilt:

- Sein Bestand muss bei der Anfrage leer sein. Der Umfang lässt sich später nicht ändern; dafür den Zugang beenden, BelegBox dort leer einrichten und neu freigeben.
- Die ersten Daten kommen, sobald ein Mac mit vollem Zugang das nächste Mal abgeglichen hat.
- Machst du einen gemeinsamen Beleg später privat, verschwindet er dort mit dem nächsten Abgleich, samt Original. Sicherungen, Exporte und was die Person schon gesehen hat, holt das nicht zurück.
- Enthält ein Dokument auch private Zeilen der anderen Person, etwa ein Kontoauszug, erscheinen dort nur die gemeinsamen Umsätze, ohne das Original.
- Monate abschließen und wieder öffnen, Geräte freigeben und den Haushalt auflösen geht nur an einem Mac mit vollem Zugang.

**Ein Mac mit vollem Zugang sieht die privaten Belege beider Personen.** Aktualisiert zuerst alle Macs, bevor ihr einen eingeschränkt freigebt. Ein iPhone sieht nur gemeinsame Umsätze, den Ausgleich und die eigenen Einreichungen. Eine andere Person in den Einstellungen zu wählen, öffnet keine weiteren Daten.

### Verlorenes Gerät entziehen

1. An einem Mac mit vollem Bestand unter **Einstellungen › Abgleich › Freigegebene Geräte** beim Gerät **Entziehen …** wählen. Neue Daten sind damit für das Gerät unlesbar.
2. Den Cloud-Zugang sperren. Nextcloud: das App-Passwort dieses Geräts widerrufen. iCloud Drive: das Gerät aus dem Apple-Account entfernen oder die Ordnerfreigabe beenden.
3. Das Gerät mit „Wo ist?“ sperren oder löschen.
4. Unter **Einstellungen › Sicherung** eine neue Sicherung anlegen. Ältere enthalten noch die bisherigen Schlüssel.

Was das Gerät schon geladen hat, lässt sich nicht zurückholen. Es ist dort weiter durch Gerätesperre und BelegBox-Passwort geschützt. Alte Daten in der Cloud bleiben mit den alten Schlüsseln lesbar, deshalb ist Schritt 2 wichtig.

Haben sich zwei Macs gegenseitig entzogen, hält der Abgleich auf beiden an. Wähle auf dem Mac, der weiter gelten soll, **Dieser Mac gilt weiter …** und danach auf dem anderen **Hier neu anfragen …**. Seine Umsätze und Belege bleiben erhalten. iPhones, die ihm schon gefolgt waren, brauchen eine neue Freigabe.

Ohne Netz gilt der Entzug zunächst nur auf diesem Mac. BelegBox zeigt dann „Noch nicht übertragen“ und holt es beim nächsten Abgleich nach; mit „Jetzt übertragen“ sofort. Entferne den Zugang des Geräts zur Cloud in jedem Fall gleich und prüfe danach die Liste der freigegebenen Geräte: Was du nicht kennst, entziehst du ebenfalls.

### Sicherung auf einem neuen Gerät öffnen

Das geht am Mac, zum Beispiel nach einem Verlust:

1. BelegBox installieren, Passwort und Code für diesen Mac festlegen.
2. Bei Namen und Aufteilung **Stattdessen eine Sicherung wiederherstellen …** wählen. Ist BelegBox schon eingerichtet: **Einstellungen › Sicherung › Sicherungsdatei wählen …**
3. Unter „Passwort oder Code“ eingeben, was beim Erstellen der Sicherung galt, und **Prüfen** wählen.
4. Die Zusammenfassung prüfen und **Bestand ersetzen** wählen.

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

1. Am ersten Mac **Einstellungen › Abgleich › Verschlüsselt übernehmen …** wählen. BelegBox legt eine Sicherung an, überträgt alles verschlüsselt in neue Ordner und prüft das Ergebnis. Fassungen, die sich noch nicht umstellen lassen, halten danach an und verlangen ein Update.
2. Den zweiten Mac und die iPhones [freigeben](#neues-gerät-freigeben). Den Ordner für die zweite Person erst freigeben, wenn der unverschlüsselte Bestand gelöscht ist.

Ein iPhone mit der alten Fassung sendet bis zum Update weiter unverschlüsselt. Der Mac holt auch diese Belege ab. Deshalb die iPhones zuerst aktualisieren.

Den alten Bestand in der Cloud zeigt **Einstellungen › Abgleich › Unverschlüsselter Bestand › Suchen und anzeigen …**. Vor dem Löschen prüft BelegBox, ob alles verschlüsselt übernommen ist, und löscht genau die gezeigten Dateien. Bestätige erst, wenn alle Geräte laufen und du eine neue Sicherung geöffnet hast.

Diese Kopien erreicht BelegBox nicht oder nicht sicher. Räume sie selbst auf:

| Kopie | Was du tun kannst |
|---|---|
| Papierkorb am Mac | entleeren |
| Papierkorb der Cloud | Nextcloud: „Gelöschte Dateien“ leeren. iCloud Drive: „Zuletzt gelöscht“ leeren. Auch bei der anderen Person nachsehen. |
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
| „Zu viele Fehlversuche.“ | Die angezeigte Zeit warten. Es wird nichts gelöscht, ein Neustart verkürzt die Zeit nicht. |
| „Der Code gehört nicht zu diesem Gerät.“ | Jedes Gerät hat einen eigenen Code. Nach einem neuen Code gilt der alte nur noch für ältere Sicherungen. |
| „Fingerabdrücke oder Gesicht wurden auf diesem Gerät geändert.“ | Passwort eingeben und Touch ID oder Face ID unter Einstellungen › Sicherheit neu einschalten. |
| „Schlüsseldatei fehlt“ | BelegBox hat nichts verändert. Mac: `Schluessel.json` aus einer Kopie des Datenordners zurückholen, zum Beispiel aus Time Machine, dann **Erneut prüfen**. Geht das nicht, auf derselben Seite **Sicherung wählen …** und mit dem damaligen Passwort oder Code einsetzen. iPhone: neu starten und erneut prüfen. |
| „Löschen nicht abgeschlossen“ | **Erneut versuchen** wählen. BelegBox löscht dann den Rest. |
| „Eine andere BelegBox verwendet diesen Bestand gerade“ | Das andere BelegBox beenden und erneut versuchen. |
| „Die Schlüsseldatei dieses Geräts ist beschädigt.“ | Mac: auf der Sperrseite **Sicherung wählen …** und mit dem damaligen Passwort oder Code einsetzen. Danach gilt dieses Passwort. Den Datenordner vorher nicht löschen. |
| „Eine verschlüsselte Datei ist verändert, vertauscht oder gehört zu einem anderen Schlüssel.“ | Nichts löschen. Prüfen, wer Zugang zur Cloud hat, und die Datei dort aus dem Versionsverlauf zurückholen. |
| „In der Cloud liegen Daten einer neueren Version von BelegBox.“ | BelegBox auf diesem Mac aktualisieren. Bis dahin ruht hier der Abgleich, eigene Änderungen warten. Das passiert mit Version 1.0.0 und 1.0.1, sobald ein anderes Gerät einen Artikel eingetragen hat. Verloren geht nichts. |
| In der Cloud fehlen Daten | Dort aus dem Papierkorb zurückholen oder am Mac „Bestand ergänzen …“ wählen. |
| „Auf diesem Mac fehlt eine Änderung, die ein anderer Mac schon kennt.“ | BelegBox auf allen anderen Macs öffnen und abgleichen. „Bestand ergänzen …“ nur, wenn die Änderung endgültig verloren ist. |
| Die Datenbank lässt sich nicht öffnen | BelegBox verändert sie nicht und zeigt den Speicherort. Dort liegt auch der Ordner „Sicherungen“. |
| Das iPhone zeigt keine Daten | Am Mac den Abgleich einschalten und „Jetzt abgleichen“ wählen. |

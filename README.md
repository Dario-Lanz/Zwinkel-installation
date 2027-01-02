# Zwinkel

<img src="Zwinkel-Symbol.png" alt="Symbol von Zwinkel: ein Gesicht, das zwinkert" width="160">

Zwinkel ist eine Uhr mit Gesicht für ein kleines Touch-Display. Er weckt, erinnert an Termine und Müllabfuhr, zeigt Wetter, Bitcoin und Aktien, spielt Radio und Musik und kennt 43 Spiele. Er zeigt Stimmungen, sagt in einer Sprechblase Bescheid und schläft nachts.

Hier gibt es die Software für das Gerät und das Flash-Programm für Windows und Mac, mit dem sie auf das Gerät kommt.

## Herunterladen

Tabelle 1: Dateien zum Herunterladen

| Datei | Wofür |
|---|---|
| `20270102_v1.0.13_Zwinkel_Software.zwinkel` | Die Software für Zwinkel, Version 1.0.13 |
| `20270102_v1.0.11_Zwinkel_Flash-Programm-Windows.zip` | Das Flash-Programm für Windows, Version 1.0.11 vom 02.01.2027 |
| `20261227_v1.0.11_Zwinkel_Flash-Programm-Mac.zip` | Das Flash-Programm für den Mac, Version 1.0.11 vom 27.12.2026 |

Gebraucht werden zwei Dateien: die Software und das Flash-Programm für den eigenen Rechner. Die Versionsnummern dürfen sich unterscheiden: Das Flash-Programm 1.0.11 liest auch die Software 1.0.13. Das Flash-Programm spielt die Software auf, verwaltet Zwinkel und liefert die Werte für PC-Status, Agentenmonitor, Spotify, Discord und Makrotasten.

Zum Laden auf den Dateinamen klicken, dann auf der nächsten Seite oben rechts auf das Symbol „Download raw file“.

## Verbessertes Flash-Programm für Windows

Das erste Flash-Programm 1.0.11 meldete an zwei Windows-Rechnern beim Aufspielen „Der Anschluss konnte nicht geöffnet werden“. Das ist seit dem Programm vom 01.01.2027 behoben und an zwei Windows-Rechnern erprobt.

Mit dem Programm vom 02.01.2027 genügt zum Verbinden ein Klick: Es findet Zwinkel selbst, das Auswählen eines Anschlusses wie COM4 entfällt. Dieser neue Ablauf ist mit automatischen Tests geprüft, mit einem echten Zwinkel unter Windows noch nicht. Die Versionsnummer ist gleich geblieben. Oben auf der Seite des Programms muss „Flash-Programm 1.0.11 vom 02.01.2027“ stehen.

## Neu in der Software 1.0.13

1. Mikrofon im Schnellzugriff: von oben nach unten wischen und das USB-Mikrofon mit einem Tippen ein- oder ausschalten. Eingeschaltet ist der Schalter rot. Beim Umschalten ist die USB-Verbindung kurz getrennt.
2. Spiel „Rechnen“: zehn Aufgaben je Runde, ohne Zeitdruck. Nach einem Fehler zeigt Zwinkel die Aufgabe als Punkte zum Abzählen.
3. Spiel „Nonogramm“: 36 Bilder in drei Größen. Jedes hat genau eine Lösung und geht ohne Raten auf.
4. Der Bitcoin-Bereich ist jetzt die Ansicht „Kacheln“, und es gibt sie für jede Kryptowährung: Kurs, Verlauf, Rechner und Preisalarm, bei Bitcoin auch Netzwerk, Bitaxe und Kalender. Der Knopf „Bitcoin-Bereich“ in der App „Aktien“ entfällt. Zu den Kacheln führen ein Tippen auf die Währung und dann Wischen.
5. Tanzen zu Musik im Raum: Zwinkel findet den Takt auch bei Lautsprechern mit wenig Bass. Dafür müssen „Zwinkel tanzt zur Musik“ und „Reagiert auch auf fremde Musik“ eingeschaltet sein, sein Gesicht muss zu sehen sein, und kein eigenes Radio oder Lied darf auf Pause stehen. Bei leiser Musik findet er den Takt oft nicht. Gemessen ist das mit künstlicher Musik, mit echter noch nicht.
6. Geräusche und Musik aus Zwinkel brauchen weniger Rechenzeit.

Wer später von 1.0.13 auf 1.0.11 zurückgeht, verliert dort fast alle Bestwerte der Spiele.

## Neu seit 1.0.9

1. Mehr zu Bitcoin in der App „Aktien“: Kurs in Euro und Dollar, Verlauf von 24 Stunden bis zurück ins Jahr 2010, Blockhöhe und Gebühren, Bitaxe, Kalender, Satoshi-Rechner und Preisalarm.
2. Neue Ansichten für Krypto, Aktien und ETF, zum Beispiel als Uhr mit Kurs. Wischen wechselt die Ansicht. Reihenfolge und Auswahl stehen in den Einstellungen und gelten für alle Werte.
3. Kennzahlen von Firmen über mehrere Jahre und der Termin der nächsten Dividende.
4. Bitcoin-Dashboard im Flash-Programm: der Bereich „Bitcoin“ zeigt die Werte von Zwinkel am Rechner, über das USB-Kabel.
5. App „Passwort“: erzeugt Passwörter mit einstellbarer Länge.
6. Kurse werden nur geholt, solange ihre Ansicht offen ist, dazu für Preisalarme. Der Abstand ist einstellbar. Bei mehreren Aktien wird er länger, weil der kostenlose Tarif von Twelve Data begrenzt ist.
7. USB-Mikrofon überarbeitet: Im Test am Mac gab es sieben Minuten lang keine Lücken, während Zwinkel nebenbei Daten lud. Ein Tipp auf das rote Mikrofonzeichen öffnet jetzt das Menü.

Die Einstellungen auf Zwinkel bleiben beim Aufspielen erhalten.

Bitcoin und andere Kryptowährungen gehen ohne Anmeldung. Aktien und ETF brauchen einen eigenen Schlüssel von Twelve Data, der Termin der Dividende einen von Alpha Vantage. Mit echten Schlüsseln und mit einem echten Bitaxe ist das noch nicht erprobt, der Preisalarm am Gerät ebenfalls nicht.

## Was gebraucht wird

Tabelle 2: Voraussetzungen

| Was | Welche |
|---|---|
| Gerät | Freenove ESP32-S3 Display FNK0104N, 3,5 Zoll, 16 MB Flash, 8 MB PSRAM |
| Rechner | Windows 10 oder 11 mit 64 Bit, oder ein Mac mit Apple-Chip ab macOS 12.1 |
| Browser | Google Chrome oder Microsoft Edge |
| Kabel | USB-C-Kabel, das auch Daten überträgt |

Andere Geräte sind nicht geprüft. Das Flash-Programm vergleicht das Gerät vor dem Aufspielen mit der Software und spielt nur auf, wenn beides zusammenpasst.

## Einrichten

Zuerst das Flash-Programm starten, dann die Software aufspielen.

### Flash-Programm unter Windows starten

Ein älteres Flash-Programm vorher beenden, siehe „Von einer älteren Version kommen“.

1. Die Datei `20270102_v1.0.11_Zwinkel_Flash-Programm-Windows.zip` herunterladen, mit der rechten Maustaste anklicken und „Alle extrahieren“ wählen.
2. `20270102_v1.0.11_Zwinkel_Flash-Programm.exe` an den Ort legen, an dem sie bleiben soll, und doppelklicken.
3. Meldet Windows „Der Computer wurde durch Windows geschützt“: „Weitere Informationen“ und dann „Trotzdem ausführen“ anklicken. Die Meldung kommt, weil das Programm nicht signiert ist.
4. Ein schwarzes Fenster geht auf, danach die Seite im Browser. Das Fenster offen lassen. Zum Beenden schließen.

### Flash-Programm am Mac starten

1. Die Datei `20261227_v1.0.11_Zwinkel_Flash-Programm-Mac.zip` herunterladen und doppelklicken. Danach gibt es die Datei `20261227_v1-0-11_Zwinkel_Flash-Programm`, einzeln oder in einem Ordner. Sie an den Ort legen, an dem sie bleiben soll.
2. Diese Datei doppelklicken. Beim ersten Mal blockiert macOS den Start, weil das Programm nicht bei Apple angemeldet ist. Die Meldung mit „Fertig“ schließen.
3. Apfel-Menü › „Systemeinstellungen“ › „Datenschutz & Sicherheit“ öffnen und nach unten scrollen. Auf „Dennoch öffnen“ klicken und in der nächsten Meldung auf „Öffnen“. Das ist nur einmal nötig. So beschreibt es auch [Apple](https://support.apple.com/de-de/102445).
4. Ein Terminal-Fenster geht auf, danach die Seite im Browser. Das Terminal-Fenster offen lassen. Zum Beenden schließen.

### Software aufspielen

1. Die Datei `20270102_v1.0.13_Zwinkel_Software.zwinkel` herunterladen.
2. Im Flash-Programm den Bereich „Aufspielen“ öffnen, „Software-Datei auswählen“ klicken und diese Datei wählen.
3. Zwinkel mit dem USB-Kabel direkt am Rechner anschließen, nicht am Monitor, und „Gerät verbinden und prüfen“ klicken.
   a. Windows: Das Programm findet Zwinkel selbst. Das kann einige Sekunden dauern. Nur wenn mehrere passende Geräte angeschlossen sind, öffnet sich ein Fenster zum Auswählen.
   b. Mac: Im Fenster des Browsers den Anschluss des Geräts wählen, zum Beispiel „USB JTAG/serial debug unit“. Meldet die Seite „Zwinkel wechselt in den Aufspielmodus“ oder „Zwinkel ist bereit zum Aufspielen“, noch einmal klicken und den neuen Anschluss wählen.
4. Wird Zwinkel nicht gefunden: das Kabel stecken lassen, eine Minute warten und noch einmal klicken. Hilft das nicht, das Kabel abziehen, wieder anstecken und von vorn beginnen.
5. „Aufspielen“ klicken und warten, bis die Seite den Abschluss meldet. Das Kabel dabei nicht abziehen, das Flash-Programm nicht beenden und seine Seite im Vordergrund lassen. Das Häkchen „Vorher den ganzen Speicher löschen“ bleibt leer, damit die Einstellungen auf Zwinkel erhalten bleiben.

Beim ersten Mal fragt Zwinkel danach nach der Sprache, dem Namen und dem WLAN. Das WLAN-Passwort wird nur auf dem Gerät eingegeben und dort verschlüsselt gespeichert.

### Von einer älteren Version kommen

Das gilt auch für das Flash-Programm 1.0.13 für Windows, das am 01.01.2027 kurz hier stand. Es heißt jetzt 1.0.11.

1. Das Fenster des alten Flash-Programms schließen, falls es offen ist. Sonst startet das neue nicht.
2. Läuft das alte Flash-Programm mit dem Rechner mit: dort den Schalter „Mit dem Rechner starten“ ausschalten, am Rechner abmelden und wieder anmelden.
3. Das neue Flash-Programm starten und die Software aufspielen, wie oben beschrieben.
4. „Mit dem Rechner starten“ im neuen Programm wieder einschalten, wenn gewünscht.

Die HTML-Datei früherer Versionen gibt es nicht mehr. Das Flash-Programm für Windows und Mac enthält alle ihre Funktionen. Für Macs mit Intel-Chip und für Linux gibt es kein Programm.

## PC-Status, Spotify, Discord und mehr

Einige Funktionen brauchen das Flash-Programm auch nach dem Aufspielen: PC-Status, Agentenmonitor, Spotify, Discord und Makrotasten. Es muss laufen, solange Zwinkel die Werte zeigen soll. Mit dem Schalter „Mit dem Rechner starten“ geht das von selbst. Im Bereich „Programme“ steht, ob Zwinkel verbunden ist.

### Von selbst starten

1. Im Flash-Programm oben den Schalter „Mit dem Rechner starten“ einschalten und warten, bis dort „Eingeschaltet“ steht. Das ist nur einmal nötig.
2. Das schwarze Fenster (Windows) oder das Terminal-Fenster (Mac) schließen. Nach einigen Sekunden läuft das Programm unsichtbar weiter.
3. Zwinkel anstecken und auf ihm „PC-Status“ öffnen. Die Werte erscheinen von selbst.

Das Programm trägt sich so ein, dass es bei jeder Anmeldung am Rechner startet. Mit einer echten Anmeldung ist das noch nicht erprobt. Unter Windows kann dabei kurz ein schwarzes Fenster aufblitzen.

Die Seite des Programms öffnet sich wieder mit einem Doppelklick auf das Programm. Zum Ausschalten dort den Schalter ausschalten. Was im Hintergrund schon läuft, läuft bis zum Abmelden weiter.

Solange das Programm im Hintergrund läuft, belegt es den USB-Anschluss. Neue Software dann über die Seite dieses Programms aufspielen.

### Weitere Funktionen

PC-Status läuft ohne weitere Schritte. Wie Agentenmonitor, Spotify, Discord und Makrotasten eingerichtet werden, steht im Programm im Bereich „Programme“ unter „Einrichten“.

Makrotasten brauchen auf dem Mac eine Freigabe unter „Datenschutz & Sicherheit › Bedienungshilfen“. Läuft das Programm im Hintergrund, gilt sie für die Datei `~/Library/Application Support/Zwinkel/Flash-Programm/Flash-Programm`.

## Bitcoin-Dashboard

1. Im Flash-Programm den Bereich „Verwalten“ öffnen, „Verbinden“ klicken und auf Zwinkel bestätigen.
2. Den Bereich „Bitcoin“ öffnen.

Nennt das Flash-Programm beim Bitaxe noch den „Bitcoin-Bereich“: auf Zwinkel in der App „Aktien“ auf Bitcoin tippen und bis zur Ansicht „Kacheln“ wischen. Dort steht „Bitaxe“. Gibt es unter der Liste eine Zeile „Bitcoin“, führt sie direkt dorthin.

Solange diese Verbindung besteht, ruhen PC-Status, Agentenmonitor, Spotify, Discord und Makrotasten.

## Eigene Apps

Eine eigene App besteht aus Texten, Werten wie Uhrzeit oder Temperatur, Zählern und Knöpfen. Eine KI kann sie schreiben.

1. Im Flash-Programm den Bereich „Verwalten“ öffnen und unter „Eigene App bauen“ den Eingangsprompt für die KI herunterladen.
2. Den Text der Datei in die KI kopieren und die gewünschte App beschreiben.
3. „Verbinden“ klicken und auf Zwinkel bestätigen.
4. Die Antwort der KI unter „Eigene Apps“ in das Feld einfügen und „Aufspielen“ klicken. Stimmt etwas nicht, nennt das Programm die Stelle.
5. Auf Zwinkel die App „Eigene Apps“ öffnen.

Platz ist für 16 Apps. Das Flash-Programm hebt von jeder eine Kopie auf dem Rechner auf. Wird der Speicher von Zwinkel gelöscht, stehen sie dort unter „Nur auf diesem Rechner“ und lassen sich wieder aufspielen.

## Zwinkel als Mikrofon

1. Zwinkel mit dem USB-Kabel am Rechner anschließen.
2. Auf Zwinkel von oben nach unten wischen und auf „Mikrofon“ tippen. Rot heißt eingeschaltet. Das geht auch unter „Einstellungen › Mikrofon“.
3. Am Rechner in den Ton-Einstellungen oder im Programm für Anrufe „Zwinkel“ als Mikrofon wählen.
4. Zum Ausschalten noch einmal auf „Mikrofon“ tippen.

Nach jedem Neustart von Zwinkel ist das Mikrofon aus. Am Mac ist es mit einem Testton geprüft, unter Windows noch nicht.

## Wenn etwas nicht klappt

Tabelle 3: Schnelle Hilfe

| Was ist los? | Was hilft |
|---|---|
| „Die Software-Datei ist unvollständig oder beschädigt“ | Die Datei noch einmal herunterladen |
| „Dieser Browser kann keine Geräte flashen“ | Die Adresse der Seite kopieren und in Google Chrome oder Microsoft Edge öffnen |
| Programm für den Mac: Doppelklick öffnet nichts im Browser | Es ist noch nicht freigegeben: Schritt 3 unter „Flash-Programm am Mac starten“ |
| „Kein Zwinkel gefunden“, oder er fehlt im Fenster mit den Anschlüssen | Das Kabel direkt am Rechner einstecken. Buchsen am Monitor geben oft nur Strom, wenn der Monitor nicht zusätzlich per USB mit dem Rechner verbunden ist. Sonst ein anderes Kabel nehmen, das auch Daten überträgt |
| „Zwinkel wechselt in den Aufspielmodus“ oder „Zwinkel ist bereit zum Aufspielen“ und nichts geht weiter | Noch einmal „Gerät verbinden und prüfen“ klicken und, falls sich ein Fenster öffnet, den neuen Anschluss wählen. Er kann unter Windows eine andere COM-Nummer haben |
| PC-Status, Agentenmonitor, Spotify, Discord oder Makrotasten zeigt „Mit dem Rechner verbinden“ | Das Flash-Programm starten und „Mit dem Rechner starten“ einschalten |
| Windows: Smart App Control blockiert das Programm | Diese Schutzfunktion von Windows 11 lässt nicht signierte Programme nicht zu und kennt [keine Ausnahme für einzelne Programme](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions). Zum Aufspielen dann einen anderen Rechner nehmen |
| Der Anschluss ist belegt | Andere Tabs und Fenster mit dem Flash-Programm schließen. Läuft es im Hintergrund, das Programm doppelklicken und auf seiner Seite weitermachen |
| Programm für den Mac: Das Fenster meldet „failed to open … for writing“ | Der Ordner `.cache` im eigenen Benutzerordner ist gesperrt. Er braucht Schreibrechte, weil sich das Programm dort beim Start auspackt |
| Das Programm soll wieder weg | Zuerst „Mit dem Rechner starten“ ausschalten, abmelden und wieder anmelden. Dann löschen. Mac: die Programmdatei (ihr Name endet auf „Zwinkel_Flash-Programm“) und die Ordner `~/.cache/Zwinkel` und `~/Library/Application Support/Zwinkel`. Windows: die Programmdatei (ihr Name endet auf „Zwinkel_Flash-Programm.exe“) und den Ordner `%LOCALAPPDATA%\Zwinkel`. Darin liegen auch die eigenen Makrotasten und die Kopien der eigenen Apps |
| „Eigene Apps“ verlangt eine Speicherkarte | Zwinkel wurde nur am Gerät aktualisiert. Die Software einmal über USB mit dem Flash-Programm aufspielen |
| Kein Ton | Von oben nach unten wischen, „Stumm“ ausschalten und die Lautstärke erhöhen |
| Uhrzeit oder Wetter fehlt | Auf Zwinkel „Einstellungen › WLAN“ öffnen und die Verbindung prüfen |
| Das Display ist dunkel | Einmal antippen |

## Lizenzen

Copyright (C) 2026, 2027 Dario Lanz. Zwinkel enthält Bausteine anderer Hersteller. Ihre Namen und Lizenztexte stehen in `LIZENZEN.txt`, die des Flash-Programms in der gleichnamigen Datei in der ZIP-Datei.

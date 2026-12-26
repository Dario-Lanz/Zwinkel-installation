# Zwinkel

<img src="Zwinkel-Symbol.png" alt="Symbol von Zwinkel: ein Gesicht, das zwinkert" width="160">

Zwinkel ist eine Uhr mit Gesicht für ein kleines Touch-Display. Er weckt, erinnert an Termine und Müllabfuhr, spielt Radio und Musik und kennt 41 Spiele. Er zeigt Stimmungen, sagt in einer Sprechblase Bescheid und schläft nachts.

Hier gibt es die Software für das Gerät und das Flash-Programm für Windows und Mac, mit dem sie auf das Gerät kommt.

## Herunterladen

Tabelle 1: Dateien der Version 1.0.9

| Datei | Wofür |
|---|---|
| `20261226_v1.0.9_Zwinkel_Flash-Programm.html` | Das Flash-Programm im Browser, für Windows und Mac. Es spielt die Software auf Zwinkel auf. PC-Status geht damit nicht |
| `20261226_v1.0.9_Zwinkel_Software.zwinkel` | Die Software für Zwinkel |
| `20261226_v1.0.9_Zwinkel_Flash-Programm-Windows.zip` | Für PC-Status, Agentenmonitor, Spotify, Discord und Makrotasten: das Programm für Windows |
| `20261226_v1.0.9_Zwinkel_Flash-Programm-Mac.zip` | Dasselbe Programm für den Mac |

Für das Aufspielen reichen die ersten beiden Dateien.

**Für PC-Status braucht es das Programm für Windows oder Mac.** Eine Seite im Browser darf CPU und Arbeitsspeicher des Rechners nicht lesen, und Zwinkel kann sie über das Kabel nicht selbst abfragen. Die Schritte stehen unter [Programm für PC-Status, Spotify, Discord und mehr](#programm-für-pc-status-spotify-discord-und-mehr).

Zum Laden auf den Dateinamen klicken, dann auf der nächsten Seite oben rechts auf das Symbol „Download raw file“.

## Neu in 1.0.9

1. Eigene Apps ohne microSD-Karte, mehrere auf einmal, umbenennen, mit Kopie auf dem Rechner.
2. Zwinkel als USB-Mikrofon für Windows und Mac.
3. Bilder: nur das Bild auf dem Display, zoomen mit zwei Fingern, eine Leiste nach einem Tipp.
4. Wecker erreichen ihre Lautstärke in 10 Sekunden. Der Schalter „Wird lauter, bis du aufstehst“ lässt sie danach weiter steigen.
5. Das Programm für Windows und Mac kann mit dem Rechner starten.

Die Version einmal über USB aufspielen, wie unter [Einrichten](#einrichten) beschrieben. Nur so bekommt Zwinkel den Speicherplatz für eigene Apps ohne Karte. Die Einstellungen bleiben dabei erhalten.

## Was gebraucht wird

Tabelle 2: Voraussetzungen

| Was | Welche |
|---|---|
| Gerät | Freenove ESP32-S3 Display FNK0104N, 3,5 Zoll, 16 MB Flash, 8 MB PSRAM |
| Rechner | Windows-Rechner oder Mac |
| Browser | Google Chrome oder Microsoft Edge |
| Kabel | USB-C-Kabel, das auch Daten überträgt |

Andere Geräte sind nicht geprüft. Das Flash-Programm vergleicht das Gerät vor dem Aufspielen mit der Software und spielt nur auf, wenn beides zusammenpasst.

## Einrichten

1. Die Dateien `20261226_v1.0.9_Zwinkel_Flash-Programm.html` und `20261226_v1.0.9_Zwinkel_Software.zwinkel` herunterladen.
2. Die HTML-Datei doppelklicken. Das Flash-Programm öffnet sich im Browser. Öffnet sie ein anderer Browser als Chrome oder Edge: die Datei mit der rechten Maustaste anklicken, „Öffnen mit“ wählen und dort Chrome oder Edge nehmen.
3. „Software-Datei auswählen“ klicken und die Datei mit der Endung `.zwinkel` wählen.
4. Zwinkel mit dem USB-Kabel direkt am Rechner anschließen, nicht am Monitor, und „Gerät verbinden und prüfen“ klicken. Im Fenster des Browsers den Anschluss des Geräts wählen, zum Beispiel „USB JTAG/serial debug unit“, unter Windows mit „COM“ und einer Zahl.
5. Erscheint kein Anschluss: am Gerät BOOT gedrückt halten, RESET kurz drücken, BOOT loslassen und noch einmal klicken.
6. „Aufspielen“ klicken und warten, bis die Seite den Abschluss meldet. Das Kabel dabei nicht abziehen. Das Häkchen „Vorher den ganzen Speicher löschen“ bleibt leer, damit die Einstellungen auf Zwinkel erhalten bleiben.

Beim ersten Mal fragt Zwinkel danach nach der Sprache, dem Namen und dem WLAN. Das WLAN-Passwort wird nur auf dem Gerät eingegeben und dort verschlüsselt gespeichert.

## Programm für PC-Status, Spotify, Discord und mehr

Einige Funktionen brauchen ein Programm, das auf dem Rechner mitläuft: PC-Status, Agentenmonitor, Spotify, Discord, Makrotasten und das Zeichnen eigener Gesichter am Rechner. Es gibt es für Windows und für den Mac, mit denselben Funktionen. Aufspielen und Verwalten kann es auch.

Das Programm muss laufen, solange Zwinkel die Werte zeigen soll. Mit dem Schalter „Mit dem Rechner starten“ geht das von selbst: siehe [Von selbst starten](#von-selbst-starten).

Den Tab mit der HTML-Datei vorher schließen, denn beide brauchen denselben USB-Anschluss.

### Windows

Für Windows 10 und 11 mit 64 Bit. Das Programm ist auf einem Windows-Testrechner gestartet und geprüft, mit angeschlossenem Zwinkel aber noch nicht.

1. Die Datei `20261226_v1.0.9_Zwinkel_Flash-Programm-Windows.zip` herunterladen, mit der rechten Maustaste anklicken und „Alle extrahieren“ wählen.
2. `20261226_v1.0.9_Zwinkel_Flash-Programm.exe` an den Ort legen, an dem sie bleiben soll, und doppelklicken.
3. Meldet Windows „Der Computer wurde durch Windows geschützt“: „Weitere Informationen“ und dann „Trotzdem ausführen“ anklicken. Die Meldung kommt, weil das Programm nicht signiert ist.
4. Ein schwarzes Fenster geht auf, danach die Seite im Browser. Das Fenster offen lassen. Zum Beenden schließen.
5. Zwinkel mit dem USB-Kabel direkt am Rechner anschließen. Im Bereich „Programme“ steht, ob er verbunden ist.

### Mac

Für Macs mit Apple-Chip ab macOS 12.1.

1. Die Datei `20261226_v1.0.9_Zwinkel_Flash-Programm-Mac.zip` herunterladen und doppelklicken. Danach gibt es die Datei `20261226_v1-0-9_Zwinkel_Flash-Programm`, einzeln oder in einem Ordner. Sie an den Ort legen, an dem sie bleiben soll.
2. Diese Datei doppelklicken. Beim ersten Mal blockiert macOS den Start, weil das Programm nicht bei Apple angemeldet ist. Die Meldung mit „Fertig“ schließen.
3. Apfel-Menü › „Systemeinstellungen“ › „Datenschutz & Sicherheit“ öffnen und nach unten scrollen. Auf „Dennoch öffnen“ klicken und in der nächsten Meldung auf „Öffnen“. Das ist nur einmal nötig. So beschreibt es auch [Apple](https://support.apple.com/de-de/102445).
4. Ein Terminal-Fenster geht auf, danach die Seite im Browser. Das Terminal-Fenster offen lassen. Zum Beenden schließen.
5. Zwinkel mit dem USB-Kabel direkt am Rechner anschließen. Im Bereich „Programme“ steht, ob er verbunden ist.

### Von selbst starten

1. Im Flash-Programm oben den Schalter „Mit dem Rechner starten“ einschalten und warten, bis dort „Eingeschaltet“ steht. Das ist nur einmal nötig.
2. Das schwarze Fenster (Windows) oder das Terminal-Fenster (Mac) schließen. Nach einigen Sekunden läuft das Programm unsichtbar weiter.
3. Zwinkel anstecken und auf ihm „PC-Status“ öffnen. Die Werte erscheinen von selbst.

Das Programm trägt sich so ein, dass es bei jeder Anmeldung am Rechner startet. Unter Windows kann dabei kurz ein schwarzes Fenster aufblitzen.

Die Seite des Programms öffnet sich wieder mit einem Doppelklick auf das Programm. Zum Ausschalten dort den Schalter ausschalten. Was im Hintergrund schon läuft, läuft bis zum Abmelden weiter.

Solange das Programm im Hintergrund läuft, belegt es den USB-Anschluss. Neue Software dann über die Seite des Programms aufspielen, nicht mit der HTML-Datei.

### Weitere Funktionen

PC-Status läuft ohne weitere Schritte. Wie Agentenmonitor, Spotify, Discord und Makrotasten eingerichtet werden, steht im Programm im Bereich „Programme“ unter „Einrichten“.

Makrotasten brauchen auf dem Mac eine Freigabe unter „Datenschutz & Sicherheit › Bedienungshilfen“. Läuft das Programm im Hintergrund, gilt sie für die Datei `~/Library/Application Support/Zwinkel/Flash-Programm/Flash-Programm`.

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
2. Auf Zwinkel „Einstellungen › Mikrofon“ öffnen und das USB-Mikrofon einschalten. Oben erscheint ein rotes Zeichen, solange es an ist.
3. Am Rechner in den Ton-Einstellungen oder im Programm für Anrufe „Zwinkel“ als Mikrofon wählen.
4. Zum Ausschalten auf das rote Zeichen tippen.

Nach jedem Neustart von Zwinkel ist das Mikrofon aus. Am Mac ist es geprüft, unter Windows noch nicht.

## Wenn etwas nicht klappt

Tabelle 3: Schnelle Hilfe

| Was ist los? | Was hilft |
|---|---|
| „Die Software-Datei ist unvollständig oder beschädigt“ | Die Datei noch einmal herunterladen |
| „Dieser Browser kann keine Geräte flashen“ | Die HTML-Datei in Google Chrome oder Microsoft Edge öffnen |
| Programm für den Mac: Doppelklick öffnet nichts im Browser | Es ist noch nicht freigegeben: Schritt 3 unter „Mac“ |
| Zwinkel fehlt im Fenster mit den Anschlüssen | Das Kabel direkt am Rechner einstecken. Buchsen am Monitor geben oft nur Strom, wenn der Monitor nicht zusätzlich per USB mit dem Rechner verbunden ist. Sonst ein anderes Kabel nehmen, das auch Daten überträgt |
| „Zwinkel ist bereit zum Aufspielen“ und nichts geht weiter | Noch einmal „Gerät verbinden und prüfen“ klicken und den neuen Anschluss wählen. Er kann unter Windows eine andere COM-Nummer haben |
| PC-Status, Agentenmonitor, Spotify, Discord oder Makrotasten zeigt „Mit dem Rechner verbinden“ | Das Flash-Programm aus der ZIP-Datei starten und „Mit dem Rechner starten“ einschalten. Die HTML-Datei allein reicht für diese Apps nicht |
| Windows: Smart App Control blockiert das Programm | Diese Schutzfunktion von Windows 11 lässt nicht signierte Programme nicht zu und kennt [keine Ausnahme für einzelne Programme](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions). Das Aufspielen mit der HTML-Datei geht trotzdem |
| Der Anschluss ist belegt | Andere Tabs und Fenster mit dem Flash-Programm schließen. Läuft es im Hintergrund, das Programm doppelklicken und auf seiner Seite weitermachen |
| Programm für den Mac: Das Fenster meldet „failed to open … for writing“ | Der Ordner `.cache` im eigenen Benutzerordner ist gesperrt. Er braucht Schreibrechte, weil sich das Programm dort beim Start auspackt |
| Das Programm soll wieder weg | Zuerst „Mit dem Rechner starten“ ausschalten, abmelden und wieder anmelden. Dann löschen. Mac: die Programmdatei (ihr Name endet auf „Zwinkel_Flash-Programm“) und die Ordner `~/.cache/Zwinkel` und `~/Library/Application Support/Zwinkel`. Windows: die Programmdatei (ihr Name endet auf „Zwinkel_Flash-Programm.exe“) und den Ordner `%LOCALAPPDATA%\Zwinkel`. Darin liegen auch die eigenen Makrotasten und die Kopien der eigenen Apps |
| „Eigene Apps“ verlangt eine Speicherkarte | Zwinkel wurde nur am Gerät aktualisiert. Die Software einmal über USB mit dem Flash-Programm aufspielen |
| Kein Ton | Von oben nach unten wischen, „Stumm“ ausschalten und die Lautstärke erhöhen |
| Uhrzeit oder Wetter fehlt | Auf Zwinkel „Einstellungen › WLAN“ öffnen und die Verbindung prüfen |
| Das Display ist dunkel | Einmal antippen |

## Lizenzen

Copyright (C) 2026 Dario Lanz. Zwinkel enthält Bausteine anderer Hersteller. Ihre Namen und Lizenztexte stehen in `LIZENZEN.txt`, die des Flash-Programms unten auf seiner Seite und in der gleichnamigen Datei in der ZIP-Datei.

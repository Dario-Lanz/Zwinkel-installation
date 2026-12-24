# Zwinkel

Zwinkel ist eine Uhr mit Gesicht für ein kleines Touch-Display. Er weckt, erinnert an Termine und Müllabfuhr, spielt Radio und Musik und kennt 41 Spiele. Er zeigt Stimmungen, sagt in einer Sprechblase Bescheid und schläft nachts.

Hier gibt es die Software für das Gerät und das Programm, mit dem sie auf das Gerät kommt.

## Herunterladen

Tabelle 1: Dateien der Version 1.0.7

| Datei | Wofür |
|---|---|
| `20261224_v1.0.7_Zwinkel_Flash-Programm.zip` | Das Programm für den Mac, das die Software auf Zwinkel aufspielt |
| `20261224_v1.0.7_Zwinkel_Software.zwinkel` | Die Software für Zwinkel |

Zum Laden auf den Dateinamen klicken, dann auf der nächsten Seite oben rechts auf das Symbol „Download raw file“.

## Was gebraucht wird

Tabelle 2: Voraussetzungen

| Was | Welche |
|---|---|
| Gerät | Freenove ESP32-S3 Display FNK0104N, 3,5 Zoll, 16 MB Flash, 8 MB PSRAM |
| Rechner | Mac mit Apple-Chip, macOS 12.1 oder neuer |
| Browser | Google Chrome oder Microsoft Edge |
| Kabel | USB-C-Kabel, das auch Daten überträgt |

Andere Geräte sind nicht geprüft. Das Flash-Programm vergleicht das Gerät vor dem Aufspielen mit der Software und spielt nur auf, wenn beides zusammenpasst.

## Einrichten

1. Beide Dateien herunterladen. Die ZIP-Datei doppelklicken: Sie packt nur aus und startet noch nichts. Manche Browser packen sie schon beim Laden aus. Danach gibt es die Datei „Flash-Programm“, einzeln oder in einem Ordner. Sie an den Ort legen, an dem sie bleiben soll.
2. **Einmalig freigeben.** macOS blockiert den ersten Start, weil das Programm nicht bei Apple angemeldet ist:
   a. „Flash-Programm“ doppelklicken. macOS meldet, dass es nicht geöffnet wurde. Die Meldung mit „Fertig“ schließen und das Programm nicht in den Papierkorb legen.
   b. Apfel-Menü › „Systemeinstellungen“ › „Datenschutz & Sicherheit“ öffnen und ganz nach unten zum Bereich „Sicherheit“ scrollen.
   c. Auf „Dennoch öffnen“ klicken und in der nächsten Meldung auf „Öffnen“. Fragt macOS nach dem Mac-Passwort oder Touch ID, dort bestätigen. Der Knopf erscheint erst nach dem Startversuch aus Schritt a. So beschreibt es auch [Apple](https://support.apple.com/de-de/102445).
   d. Danach startet das Programm immer mit einem Doppelklick.
3. Ein Terminal-Fenster geht auf, danach die Seite des Flash-Programms im Browser. Das Terminal-Fenster offen lassen.
4. „Software-Datei auswählen“ klicken und die Datei mit der Endung `.zwinkel` wählen.
5. Zwinkel mit dem USB-Kabel anschließen und „Gerät verbinden und prüfen“ klicken. Im Fenster des Browsers den Anschluss des Geräts wählen, zum Beispiel „USB JTAG/serial debug unit“.
6. Erscheint kein Anschluss: am Gerät BOOT gedrückt halten, RESET kurz drücken, BOOT loslassen und noch einmal klicken.
7. „Aufspielen“ klicken und warten, bis die Seite den Abschluss meldet. Das Kabel dabei nicht abziehen. **Bei einem Update vorher das Häkchen „Vorher den ganzen Speicher löschen“ entfernen, sonst gehen alle Einstellungen verloren.**
8. Zum Beenden das Terminal-Fenster schließen.

Danach fragt Zwinkel nach der Sprache, dem Namen und dem WLAN. Das WLAN-Passwort wird nur auf dem Gerät eingegeben und dort verschlüsselt gespeichert.

## Wenn etwas nicht klappt

Tabelle 3: Schnelle Hilfe

| Was ist los? | Was hilft |
|---|---|
| „Die Software-Datei ist unvollständig oder beschädigt“ | Die Datei noch einmal herunterladen |
| Doppelklick auf „Flash-Programm“ öffnet nichts im Browser | Das Programm ist noch nicht freigegeben: Schritt 2 unter „Einrichten“ |
| Der Anschluss ist belegt | Andere Tabs und Fenster mit dem Flash-Programm schließen |
| Das Fenster meldet „failed to open … for writing“ | Der Ordner `.cache` im eigenen Benutzerordner ist gesperrt. Er braucht Schreibrechte, weil sich das Programm dort beim Start auspackt |
| Das Flash-Programm soll wieder weg | Die Datei „Flash-Programm“ und den Ordner `~/.cache/Zwinkel` löschen |
| Kein Ton | Von oben nach unten wischen, „Stumm“ ausschalten und die Lautstärke erhöhen |
| Uhrzeit oder Wetter fehlt | Auf Zwinkel „Einstellungen › WLAN“ öffnen und die Verbindung prüfen |
| Das Display ist dunkel | Einmal antippen |

## Lizenzen

Copyright (C) 2026 Dario Lanz. Zwinkel enthält Bausteine anderer Hersteller. Ihre Namen und Lizenztexte stehen in `LIZENZEN.txt`, die des Flash-Programms in der gleichnamigen Datei in der ZIP-Datei.

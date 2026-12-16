# gesehen-werden
Workshop-Website – Einrichtung

KI-unterstützt erstellt mit Claude (Anthropic), 16.12.2026. Entwurf.

Was wohin gehört
Datei	Gerät	Zweck
ipad.html	iPad (Simon)	Station 1: Person wählen, Bogen nach jeder Fahrt, Video-Clip. Station 3: Protokoll je Aufgabe.
index.html	Handys der Teilnehmenden	Vorab-Fragebogen, Aufruf über QR-Code je Durchgang (index.html?w=W1)
google_apps_script.gs	Google-Tabelle	nimmt die Daten an, schreibt sie in die Blätter vorab, fahrt, station3

Der Spitzname verbindet alles. Die Teilnehmenden denken ihn sich im Vorab-Fragebogen selbst aus. Er steht dann in jeder Fahrt und jeder Station-3-Aufgabe.

Je Durchgang darf ein Spitzname nur einmal vorkommen (Groß- und Kleinschreibung egal). Ist er vergeben, sagt der Fragebogen das sofort.
Die Reihenfolge der Bedingungen (lateinisches Quadrat) vergibt das iPad der Reihe nach: Die erste Person an Station 1 bekommt Zeile 1, die zweite Zeile 2 usw.
Datenschutz: Kinder schreiben manchmal doch ihren echten Namen. Steht ein echter Name in der Tabelle, später durch ein Kürzel ersetzen.
1. Google-Tabelle einrichten (einmal, ca. 10 min)
Die Tabelle ist schon angelegt: Gesehen werden – Workshop-Daten im Drive-Ordner Bachelorarbeit_claude, mit den Blättern vorab, fahrt, station3.
In der Tabelle Erweiterungen → Apps Script. Den Inhalt von google_apps_script.gs hineinkopieren.
In Zeile const SCHLUESSEL = 'HIER-EIN-EIGENES-WORT'; ein eigenes Wort eintragen. Speichern.
Bereitstellen → Neue Bereitstellung → Typ: Web-App.
Ausführen als: Ich
Zugriff: Jeder (nötig, damit die Handys ohne Google-Konto senden können)
Bereitstellen, Zugriff erlauben (Google warnt vor einer „nicht überprüften App“: Erweitert → trotzdem öffnen, es ist dein eigenes Skript).
Die Web-App-URL kopieren (endet auf /exec).

Wichtig: Wird das Skript später geändert, unter Bereitstellungen verwalten → Bearbeiten → Version: Neue Version neu bereitstellen. Sonst läuft die alte Fassung weiter.

2. Handy-Seite einrichten
In index.html oben im Skript die Zeile const WEBAPP_URL = ""; suchen und die Web-App-URL zwischen die Anführungszeichen setzen.
Mit ipad.html zusammen auf GitHub hochladen (siehe unten).
Testen: …/index.html?w=W1 auf dem eigenen Handy öffnen, ausfüllen, in der Tabelle prüfen, Testzeile löschen.

Fragen und Quellen

Fragen 5–7: TiA-Items 5, 12 und 18, wortgleich aus der deutschen Fassung (Körber). Zuordnung zur Skala „Vertrauensneigung“ im TiA-Manual prüfen.
Technikaffinität: ATI-S, deutsche Kurzskala von ati-scale.org (Fassung 2022-02-25), 6-stufig, Items 3 und 4 umgepolt auswerten. Zitieren: Wessel, Attig und Franke 2019. Item 2 am PDF prüfen: Die abgerufene Fassung hatte „neuer technischen Systeme“, hier steht „neuer technischer Systeme“.
Frage 4 („Bild von Robotern“) ist an die EU-Umfrage Eurobarometer angelehnt, eigener Wortlaut.
Führerschein erscheint erst ab 16 Jahren.
Ein Handy kann für mehrere Personen genutzt werden („Andere Person an diesem Handy“).
3. iPad einrichten
ipad.html in Safari öffnen (nach dem Veröffentlichen über GitHub Pages die Adresse …/ipad.html).
Tab Daten: Web-App-URL und Schlüssel eintragen → Speichern und testen.
Teilen → Zum Home-Bildschirm, dann öffnet sie wie eine App.
Vor Freitag einmal komplett durchspielen und danach in der Tabelle die Testzeilen löschen.
4. Am Workshop-Tag
Oben den Durchgang wählen (W1, W2, W3).
Station 1: Spitznamen aus der Liste wählen (oder von Hand) → Video-Nummer eintragen → Für die Kamera zeigen und das iPad kurz filmen → Fahrt auslösen (die Seite zeigt die geplante Bedingung) → Bogen öffnen und übergeben.
Station 3: Gruppe antippen → je Aufgabe ausfüllen → Aufgabe speichern.
Oben steht, ob alles gesendet ist. Ohne Netz bleibt alles auf dem iPad und wird gesendet, sobald wieder Netz da ist (alle 30 s oder Jetzt senden).
Am Ende: Tab Daten → als CSV speichern (Sicherung). Erst danach gesendete Einträge vom iPad löschen.
5. Auf GitHub veröffentlichen
Neues Repository, z. B. gesehen-werden, Public (GitHub Pages ist kostenlos nur öffentlich).
Add file → Upload files: index.html und ipad.html. Die .gs-Datei und diese Anleitung nicht hochladen.
Settings → Pages → Branch: main, / (root) → Save.
Adressen: https://DEINNAME.github.io/gesehen-werden/ (Handy) und …/ipad.html (iPad).
Datenschutz
Keine echten Namen, nur Spitznamen. Eine Liste Name ↔ Spitzname wird nicht geführt.
Die Daten liegen in deinem Google-Konto (Google-Server, teils außerhalb der EU). Das gehört in den Informationsbogen. Mit der Betreuung klären.
Der Vorab-Fragebogen kann ohne Schlüssel schreiben. Wer die Adresse kennt, könnte Unsinn eintragen; lesen kann ohne Schlüssel niemand etwas.
Nicht getestet

Das Skript lief nur in einem Nachbau der Google-Tabelle, nicht bei Google selbst. Schritt 2 („Speichern und testen“) zeigt sofort, ob die Verbindung steht.

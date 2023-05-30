


# Login User

## 1 Testvorbereitung
Der Webserver wurde gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user2 | passwd | User |  |
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester: Fabian Margreiter, Fabio Plunser, Emanuel Prader\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver wie beschrieben gestartet, MySQL Datenbank lokal aufgesetzt

## 3 Testfälle

|  **Login User**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Der Nutzer ist angemeldet. |
|**Beobachtete Abweichungen:** ||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Login Nutzer falsches Passwort**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt den username user1 ein. <br> 4. Der Nutzer gibt ein falsches Passwort an. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Login deaktivierter Nutzer**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von admin ein. <br> 4. Der Nutzer wählt den Raster Manage Users. <br> 5. Der Nutzer wählt bei user1 das Bearbeiten-Icon. <br> 6. Der Nutzer wählt den enabled-Haken ab. <br> 7. Der Nutzer klickt auf Save. <br> 8. Der Nutzer wählt den Raster Logout. <br> 9. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Login gelöschter Nutzer**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von admin ein. <br> 4. Der Nutzer wählt den Raster Manage Users. <br> 5. Der Nutzer klickt bei user1 auf das Löschen-Icon. <br> 6. Der Nutzer bestätigt im aufscheinenden Pop-Up das Löschen. <br> 7. Der Nutzer wählt den Raster Logout. <br> 8. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# Erstellen User

## 1 Testvorbereitung
Der Webserver wurde gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester: Fabian Margreiter, Fabio Plunser, Emanuel Prader\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver wie beschrieben gestartet, MySQL Datenbank lokal aufgesetzt

## 3 Testfälle

|  **Erstellen User**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer ist mit dem User admin eingeloggt. |
| **Aktion:** | 1. Der Nutzer wählt den Raster Manage Users. <br> 2. Der Nutzer klickt das blaue Create User-Icon. <br> 3. Der Nutzer trägt beliebige Anmeldedaten für Username und Password ein. <br> 4. Der Nutzer wählt beliebige Rollen an. <br> 5. Der Nutzer wählt den Enabled-Haken an. <br> 6. Der Nutzer klickt auf Save. <br> 7. Der neu angelegte Nutzer erscheint mit den korrekten Rollen in der Liste <br> 8. Der Nutzer wählt den Raster Logout. <br> 9. Der Nutzer gibt die Login-Daten des neu angelegten Nutzers ein. |
| **Erwarteter Ergebniszustand:** | Der neue Nutzer ist angemeldet. |
|**Beobachtete Abweichungen:**| Bestätigung des Erstellen-Dialogs mit Enter leert den Dialog. Daten werden nicht übernommen. |
|| <ul><li>- [ ] OK </li> <li>- [X] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# Hochladen Bild

## 1 Testvorbereitung
Der Webserver wurde gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user1 | passwd | Gardener |  |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester: Fabian Margreiter, Fabio Plunser, Emanuel Prader\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver wie beschrieben gestartet, MySQL Datenbank lokal aufgesetzt

## 3 Testfälle

|  **Hochladen Bild**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt bei radish das Gallery-Icon. <br> 2. Der Nutzer wählt den Browse-Button. <br> 3. Der Nutzer wählt eine .png oder .jpg Datei von seinem System. <br> 4. Der Nutzer klickt den Button Upload. |
| **Erwarteter Ergebniszustand:** | Das Bild erscheint in der Galerie |
|**Beobachtete Abweichungen:**| Beim Upload von mehreren Bildern mit unterschiedlichen Größen, kann es passieren, dass sich die Anzeigegröße des dargestellten Bildes ändert, sobald mehrere Bilder hochgeladen werden. Die Anzeigereihenfolge der Bilder erscheint zufällig. |
|| <ul><li>- [ ] OK </li> <li>- [X] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Hochladen von Datei mit falschem Format**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Gärtner wählt bei radish das Gallery-Icon. <br> 2. Der Nutzer wählt den Browse-Button. <br> 3. Der Nutzer wählt einen beliebigen Dateityp, der kein .jpg oder .png ist, von seinem System. <br> 4. Der Nutzer klickt den Button Upload. |
| **Erwarteter Ergebniszustand:** | Ein Pop-Up mit einer Warnung erscheint. |
|**Beobachtete Abweichungen:**| Tippfehler im Pop-Up Dialog. |
|| <ul><li>- [ ] OK </li> <li>- [X] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Hochladen über QR-Code**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einer beliebigen Pflanze den DownloadQRCode-Button. <br> 2. Die Datei wird heruntergeladen. <br> 3. Der Nutzer scannt mit einem anderen Gerät, das sich im selben Netzwerk befindet, den QR-Code. <br> 4. Der QR-Code führt auf eine Website, auf der Bilder für diese Sensorstation hochgeladen werden können. <br> 5. Der Nutzer lädt ein Bild hoch. |
| **Erwarteter Ergebniszustand:** | Das Bild erscheint in der Galerie. |
|**Beobachtete Abweichungen:**| Firewall muss deaktiviert werden, damit der Zugriff funktioniert (wird nicht im Test erwähnt). Header-Leiste ist weiß, Hintergrund dunkel. Die Seite ist anders formattiert, als beim direkten Hochladen als eingeloggter Nutzer. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [X] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# Bluetooth Verbindung

## 1 Testvorbereitung
Der Webserver und der Accesspoint wurden gestartet und sind miteinander verbunden. Der Accesspoint ist verifiziert.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester: Fabian Margreiter, Fabio Plunser, Emanuel Prader\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver wie beschrieben gestartet, MySQL Datenbank lokal aufgesetzt, AccessPoint wie beschrieben eingerichtet, zusätzlich SensorStation konfiguriert

## 3 Testfälle

|  **Coupling-Modus AccessPoint starten**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode.
| **Erwarteter Ergebniszustand:** | Der AccessPoint befindet sich im Couplingmode. Nach fünf Minuten erfolgt ein automatischer Timeout. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |


|  **Coupling-Modus Access-Point beenden**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich in der Couple-Ansicht. Der Couplemode ist aktiv. |
| **Aktion:** | 1. Der Nutzer klickt den Button deactivate Couplingmode.|
| **Erwarteter Ergebniszustand:** | Der AccessPoint befindet sich nicht mehr im Couplingmode. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Coupling-Modus an der SensorStation starten**  ||
|--|--|
| **Ausgangszustand** | Der Arduino ist eingeschaltet |
| **Aktion:** | 1. Der Nutzer drückt den "äußeren" Button am Steckbrett.<br> 2. Die LED am Steckbrett beginnt blau zu blinken |
| **Erwarteter Ergebniszustand:** | Der Arduino befindet sich im Couple-Mode. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Verbinden SensorStation**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode. <br> 3. Der (äußere) Coupling-Button an der SensorStation wird gedrückt. <br> 4. Die SensorStation scheint in der Liste verfügbarer Geräte auf. <br> 5.  Der Nutzer klickt auf den Verbinden-Button. <br> 6. Ein Dialog mit der Nachricht "Connecting" erscheint. <br> 7a. Die Sensorstation wurde erfolgreich verbunden. Das Fenster schließt sich mit einer Nachricht über den Erfolg. Der Arduino spielt eine Tonfolge. <br> 7b. Der Verbindungsaufbau timed nach ca. 30s aus. Eine entsprechende Error-Nachricht wird am oberen Rand des Bildschirms angezeigt. Der Arduino ist nicht verbunden. <br> 8. Die Couple-Ansicht wird geschlossen. <br> 9. Die neu verbundene SensorStation wird in der Liste angezeigt und ist nicht enabled. <br> 10. Der Haken im Feld "enabled" wird gesetzt. |  
| **Erwarteter Ergebniszustand:** | Die SensorStation ist verbunden und wird auf der Webseite angezeigt. |
|**Beobachtete Abweichungen:** | Verbindungsherstellung ist instabil. Die Abfolge der Events wirkt teilweise zufällig. Einmal wurde die Sensorstation in der Webapp als verbunden angezeigt, die blaue LED an der Sensorstation hat aber weitergeleuchtet. Über den Serial Bus hat der Arduino durchgehend 'Connecting' gemeldet. Beim nächsten Verbindungsversuch hat die LED nach dem Tastendruck kurz aufgeleuchtet (ca. 0.5s) und eine Tonfolge wurde gespielt. Die blaue LED war danach wieder aus. Im Webserver wurde die Sensorstation dann ca. 15 Sekunden später als gefunden gemeldet. Erst nachher wurde der Verbinden-Button angeklickt. Eine Verbindungsherstellung war dann nicht mehr möglich und hat zu einem Timeout geführt. Die blaue LED war währenddessen aus. Nach 4 Versuchen war die Verbindungsherstellung erfolgreich. Für einen nachfolgenden Testversuch wurde ein neuer Testversuch gestartet. Hier trat eine Vielzahl an unterschiedlichen Exceptions am Accesspoint auf, die sich bei den nächsten Verbindungsversuchen trotz reboot und Datenbank reset laufend wiederholten. Von insgesamt 15 Verbindungsversuchen war ein einziger erfolgreich. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [X] System unbenutzbar </li></ul> |

|  **Unerwarteter Neustart AccessPoint**  ||
|--|--|
| **Ausgangszustand** | AccessPoint und SensorStation sind miteinander verbunden. |
| **Aktion:** | 1. Der Nutzer führt den Befehl `sudo reboot` am AccessPoint aus. <br> 2. Die SensorStation spielt eine Tonfolge und fängt an, rot zu blinken. <br> 3. Sobald der Raspberry Pi wieder läuft, führt der Nutzer `./configure` aus (weil Autostart derzeit deaktiviert ist). <br> 4. Die SensorStation verbindet sich von selbst. Eine Tonfolge erklingt und die LED hört auf zu blinken. |  
| **Erwarteter Ergebniszustand:** | Die SensorStation ist verbunden. |
|**Beobachtete Abweichungen:**| Vorweg - der Testfall beschreibt nicht einen unerwarteten Neustart, wenn der Nutzer den AccessPoint über `./configure` neu starten muss. Die Sensorstation hat bereits vor Beginn des Tests selbstständig angefangen rot zu blinken. Es wird eine Grenzwertüberschreitung vermutet, obwohl keine Grenzwerte gesetzt wurden. Eine Tonfolge bei Verbindungsverlust, als auch bei vermuteter Verbindungswiederherstellung wurde nicht abgespielt. Aufgrund fehlender Ausgaben im Logging des AccessPoint, als auch im Logging der Sensorstation und keiner Verbindungsstatusanzeige im Webserver war es nicht möglich zu bestimmen, ob die Verbindung tatsächlich wiederhergestellt wurde. Sensordaten wurden keine in den Charts dargestellt - auch keine Daten von vor dem simulierten Ausfall. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [X] System unbenutzbar </li></ul> |

|  **Stromausfall SensorStation**  ||
|--|--|
| **Ausgangszustand** | AccessPoint und SensorStation sind miteinander verbunden. |
| **Aktion:** | 1. Der Nutzer zieht den Stecker der SensorStation. Die Verbindung ist dadurch unterbrochen. <br> 2. Die SensorStation wird wieder angesteckt. <br> 3. Der Coupling-Button auf der SensorStation wird gedrückt. Die LED fängt an, blau zu blinken. <br> 4. Die SensorStation verbindet sich mit dem AccessPoint. Eine Tonfolge erklingt. |  
| **Erwarteter Ergebniszustand:** | Die SensorStation ist verbunden. |
|**Beobachtete Abweichungen:**| Test konnte nicht durchgeführt werden, da keine Verbindungsherstellung mit Sensorstation möglich. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [X] System unbenutzbar </li></ul> |

# Zuweisung SensorStations

## 1 Testvorbereitung
Der Webserver, AccessPoint und SensorStation sind gestartet und miteinander verbunden. AccessPoint ist verifiziert und SensorStation ist enabled.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user1 | passwd | Gardener |  |
| user2 | passwd | User | |
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester:Lukas Kirchmair, Fabian Margreiter, Fabio Plunser\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver lokal gestartet, Accesspoint konfiguriert, Sensorstation geflasht - Verbindungsherstellung zwischen Accesspoint und Sensorstation nicht möglich

## 3 Testfälle
|  **Zuweisung SensorStations**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint auf den Button SensorStations. <br> 2. Anschließende klickt er bei einer beliebigen SensorStation auf den Button Assign. <br> 3. Der Nutzer beginnt user1 in das Textfeld einzutippen. <br> 4. user1 wird unter dem Textfeld vorgeschlagen. <br> 5a. Der Nutzer gibt den Namen fertig ein. <br> 5b. Der Nutzer klickt den vorgeschlagenen Namen an <br> 6. Der Nutzer klickt den Button Submit <br> 8. Das Dialogfenster schließt sich automatisch. <br> 9. Die gewählte Sensorstation ist jetzt user1 zugewiesen.|
| **Erwarteter Ergebniszustand:** | Die gewählte SensorStation ist user1 zugewiesen und scheint auch auf dem Dashboard von user1 auf. |
|**Beobachtete Abweichungen:**| Getestet mit einer simulierten Sensorstation - die reale Sensorstation konnte nicht verbunden werden.  |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Zuweisung falscher Nutzer SensorStations**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint auf den Button SensorStations. <br> 2. Der Nutzer klickt bei einer beliebigen SensorStation auf den Button Assign. <br> 3. Der Nutzer beginnt einen nicht existierenden Nutzer oder einen Nutzer ohne Gardener-Berechtigung (z. B. user2) in das Textfeld einzutippen. <br> 4. Der Nutzer klickt den Button Submit <br> 5. Der Dialog wird nicht geschlossen und es wird nichts gespeichert.  |
| **Erwarteter Ergebniszustand:** | Der Nutzer wurde der Sensorstation nicht zugewiesen. |
|**Beobachtete Abweichungen:**| Getestet mit einer simulierten Sensorstation - die reale Sensorstation konnte nicht verbunden werden. Die Fehlermeldung meldet 'Username does not exist' - das ist so nicht korrekt, denn der Nutzer 'user2' existiert. Er ist nur kein Gärtner. |
|| <ul><li>- [ ] OK </li> <li>- [X] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# AccessPoint

## 1 Testvorbereitung
Der Webserver ist gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester: Fabian Margreiter, Fabio Plunser, Emanuel Prader\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver wie beschrieben gestartet, MySQL Datenbank lokal aufgesetzt

## 3 Testfälle
|  **neuen AccessPoint registrieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. Der AccessPoint ist nicht verbunden. Die Datei `identification.yaml` existiert, ist aber leer. |
| **Aktion:** | 1. "./configure" wird im CLI eingegeben. <br> 2. Der Raspberry Pi gibt auf dem CLI `Register as new accesspoint` zusammen mit dem generierten Username und Passwort aus. <br> 3. Der Nutzer meldet sich mit `admin` im Webinterface an. <br> 4. Im Dashboard erscheint der neue AccessPoint. Der Enabled-Haken ist nicht gesetzt. <br> 5. Der Nutzer klickt den Enabled-Haken an. <br> 6. Am CLI des Raspberry Pi wird `successfully authenticated` ausgegeben. |
| **Erwarteter Ergebniszustand:** | Der AccessPoint ist registriert. |
|**Beobachtete Abweichungen:**| AccessPoint wird im Tab AccessPoints und nicht im Tab Dashboard angezeigt. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [X] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **AccessPoint editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und der AccessPoint ist verbunden. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `admin` an. <br> 2. Der Nutzer wählt den Raster AccessPoints. <br> 3. Der Nutzer klickt beim entsprechenden (verbundenen) AccessPoint das Bearbeiten-Icon. <br> 4. Der Nutzer wählt einen anderen Wert für das Intervall / den Namen. <br> 5. Der Nutzer klickt den Button Save. <br> 6. Am CLI des Raspberry Pi wird ein neues Intervall, welches durch einen Overhead 20s größer ist, als der eingegebene Wert, ausgegeben. Das kann aber durch sleeps zwischen den Polling-Anfragen etwas dauern.|
| **Erwarteter Ergebniszustand:** | Der Name / das Intervall des AccessPoint wurde geändert. |
|**Beobachtete Abweichungen:**| Am AccessPoint wird exakt das Intervall angezeigt, dass im Webserver eingegeben wird, solange der Wert größer als 20 ist. Dass 20 Sekunden auf das Interval aufgeschlagen werden ist im Webserver nicht ersichtlich, wäre aber eine relevante Information für den Nutzer. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [X] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |


|  **AccessPoint löschen**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer `admin` ist angemeldet und befindet sich im Reiter AccessPoints. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint das Löschen-Icon <br> 2. Der Nutzer bestätigt das PopUp mit Yes. <br> 3. Der AccessPoint befindet isch nicht mehr in der Liste. <br> 4. Im Falle, dass der AccessPoint zuvor verbunden war wird auf dessen CLI nun `<Response [401]>` ausgegeben. |
| **Erwarteter Ergebniszustand:** | Der AccessPoint ist gelöscht. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# Logging

## 1 Testvorbereitung
Der Webserver ist gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester: Fabian Margreiter, Fabio Plunser, Emanuel Prader\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver wie beschrieben gestartet, MySQL Datenbank lokal aufgesetzt

## 3 Testfälle
|  **Einsehen Logs via Webinterface**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer führt beliebige Änderungen am System durch <br> 2. Der Nutzer meldet sich mit `admin` an. <br> 3. Der Nutzer wählt den Raster Audit Log. |
| **Erwarteter Ergebniszustand:** | Die Ereignisse sind im Log gelistet. |
|**Beobachtete Abweichungen:**| Es sind irgendwelche Ereignisse im Log ersichtlich, aber keinerlei Information darüber, was tatsächlich gemacht wurde. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [X] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Einsehen Logs via Dateien**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer führt beliebige Änderungen am System durch <br> 2. Der navigiert im File-System in den Ordner `/src/main/resources`. <br> 3. Der Nutzer begutachtet die Dateien `info.log` und `warn_error.log`. |
| **Erwarteter Ergebniszustand:** | Die Ereignisse sind in den Dateien gelistet. |
|**Beobachtete Abweichungen:**| Es sind irgendwelche Ereignisse im Log ersichtlich, aber die Information, was tatsächlich gemacht wurde, ist eher unverständlich. Es ist außerdem fraglich, ob es ein sinnvoller Use-Case ist, Logdateien im Dateisystem manuell zu inspizieren (aus Sicht eines nicht IT-Admins, sondern eines Admins, der das Gewächshaussystem verwalten soll). |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [X] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# User-Funktionen

## 1 Testvorbereitung
Der Webserver ist gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user1 | passwd | Gardener |  |
| user2 | passwd | User |  |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester: Fabian Margreiter, Fabio Plunser, Emanuel Prader\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver wie beschrieben gestartet, MySQL Datenbank lokal aufgesetzt

## 3 Testfälle
|  **User-Favourite hinzufügen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt den Raster All Plants. <br> 3. Der Nutzer klickt bei einer Pflanze, die sich noch nicht unter den Favoriten des Nutzers befindet, den Favoriten-Button. <br> 4. Der Nutzer wählt den Raster Dahboard. |
| **Erwarteter Ergebniszustand:** | Die gewählt Pflanze ist gelistet. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **User-Favourite entfernen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt den Raster Dashboard. <br> 3. Der Nutzer klickt bei einer beliebigen Pflanze auf das Löschen-Icon. |
| **Erwarteter Ergebniszustand:** | Die gewählt Pflanze ist nicht mehr gelistet. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Plant-Data ansehen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei der Pflanze rose den Button Sensordata. <br> 3. Der Nutzer wählt links oben das Menü Select a dataType for chart. <br> 4. Der Nutzer wählt die Option Temperature und anschließend das sich ausklappende Menü |
| **Erwarteter Ergebniszustand:** | Die Beispieldaten werden grafisch angezeigt. |
|**Beobachtete Abweichungen:**| Im und um den Graph wird dunkle Schrift auf schwarzem Hintergrund verwendet. Auch wenn es sich dabei um eine kosmetische Abweichung handelt, ist das System damit quasi unbenutzbar. Die wenigen  gelieferten Beispieldaten lassen nicht wirklich eine Aussage zu, ob die Anzeige richtig funktioniert. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [X] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# SensorStation

## 1 Testvorbereitung
Der Webserver ist gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin | |
| user1 | passwd | Gardener | |

## 2 Testprotokoll
Testdatum: 19.05.2023\
Tester: Fabian Margreiter, Fabio Plunser, Emanuel Prader\
Getestete Version: main\
Testeingangskriterien erfüllt: nicht beschrieben - Testvorbereitung ausgeführt\
Testumgebung: Webserver wie beschrieben gestartet, MySQL Datenbank lokal aufgesetzt

## 3 Testfälle
|  **Min/Max-Werte editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze den Button Min/Max edit. <br> 3. Der Nutzer wählt einen beliebigen Datentyp im Feld links oben. <br> 4a. Der Nutzer gibt für den ausgewählten Typ neue, numerische Min- und Max-Werte ein. <br> 4b. Die Min- und Max-Werte machen keinen Sinn. (Max <= Min oder nicht numerisch). <br> 5. Der Nutzer klickt den Button Save. <br> 6a. Folge von 4a: Die Änderung wird per Nachricht bestätigt. <br> 6b. Folge von 4b: Eine Error-Nachricht wird angezeigt. Die Werte wurden nicht gespeichert. |
| **Erwarteter Ergebniszustand:** | Die Limits wurden gespeichert. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Intervall editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze das Bearbeiten-Icon. <br> 3. Der Nutzer gibt für das Interval einen neuen Wert ein. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Ein erneutes klicken des Bearbeiten-Buttons zeigt den neuen Intervall-Wert. Alle Pflanzen, die mit demselben AccessPoint verbunden sind, haben das selbe Intervall. |
|**Beobachtete Abweichungen:**| Es kann eine beliebig große Zahl eingegeben werden. Es fehlt die Einheit des Intervalls. Handelt es sich dabei um Sekunden, Minuten, etc.? |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [X] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **SensorStation editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze das Bearbeiten-Icon. <br> 3. Der Nutzer gibt für das Intervall und den Namen neue Werte ein. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Die Pflanze trägt im Dashboard den neuen Namen. |
|**Beobachtete Abweichungen:**| Fehler in der Testbeschreibung. Ansonsten OK. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [X] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Alarm ausgeben**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und ist mit dem AccessPoint verbunden. Der AccessPoint ist mit der SensorStation verbunden. Die SensorStation wurde `user1` zugewiesen |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei der SensorStation den Button Min/Max edit. <br> 3. Der Nutzer gibt für einen beliebigen Parameter die Werte so ein, dass der aktuelle Wert über- oder unterschritten wird. Alle anderen Limits sollten passend eingestellt werden. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Die LED am Steckbrett beginnt nach einiger Zeit in der entsprechenden Farbe (siehe Bedienungsanleitung) zu blinken. |
|**Beobachtete Abweichungen:**| Verbindungsherstellung mit der Sensorstation auch nach vielfachen Versuchen gescheitert. |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [X] System unbenutzbar </li></ul> |

|  **Alarm stornieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und ist mit dem AccessPoint verbunden. Der AccessPoint ist mit der SensorStation verbunden. Der Alarm ist ausgelöst. |
| **Aktion:** | 1. Der Nutzer klickt den (inneren) Stornieren-Button am Steckbrett. |
| **Erwarteter Ergebniszustand:** | Die LED am Steckbrett hört auf zu blinken. Falls die Werte nach ca. einer Minute immer noch bzw. wieder überschritten werden, blinkt die LED wieder.  |
|**Beobachtete Abweichungen:**| Verbindungsherstellung mit der Sensorstation auch nach vielfachen Versuchen gescheitert.  |
|| <ul><li>- [ ] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [X] System unbenutzbar </li></ul> |

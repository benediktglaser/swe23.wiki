




# Login User

## 1 Testvorbereitung
Der Webserver wurde gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user2 | passwd | User |  |
| magret | passwd | User | |
| michael | passwd | User | |
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 12.06.2023\
Tester: Glaser Benedikt, Jona Müller\
Getestete Version: dev\
Testeingangskriterien erfüllt: Ja\
Testumgebung: Laptop

## 3 Testfälle

|  **Login User**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user2 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von user2 ein und klickt den Login-Button. |
| **Erwarteter Ergebniszustand:** | Der Nutzer ist angemeldet. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Login Nutzer falsches Passwort**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user2 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt den username user2 ein. <br> 4. Der Nutzer gibt ein falsches Passwort an und klickt den Login-Button. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Login deaktivierter Nutzer**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer magret ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von admin ein. <br> 4. Der Nutzer wählt den Raster Manage Users. <br> 5. Der Nutzer wählt bei magret das Bearbeiten-Icon. <br> 6. Der Nutzer wählt den enabled-Haken ab. <br> 7. Der Nutzer klickt auf Save. <br> 8. Der Nutzer wählt den Raster Logout. <br> 9. Der Nutzer gibt die Anmeldedaten von magret ein. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Login gelöschter Nutzer**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer michael ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von admin ein. <br> 4. Der Nutzer wählt den Raster Manage Users. <br> 5. Der Nutzer klickt bei michael auf das Löschen-Icon. <br> 6. Der Nutzer bestätigt im aufscheinenden Pop-Up das Löschen. <br> 7. Der Nutzer wählt den Raster Logout. <br> 8. Der Nutzer gibt die Anmeldedaten von michael ein. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**| - |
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
Testdatum: 12.06.2023\
Tester: Glaser Benedikt, Jona Müller\
Getestete Version: dev\
Testeingangskriterien erfüllt: Ja\
Testumgebung: Laptop

## 3 Testfälle

|  **Erstellen User**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer ist mit dem User admin eingeloggt. |
| **Aktion:** | 1. Der Nutzer wählt den Raster Manage Users. <br> 2. Der Nutzer klickt das Create User-Icon. <br> 3. Der Nutzer trägt beliebige Anmeldedaten für Username und Password ein. <br> 4. Der Nutzer wählt beliebige Rollen an (min. 1 Rolle). <br> 5. Der Nutzer wählt den Enabled-Haken an. <br> 6. Der Nutzer klickt auf Save. <br> 7. Der neu angelegte Nutzer erscheint mit den korrekten Rollen in der Liste <br> 8. Der Nutzer wählt den Raster Logout. <br> 9. Der Nutzer gibt die Login-Daten des neu angelegten Nutzers ein. |
| **Erwarteter Ergebniszustand:** | Der neue Nutzer ist angemeldet. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# Bildgalerie

## 1 Testvorbereitung
Der Webserver wurde gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user1 | passwd | Gardener |  |

## 2 Testprotokoll
Testdatum: 12.06.2023\
Tester: Glaser Benedikt, Jona Müller\
Getestete Version: dev\
Testeingangskriterien erfüllt: Ja\
Testumgebung: Laptop

## 3 Testfälle

|  **Hochladen Bild**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt bei radish das Gallery-Icon. <br> 2. Der Nutzer wählt den Datei hochladen-Button. <br> 3. Der Nutzer wählt eine .png, .jpeg oder .jpg Datei von seinem System. <br> 4. Der Nutzer klickt den Button Upload. |
| **Erwarteter Ergebniszustand:** | Das Bild erscheint in der Galerie |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Hochladen von Datei mit falschem Format**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Gärtner wählt bei radish das Gallery-Icon. <br> 2. Der Nutzer wählt den Browse-Button. <br> 3. Der Nutzer wählt einen beliebigen Dateityp, der kein .jpg, .jpeg oder .png ist, von seinem System. <br> 4. Der Nutzer klickt den Button Upload. |
| **Erwarteter Ergebniszustand:** | Ein Pop-Up mit einer Warnung erscheint. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Hochladen über QR-Code**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einer beliebigen Pflanze den DownloadQRCode-Button. <br> 2. Die Datei wird heruntergeladen. <br> 3. Der Nutzer scannt mit einem anderen Gerät, das sich im selben Netzwerk befindet, den QR-Code. <br> 4. Der QR-Code führt auf eine Website, auf der Bilder für diese Sensorstation hochgeladen werden können. <br> 5. Der Nutzer lädt ein Bild hoch. |
| **Erwarteter Ergebniszustand:** | Das Bild erscheint in der Galerie. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Löschen Bild**  ||
|--|--|
| **Ausgangszustand** | Bei min. einer der Pflanzen wurde min. ein Bild hochgeladen. Der dieser Pflanze zugewiesene Gärtner ist angemeldet und befindet sich in der entsprechenden Galerie. |
| **Aktion:** | 1. Der Nutzer richtet den Curser auf das Bild. <br> 2. Ein Löschen-Icon erscheint. <br> 3. Der Nutzer klickt das Löschen-Icon. |
| **Erwarteter Ergebniszustand:** | Das Bild verschwindet aus der Galerie. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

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
Testdatum: 19.06.2023\
Tester: Kirchmair Andreas\
Getestete Version: dev mit Quickfix von Issue #148\
Testeingangskriterien erfüllt: Ja\
Testumgebung: AccessPoint - Raspberry Pi, Webserver - Desktop-PC, SensorStation - Arduino

## 3 Testfälle
|  **Zuweisung SensorStations**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint(enabled=true) auf den Button SensorStations. <br> 2. Anschließend klickt er bei einer beliebigen SensorStation(enabled=true) auf den Button Assign. <br> 3. Der Nutzer beginnt user1 in das Textfeld einzutippen. <br> 4. user1 wird unter dem Textfeld vorgeschlagen. <br> 5a. Der Nutzer gibt den Namen fertig ein. <br> 5b. Der Nutzer klickt den vorgeschlagenen Namen an <br> 6. Der Nutzer klickt den Button Submit <br> 7. Das Dialogfenster schließt sich automatisch. <br> 8. Die gewählte Sensorstation ist jetzt user1 zugewiesen.|
| **Erwarteter Ergebniszustand:** | Die gewählte SensorStation ist user1 zugewiesen und scheint auch auf dem Dashboard von user1 auf. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Zuweisung falscher Nutzer SensorStations**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint auf den Button SensorStations. <br> 2. Der Nutzer klickt bei einer beliebigen SensorStation auf den Button Assign. <br> 3. Der Nutzer beginnt einen nicht existierenden Nutzer oder einen Nutzer ohne Gardener-Berechtigung (z. B. user2) in das Textfeld einzutippen. <br> 4. Der Nutzer klickt den Button Submit <br> 5. Der Dialog wird nicht geschlossen und es wird nichts gespeichert.  |
| **Erwarteter Ergebniszustand:** | Der Nutzer wurde der Sensorstation nicht zugewiesen. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# AccessPoint

## 1 Testvorbereitung
Der Webserver ist gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 19.06.2023\
Tester: Kirchmair Andreas\
Getestete Version: dev dev mit Quickfix von Issue #148\
Testeingangskriterien erfüllt: Ja\
Testumgebung: AccessPoint - Raspberry Pi, Webserver - Desktop-PC

## 3 Testfälle
|  **neuen AccessPoint registrieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. Der AccessPoint ist noch nicht aufgesetzt und nicht verbunden. Die Datei `identification.yaml` existiert, ist aber leer. |
| **Aktion:** | 1. Raspberry Pi wie im Quick-Start-Guide erklärt wird aufsetzen. <br> 2. Im Logfile am Raspberry Pi steht die Info: `Register as new access_point` und der Raspberry wartet auf die Authentifizierung. <br> 3. Der Nutzer meldet sich mit `admin` im Webinterface an. <br> 4. Im Raster AccessPoints erscheint der neue AccessPoint. Der Enabled-Haken ist nicht gesetzt. <br> 5. Der Nutzer klickt den Enabled-Haken an. <br> 6. Im Log des Raspberry Pi steht `successfully authenticated`. |
| **Erwarteter Ergebniszustand:** | Der AccessPoint ist registriert. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **AccessPoint editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und der AccessPoint ist verbunden. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `admin` an. <br> 2. Der Nutzer wählt den Raster AccessPoints. <br> 3. Der Nutzer klickt beim entsprechenden (verbundenen) AccessPoint das Bearbeiten-Icon. <br> 4. Der Nutzer wählt einen anderen Wert für das Threshold/ den Namen. <br> 5. Der Nutzer klickt den Button Save. <br> 6. Im Log des Raspberry Pi wird ein neues Intervall angegeben. Der Threshold-Wert gibt den den Mindestwert des Intervalls an (interval >=threshold). Das kann aber durch sleeps zwischen den Polling-Anfragen etwas dauern.|
| **Erwarteter Ergebniszustand:** | Der Name / das Intervall des AccessPoint wurde geändert. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |


|  **AccessPoint löschen**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer `admin` ist angemeldet und befindet sich im Reiter AccessPoints. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint das Löschen-Icon <br> 2. Der Nutzer bestätigt das PopUp mit Yes. <br> 3. Der AccessPoint befindet sich nicht mehr in der Liste. <br> 4. Im Falle, dass der AccessPoint zuvor verbunden war, wird das Programm nach max. 1min von selbst beendet und die Datenbank gelöscht. Jede verbundene SensorStation wird gelöscht, wodurch eine Tonfolge abgespielt wird und die LED anfängt, rot zu blinken. |
| **Erwarteter Ergebniszustand:** | Der AccessPoint ist gelöscht. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

# Bluetooth Verbindung

## 1 Testvorbereitung
Der Webserver und der Accesspoint wurden gestartet und sind miteinander verbunden. Der Accesspoint ist verifiziert.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum: 19.06.2023\
Tester: Kirchmair Andreas\
Getestete Version: dev mit Quickfix von Issue #148\
Testeingangskriterien erfüllt: Ja\
Testumgebung: AccessPoint - Raspberry Pi, Webserver - Desktop-PC, SensorStation - Arduino

## 3 Testfälle

|  **Coupling-Modus AccessPoint starten**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode.
| **Erwarteter Ergebniszustand:** | Der AccessPoint befindet sich im Couplingmode (Das kann bis zu ca. 30 Sekunden dauern). Nach fünf Minuten erfolgt ein automatischer Timeout. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |


|  **Coupling-Modus Access-Point beenden**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich in der Couple-Ansicht. Der Couplemode ist aktiv (AccessPoint ist informiert). |
| **Aktion:** | 1. Der Nutzer klickt den Button deactivate Couplingmode.|
| **Erwarteter Ergebniszustand:** | Der AccessPoint befindet sich nicht mehr im Couplingmode. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Coupling-Modus an der SensorStation starten**  ||
|--|--|
| **Ausgangszustand** | Der Arduino ist eingeschaltet. |
| **Aktion:** | 1. Der Nutzer drückt den "äußeren" Button am Steckbrett.<br> 2. Die LED am Steckbrett beginnt blau zu blinken |
| **Erwarteter Ergebniszustand:** | Der Arduino befindet sich im Couple-Mode. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Verbinden SensorStation**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. Der Arduino ist eingeschaltet und noch nicht verbunden. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden AccessPoint den Button SensorStations. <br> 2. Der Nutzer klickt den Button Activate Couplemode. <br> 3. Der (äußere) Coupling-Button an der SensorStation wird gedrückt. <br> 4. Die SensorStation scheint in der Liste verfügbarer Geräte auf. <br> 5.  Der Nutzer klickt auf den Verbinden-Button. <br> 6. Ein Dialog mit der Nachricht "Connecting" erscheint. <br> 7a. Die Sensorstation wurde erfolgreich verbunden. Das Fenster schließt sich mit einer Nachricht über den Erfolg. Der Arduino spielt eine Tonfolge. <br> 7b. Der Verbindungsaufbau timed nach ca. 30s aus. Eine entsprechende Error-Nachricht wird am oberen Rand des Bildschirms angezeigt. Der Arduino ist nicht verbunden. <br> 8. Die Couple-Ansicht wird geschlossen. <br> 9. Die neu verbundene SensorStation wird in der Liste angezeigt und ist nicht enabled. <br> 10. Der Haken im Feld "enabled" wird gesetzt. |  
| **Erwarteter Ergebniszustand:** | Die SensorStation ist verbunden und wird auf der Webseite angezeigt. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Unerwarteter Neustart AccessPoint**  ||
|--|--|
| **Ausgangszustand** | AccessPoint und SensorStation sind miteinander verbunden. |
| **Aktion:** | 1. Der Nutzer führt den Befehl `sudo reboot` am AccessPoint aus, um einen unerwarteten Neustart zu simulieren. <br> 2. Die SensorStation spielt eine Tonfolge und fängt an, rot zu blinken. <br> 3. Die SensorStation verbindet sich nach einer Zeit von selbst. Eine Tonfolge erklingt und die LED hört auf zu blinken. |  
| **Erwarteter Ergebniszustand:** | Die SensorStation ist verbunden. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Stromausfall SensorStation**  ||
|--|--|
| **Ausgangszustand** | AccessPoint und SensorStation sind miteinander verbunden. |
| **Aktion:** | 1. Der Nutzer zieht den Stecker der SensorStation. Die Verbindung ist dadurch unterbrochen. <br> 2. Die SensorStation wird wieder angesteckt. <br> 3. Der Coupling-Button auf der SensorStation wird gedrückt. Die LED fängt an, blau zu blinken. <br> 4. Die SensorStation verbindet sich mit dem AccessPoint. Eine Tonfolge erklingt. |  
| **Erwarteter Ergebniszustand:** | Die SensorStation ist verbunden. |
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
Testdatum: 12.06.2023\
Tester: Glaser Benedikt, Jona Müller\
Getestete Version: dev\
Testeingangskriterien erfüllt: Ja\
Testumgebung: Laptop

## 3 Testfälle
|  **Einsehen Logs via Webinterface**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer führt beliebige Änderungen am System durch <br> 2. Der Nutzer meldet sich mit `admin` an. <br> 3. Der Nutzer wählt den Raster Audit Log. |
| **Erwarteter Ergebniszustand:** | Die Ereignisse sind im Log gelistet. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |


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
Testdatum: 12.06.2023\
Tester: Glaser Benedikt, Jona Müller\
Getestete Version: dev\
Testeingangskriterien erfüllt: Ja\
Testumgebung: Laptop

## 3 Testfälle
|  **User-Favourite hinzufügen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt den Raster All Plants aus. <br> 3. Der Nutzer klickt bei einer Pflanze, die sich noch nicht unter den Favoriten des Nutzers befindet, den Favoriten-Button. <br> 4. Der Nutzer wählt den Raster Dahboard. |
| **Erwarteter Ergebniszustand:** | Die gewählte Pflanze ist gelistet. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **User-Favourite entfernen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt den Raster Dashboard. <br> 3. Der Nutzer klickt bei einer beliebigen Pflanze auf das Löschen-Icon. |
| **Erwarteter Ergebniszustand:** | Die gewählte Pflanze ist nicht mehr gelistet. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Plant-Data ansehen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei der Pflanze rose den Button mit dem Graph-Icon. <br> 3. Der Nutzer wählt links oben das Menü Select a dataType for chart. <br> 4. Der Nutzer wählt die Option Temperature und anschließend das sich sich das ausklappende Menü.|
| **Erwarteter Ergebniszustand:** | Die Beispieldaten werden grafisch angezeigt. |
|**Beobachtete Abweichungen:**| - |
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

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
Testdatum: 19.06.2023\
Tester: Kirchmair Andreas\
Getestete Version: dev mit Quickfix von Issue #148\
Testeingangskriterien erfüllt: Ja\
Testumgebung: AccessPoint - Raspberry Pi, Webserver - Desktop-PC

## 3 Testfälle
|  **Min/Max-Werte editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze den Button Min/Max edit. <br> 3. Der Nutzer wählt einen beliebigen Sensortyp im Feld links oben. <br> 4a. Der Nutzer gibt für den ausgewählten Typ neue, numerische Min- und Max-Werte ein. <br> 4b. Die Min- und Max-Werte machen keinen Sinn. (Max <= Min oder nicht numerisch). <br> 5. Der Nutzer klickt den Button Save. <br> 6a. Folge von 4a: Die Änderung wird per Nachricht bestätigt. <br> 6b. Folge von 4b: Eine Error-Nachricht wird angezeigt. Die Werte wurden nicht gespeichert. |
| **Erwarteter Ergebniszustand:** | Die Limits wurden gespeichert. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Intervall editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze das Bearbeiten-Icon. <br> 3. Der Nutzer gibt für das Intervall einen neuen Wert ein. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Beim erneuten Klicken des Bearbeiten-Buttons wird das neue Intervall angezeigt, sofern es größer gleich dem Threshold des verbundenen AccessPoints ist. Alle Pflanzen, die mit demselben AccessPoint verbunden sind, haben das selbe Intervall. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Name/Kategorie der SensorStation editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze das Bearbeiten-Icon. <br> 3. Der Nutzer gibt für die Kategorie und den Namen neue Werte ein. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Die Pflanze trägt im Dashboard den neuen Namen. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Alarm ausgeben**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und ist mit dem AccessPoint verbunden. Der AccessPoint ist mit der SensorStation verbunden. Die SensorStation wurde `user1` zugewiesen |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei der SensorStation den Button Min/Max edit. <br> 3. Der Nutzer gibt für einen beliebigen Parameter die Werte so ein, dass der aktuelle Wert über- oder unterschritten wird. Alle anderen Limits sollten passend eingestellt werden. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Die LED am Steckbrett beginnt nach einiger Zeit in der entsprechenden Farbe (siehe Bedienungsanleitung) zu blinken. |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **Alarm stornieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und ist mit dem AccessPoint verbunden. Der AccessPoint ist mit der SensorStation verbunden. Der Alarm ist ausgelöst. |
| **Aktion:** | 1. Der Nutzer klickt den (inneren) Stornieren-Button am Steckbrett. |
| **Erwarteter Ergebniszustand:** | Die LED am Steckbrett hört auf zu blinken. Falls die Werte nach ca. einer Minute immer noch bzw. wieder überschritten werden, blinkt die LED wieder.  |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

|  **SensorStation löschen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und ist mit dem AccessPoint verbunden. Der AccessPoint ist mit der SensorStation verbunden. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `admin` an. <br> 2. Der Nutzer wählt bei dem AccessPoint den Knopf `SensorStations`. <br> 3. Er klickt rechts vom Zahnrad auf das DropDownMenu und klickt auf das Löschen-Symbol. |
| **Erwarteter Ergebniszustand:** | Eine Tonfolge ertönt. Die LED am Steckbrett fängt an, rot zu blinken. Die SensorStation wurde aus der Datenbank am AccessPoint und aus der Datenbank des Webservers gelöscht und kann neu verbunden werden.  |
|**Beobachtete Abweichungen:**||
|| <ul><li>- [X] OK </li> <li>- [ ] kosmetische Abweichungen </li> <li>-  [ ] mittlere Abweichungen </li> <li>- [ ] große Abweichungen </li> <li>- [ ] System unbenutzbar </li></ul> |

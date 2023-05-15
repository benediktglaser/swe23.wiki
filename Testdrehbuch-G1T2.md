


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
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle

|  **Login User**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Der Nutzer ist angemeldet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Login Nutzer falsches Passwort**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt den username user1 ein. <br> 4. Der Nutzer gibt ein falsches Passwort an. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Login deaktivierter Nutzer**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von admin ein. <br> 4. Der Nutzer wählt den Raster Manage Users. <br> 5. Der Nutzer wählt bei user1 das Bearbeiten-Icon. <br> 6. Der Nutzer wählt den enabled-Haken ab. <br> 7. Der Nutzer klickt auf Save. <br> 8. Der Nutzer wählt den Raster Logout. <br> 9. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Login gelöschter Nutzer**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von admin ein. <br> 4. Der Nutzer wählt den Raster Manage Users. <br> 5. Der Nutzer klickt bei user1 auf das Löschen-Icon. <br> 6. Der Nutzer bestätigt im aufscheinenden Pop-Up das Löschen. <br> 7. Der Nutzer wählt den Raster Logout. <br> 8. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

# Erstellen User

## 1 Testvorbereitung
Der Webserver wurde gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle

|  **Erstellen User**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer ist mit dem User admin eingeloggt. |
| **Aktion:** | 1. Der Nutzer wählt den Raster Manage Users. <br> 2. Der Nutzer klickt das blaue Create User-Icon. <br> 3. Der Nutzer trägt beliebige Anmeldedaten für Username und Password ein. <br> 4. Der Nutzer wählt beliebige Rollen an. <br> 5. Der Nutzer wählt den Enabled-Haken an. <br> 6. Der Nutzer klickt auf Save. <br> 7. Der neu angelegte Nutzer erscheint mit den korrekten Rollen in der Liste <br> 8. Der Nutzer wählt den Raster Logout. <br> 9. Der Nutzer gibt die Login-Daten des neu angelegten Nutzers ein. |
| **Erwarteter Ergebniszustand:** | Der neue Nutzer ist angemeldet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

# Hochladen Bild

## 1 Testvorbereitung
Der Webserver wurde gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user1 | passwd | Gardener |  |

## 2 Testprotokoll
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle

|  **Hochladen Bild**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt bei radish das Gallery-Icon. <br> 2. Der Nutzer wählt den Browse-Button. <br> 3. Der Nutzer wählt eine .png oder .jpg Datei von seinem System. <br> 4. Der Nutzer klickt den Button Upload. |
| **Erwarteter Ergebniszustand:** | Das Bild erscheint in der Galerie |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Hochladen von Datei mit falschem Format**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Gärtner wählt bei radish das Gallery-Icon. <br> 2. Der Nutzer wählt den Browse-Button. <br> 3. Der Nutzer wählt einen beliebigen Dateityp, der kein .jpg oder .png ist, von seinem System. <br> 4. Der Nutzer klickt den Button Upload. |
| **Erwarteter Ergebniszustand:** | Ein Pop-Up mit einer Warnung erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Hochladen über QR-Code**  ||
|--|--|
| **Ausgangszustand** | Der Gärtner user1 ist angemeldet und befindet sich auf der SensorStation-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einer beliebigen Pflanze den DownloadQRCode-Button. <br> 2. Die Datei wird heruntergeladen. <br> 3. Der Nutzer scannt mit einem anderen Gerät, das sich im selben Netzwerk befindet, den QR-Code. <br> 4. Der QR-Code führt auf eine Website, auf der Bilder für diese Sensorstation hochgeladen werden können. <br> 5. Der Nutzer lädt ein Bild hoch. |
| **Erwarteter Ergebniszustand:** | Das Bild erscheint in der Galerie. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

# Coupling-Modus Access-Point

## 1 Testvorbereitung
Der Webserver und der Accesspoint wurden gestartet und sind miteinander verbunden.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle

|  **Coupling-Modus AccessPoint starten**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode.
| **Erwarteter Ergebniszustand:** | Der AccessPoint befindet sich im Couplingmode. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|


|  **Coupling-Modus Access-Point beenden**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode. <br> 3. Der Nutzer klickt den Button deactivate Couplingmode.|
| **Erwarteter Ergebniszustand:** | Der AccessPoint befindet sich nicht mehr im Couplingmode. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Coupling-Modus an der SensorStation starten**  ||
|--|--|
| **Ausgangszustand** | Der Arduino ist eingeschaltet |
| **Aktion:** | 1. Der Nutzer drückt den "äußeren" Button am Steckbrett.<br> 2. Die LED am Steckbrett beginnt blau zu blinken |
| **Erwarteter Ergebniszustand:** | Der Arduino befindet sich im Couple-Mode. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Verbinden SensorStation**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode. <br> 3. Der (äußere) Coupling-Button an der SensorStation wird gedrückt. <br> 4. Die SensorStation scheint in der Liste verfügbarer Geräte auf. <br> 5.  Der Nutzer klickt auf den Verbinden-Button. <br> 6. Ein Dialog mit der Nachricht "Connecting" erscheint. <br> 7. Sobald dieses Fenster geschlossen wird, erscheint eine Nachricht, dass die Sensorstation erfolgreich verbunden wurde.|  
| **Erwarteter Ergebniszustand:** | Die SensorStation ist verbunden und kann auf der Webseite angezeigt. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

# Zuweisung SensorStations

## 1 Testvorbereitung
Der Webserver, AccessPoint und SensorStation sind gestartet und miteinander verbunden
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user1 | passwd | Gardener |  |
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle
|  **Zuweisung SensorStations**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint auf den Button SensorStations. <br> 2. Anschließende klickt er bei einer beliebigen SensorStation auf den Button Assign. <br> 3. Der Nutzer beginnt user1 in das Textfeld einzutippen. <br> 4. user1 wird unter dem Textfeld vorgeschlagen. <br> 5a. Der Nutzer gibt den Namen fertig ein. <br> 5b. Der Nutzer klickt den vorgeschlagenen Namen an <br> 6. Der Nutzer klickt den Button Submit <br> 8. Das Dialogfenster schließt sich automatisch. <br> 9. Die gewählte Sensorstation ist jetzt user1 zugewiesen.|
| **Erwarteter Ergebniszustand:** | Die gewählte SensorStation ist user1 zugewiesen und scheint auch auf dem Dashboard von user1 auf. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Zuweisung falscher Nutzer SensorStations**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf der AccessPoint-Ansicht. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint auf den Button SensorStations. <br> 2. Der Nutzer klickt bei einer beliebigen SensorStation auf den Button Assign. <br> 3. Der Nutzer beginnt einen nicht existierenden Nutzer oder einen Nutzer ohne Gardener-Berechtigung in das Textfeld einzutippen. <br> 4. Der Nutzer klickt den Button Submit <br> 5. Der Dialog wird nicht geschlossen und es wird nichts gespeichert.  |
| **Erwarteter Ergebniszustand:** | Die Gärtner wurde der Sensorstation nicht zugewiesen. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

# AccessPoint

## 1 Testvorbereitung
Der Webserver ist gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle
|  **neuen AccessPoint registrieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzter löscht Benutzername und Passwort aus der `identification.yaml`-file und speichert die Änderungen. <br> 2. Der Nutzer startet den Raspberry Pi neu. <br> 3. Der Raspberry Pi gibt auf dem CLI `Register as new accesspoint` zusammen mit dem generierten Username und Passwort aus. <br> 4. Der Nutzer meldet sich mit `admin` im Webinterface an. <br> 5. Im Dashboard erscheint der neue AccessPoint. Der Enabled-Haken ist nicht gesetzt. <br> 6. Der Nutzer wählt den Enabled-Haken an. <br> 7. Am CLI des Raspberry Pi wird `successfully authenticated` ausgegeben. |
| **Erwarteter Ergebniszustand:** | Der AccessPoint ist registriert. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **AccessPoint editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und der AccessPoint ist verbunden. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `admin` an. <br> 2. Der Nutzer wählt den Raster AccessPoints. <br> 3. Der Nutzer klickt beim entsprechenden (verbundenen) AccessPoint das Bearbeiten-Icon. <br> 4. Der Nutzer wählt einen anderen Wert für das Intervall / den Namen. <br> 5. Der Nutzer klickt den Button Save. <br> 6. Am CLI des Raspberry Pi wird ein neues Intervall ausgegeben, es handelt sich hier jedoch nicht um das vom Nutzer gewählte Intervall. |
| **Erwarteter Ergebniszustand:** | Der Name / das Intervall des AccessPoint wurde geändert. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|


|  **AccessPoint löschen**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer `admin` ist angemeldet und befindet sich im Reiter AccessPoints. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint das Löschen-Icon <br> 2. Der Nutzer bestätigt das PopUp mit Yes. <br> 3. Der AccessPoint befindet isch nicht mehr in der Liste. <br> 4. Im Falle, dass der AccessPoint zuvor verbunden war wird auf dessen CLI nun `<Response [401]>` ausgegeben. |
| **Erwarteter Ergebniszustand:** | Der AccessPoint ist gelöscht. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

# Logging

## 1 Testvorbereitung
Der Webserver ist gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle
|  **Einsehen Logs via Webinterface**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer führt beliebige Änderungen am System durch <br> 2. Der Nutzer meldet sich mit `admin` an. <br> 3. Der Nutzer wählt den Raster Audit Log. |
| **Erwarteter Ergebniszustand:** | Die Ereignisse sind im Log gelistet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Einsehen Logs via Dateien**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer führt beliebige Änderungen am System durch <br> 2. Der navigiert im File-System in den Ordner `/src/main/resources`. <br> 3. Der Nutzer begutachtet die Dateien `info.log` und `warn_error.log`. |
| **Erwarteter Ergebniszustand:** | Die Ereignisse sind in den Dateien gelistet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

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
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle
|  **User-Favourite hinzufügen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt den Raster All Plants. <br> 3. Der Nutzer klickt bei einer Pflanze, die sich noch nicht unter den Favoriten des Nutzers befindet, den Favoriten-Button. <br> 4. Der Nutzer wählt den Raster Dahboard. |
| **Erwarteter Ergebniszustand:** | Die gewählt Pflanze ist gelistet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **User-Favourite entfernen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt den Raster Dashboard. <br> 3. Der Nutzer klickt bei einer beliebigen Pflanze auf das Löschen-Icon. |
| **Erwarteter Ergebniszustand:** | Die gewählt Pflanze ist nicht mehr gelistet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **User-Favourite entfernen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt den Raster Dashboard. <br> 3. Der Nutzer klickt bei einer beliebigen Pflanze auf das Löschen-Icon. |
| **Erwarteter Ergebniszustand:** | Die gewählt Pflanze ist nicht mehr gelistet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Plant-Data ansehen**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user1` an. <br> 2. Der Nutzer wählt bei der Pflanze rose den Button Sensordata. <br> 3. Der Nutzer wählt links oben das Menü Select a dataType for chart. <br> 4. Der Nutzer wählt die Option Temperature und anschließend das sich ausklappende Menü |
| **Erwarteter Ergebniszustand:** | Die Beispieldaten werden grafisch angezeigt. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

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
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle
|  **Min/Max-Werte editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze den Button Min/Max edit. <br> 3. Der Nutzer gibt für Temperature neue, numerische Min- und Max-Werte ein. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Ein Banner, welches die Änderungen bestätigt, erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Intervall editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze das Bearbeiten-Icon. <br> 3. Der Nutzer gibt für das Interval einen neuen Wert ein. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Ein erneutes klicken des Bearbeiten-Buttons zeigt den neuen Intervall-Wert. Alle Pflanzen, die mit demselben AccessPoint verbunden sind, haben das selbe Intervall. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **SensorStation editieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt bei einer beliebigen Pflanze das Bearbeiten-Icon. <br> 3. Der Nutzer gibt für das Intervall und den Namen neue Werte ein. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Die Pflanze trägt im Dashboard den neuen Namen. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|


|  **Alarm ausgeben**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und ist mit dem AccessPoint verbunden. Der AccessPoint ist mit der SensorStation verbunden. Die SensorStation wurde `user2` zugewiesen |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt bei der SensorStaion den Button Min/Max edit. <br> 3. Der Nutzer gibt für einen beliebigen Parameter die Werte so ein, dass der aktuelle Wert Über- oder Unterschritten wird. <br> 4. Der Nutzer klickt den Button Save. |
| **Erwarteter Ergebniszustand:** | Die LED am Steckbrett beginnt in der entsprechenden Farbe zu blinken. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Alarm stornieren**  ||
|--|--|
| **Ausgangszustand** | Der Webserver ist gestartet und ist mit dem AccessPoint verbunden. Der AccessPoint ist mit der SensorStation verbunden. Der Alarm ist ausgelöst. |
| **Aktion:** | 1. Der Nutzer meldet sich mit `user2` an. <br> 2. Der Nutzer wählt bei der SensorStaion den Button Min/Max edit. <br> 3. Der Nutzer gibt für den Über- bzw. Unterschrittenen  Parameter die Werte so ein, dass der aktuelle Wert nicht mehr Über- oder Unterschritten wird. <br> 4. Der Nutzer klickt den Button Save. <br> 5. Der Nutzer klickt den (äußeren) Stornieren-Button am Steckbrett. |
| **Erwarteter Ergebniszustand:** | Die LED am Steckbrett hört auf zu blinken. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

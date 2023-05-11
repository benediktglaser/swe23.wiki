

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
| **Ausgangszustand** | Der Nutzer ist mit dem User admin eingeloggt und befindet sich am Dashboard. |
| **Aktion:** | 1. Der Nutzer wählt den Raster Manage Users. <br> 2. Der Nutzer klickt das blaue New-Icon. <br> 3. Der Nutzer trägt beliebige Anmeldedaten für Username und Password ein. <br> 4. Der Nutzer wählt beliebige Rollen an. <br> 5. Der Nutzer wählt den Enabled-Haken an. <br> 6. Der Nutzer klickt auf Save. <br> 7. Der neu angelegte Nutzer erscheint mit den korrekten Rollen in der Liste <br> 8. Der Nutzer wählt den Raster Logout. <br> 9. Der Nutzer gibt die Login-Daten des neu angelegten Nutzers ein. |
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
| user2 | passwd | User |  |

## 2 Testprotokoll
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle

|  **Hochladen Bild**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist angemeldet und befindet sich am Dashboard. |
| **Aktion:** | 1. Der Nutzer wählt bei radish das Gallery-Icon. <br> 2. Der Nutzer wählt den Browse-Button. <br> 3. Der Nutzer wählt ein Bild von seinem System. |
| **Erwarteter Ergebniszustand:** | Das Bild erscheint in der Galerie |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Hochladen andere Datei**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist angemeldet und befindet sich am Dashboard. |
| **Aktion:** | 1. Der Nutzer wählt bei radish das Gallery-Icon. <br> 2. Der Nutzer wählt den Browse-Button. <br> 3. Der Nutzer wählt einen beliebigen Dateityp, der kein Bild ist, von seinem System. |
| **Erwarteter Ergebniszustand:** | Ein Pop-Up mit einer Warnung erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Hochladen über QR-Code**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist angemeldet und befindet sich am Dashboard. |
| **Aktion:** | 1. Der Nutzer klickt bei einer beliebigen Pflanze den DownloadQRCode-Button. <br> 2. Der Nutzer speichert die Datei. <br> 3. Der Nutzer scannt mit einem anderen Gerät, das sich im selben Netzwerk befindet, den QR-Code. <br> 4. Der QR-Code führt auf eine Website, auf der Bilder hochgeladen werden können. <br> 5. Der Nutzer lädt ein Bild hoch. |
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
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich am Dashboard. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode. <br> 3. Am CLI des AccessPoint wird Coupling: True ausgegeben. |
| **Erwarteter Ergebniszustand:** | Der AccessPoint befindet sich im Couplingmode. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|


|  **Coupling-Modus Access-Point beenden**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich am Dashboard. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode. <br> 3. Am CLI des AccessPoint wird Coupling: True ausgegeben. <br> 4. Der Nutzer klickt den Button deaktivate Couplingmode. <br> 5. Am CLI des AccessPoints wird wieder Coupling: False ausgegeben. |
| **Erwarteter Ergebniszustand:** | Der AccessPoint befindet sich nicht mehr im Couplingmode. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Coupling-Modus SensorStation starten**  ||
|--|--|
| **Ausgangszustand** | Der Arduino ist eingeschaltet |
| **Aktion:** | 1. Der Nutzer drückt den "äußeren" Button am Steckbrett.<br> 2. Die LED am Steckbrett beginnt blau zu blinken |
| **Erwarteter Ergebniszustand:** | Der Arduino befindet sich im Couple-Mode. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Verbinden SensorStation**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich am Dashboard. |
| **Aktion:** | 1. Der Nutzer wählt beim entsprechenden Access-Point den Button Sensorstations. <br> 2. Der Nutzer klickt den Button Activate Couplemode. <br> 3. Der (äußere) Coupling-Button an der SensorStation wird gedrückt. <br> 4. Die SensorStation scheint in der Liste verfügbarer Geräte auf. <br> 5.  Der Nutzer klickt auf den Verbinden-Button |
| **Erwarteter Ergebniszustand:** | Die SensorStation ist verbunden. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

# Zuweisung SensorStations

## 1 Testvorbereitung
Der Webserver, AccessPoint und SensorStationsind gestartet und miteinander verbunden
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
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf dem Dashboard. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint auf den Button SensorStations. <br> 2. Der Nutzer klickt bei einer beliebigen SensorStation auf den Button Assign. <br> 3. Der Nutzer beginnt user1 in das Textfeld einzutippen. <br> 4. user1 wird unter dem Textfeld angezeigt. <br> 5a. Der Nutzer gibt den Namen fertig ein. <br> 5b. Der Nutzer klickt den vorgeschlagenen Namen an <br> 6. Der Nutzer klickt den Button Submit <br> 8. Der Nutzer schließt das Dialogfenster durch das X oben rechts. <br> 9. Der Nutzer wählt das Raster Logout <br> 10. Der Nutzer meldet sich mit user1 an |
| **Erwarteter Ergebniszustand:** | Die zugewiesene SensorStation scheint auf dem Dashboard von user1 auf. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Zuweisung falscher Nutzer SensorStations**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer admin ist angemeldet und befindet sich auf dem Dashboard. |
| **Aktion:** | 1. Der Nutzer klickt bei einem beliebigen AccessPoint auf den Button SensorStations. <br> 2. Der Nutzer klickt bei einer beliebigen SensorStation auf den Button Assign. <br> 3. Der Nutzer beginnt einen nicht existierenden Nutzer oder einen Nutzer ohne Gardener-Berechtigung in das Textfeld einzutippen. <br> 4. Der Nutzer klickt den Button Submit <br> 5. Die Fehlermeldung Username does not exist erscheint |
| **Erwarteter Ergebniszustand:** | Die SensorStation wurde nicht zugewiesen. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|
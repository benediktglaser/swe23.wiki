
# 0 Quick-Start-Guide

## 0.1 Webserver starten

Erstellen Sie eine MySql Datenbank namens `software_engineering_project`, die lokal auf Ihrem Gerät läuft. Bitte achten Sie darauf, dass die Datenbank unter localhost auf dem Port 3306 läuft. Infolgedessen erstellen Sie einen user mit Username `se` und Passwort `password` und den benötigten Rechten. Achtung: Die Datenbank wird nach jedem Neustart des Webservers neu aufgesetzt, das heißt alle Tabellen werden gelöscht und neue Tabellen werden mit entsprechenden Testdaten, die sich in die `import.sql` file befinden, geladen. Diese Datenbank ist nur für Testzwecke so konfiguriert und die Umstellung auf eine wirklich persistente Datenbank ist schnell änderbar. Webserver wird mit dem Befehl `mvn spring-boot:run` gestartet.
Um eine reibungslose Funktion der Website zu garantieren, schalten Sie bitte Port 8080 in Ihrer Firewall frei.

## 0.2 Raspberry Pi
Kopieren Sie den `src/main/python`-Ordner auf den Raspberry Pi. Die Python-Dateien benötigen vier externe packages (bleak, pyyaml,  requests, asyncio-taskpool).  Diese können einzeln installiert werden oder alternativ gesammelt mit dem Befehl `pip3 install -r requirements.txt` heruntergeladen werden.
Wichtig ist, dass die `identification.yaml`-Datei vorhanden ist. 
In `confg.yaml` wird die Adresse des Webserver, das initiale Sendungsintervall und der Name des AccessPoints
angegeben. 

Um die verschiedene Parameter des AccessPoints zu ändern, öffnen Sie das `conf.yaml`-file im python-Ordner des Pi's. Hier finden Sie die Parameter `address`, `interval` und `name`. `address` ist die Adresse des Webserver, `interval` das initiale Übertragungsintervall und `name` der Name des AccessPoint. Diese Werte werden nur bei Neuanmeldung des Accesspoints verwendet.

Ändern Sie `plant_health.service` so ab, dass der Username Ihres Raspberrys in Zeile 7 steht (default: "pi") und dass in Zeile 8 der absolute Pfad zu den python-Files steht (hier beispielsweise "/home/pi/python", wenn die Ordnerstruktur "/home/pi/python/configure" lautet).  Mit `./configure` wird der Systemd-Service erstellt, für den Autostart aktiviert und gestartet. Unter Umständen müssen Sie dafür Ihr Passwort eingeben. Den aktuellen Status des Services können Sie mit `systemctl status plant_health.service` einsehen. Sollten Sie aus gewissen Gründen (z. B. Änderung der Adresse des Webservers) das Skript neustarten müssen, verwenden Sie den Befehl `sudo systemctl restart plant_health.service`.

## 0.3 Arduino
Benötigte Libraries:\
Adafruit BME680 Library v2.0.2\
Adafruit BusIO v1.14.1\
Adafruit GFX Library v1.11.5\
Adafruit SSD1306 v2.5.7\
Adafruit Unified Sensor v1.1.9\
ArduinoBLE v1.3.4

### Visual Studio Code mit PlatformIO-Plugin
Erstellen Sie ein Projekt für den Arduino Nano 33 BLE mit der Datei src/main/arduino/main.cpp in Ihrem src-Folder. Verwenden Sie bei der Plattform für das Board die Version 9.5.0 von Nordic nRF52. Die platformio.ini-Datei können Sie durch die von uns zur Verfügung gestellte Datei ersetzen. Kompilieren und laden Sie das Projekt mit `Strg+Alt+U` auf Ihren Arduino.

### Arduino IDE
Installieren Sie das Board Arduino Nano 33 BLE im Boards Manager. Kopieren Sie den Dateiinhalt von src/main/arduino/main.cpp in einen Sketch. Kompilieren und laden Sie die Datei auf Ihren Arduino mithilfe des Knopfs links oben.


# 1 Webserver
## 1.1 Vorhandene Nutzer
| **username** | **password** | **role(s)**
| ------ | ------ | ------ |
| admin | passwd | ADMIN |
| dave | passwd | USER, ADMIN |
| elvis | passwd | GARDENER, ADMIN |
| magret | passwd | USER |
| michael | passwd | USER |
| petersen | passwd | GARDENER, USER |
| user1 | passwd | GARDENER |
| user2 | passwd | USER |

## 1.2 Nutzer Verwalten (Anlegen, Löschen, Bearbeiten)
Nutzer können von Administratoren verwaltet werden. Melden Sie sich dazu mit einem Administrator an und wählen Sie den Raster “Manage Users”. Von dort aus können Sie
1. Bestehende Nutzer bearbeiten
2. Bestehende Nutzer löschen
3. Bestehende Nutzer deaktivieren
4. Neue Nutzer anlegen
Um einen Nutzer zu bearbeiten, wählen Sie beim entsprechenden Eintrag bearbeiten. Von dort aus können diverse Daten angepasst werden. **Username und Passwort können nicht geändert werden**. Wird den “Enabled”-Haken abgewählt, kann sich der Nutzer nicht mehr anmelden, seine Daten bleiben aber vorhanden und können zu einem späteren Zeitpunkt wieder aktiviert werden. Nach den gewünschten Änderungen das Speichern nicht vergessen!
Um einen neuen Nutzer anzulegen, wählen Sie das entsprechende Icon. Von dort aus können Daten eingegeben werden. Die gewünschten Rollen können durch das Anklicken der entsprechenden Boxen gewählt werden. Achtung, der “Enabled”-Haken ist standardmäßig abgewählt.

## 1.3 Darstellen von Daten
Die Daten einer SensorStation können entweder in Tabellen oder in grafischer Form dargestellt werden. Es existieren auch Probedaten in dem System die ohne die Verbindung einer SensorStation angezeigt werden können. Melden Sie sich hierzu mit dem Benutzer `user1` und dem Passwort `passwd` an und wählen Sie bei der SensorStation `rose` den Button Sensordata. Hier werden Probedaten für Temperatur und Luftqualität in Tabellenform angezeigt. Um zur grafischen Darstellung der Daten zu gelangen, wählen Sie links oben das Menü Select a dataType for chart und wählen Sie Temperature oder Air Quality und anschließend Shoe Chart aus. Dort sehen Sie die Daten dann grafisch. Die Zeitspanne in der die Daten angezeigt werden sollen kann unten links eingestellt werden.
Natürlich können auch Daten der tatsächlichen SensorStation dargestellt werden. Um eine Verbindung zu dieser darzustellen, befolgen Sie die Schritte unter 3.2 SensorStation mit AccessPoint verbinden.

## 1.4 Bilder
Nutzer können zu jeder Pflanze Bilder im Format `.jpg` oder `.png` hochladen. Dies kann entweder über einen QR-Code oder das Webinterface geschehen. Das Thumbnail der Pflanze wird aus einem zufälligem Bild aus der Galerie ausgewählt.
Um den QR-Code zu generieren, melden Sie sich mit dem Benutzer an, der die Pflanze als Gärtner verwaltet. Dort befindet sich bei jeder Pflanze der Button `DownloadQRCode`. Dieser lädt den Code als Bilddatei herunter. Wird der Code gescannt führt er auf eine Website, auf der Nutzer unangemeldet Bilder hochladen können.
Um als angemeldeter User Bilder hochzuladen müssen Sie Gardener sein. Klicken Sie bei der entsprechenden Pflanze auf den Galerie-Button und laden Sie das gewünschte Bild hoch.

## 1.5 Logs
Logs werden im Webinterface mit der Benutzerstufe Admin im Reiter Audit Log angezeigt. Sie werden auch in den Dateien `/src/main/resources/info.log` und `/src/main/resources/warn_error.log` gespeichert.

## 1.6 Userfavoriten verwalten
Nutzer mit der Berechtigung Admin oder User können sich Daten beliebiger Pflanzen in Tabellenform oder als Graph anzeigen lassen. Um diesen Vorgang zu erleichtern können Nutzer sich beliebige Pflanzen als Favoriten markieren, die dann im Dashboard angezeigt werden. Melden Sie sich dazu als Admin oder User an und wählen Sie den Raster All Plants. Hier können nun Pflanzen mit dem Favoriten-Icon als Favorit markiert werden. Um eine Pflanze wieder zu entfernen, wählen Sie im Dashbaord bei dieser das Löschen-Icon.

## 1.7 (Grafische) Darstellung von Daten
Um die Daten einer Sensorstation anzusehen, wählen Sie bei der entsprechenden Pflanze den Button SensorData. Hier werden nun die Sensordaten in Tabellenform gelistet. Die Farbcodes haben hierbei folgende Bedeutung:
| Farbe | Bedeutung |
|--|--|
| rot | Wertunter/-überschreitung |
| grün | Wert innerhalb des Thresholds |
| weiß | keine Limits gesetzt |
Um zur grafischen Ansicht der Daten zu gelange, wählen Sie links oben das Menü Select a dataType for chart. Hier kann nun die Datenart, die angezeigt werden soll, ausgewählt werden. Links unten kann der anzuzeigende Zeitrahmen angepasst werden.
Wird das Limit eines Sensors geändert, tritt diese Änderung Rückwirkend in Kraft, das heißt eine Werteüberschreitung bzw. -unterschreitung wird in der Tabelle/dem Graphen angezeigt.

# 2 AccessPoint
Wichtig: Sollten Sie das gesamte System resetten (Webserver), löschen Sie die database.db am AccessPoint! Ansonsten versucht er sich mit jedem bereits bekannten Gerät wieder zu verbinden, was durch das Neustarten des Webservers Komplikationen verursacht.

## 2.1 AccessPoint Konfigurieren
Um die verschiedene Parameter des AccessPoints zu ändern öffnen Sie das `conf.yaml`-file im python-Ordner des Pi's. Hier finden Sie die Parameter `address`, `interval` und `name`. `address` ist die Adresse des Webserver, `interval` das initiale Übertragungsintervall und gleichzeitig auch der initiale `threshold` und `name` der Name des AccessPoint. Diese Werte werden bei der Ausführung von `./configure` verwendet.

## 2.2 Funktionsweise des Pi
Bei jedem Start des Programms `configure` wird überpüft:

1. Ob es einen AccessPoint mit diesem Namen am Webserver bereits gibt.
2. Falls es ihn bereits gibt, ob der AccessPoint enabled ist.

Beim Starten gibt es folgende Szenarien: 

1. Im identification.yaml steht ein gültiger name und password für die Kommunikation über HTTP-Basic. 
2. Die identification.yaml-Datei ist leer, es wird ein neuer AccessPoint beim Webserver registiert, dieser wartet solange, bis er von einem Administrator enabled wird.
3. In der identification.yaml-Datei stehen ungültige/falsche Anmeldedaten, in diesem Fall wird ein neuer AccessPoint erstellt.

Nach erfolgreichem Start des AccessPoint starten verschiedene Threads:

Für jede eingetragene SensorStation in der database.db wird ein Wiederaufbau der Verbindung versucht und bei Erfolg die BLE-Services aufgerufen.\
Ein Thread überprüft, ob sich der AccessPoint in den Couple-Mode versetzen soll.\
Ein Thread überprüft, ob sich das Intervall verändert hat.\
Ein Thread überprüft, ob sich die minLimits oder die maxLimits der Sensordaten verändert haben.\
Ein weiterer Thread, der überprüft ob alle Sensorstation noch enabled sind.\
Ein Thread der in dem definierten Intervall Sensordaten aus der SQL-Lite-Datenbank ausliest, an den Server schickt und anschließend aus dieser Datenbank löscht.

## 2.3 AccessPoint verwalten
Um einen neuen AccessPoint zu registrieren starten Sie das `configure`-Programm einfach mit leerem `identification.yaml`-file. Achtung, die Datei darf nicht gelöscht werden! Meldet sich nun der Nutzer `admin` an, sieht er auf dem AccessPoint-Dashboard einen neuen AccessPoint, bei dem der Enabled-Haken nicht gesetzt ist. Wird dieser Haken ausgewählt, ist der neue AccessPoint verbunden und seine Anmeldedaten werden automatisch in die `identification.yaml`-file geschrieben. Beim neu starten des Programms meldet er sich selbstständig an.
Mit dem Bearbeiten-Icon kann ein Admin den Namen und das Intervall des AccessPoint bearbeiten. mit dem Löschen-Icon kann er gelöscht werden.

## 2.4 Intervall
Für jeden AccessPoint kann konfiguriert werden, in welchem Zeitabstand er Daten an den Webserver schicken soll. Die Daten aller Pflanzen eines AccessPoints werden gleichzeitig übertragen.
Um eine Überlastung des Systems zu verhindern hat jeder AccessPoint einen Threshold, dieser kann von einem Admin im AccessPoint-Menü verändert werden. Der Threshold bestimmt die minimale Zeit die zwischen Datenübertragungen verstreichen muss.

Der Gärtner kann das Intervall für die Datenübertragung einstellen. Wird ein Wert gewählt der kleiner als der Threshold ist, bleibt der Threshold das Intervall, andernfalls wird der eingegebene Intervall gesetzt. Diese Änderung gilt für alle Pflanzen, die mit dem AccessPoint verbunden sind. Um das Intervall zu ändern melden Sie sich als Gardener an und klicken Sie bei einer Pflanze auf das Bearbeiten-Icon.

# 3 SensorStation
## 3.1 Overview
![image2](uploads/779eb54b4fe1fd579ee70de71e8e45dd/image2.png)

## 3.2 SensorStation mit AccessPoint verbinden
Um die SensorStation mit dem AccessPoint zu verbinden, stellen Sie zuerst sicher, dass der AccessPoint mit dem Webserver verbunden ist. Melden Sie sich dazu mit einem Nutzer mit ADMIN-Berechtigungen an und wählen Sie den Raster AccessPoints. Der AccessPoint muss sich in der Liste befinden und die Connected- und Enabled-Haken müssen gewählt sein.
![image4](uploads/6fa03e6464d22b96560a0badfd698f91/image4.png)
Bevor Sie den Arduino der SensorStation starten, stellen Sie die gewünschte ID über den DIP-Schalter ein. Klicken Sie nun auf den Button SensorStations und anschließend auf den  Button Activate Couple-Mode. Der AccessPoint befindet sich nun im CoupleMode. Dies wird auf dem CLI des Raspberry Pi's durch die Meldung CoupleMode: True ausgegeben.
Als nächstes muss die SensorStation in den Couple-Mode versetzt werden. Drücken Sie dazu den "äußeren" Knopf wie auf dem Diagram in 3.1 zu sehen.
Die SensorStation sollte nun im Webinterface als verfügbar aufscheinen. Klicken Sie den Verbinden-Button um eine Verbindung zur SensorStation herzustellen. Die SensorStation hört nun auf zu blinken und bestätigt die Verbindung akustisch.
![image](uploads/9f3306229b8e73f8a5dc6f64604298e0/image.png)

## 3.3 Alarm stornieren
Wenn einer oder mehrere der gemessenen Werte den jeweiligen eingestellten Grenzwert Über- bzw. Unterschreitet wird nach einer konfigurierbaren Zeit ein visueller Alarm an der Sensorstation ausgegeben. Die erfolgt in Form der RBG-LED. Die Farbcodes bedeuten die Über-/Unterschreitung von folgendem Wert:
| Wert | Farbe |
| ------ | ------ |
| Temperatur | orange |
| Luftdruck | grün |
| Luftqualität | blau |
| Luftfeuchtigkeit | gelb |
| Erdfeuchtigkeit | türkis |
| Lichtintensität | violett |

Um den Alarm zu stornieren, drücken Sie auf den inneren Button des Steckbrettes, wie auf dem Diagramm unter 3.1 zu sehen. Wenn die Werteabweichung nicht aufgehoben ist, tritt der Alarm nach einer Minute erneut auf!

## 3.4 SensorStation zuweisen
Eine SensorStation kann von einem Admin einem Gärtner zugewiesen werden. Wählen Sie dazu aus der Liste von AccessPoints bei jenem, der mit der SensorStation verbunden ist, den Button SensorStations. Von dort aus können Sie bei der entsprechenden SensorStation den Button Assign klicken. Hier öffnet sich ein Dialogfeld in dem Sie den Username des Gärtners eingeben können. 

## 3.5 SensorStation editieren
An einer SensorStation können folgende Parameter bearbeitet werden:
* Min/Max Threshold aller Parameter
* Name
* Kategorie
* Intervall zwischen Messungen
Diese Anpassungen können vom zuständigen Gärtner getroffen werden. Hierzu muss einfach der gewünscht Button an der entsprechenden Pflanze gewählt werden.

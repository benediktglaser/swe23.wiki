# 0 Quick-Start-Guide

## 1 Webserver starten
Erstellen Sie eine MySql Datenbank namens "software_engineering_project". In folgedessen erstellen Sie einen user mit username:"se" und password:"password". Achtung: die Datenbank wird nach jedem Neustart des Webservers erneuert gebildet, das heißt alle Tabellen werden gelöscht und neue Tabellen werden mit entsprechenden Testdaten, die sich in die import.sql file befinden, geladen. Diese Datenbank ist nur für Testzwecke so konfiguriert und die Umstellung auf eine wirklich persistente Datenbank is schnell änderbar. Webserver kann mit dem Befehl:mvn spring-boot:run gestartet werden.

## 2 Raspberry Pi
Die Python-Dateien benötigen drei externe packages (bleak, pyyaml,  requests ).  Diese können einzeln installiert werden oder alternativ gesammelt mit dem Befehl "pip3 install -r requirements.txt" heruntergeladen werden.
Wichtig ist, dass die identification.yaml-Datei vorhanden ist. 
In der confg.yaml wird die Adresse des Webserver, das initiale Sendungsintervall und der Name des Accesspoints
angegeben. 

Das Python-Programm kann mit ./configure gestartet werden.


# 1 Nutzer
## 1.1 Vorhandene Nutzer
| **username** | **password** | **role(s)**
| ------ | ------ | ------ |
| amdin | passwd | ADMIN |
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

# 2 AccessPoint
# 2.1 AccessPoint Konfigurieren
Der AccessPoint führt bei jedem Start automatisch das notwendige Programm aus. Um verschiedene Parameter wie z.B. Name oder Addresse des Webservers zu ändern öffnen Sie das `conf.yaml`-file im python-Ordner des Pi's. Hier finden Sie die Parameter `address`, `interval` und `name`. `address` ist die Addresse des Webserver, `interval` das Standardübertragungsinterval und `name` der Name des AccessPoint. Nach dem verändern der Werte muss der Pi neu gestartet werden um die Änderungen zu übernehmen.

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
| Temperatur | rot |
| Luftdruck | grün |
| Luftqualität | blau |
| Luftfeuchtigkeit | gelb |
| Erdfeuchtigkeit | türkis |
| Lichtintensität | violett |

Um den Alarm zu stornieren drücken Sie auf den "inneren" Button des Steckbrettes, wie auf dem Diagram unter 3.1 zu sehen. Wenn die Werteabweichung nicht aufgehoben ist tritt der Alarm erneut auf!
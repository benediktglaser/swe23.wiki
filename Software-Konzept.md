# 1. Systemüberblick
>Diese Software soll es ermöglichen, viele kleine, zu Clustern zusammengefasste, Gewächshäuser zentral zu verwalten.
Um dies zu bewerkstelligen, sind in jedem Gewächshaus auf einem Arduino mehrere Sensoren verbaut, die über Bluetooth LE Messdaten an einen AccessPoint schicken. Die Gewächshäuser sind batteriebetrieben. Im Falle einer Messwert Unter- bzw- Überschreitung kann diese über eine RGB-LED kommuniziert werden.
Ein AccessPoint kann sich mit bis zu 255 Gewächshäuser (SensorStations) verbinden. Die zugeschickten Daten werden auf Messwert Unter- bzw- Überschreitungen geprüft und diese werden der entsprechenden SensorStation ggf. mitgeteilt. Die Daten werden in einstellbaren Intervallen an einen zentralen Webserver übertragen, über dessen Weboberfläche verschiedene Akteure auf die Daten zugreifen und diese verwalten können.
Des Weiteren ist an jedem Gewächshaus ein QR-Code angebracht, über den man auf eine Seite gelangt, auf der man Bilder der Pflanze ohne Anmeldung hochladen kann.


# 2. Use Cases

## 2.1 Use Cases Diagramm

![UseCases_1_](uploads/ef737b2c008ba3d3c6e23e8eed8ca399/UseCases_1_.png)

# 3. Klassendiagramm

>
![ScreenShot_14.03.2023_11_52_32](uploads/6dd505e0867c409f533601852a8aaf17/ScreenShot_14.03.2023_11_52_32.png)

Userx ist die Basisklasse für alle vier möglichen Nutzer, diese werden über ein Set identifiziert, in dem das Enum “Roles” steht. Einer SensorStation ist genau einem AccessPoint zugeordnet, jeder AccessPoint kann soviele Sensorstationen betreuen, wie es seine Verbindung zulässt. Die Klasse SensorData enthält den Typen der Daten (Wassergehalt, Luftqualität, usw.), den Messwert selbst, einen Wert, ob der Grenzwert überschritten wurde und die Farbe, in der die LED blinken soll, als String.

# 4. SW-Architektur

![KomponentenDiagramm](uploads/4aeef8db6f965b47c9fc7bfc37ce7ca7/KomponentenDiagramm.png)

[¹]: https://arc42.org (Zugriff: 17.02.2023)
**Ablauf Datenübertragung zwischen den Systemen:**

![ScreenShot_14.03.2023_12_00_05](uploads/a7f97f46f981c7492bb16b106d111e02/ScreenShot_14.03.2023_12_00_05.png)


**Ablauf Einrichtung der Systeme:**

![ScreenShot_14.03.2023_11_59_33](uploads/3e461552776dd307c292c872d4630d3e/ScreenShot_14.03.2023_11_59_33.png)

# 5. Ausfallsicherheit

**T1: Eingeschränkte Kommunikation zwischen Arduino Sensorstationen und Minirechner**
- Daten, die von dem Arduino kommen, werden nicht in die Datenbank aufgenommen, da sie u.U. verfälscht sind
- Warten, bis Verbindung besser wird

**T2: Unerwarteter Neustart eines Minirechners (Raspberry)**
- muss gewährleistet sein, dass alle Sensorstationen, die vor dem Neustart verbunden waren, wieder eine Verbindung aufgebaut wird
- Skripte zur automatischen Wiederherstellung der Verbindung
- Daten, die in dieser Zeit zum Raspberry gesendet wurden, sind verloren

**T3: Temporärer Ausfall der Kommunikationswege zwischen Minirechnern und zentralem Backend**
- Daten (bis zu einem Gewissen Punkt) buffern bis Verbindung wiederhergestellt wurde
- automatische Wiederherstellung der Verbindung

**T4: Kurzfristiger Ausfall des zentralen Backends.**
- Benachrichtigung alle Benutzer über den den Ausfall

**T5: Ausfall der Sensorstation**
- Verbindung zum AccessPoint ist eingeschränkt, aber Stromversorgung ist vorhanden:
optisches und akustisches Signal (blinken)
- kompletter Ausfall des Strom:
AccessPoint sendet Nachricht an den Webserver, ein Admin sieht diese Fehlermeldung und muss dann die Sensorstation warten und gegebenenfalls neu einrichten.

# 6. Ausgewählte Technologien

**Java:**
Der Webserver wird mit der objektrelationalen Programmiersprache Java implementiert.

**C:**
C ist eine Programmiersprache, die für die Entwicklung von Betriebssystemen, Gerätetreibern und Systemsoftware entwickelt wurde. Die Anwendung auf dem Arduino wird mit C implementiert.

**Python:**
Python ist eine Programmiersprache, die vor allem durch ihre große Auswahl an Bibliotheken besticht. Die Anwendung auf unserem Raspberry Pie (dem AccessPoint)  wird mit Python implementiert, da sich damit die Kommunikation leichter implementieren lässt. 

**Spring:**
Spring ist ein Framework für Java. Die Technologie bietet eine umfassende Infrastruktur zur Entwicklung von Anwendungen auf Basis von Inversion of Control und Dependency Injection. Zusätzlich wird Spring Boot verwendet.

**MySQL:**
MySQL ist ein relationales Datenbanksystem. Mit MySQL lassen sich Daten speichern, abfragen und löschen. Zusammen mit Java ist ORM möglich.

**GitLab:**
Gitlab basiert auf dem Versionskontrollsystem Git, dies ermöglicht eine effiziente Lösung, um als Team an dem Projekt zu arbeiten.
   
**Sonar-Qube:**
Sonar-Qube ist ein Analyse-Tool und wird mit dem Repository auf Git verknüpft. Sonar-Qube erleichtert die Analyse von Code Smells, Bugs und Testabdeckung.

**JUnit:**
JUnit ist ein Test-Framework für Java. Mit diesem Framework werden automatisierte Tests für Java-Anwendungen implementiert.

**Java Server Faces:**
JSF ist ein Framework und erleichtert die Entwicklung von Weboberflächen. JSF wird für die Webdarstellung des Webservers verwendet.

**Primefaces:**
Primefaces ist ein Framework und erweitert eine JSF-Implementierung. 
 
**Apache Maven:**
Apache Maven ist für das Build-Management zuständig. Mit dieser Technologie werden Java-Programme verwaltet. 

# 7. GUI Prototyp

**Login-Page für alle Rollen:**

![Screenshot_2023-03-13_120830](uploads/d1ca494a2010823f6489596b7ac8436f/Screenshot_2023-03-13_120830.png)

**Sicht des Admins auf die Sensorstationen bzw. Sicht des Gärtners auf die ihm zugeteilten Stationen:**

![Screenshot_2023-03-10_113035](uploads/93a250b16462494f760f0541267e22a5/Screenshot_2023-03-10_113035.png)

**Sicht des Admins auf die User-Daten und mögliche Verwaltung:**

![Screenshot_2023-03-10_113103](uploads/3a8a3bea547e6cd6a152fc842842efa1/Screenshot_2023-03-10_113103.png)

**Sicht des  Admins auf die Access Points und deren Verwaltung:**

![Screenshot_2023-03-10_113250](uploads/c63a79a54f6aae3defe66ffa0fcf1b97/Screenshot_2023-03-10_113250.png)

**Sicht des Gärtners auf die Messwerte und der Daten der Pflanzen:**

![Screenshot_2023-03-10_114445](uploads/6655a326ff337aa3e2dbe127fb21d34d/Screenshot_2023-03-10_114445.png)

**Sicht des Gärtners auf die Bildergalerien seiner Pflanzen:**

![dashboard](uploads/f6882acb8ac0610f3b929d183095d70f/dashboard.png)

**Sicht des Nutzers auf sein Dashboard:**

![dashboard_user](uploads/792bcc2c4b9a686e3bf5b472a84829fc/dashboard_user.png)

**Sicht des Besuchers (über den QR-Code):**

![galerie_for_visitors](uploads/953610f975ae4f3791b1c777f8bc00dc/galerie_for_visitors.png)


# 8. Projektplan

## 8.1	Verantwortlichkeiten

**Marco Cotrotzo:**
- REST API mit Spring Framework, 
- Testdrehbücher und Abnahmetests, 
- Java Webapp

**Benedikt Glaser:**
- Arduino
- Python, REST und Co @ Raspberry Pi
- Kontaktperson

**Medin Jasharoski:**
- REST API mit Spring Framework, 
- Testdrehbücher und Abnahmetests, 
- Java Webapp

**Andreas Kirchmair:**
- Github
- Arduino
- Bluetooth

**Jona Müller:**
- Python, REST und Co @ Raspberry Pi
- Bluetooth
- Java Webapp

## 8.2	Milestones

- 16. 3 Einrichtung Git
- 16.3 Konzept fertig
- 23.3 Implementierung fachliche Komponenten (Models) zwischen Raspberry & Webserver
- 23.3 Steckplan fertig
- 30.3 REST-Schnittstellen
- 6.4 Bluetooth Verbindung zw. Arduino & Raspberry
- 20.4 Hardwareaufbau fertig
- 10.5 Lauffähiges Projekt
- 18.5 Bugfixes & Implementation
- 19.5 Lauffähiges Projekt + Präsentation
- 24. 5 Bugfixes & Implementation
- 25.5 Abnahmetests
- 20.6 Bugfixes & Dokumentierung (ARC 42)
- 22.6 finale Abgabe + Präsentation

```


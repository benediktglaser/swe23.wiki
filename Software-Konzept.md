# 1. Systemüberblick
>Diese Software soll es ermöglichen, viele kleine, zu Clustern zusammengefasste, Gewächshäuser zentral zu verwalten.
Um dies zu bewerkstelligen, sind in jedem Gewächshaus auf einem Arduino mehrere Sensoren verbaut, die über Bluetooth LE Messdaten an einen AccessPoint schicken. Die Gewächshäuser sind batteriebetrieben. Im Falle einer Messwert Unter- bzw- Überschreitung kann diese über eine RGB-LED kommuniziert werden.
Ein AccessPoint kann sich mit bis zu 255 Gewächshäuser (SensorStations) verbinden. Die zugeschickten Daten werden auf Messwert Unter- bzw- Überschreitungen geprüft und diese werden der entsprechenden SensorStation ggf. mitgeteilt. Die Daten werden in einstellbaren Intervallen an einen zentralen Webserver übertragen, über dessen Weboberfläche verschiedene Akteure auf die Daten zugreifen und diese verwalten können.
Des Weiteren ist an jedem Gewächshaus ein QR-Code angebracht, über den man auf eine Seite gelangt, auf der man Bilder der Pflanze ohne Anmeldung hochladen kann.


# 2. Use Cases

> Dieser Abschnitt gibt einen Überblick über die Akteuer und deren Anforderungen an das System. Hierzu soll ein Use Case Diagramm erstellt werden und mit entsprechenden textuellen Beschreibungen der Use Cases (Vorbedingung, Basisablauf, Alternativen, involvierte Klassen, vgl. **TODO** Vorlesungsunterlagen) ergänzt werden. Orientieren Sie sich für diesen Abschnitt an den **TODO: check** Vorlesungsfolien und dem in der Vorlesung besprochnenen Beispiel (Terminverwaltung) **TODO: check end**

# 3. Klassendiagramm

>
![ScreenShot_14.03.2023_11_52_32](uploads/6dd505e0867c409f533601852a8aaf17/ScreenShot_14.03.2023_11_52_32.png)

Userx ist die Basisklasse für alle vier möglichen Nutzer, diese werden über ein Set identifiziert, in dem das Enum “Roles” steht. Einer SensorStation ist genau einem AccessPoint zugeordnet, jeder AccessPoint kann soviele Sensorstationen betreuen, wie es seine Verbindung zulässt. Die Klasse SensorData enthält den Typen der Daten (Wassergehalt, Luftqualität, usw.), den Messwert selbst, einen Wert, ob der Grenzwert überschritten wurde und die Farbe, in der die LED blinken soll, als String.

# 4. SW-Architektur

> Dieser Abschnitt soll die Bausteinsicht (Komponenten des Systems), Laufzeitsicht (Abläufe und Beziehungen zwischen den Komponenten) und Verteilungssicht (vlg. Beschreibung der technischen Infrastruktur des Systems und deren Beziehung zu den Komponenten) basierend auf dem arc42[¹] Template dokumentieren. 
Zu Beginn des Projektes ist es ausreichend, ein entsprechendes Komponentendiagramm des Systems anzufertigen. Ergänzen Sie in der Endversion am Ende des Projektes Diagramme für die Laufzeitsicht und Verteilungssicht des Systems.

![KomponentenDiagramm](uploads/4aeef8db6f965b47c9fc7bfc37ce7ca7/KomponentenDiagramm.png)

[¹]: https://arc42.org (Zugriff: 17.02.2023)
**Ablauf Datenübertragung zwischen den Systemen:**
![ScreenShot_14.03.2023_12_00_05](uploads/a7f97f46f981c7492bb16b106d111e02/ScreenShot_14.03.2023_12_00_05.png)


**Ablauf Einrichtung der Systeme:**
![ScreenShot_14.03.2023_11_59_33](uploads/3e461552776dd307c292c872d4630d3e/ScreenShot_14.03.2023_11_59_33.png)

# 5. Ausfallsicherheit

# 6. GUI Prototyp

> Dieser Abschnitt soll die Kernfunktionalitäten des Webapps ahand eines GUI Prototyps darstellen. Erstellen Sie dazu einfache GUI Mockups und beschreiben Sie diesen. Analog gezeichnete Sketches sind ausdrücklich erlaubt, achten Sie auf Lesbarkeit und eine angemessene Qualität der eingebundenen Scans.

Login-Page für alle Rollen:

![Screenshot_2023-03-13_120830](uploads/d1ca494a2010823f6489596b7ac8436f/Screenshot_2023-03-13_120830.png)

Sicht des Admins auf die Sensorstationen bzw. Sicht des Gärtners auf die ihm zugeteilten Stationen:

![Screenshot_2023-03-10_113035](uploads/93a250b16462494f760f0541267e22a5/Screenshot_2023-03-10_113035.png)

Sicht des Admins auf die User-Daten und mögliche Verwaltung:

![Screenshot_2023-03-10_113103](uploads/3a8a3bea547e6cd6a152fc842842efa1/Screenshot_2023-03-10_113103.png)

Sicht des  Admins auf die Access Points und deren Verwaltung:

![Screenshot_2023-03-10_113118](uploads/88b50bc6059b160361bdebd5b48f8600/Screenshot_2023-03-10_113118.png)

Sicht des Gärtners auf die Messwerte und der Daten der Pflanzen:

![Screenshot_2023-03-10_114445](uploads/6655a326ff337aa3e2dbe127fb21d34d/Screenshot_2023-03-10_114445.png)

Sicht des Gärtners auf die Bildergalerien seiner Pflanzen:

![dashboard](uploads/f6882acb8ac0610f3b929d183095d70f/dashboard.png)

Sicht des Nutzers auf sein Dashboard:

![dashboard_user](uploads/792bcc2c4b9a686e3bf5b472a84829fc/dashboard_user.png)

Sicht des Besuchers (über den QR-Code):

![galerie_for_visitors](uploads/953610f975ae4f3791b1c777f8bc00dc/galerie_for_visitors.png)


# 7. Projektplan

> Dieser Abschnitt soll die Aufteilung der Verantwortlichkeiten im Projektteam beschreiben und einen groben Zeitplan mit Meilensteinen beinhalten. Dieser Zeitplan soll folgende Fragestellungen beantworten:
> - In welchen Inkrementen wird das System implementiert (wann sind diese Inkremente fertig und welche Funktionalität ist in ihnen umgesetzt?) Bitte beachten Sie, dass ein Inkrement ein qualitätsgesichertes, lauffähiges Stück Software darstellt.
> - Welche anderen Aufgaben werden bis wann erledigt?
```


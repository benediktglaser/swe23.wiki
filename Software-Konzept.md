# 1. Systemüberblick
>Diese Software soll es ermöglichen, viele kleine, zu Clustern zusammengefasste, Gewächshäuser zentral zu verwalten.
Um dies zu bewerkstelligen, sind in jedem Gewächshaus auf einem Arduino mehrere Sensoren verbaut, die über Bluetooth LE Messdaten an einen AccessPoint schicken. Die Gewächshäuser sind batteriebetrieben. Im Falle einer Messwert Unter- bzw- Überschreitung kann diese über eine RGB-LED kommuniziert werden.
Ein AccessPoint kann sich mit bis zu 255 Gewächshäuser (SensorStations) verbinden. Die zugeschickten Daten werden auf Messwert Unter- bzw- Überschreitungen geprüft und diese werden der entsprechenden SensorStation ggf. mitgeteilt. Die Daten werden in einstellbaren Intervallen an einen zentralen Webserver übertragen, über dessen Weboberfläche verschiedene Akteure auf die Daten zugreifen und diese verwalten können.
Des Weiteren ist an jedem Gewächshaus ein QR-Code angebracht, über den man auf eine Seite gelangt, auf der man Bilder der Pflanze ohne Anmeldung hochladen kann.


# 2. Use Cases

> Dieser Abschnitt gibt einen Überblick über die Akteuer und deren Anforderungen an das System. Hierzu soll ein Use Case Diagramm erstellt werden und mit entsprechenden textuellen Beschreibungen der Use Cases (Vorbedingung, Basisablauf, Alternativen, involvierte Klassen, vgl. **TODO** Vorlesungsunterlagen) ergänzt werden. Orientieren Sie sich für diesen Abschnitt an den **TODO: check** Vorlesungsfolien und dem in der Vorlesung besprochnenen Beispiel (Terminverwaltung) **TODO: check end**

# 3. Klassendiagramm

> Dieser Abschnitt soll ein fachliches Klassendiagramm mit entsprechender textueller Erklärung der Klassen und deren Aufgaben beinhalten. Orientieren Sie sich an dem **TODO: check** in der Vorlesung besprochenen Beispiel-Klassediagramm (Terminverwaltung) **TODO: check end**

Ein Image im Inline-Style eingebunden:

![UML Klassendiagramm]

Ein Image im Reference-Style eingebunden:

![UML Klassendiagramm][UML] 


# 4. SW-Architektur

> Dieser Abschnitt soll die Bausteinsicht (Komponenten des Systems), Laufzeitsicht (Abläufe und Beziehungen zwischen den Komponenten) und Verteilungssicht (vlg. Beschreibung der technischen Infrastruktur des Systems und deren Beziehung zu den Komponenten) basierend auf dem arc42[¹] Template dokumentieren. 
Zu Beginn des Projektes ist es ausreichend, ein entsprechendes Komponentendiagramm des Systems anzufertigen. Ergänzen Sie in der Endversion am Ende des Projektes Diagramme für die Laufzeitsicht und Verteilungssicht des Systems.

![KomponentenDiagramm](uploads/4aeef8db6f965b47c9fc7bfc37ce7ca7/KomponentenDiagramm.png)

[¹]: https://arc42.org (Zugriff: 17.02.2023)

# 5. GUI Prototyp

> Dieser Abschnitt soll die Kernfunktionalitäten des Webapps ahand eines GUI Prototyps darstellen. Erstellen Sie dazu einfache GUI Mockups und beschreiben Sie diesen. Analog gezeichnete Sketches sind ausdrücklich erlaubt, achten Sie auf Lesbarkeit und eine angemessene Qualität der eingebundenen Scans.

![Screenshot_2023-03-13_120830](uploads/f42f887c7297c05034248753278d5916/Screenshot_2023-03-13_120830.png)
![Screenshot_2023-03-10_113035](uploads/93a250b16462494f760f0541267e22a5/Screenshot_2023-03-10_113035.png)
![Screenshot_2023-03-10_113103](uploads/3a8a3bea547e6cd6a152fc842842efa1/Screenshot_2023-03-10_113103.png)
![Screenshot_2023-03-10_113118](uploads/88b50bc6059b160361bdebd5b48f8600/Screenshot_2023-03-10_113118.png)
![Screenshot_2023-03-10_113216](uploads/0c70fe7b47db2b31dd03a1efd0b63b69/Screenshot_2023-03-10_113216.png)
![Screenshot_2023-03-10_113250](uploads/44bb98a6f810b82b2b836568a3b01a6a/Screenshot_2023-03-10_113250.png)
![Screenshot_2023-03-10_114445](uploads/6655a326ff337aa3e2dbe127fb21d34d/Screenshot_2023-03-10_114445.png)
![galerie_for_visitors](uploads/9bdd232fbcb6373f6852f0112e471146/galerie_for_visitors.png)
![dashboard](uploads/6d2b0e1ae27f3c8e870c240293b0af5e/dashboard.png)
![dashboard_user](uploads/fb6066b7ce71bd2637a9d9e6d28aec71/dashboard_user.png)


# 6. Projektplan

> Dieser Abschnitt soll die Aufteilung der Verantwortlichkeiten im Projektteam beschreiben und einen groben Zeitplan mit Meilensteinen beinhalten. Dieser Zeitplan soll folgende Fragestellungen beantworten:
> - In welchen Inkrementen wird das System implementiert (wann sind diese Inkremente fertig und welche Funktionalität ist in ihnen umgesetzt?) Bitte beachten Sie, dass ein Inkrement ein qualitätsgesichertes, lauffähiges Stück Software darstellt.
> - Welche anderen Aufgaben werden bis wann erledigt?
```


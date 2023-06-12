
# Systemtest

# 1. Ergebnis

Alle vorhandenen Tests wurden am 12.06.2023 von diversen Teammitgliedern durchgeführt. Für nähere Informationen referenzieren Sie bitte der Abschnitt 2 Testprotokoll im jeweiligen Testfall. Es konnten keine Auffälligkeiten oder Abweichungen festgestellt werden. Alle Tests verliefen nach Plan.

# 2. Funktionalität

Die Testfälle decken die wichtigsten Funktionen von PlantCare ab. Dies betrifft vor allem die Interaktion der vier Akteure (User, Gärtner, Administrator, unangemeldeter Nutzer). Ungefähr die Hälfte der Testcases beschäftigt sich mit der Kommunikation von AccessPoint (Raspberry Pi), Arduino und Webserver. Jeweils ein Testcase behandelt unsere Konzepte zur Ausfallsicherheit von Arduino bzw. Raspberry Pi. 

Die Kommunikation der drei Einheiten funktionierte bei unseren Test ohne größere Probleme, jedoch kann die Kommunikation über die REST-API von AccessPoint und Webserver etwas verzögert sein. Dies kommt daher, da der AccessPoint Änderungen nur in bestimmten Zeitabständen abfragt, um Hardwareressourcen zu sparen.
Auch der Aufbau der BLE-Verbindung kann je nach Verbindungsstärke bzw. Entfernung des Arduinos etwas länger dauern.


# 3. Performanz, Fehlertoleranz und Stabilität

Alle in der Aufgabenstellung gelisteten Funktionen wurden korrekt implementiert. Das System reagiert angemessen auf Fehler und entspricht der Aufgabenstellung in Punkten Ausfallsicherheit. Das heißt konkret, dass ungeplante, kurzzeitige Ausfälle von einer der drei Komponenten (SensorStation, AccessPoint oder Webserver) von den anderen Komponenten erkannt und behandelt werden kann.
Wir konnten keine fehlerhaften Eingaben finden die das System beschädigen. Auch deaktivierte Benutzer oder AccessPoints können keinen Einfluss mehr auf das System nehmen.

# 4. Usability

Auf die Usability des Systems wurde während des gesamten Entwicklungsprozesses geachtet. Dementsprechend sollten alle Zielgruppen keine Probleme bei der Benutzung des Systems haben. Die Usability auf mobilen Geräten war nicht der Hauptfokus unserer Plannung. Alle Funktionalitäten können auch über mobile Geräte in Anspruch genommen werden, manche Ansichten sind aber unübersichtlicher als die Desktop-Ansicht.


# 5. Weiter Auffälligkeiten

Das Design der Website ist durch die Verwendung von PrimeFaces visuell etwas veraltet. Um Nutzer besser anzusprechen könnte auf ein anderes Frontend-Framework zurückgegriffen werden.
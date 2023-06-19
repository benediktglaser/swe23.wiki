
# Systemtest

# 1. Ergebnis

Alle vorhandenen Tests wurden am 12.06.2023 von diversen Teammitgliedern durchgeführt. Für nähere Informationen referenzieren Sie bitte der Abschnitt 2 Testprotokoll im jeweiligen Testfall. Es konnten keine Auffälligkeiten oder Abweichungen festgestellt werden. Alle Tests verliefen nach Plan.

# 2. Funktionalität

Die Testfälle decken die wichtigsten Funktionen von PlantCare ab. Ungefähr die Hälfte der Testfälle betrifft vor allem die Interaktion der vier Akteure (User, Gärtner, Administrator, unangemeldeter Nutzer) mit dem System. Ein großer Teil der Testfälle beschäftigt sich mit der Kommunikation von AccessPoint (Raspberry Pi), Arduino und Webserver. Jeweils ein Testcase behandelt unsere Konzepte zur Ausfallsicherheit von Arduino bzw. Raspberry Pi. 

Die Kommunikation der drei Einheiten funktionierte bei unseren Test ohne größere Probleme, jedoch kann die Kommunikation über die REST-API von AccessPoint und Webserver etwas verzögert sein. Dies kommt daher, da der AccessPoint Änderungen am Webserver nur in bestimmten Zeitabständen abfragt, um Hardwareressourcen zu sparen.
Auch der Aufbau der BLE-Verbindung kann je nach Verbindungsstärke bzw. Entfernung des Arduinos etwas länger dauern.


# 3. Performanz, Fehlertoleranz und Stabilität

Alle in der Aufgabenstellung gelisteten Funktionen wurden korrekt implementiert. Das System reagiert angemessen auf Fehler und entspricht der Aufgabenstellung in Punkten Ausfallsicherheit. Das heißt konkret, dass ungeplante, kurzzeitige Ausfälle von einer der drei Komponenten (SensorStation, AccessPoint oder Webserver) von den anderen Komponenten erkannt und behandelt werden kann.
Wir konnten keine fehlerhaften Eingaben finden, die das System beschädigen. Bei den wichtigsten Eingabefeldern erscheint eine Fehlermeldung, die den genauen Grund angibt, warum eine Eingabe nicht gespeichert werden konnte.   Auch deaktivierte Benutzer oder AccessPoints können keinen Einfluss mehr auf das System nehmen. AccessPoints, welche nicht authentifiziert sind bzw. diese Authentifizierung wieder verloren haben, sind nicht in der Lage Daten an den Server zu senden. Die AccessPoint warten so lange, bis sie wieder "enabled" sind. Der AccessPoint überprüft per Abfrage an den Webserver, ob seine verbundenen Sensorstation "enabled" sind. Sollte dies nicht der Fall sein, werden für die nicht freigegebenen Stationen keine Daten am Pi gespeichert.

# 4. Usability

Auf die Usability des Systems wurde während des gesamten Entwicklungsprozesses geachtet. Dementsprechend sollten alle Zielgruppen keine Probleme bei der Benutzung des Systems haben. Die Usability auf mobilen Geräten war nicht der Hauptfokus unserer Planung. Alle Funktionalitäten können auch über mobile Geräte in Anspruch genommen werden, manche Ansichten können aber bei großen Datenmengen unübersichtlicher sein als die Desktop-Ansicht. Das Hochladen von Fotos ist jedoch mit Fokus auf mobile Endgeräte entwickelt worden. Bei den meisten Dialogen bekommt der Nutzer eine eindeutige Fehlermeldung, die darauf hinweist, warum diese Eingabe ungültig ist. Sollte der User jedoch eine unerwartete Eingabe (z. B.: Text in ein Zahlenfeld) kann es dazu kommen, dass sich der Dialog schließt, ohne eine aussagende Fehlermeldung anzuzeigen. Übernommen wird eine solche falsche Eingabe jedoch nie.


# 5. Weiter Auffälligkeiten

Das Design der Website ist durch die Verwendung von PrimeFaces visuell etwas veraltet. Um Nutzer besser anzusprechen könnte auf ein anderes Frontend-Framework zurückgegriffen werden.


# Abschlussbericht

## 1. Analyse des Projektablaufs

### 1.1 Analyse Meilensteine

Sämtliche gesetzte Meilensteine wurden vor der geplanten Deadline fertiggestellt. Im Anschluss folgt eine Auflistung:

|  **Meilenstein**| **Geplantes Datum** | **Tatsächliches Datum** | **Anteil Aufgewendeter Stunden** |
|--|--|--|--|
| Einrichtung Git-Repository | 16.03. | 10.03. | 1% |
| Konzept fertig | 16.03. | 14.03. | 2% |
| Implementierung fachliche Komponenten zwischen Raspberry & Webserver | 23.03. | 22.03. | 10% |
| Steckplan fertig | 23.03. | 20.03. | 4% |
| REST-Schnittstellen | 30.03. | 28.03. | 5% |
| Bluetooth Verbindung zw. Arduino & Raspberry | 06.04. | 06.04. | 5% |
| Hardwareaufbau fertig | 20.04. | 20.03. | 2% |
| Lauffähiges Projekt | 10.05. | 16.04. | 20% |
| Bugfixes & Implementation | 18.05. | 17.05. | 5% |
| Lauffähiges Projekt + Präsentation | 19.05. | 18.05. | 20% |
| Bugfixes & Implementation | 24.05. | 23.05. | 5% |
| Abnahmetests | 25.05. | 28.05. | 3% |
| Bugfixes & Dokumentierung | 20.06. | 19.06. | 15% |
| finale Abgabe & Präsentation | 22.06. | 10.06. | 3% |


## 2. Analyse des implementierten Systems

Alle ursprünglich geplanten Funktionalitäten konnten umgesetzt werden. Da zu Projektstart viel Zeit in die Planung floss, konnte die grundlegende Struktur im Laufe des Projekts bei fast allen Komponenten beibehalten werden. Die Ausnahme stellte der AccessPoint dar. Das ursprüngliche Konzept sah vor, für jede verbundene SensorStation einen eigenen Thread zu starten. Da Bleak, die von uns verwendet Library für die Bluetooth-Verbindung, jedoch nicht Thread-Safe ist mussten wir den Code hier grundlegend neu strukturieren. Im neuen Code ist 1 Thread für alle Bluetooth-Verbindungen zuständig.
Wir achteten von Anfang an sehr auf die Qualität des Codes wodurch sich deutlich weniger Technical Dept als in vergangenen Projekten aufstaute. Auch die frühere Implementierung von Tests führte zu einer höheren Softwarequalität. Jedoch hätte im Nachhinein betrachtet das Zusammenspielen der einzelnen Komponenten (Webserver, AccessPoint und SensorStation) früher auf der tatsächlichen Hardware getestet müssen. 

## 3. Ursachenanalyse

Wie bereits beschrieben trafen wir die fälschliche Annahme, dass Bleak Thread-Safe sei. Das passierte, da in der Dokumentation nirgends das Gegenteil behauptet wird. Der einzige Hinweis darauf befindet sich in einem User-Forum-Thread.  Nichts­des­to­trotz war diese Annahme falsch. Auch durch ausgiebiges Testen der Software ist uns dieser Fehler nicht aufgefallen und wurde uns erst durch die Abnahmetests von Team 1 mitgeteilt.

## 4. Erfahrungen mit den eingesetzten Werkzeugen

Die Arbeit mit Spring-Boot gestaltete sich als sehr angenehm. Jedoch gestaltete sich die Arbeit mit verschiedenen Webdev-Tools, vor allem JavaServerFaces und PrimeFaces, als sehr mühsam. Wie bereits viele andere Gruppen in diesem Proseminar würden wir nächstes Mal auf ein alternatives Frontend-Framework (wie z.B. Angular oder React) zurückgreifen.

## 5. Feedback zur Proseminar-Organisation

Das Projekt war prinzipiell sehr interessant. Eine mögliche Kritik wäre die Nicht-Beachtung von Security-Aspekten da diese ja in der Praxis eine sehr entscheidende Rolle spielen.

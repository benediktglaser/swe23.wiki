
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

Da die Meilensteine mit genügend zeitlichen Polster versehen wurden, konnte mit einer Ausnahme alle Meilensteine eingehalten werden. Durch das bei den Abnahmetests entdeckte Problem mit dem Aufbau der Bluetooth-Verbindung musste dieser Meilenstein zeitlich nach hinten verschoben werden.

Die geleistete Stundenanzahl übersteigt deutlich den laut Curriculum geforderten Zeitaufwand. Dies entstand unteranderem dadurch, das uns gewisse Anforderungen an das Projekt von der PS-Leitung erst durch Gespräch in der PS-Einheit oder durch Forumbeiträge klar wurden. Die Implementierung dieser Anforderungen beziehungsweise die Anpassung daran waren sehr zeitintensiv. Auch das Bug-Fixen und das anschließende Testen der verbesserten Software waren sehr zeitintensiv.

## 2. Analyse des implementierten Systems

Die Use-Cases der verschiedenen Nutzergruppen blieben seit Anfang des Projektes unverändert. Lediglich der Admin hatte laut ursprünglichen Konzept nur die Möglichkeit das System zu verwalten, in der finalen Version hat er jedoch alle Rechte, die auch eine User bzw. Gärtner hat. 
Die großen Entitätsklassen(z.B.: AccessPoint, SensorStation) blieben seit Anfang des Projektes zum größten Teil unverändert. Einzelne Attribute (coupleMode, online) wurden beim AccessPoint hinzugefügt, die Notwendigkeit ergab sich im Laufe der Implementierung der jeweiligen Funktionalitäten. Die Klasse SensorDataInfo war nicht seit Anfang vorgesehen, erst im Entwicklungsverlauf wurde diese hinzugefügt, um zu ermöglichen, dass auch historische Limits im Graphen angesehen werden können.

Alle ursprünglich geplanten Funktionalitäten konnten umgesetzt werden. Da zu Projektstart viel Zeit in die Planung floss, konnte die grundlegende Struktur im Laufe des Projekts bei fast allen Komponenten beibehalten werden. Die Ausnahme stellte der AccessPoint dar. Das ursprüngliche Konzept sah vor, für jede verbundene SensorStation einen eigenen Thread zu starten. Da Bleak, die von uns verwendet Library für die Bluetooth-Verbindung, jedoch nicht Thread-Safe ist mussten wir den Code hier grundlegend neu strukturieren. Im neuen Code ist 1 Thread für alle Bluetooth-Verbindungen zuständig.
Wir achteten von Anfang an sehr auf die Qualität des Codes wodurch sich deutlich weniger Technical Dept als in vergangenen Projekten aufstaute. Auch die frühere Implementierung von Tests führte zu einer höheren Softwarequalität. Die SonarQube-Einbindung half sehr dabei Fehler im Code zu erkennen und so größere Probleme zu verhindern. Für den Python-Code am AccessPoint schrieben wir nach den Abnahmetests ebenfalls Unittests, die die wichtigsten Funktionen (z.B.: Datenbankzugriff) testen. Diese Test müssen jedoch manuell ausgeführt werden.

## 3. Ursachenanalyse

Wie bereits beschrieben trafen wir die fälschliche Annahme, dass Bleak Thread-Safe sei. Das passierte, da in der Dokumentation nirgends das Gegenteil behauptet wird. Der einzige Hinweis darauf befindet sich in einem User-Forum-Thread.  Nichts­des­to­trotz war diese Annahme falsch. Auch durch ausgiebiges Testen der Software ist uns dieser Fehler nicht aufgefallen und wurde uns erst durch die Abnahmetests von Team 1 mitgeteilt. Im Nachhinein betrachtet das Zusammenspielen der einzelnen Komponenten (Webserver, AccessPoint und SensorStation) früher auf der tatsächlichen Hardware getestet müssen. Da die Simulation des AccessPoint auf dem lokalen Rechner nicht das repräsentativ für den Raspberry Pi ist.


## 4. Erfahrungen mit den eingesetzten Werkzeugen

Die Arbeit mit Spring-Boot gestaltete sich als sehr angenehm. Das Projektmanagement auf GitLab funktionierte auch sehr gut, besonders angenehm war, dass die PS-Leitung Anmerkungen für das Software-Konzept oder Ähnliches direkt als Issue erstellte.
Jedoch gestaltete sich die Arbeit mit verschiedenen Webdev-Tools, vor allem JavaServerFaces und PrimeFaces, als sehr mühsam. Wie bereits viele andere Gruppen in diesem Proseminar würden wir nächstes Mal auf ein alternatives Frontend-Framework (wie z.B. Angular oder React) zurückgreifen. 
Die Workshop erwähnte nRF Connect App erwies sich als äußerst hilfreich, um effizient die Bluetooth-Verbindung testen zu können. Auch Insomnia erwies sich als äußerst praktisch, um REST-Methoden im Frontend zu testen, ohne eine Verbindung mit AccessPoint und oder SensorStation erstellen zu müssen.

## 5. Feedback zur Proseminar-Organisation

Das Projekt war prinzipiell sehr interessant. Eine mögliche Kritik wäre die Nicht-Beachtung von Security-Aspekten da diese ja in der Praxis eine sehr entscheidende Rolle spielen. Weiters wäre es unserer Meinung besser gewesen, wenn die Anforderungen an das Projekt weniger restriktiv gewesen wären (User Stories, Use case). Dies hätte mehr Spielraum für eigene Lösungsansätze und Ideen gelassen.

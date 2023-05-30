# 1. Ergebnis

Das System erfüllt alle Grundfunktionen und läuft stabil. Auch wenn wichtige Aspekte, wie zum Beispiel die Ausfallsicherheit, noch ausgearbeitet werden müssen sind die Funktionen, die zum jetzigen Zeitpunkt implementiert wurden zum größten Teil intuitiv. Die Verbindung der einzelnen Komponenten (Webserver, AccessPoint und SensorStation) kann in einzelnen Aspekten auch noch überarbeitet werden.
Gewisse Funktionalitäten des Systems sind schwer zu finden (z.B. : die graphische Darstellung der Messdaten), ansonsten ist die Weboberfläche leicht zu bedienen. Eine Besonderheit ist die Zuweisung der Gärtner zu den Sensorstationen, diese erfolgt per Drag and Drop. Das macht die Bedienung unkompliziert und gleichzeitig hat der Admin auch einen Überblick über das gesamte Kommunikationsnetzwerk und kann so zum Beispiel mit einem Blick erkennen, wie viele Stationen einem bestimmten Gärtner zugeteilt sind.

Während des gesamten Tests lief die Kommunikation der drei Kommunikations-Einheiten ohne größerer Probleme ab. 

Zusammenfassung:

Positiv:

- Kommunikation der Komponente sehr zuverlässig
- Schöne, klare graphische Gestaltung der Webseite
- klare verständliche Signale (akkustisch und optisch) am Arduino

Verbesserungsvorschläge:

- Funktionalitäten oft hinter vielen Menüs "versteckt"
- Anhand der Benennung mancher Reiter oder Funktionalitäten kann man manchmal nicht sofort erkennen welche Funktion diese Seite hat (z.B: "OpenSensor")
-Gedanken zur Ausfallsicherheit
einzelne Anforderungen sind noch nicht implementiert (siehe Punkt 2)

Unsere Vorgehensweise:

- Setup: Ausführung des Webservers auf lokalen Rechnern, Python-Verzeichnis auf dem Pi und Arduino als Sensorstation.

Ablauf:
1. Abarbeitung des Testdrehbuchs (siehe 5. Testdrehbuch)
2. Selbstständiges Navigieren auf der Seite
3. Vergleich der vorhandenen Funktionalität mit den Anforderungen aus der Projektbeschreibung



# 2. Funktionalität

Der größte Teil der Anforderungen aus der Projektbeschreibung wurden implementiert. Besonders hervorzuheben sind die akustischen und optischen Signale des Arduino. Mithilfe der Erklärung aus dem Wiki kann ein Gärtner schnell erkennen, welcher Grenzwert unter- oder überschritten wurde. Auch die graphische Darstellung der Sensordaten ist gelungen, die Limits sind klar zu erkennen und das Datum der dargestellten Daten kann ausgewählt werden. 

Nachfolgend eine Aufzählung jener Aspekte die noch nicht oder nicht vollständig implementiert wurden:
- Logging am Webserver fehlt (Audit Logger und  Log-Files)
- der conf.yaml fehlt der Name, für den AccessPoint
- SensorStations haben keine UUID, sondern einen Zahlenwert als Identifier
- kein Ton beim Einschalten der SensorStation
- Nach Drücken des dafür bestimmten Knopfes wird der Pairing Modus wieder gestartet, aber die Lampe leuchtet nicht

Thema Ausfallsicherheit:
 - nach Neustart des Pi's verbindet sich die Sensorstation nicht automatisch mit den Sensorstationen
 - Nach Neustart der Sensorstation ist diese wieder im Kopplungsmodus und muss wieder verbunden werden

# 3. Performance, Fehlertoleranz und Stabilität

Der Webserver läuft sehr stabil, die Weboberfläche reagiert sehr schnell auf Eingaben. Nach dem Editieren von Elementen über den dafür vorgesehnen Dialog werden sofort die neuen Informationen auf der Webseite angezeigt ohne das die Seite manuell neu geladenen werden muss. Auch das Zuteilen des Gärtner mit Hilfe des Organigramms funktioniert ohne große Verzögerungen.

Das Verbinden mit der SensorStation hat reibungslos funktioniert. Auffällig ist nur, dass der Dialog sehr lange geöffnet bleibt, obwohl die Sensorstation schon längst den Ton gegeben hat, dass sie verbunden ist. Wenn wir den Dialog schlossen, bevor er automatisch geschlossen wird, hatten wir Probleme mit der Verbindung. 
 
In Zuge unseres Tests wurde das komplette Setup für ca. 30 Minuten am Stück laufen gelassen, in diesem Zeitraum wurden verlässlich Daten an den Server gesendet und die Verbindung blieb erhalten. Das Koppeln funktionierte bei unseren Tests auch ohne größere Probleme, die Sensorstation wurde gefunden und konnte dann erfolgreich verbunden werden. 

Bei den Eingaben der Min- und Max-Limits wird nicht überprüft, ob Min-Limit kleiner als das Max-Limit ist. Ansonsten wird in den Formularen darauf geachtet, dass die Eingaben sinnvoll sind und wichtige Felder nicht leer sein dürfen.

Ansonsten konnten wir keine falsche Eingabe erzwingen. Bei falschen Eingaben erscheint meist eine Fehlernachricht oder das Fenster schließt sich von selbst und bei erneutem Öffnen dieses Fensters wird das Eingabefeld jenes Wertes, welcher ungültig eingegeben wurde, rot markiert.

User, die deaktiviert wurden, können sich nicht mehr anmelden, jedoch konnten wir diese User danach nicht mehr "reaktivieren" (siehe TC Login.3: Login deaktivierter Nutzer). Ein kleiner Randfall, der zufällig auffiel ist, dass wenn ein User gerade angemeldet ist und ein Admin ihn löscht, der User wieder in der Datenbank gespeichert wird, wenn er sein Password ändert. 


# 4. Usability

Beim Thema Usability sind einige Auffälligkeiten zu bemerken: 
- Wenn viele neue User von dem Admin registriert werden, erscheint die Ansicht "Übersicht Gärtner" sehr groß und kann nicht leicht navigiert werden.(Generell die Baum-Struktur tendiert unübersichtlich zu werden, je mehr Komponenten es hat). 
- Durch Rechtsklick gelangt man zu wichtige Funktionen, die auf dem ersten Blick nicht sichtbar sind. Da man keinen Hinweis darauf hat, könnte es zu Verwirrungen kommen. 
- Listen und Datentabellen sollten laut Anforderung filterbar und sortierbar sein.
- Die Graphen sind nicht leicht auffindbar. Das Design ist aber passend gewählt und gut sortierbar.

Im Allgemeinen ist die Webseite aber gut navigierbar und nach einer kleinen Eingewöhnungszeit findet man schnell die gewünschte Ansicht. Besonderes gelungen ist das Menü zur Einrichtung des User-Dashboard, es ermöglicht einen effizienten Zugriff auf die verfügbaren Sensorstationen und das Fenster muss explizit vom User selbst geschlossen werden.

Den QR-Code für die jeweiligen Sensorstationen kann man sich entweder als .png-Datei herunterladen oder alternativ gelangt der User in eine Druckeransicht, um den Code als .pdf-Datei auszudrucken. 

![Ubersicht_Gartner](uploads/fcff9661700dd0ec7b13abd16e75305f/Ubersicht_Gartner.png)
Das einzigartige Baumdiagramm wird leider mit zunehmender Größe schwierig zu bedienen.

![WhatsApp_Image_2023-05-24_at_13.35.45](uploads/492d80c3ce92fcc1dd8d87dd7301d8bc/WhatsApp_Image_2023-05-24_at_13.35.45.jpeg)
Dem User ist es möglich, den selben Sensor beliebig oft auf sein Dashboard zu platzieren. 

# 5. Testdrehbuch

Das von Team G1T3 zur Verfügung gestellte Testdrehbuch beinhaltet viele der relevanten Fälle. Teilweise sind sie ein wenig schwammig formuliert, oft wäre eine genauere Anleitung durch die Menüs hilfreich. Wenn die Ausfallsicherheit implementiert wurde, wäre es wünschenswert, wenn zu diesem Thema auch noch mindestens zwei Testcases ergänzt werden würden.

 [1. Testvorbereitung](#1_test_preperation)
  - [1.1 Testdaten](#1_1_test_data)
  - [1.2 Testeingangskriterien](#1_2_test_entry_criteria)
- [2. Testprotokoll](#2_test_protocol)
- [3. Testfälle](#3_test_cases)
  - [3.1 Testfälle User](#3_1_test_cases_login)
  - [3.2 Testfälle Admin](#3_2_test_cases_Admin)
  - [3.3 Testfälle Besucher](#3_3_test_cases_Besucher)
  - [3.4 Testfälle Gärtner](#3_4_test_cases_Gaertner)
  - [3.4 Testfälle Accesspoint](#3_5_test_cases_accesspoint)
- [4. Anhang](#4_attachment)
  - [4.1 Glossar](#4_1_glossary)
  - [4.2 Referenzierte Dokumente](#4_2_referenced_documents)

# 1. Testvorbereitung <a name="1_test_preperation"></a>
Projekt muss laut [Readme](https://git.uibk.ac.at/informatik/qe/swess23/group1/g1t3/-/blob/dev/README.md) eingerichtet und startbereit sein.

## 1.1 Testdaten <a name="1_1_test_data"></a>
    
Zu Testbeginn sind folgende Nutzer eingerichtet:
| Nutzer/Passwort | Rolle | Anmerkung |
|-----------------|-------|-----------|
| admin/passwd | Admin | Firma A |
| user1/passwd | Gardener | Firma A |
| user2/passwd | User | Verantwortlich Firma A |

Initialer Testdatenbestand: (Beispiele)

* Nutzerdaten (siehe oben), ggf. einschließlich weiterer Daten (E-Mail-Addressen, etc.)
* Ereignisse/Messdaten für den letzten Monat
* Zugeordnete Accesspoints/Sensorstationen
* Konfigurationen (Accesspoint, Sensorstation, Backend Log Files und Image Storage)

## 1.2 Testeingangskriterien <a name="1_2_test_entry_criteria"></a>

* Testdatum: ab 24.05.2023
* Tester: Gruppe 2
* Getestete Version: 1.0.0
* Testeingangskriterien erfüllt: ja
* Testumgebung: Lokaler Rechner, Accesspoint auf Raspberry pi und Sensor Station auf Arduino

# 2. Testprotokoll <a name="2_test_protocol"></a>

- Testdatum: 24.05.2023
- Tester: Gruppe 2
- Getestete Version: 1.0.0
- Testeingangskriterien erfüllt: ja
- Testumgebung: Lokaler Rechner, Accesspoint auf Raspberry pi und Sensor Station auf Arduino


# 3. Testfälle <a name="3_test_cases"></a>

Die hier beschriebenen Testfälle decken die in der Konzeptbeschreibung angeführten Use Cases vollumfänglich ab. Weitere Testfälle wurden zur Überprüfung allgemeiner funktionaler Anforderungen ergänzt. Abweichungen von den erwarteten Ergebniszuständen wurden im Rahmen des durchgeführten Tests (vgl. Abschnitt 2, Testprotokoll) dokumentiert und entsprechend der nachfolgenden Einstufungen klassifiziert.
- <b>OK</b>: Keine Abweichungen gefunden.
- <b>Kosmetische Abweichungen</b>: Kleinere Layout Probleme: z.B. Zeilenumbrüche im Text ungeschickt, Texte für Buttons zu lange, etc.
- <b>Mittlere Abweichungen</b>: Die Funktionalität ist grundsätzlich vorhanden, kann aber nur eingeschränkt benutzt werden, z.B. einige erwartete Einträge in einer Dropdown Liste fehlen, Datenänderungen sind erst nach Schließen und wieder Öffnen eines Dialoges sichtbar, usw.
- <b>Große Abweichungen</b>: Die Funktionalität ist nicht benutzbar, z.B. Aktionsbuttons zeigen keine Reaktion, Daten werden nicht korrekt in die Datenbank geschrieben, etc.
- <b>System unbenutzbar</b>: Die Durchführung dieses Tests hinterlässt das System in einem unbenutzbaren Zustand, z.B. System stürzt ab. Datenbank wird inkonsistent, Daten werden (ungeplant) gelöscht, etc.

## 3.1 Testfälle User <a name="3_1_test_cases_login"></a>
<table>
  <tr>
    <th colspan="2">TC Login.1: Login Nutzer</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Login</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer (admin) ist ausgeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer gibt die URL host/login.xhtml ein.</li>
        <li>Die Login-Maske erscheint.</li>
        <li>Der Nutzer gibt admin und sein Nutzerpasswort passwd ein und klickt Login.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Nutzer ist angemeldet.</li>
        <li>Der Nutzer sieht die Dashboardseite.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td> 
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Login.2: Login Nutzer (Falsches Passwort)</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Login</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer (admin) ist ausgeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer gibt die URL host/login.html ein.</li>
        <li>Die Login-Maske erscheint.</li>
        <li>Der Nutzer gibt admin und ein falsches Nutzerpasswort ein und klickt Login.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Nutzer ist nicht angemeldet.</li>
        <li>Es erscheint eine Fehlermeldung.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Login.3: Login deaktivierter Nutzer</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Login</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer (user1) ist ausgeloggt. Das Profil des Nutzers wurde von einem Administrator im Benutzerverwaltungs-Tab deaktiviert.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer gibt die URL host/login.xhtml ein.</li>
        <li>Die Login-Maske erscheint.</li>
        <li>Der Nutzer gibt den deaktivierten Usernamen (user1) und das Passwort (passwd) ein.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Nutzer ist nicht angemeldet.</li>
        <li>Der Nutzer sieht eine Fehlermeldung.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Nachdem der User wieder aktiviert wurde kann er sich trotzdem nicht anmelden. Dies kann nur durch den Neustart des Systems behoben werden.</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [x] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Logout.1: Logout eines Benutzers</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Logout</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer (admin, passwd) ist eingeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer ist auf dem Dashboard.</li>
        <li>Der Nutzer clickt rechts oben auf den Logout button.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Nutzer ist nicht angemeldet.</li>
        <li>Der Nutzer sieht die Login maske.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Passowort.1: Passwort ändern erfolgreich</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Passwort</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Ein frisch gestarteter Webserver auf dem sich ein Benutzer (user1, passwd) eingeloggt hat.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer ist auf dem Profile tab.</li>
        <li>Der Nutzer gib 2 mal das gleiche Passwort in die beiden Felder ein</li>
        <li>Der Nutzer drückt den Passwort ändern Knopf</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Es kommt keine Fehlermeldung und die Felder werden geleert</li>
        <li>Es erscheint ein Popup mit der entsprechenden Information.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Das genannte Pop-Up erscheint nicht.</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [x] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>


<table>
  <tr>
    <th colspan="2">TC Passowort.1: Passwort ändern fehler nichts eingeben</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Passwort</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Ein Benutzer (user1, passwd) ist eingeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer ist auf dem Profile tab.</li>
        <li>Der Nutzer drückt den Passwort ändern Knopf</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Es kommt eine Fehlermeldung das die Felder leer sind</li>
        <li>Es erscheint ein Popup mit der entsprechenden Information.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Die Fehlermeldung wird doppelt angezeigt.</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [x] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Passowort.1: Passwort ändern fehler nicht gleiche Passwörter eingeben</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Passwort</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Ein Benutzer (user1, passwd) ist eingeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer ist auf dem Profile tab.</li>
        <li>Der Nutzer gib 2 verschiedene Passwörter ein</li>
        <li>Der Nutzer drückt den Passwort ändern Knopf</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Es kommt eine Fehlermeldung das die Passwörter unterschiedlich sind</li>
        <li>Es erscheint ein Popup mit der entsprechenden Information.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Es erscheint in manchen Fällen ein Pop-Up, mit der Überschrift "Select which login to update" und einer Auflistung aller User. Unabhängig von der Auswahl aus diesem Pop-Up kommt es zu keiner ersichtlichen Änderung. Dieses Pop-Up erschien nicht immer und wir konnten keine Methode finden, um es verlässlich zu reproduzieren.</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [ ] kosmetische Abweichungen
 - [x] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC User: Dashboard Item hinzufügen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Dashboard SensorStation hinzufügen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer ist eingeloggt als Admin.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>User drückt auf den Button "Edit".</li>
        <li>User drückt auf den Button "New".</li>
        <li>User wählt die gewünschte Sensorstation und Sensoren aus</li>
        <li>User drückt Button "Dashboard speichern".</li>
        <li>User drückt auf den Button "add Item"</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Neues Item auf dem Dashboard</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Der Button Dashboard speichern existiert nicht. Es muss zuerst der Button add Item geklickt werden, dann muss das Pop-Up mit dem X geschlossen wrden und anschließend muss der Save-Button geklickt werden.</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [x] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC User: Dashboard Item löschen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Dashboard SensorStation löschen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer ist eingeloggt als Admin.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>User drückt auf den Button "Edit".</li>
        <li>User drückt auf den Button "löschen".</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Item auf dem Dashboard wurde entfernt</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>


## 3.2 Testfälle Admin <a name="3_2_test_cases_Admin"></a>

 <table>
  <tr>
    <th colspan="2">TC admin1.1: Status der Sensorstationen einsehen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Status der Sensorstationen einsehen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Das System läuft, User ist angemeldet, User hat Rolle "Admin", User ist auf der Übersicht.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>In der Übersicht die Status, der Sensorstationen, anschauen.</li>
        <li>Mit "Rechts-Klick" kann mit "Show Status" oder mit "Tooltip-Text" des Roten/Grünen Punktes neben dem Namen der Status der Sensorstation angezeigt werden.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>User erkennt, welche Sensorstationen funktionieren / nicht funktionieren.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Testfall ein wenig schwammig formuliert, funktioniert jedoch.</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

 <table>
  <tr>
    <th colspan="2">TC admin1.2: User erstellen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>User erstellen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Das System läuft, User ist angemeldet, hat Rolle "Admin".</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Admin klickt im Menü auf "Manage Users".</li>
        <li>Die Liste der Benutzer wird angezeigt</li>
        <li>User klickt auf "Add a new user".</li>
        <li>Ein Pop-up wird angezeigt.</li>
        <li>Admin gibt Daten des neuen User an (Vorname, Nachname, Mail, Benutzername, Passwort, Rolle).</li>
        <li>Admin klickt auf "save".</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der neue Benutzer wurde erstellt, das Pop-up wird geschlossen.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC admin1.3: User bearbeiten</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>User bearbeiten</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Das System läuft, User ist angemeldet, hat Rolle "Admin".</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Admin klickt im Menü auf "Manage Users".</li>
        <li>Die Liste der Benutzer wird angezeigt</li>
        <li>User klickt auf den Button eines Users "edit".</li>
        <li>Ein Pop-up wird angezeigt.</li>
        <li>Admin gibt Daten des neuen User an (Username, Password, Vorname, Nachname, E-Mail, Phone, Enabled).</li>
        <li>User klickt auf "Save".</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Benutzer wird gespeichert und das Pop-up schließt sich.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Username und Password können nicht geändert werden</td>
  </tr>
  <tr><td></td>
    <td>

 - [X] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC admin1.4: User löschen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>User löschen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer ist eingeloggt als Admin.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>User klickt im Menü auf "Manage Users"</li>
        <li>die Liste der Personen wird angezeigt</li>
        <li>User klickt auf den Button eines Users "delete"</li>
        <li>Ein Bestätigungs Pop-up wird angezeigt</li>
        <li>User klickt auf den Button "Yes"</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>User wird aus der Liste von Users gelöscht.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>admin, user1 & elvis können nicht gelöscht werden. Im CLI wird eine SQLIntegrityConstraintViolationException geworfen wenn versucht wird, genannte user zu löschen.</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [x] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Sensorstation.2: Grenzwert eine Sensorstation verändern</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Sensorstation</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer (user1, passwd) ist eingeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer ist auf dem Übersicht tab.</li>
        <li>Der Nutzer macht einen Rechts-click und wählt "Open sensor".</li>
        <li>Der nutzer passt die Grenzwerte an und GIBT EINEN NAMEN fals noch nicht vorhanden.</li>
        <li>Der Nutzer clickt den Save Button</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Im Graph mit den Messerten werden die neuen Grenzwerte angezeigt</li>
        <li>Im Detail Form bleiben die Grenzwerte gleich.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>user1 musste die Sensorstation zugewiesen werden</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [x] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Sensorstation.3: Alte Daten einer Sensorstation anschauen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Sensorstation</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Ein Gärtner (user1, passwd) ist eingeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer ist auf dem Übersicht tab.</li>
        <li>Der Nutzer macht einen Rechts-click aud einem Sensor seiner Wahl und wählt "Open sensor".</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der nutzer kommt auf die Detailseite.</li>
        <li>Der nutzer sieht den Graphen mit den messwerten und kann mit der maus über einen Datenpunkt hovern.</li>
        <li>Der genaue Messwert wird igm angezeit.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td></td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Sensorstation.1: Gewächshaus / Sensorstation Gärtner zuordnen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Sensorstation</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Ein Admin (admin, passwd) ist eingeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer ist auf dem Übersicht Gärtner tab.</li>
        <li>Der Nutzer zieht eine Sensorstation (roter Kasten) von 'not assigned' zu einem der angezeigten Gärtner</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Die Station ist nun beim zugewiesenen Gärtner.</li>
        <li>Es erscheint ein Popup mit der entsprechenden Information.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td></td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC admin1.5: Accesspoint löschen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Accesspoint löschen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer ist eingeloggt als Admin.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer drückt auf den Menüpunkt Übersicht</li>
        <li>Rechtsklickt auf eine der Accesspoints</li>
        <li>Klickt auf den Button "Delete Accesspoint"</li>
        <li>Bestätigt das Popup mit Ja</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Accesspoint wird aus dem Organigram gelöscht.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td></td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC admin1.6: Erfolgreiches erstellen des QR-Code eines Gewächshaus / Sensorstation</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Die UUID eines Gewächshaus / Sensorstation erstellen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Das System läuft, User ist angemeldet, hat Rolle "Admin".</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>User klickt auf den Menüpunkt "Sensor Stationen".</li>
        <li>Liste der SensorStationen öffnet sich.</li>
        <li>User klickt rechts auf Button mit image-icon.</li>
        <li>"Image-Gallery öffnet sich.</li>
        <li>User klickt rechts auf "QR-code" - Button.</li>
        <li>Pop-up mit QR-code öffnet sich.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der QR-Code wird erstellt und kann ausgedruckt oder gespeichert werden.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

 <table>
  <tr>
    <th colspan="2">TC admin1.7: Erfolgloses erstellen des QR-Code eines Gewächshaus / Sensorstation</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Die UUID eines Gewächshaus / Sensorstation erstellen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Das System läuft, User ist angemeldet, hat Rolle "Admin".</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>User klickt auf den Menüpunkt "Sensor Stationen".</li>
        <li>Liste der SensorStationen öffnen sich.</li>
        <li>User klickt rechts auf Button mit image-icon.</li>
        <li>"Image-Gallery öffnet sich.</li>
        <li>User klickt rechts auf "QR-code" - Buttonli>
        <li>Pop-up mit QR-code öffnet sich.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Es wird eine Fehlermeldung angezeigt.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Wir schafften es nicht, dass das Erstellen des QR-Codes fehlschlägt. Nicht sicher, was "bttonli>" heißen soll. Unter Umständen fehlt ein Schritt in den Aktionen? </td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

## 3.3 Testfälle Besucher <a name="3_3_test_cases_Besucher"></a>

<table>
  <tr>
    <th colspan="2">TC Upload1.1: Upload eines Bildes</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Bilder eines Gartenhäuses hochladen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer ist ausgeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Besucher scanned einen QR Code. Für den Test direkt Link zu Image Gallery: http://localhost:8080/public/images.xhtml?id=1</li>
        <li>Er klickt auf den Knopf Upload.</li>
        <li>Er klickt im Popup auf den Choose Button und wählt ein Bild (Max: 100kb) in Seinem Filesystem aus.</li>
        <li>Dann klickt er auf Upload</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Besucher findet sein Bild nach dem Upload in der Gallery vor.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Upload1.2: Upload eines Bildes (über 100KB)</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Bilder eines Gartenhäuses hochladen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer ist ausgeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>1 .Der Besucher scanned einen QR Code. Für den Test direkt Link zu Image Gallery: http://localhost:8080/public/images.xhtml?id=1</li>
        <li>2. Er klickt auf den Knopf Upload.</li>
        <li>3. Er klickt im Popup auf den Choose Button und wählt ein Bild in Seinem Filesystem aus.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Besucher erhält eine Fehlermeldung beim Versuch des Uploads des Bildes</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>Wurden die Einheiten kBit und kByte vertauscht? Ein 700kB Bild kann hochgeladen werden.</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [x] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC View: Bilder anzeigen</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Bilder der Gartenhäuser anschauen</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer ist ausgeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Besucher scanned einen QR Code. Für den Test direkt Link zu Image Gallery: http://localhost:8080/public/images.xhtml?id=1</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Besucher sieht eine Gallery wenn Bilder zum Gartenhaus vorhanden sind.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

## 3.4 Testfälle Gärtner<a name="3_4_test_cases_Gaertner"></a>
> Führen Sie in diesem Abschnitt weitere Testfälle zur nachvollziehbaren und reproduzierbaren Überprüfung relevanter nicht-funktionaler Anforderungen an. Diese sind z.B.:
> - Tests zu Antwortzeiten
> - Konsistenz der Nutzeroberfläche
> - Stabilitätstests

## 3.5 Testfälle Accesspoint<a name="3_5_test_cases_accesspoint"></a>

<table>
  <tr>
    <th colspan="2">TC Accesspoint 1</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Starten des Accesspoints</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Accesspoint hat Stromzufuhr, eine funktionierende Internetverbindung und jemand kann auf das Terminal zugreifen.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Bleak muss installiert werden.</li>
        <li>Das Skript configure.sh und das conf.yaml müssen auf den Accesspoint kopiert werden.</li>
        <li>cofigure.sh muss ausführbar gemacht werden.</li>
        <li>Das Skript configure.sh ausführen.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Ein Log und eine Datenbank werden erstellt. Dabei wird der Log ohne Fehler beschrieben.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Accesspoint 2</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Verbinden des Webservers mit dem Accesspoint</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Accesspoint und Webserver laufen. Wobei der Accesspoint die korrekte URL des Webservers in der conf.yaml hinterlegt haben muss.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Im Log werden keine Fehler bei der Verbindung zum Server ausgegeben. Es werden INFO Logs geschrieben nach Kommunikationen.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>-</td>
  </tr>
  <tr><td></td>
    <td>

 - [x] OK  
 - [ ] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Accesspoint 3</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Verbinden des Accesspoints mit einer Sensorstation</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Accesspoint und Webserver laufen und sind verbunden.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
      <li>Zur Detailview des Accesspoints, auf dem Webserver, navigieren.
      </li>
      <li>"Connect new station"-Button betätigen.
      </li>
      <li>Search Connection starten.
      </li>
      <li> Sensorstation starten.
      </li>
      <li>Warten bis die Sensorstation beim Webserver angezeigt wird. Diese startet mit G1T3_* wobei der * für die ID der Sensorstation steht.
      </li>
      <li>Verbindungsbutton betätigen.
      </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Positives Feedback der Sensorstation durch Ton.</li>
        <li>Kurz darauf wird die Search Connection automatisch geschlossen.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td> Search Connection-Fenster wurde erst nach ca. 1 Minute geschlossen.</td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [x] kosmetische Abweichungen
 - [ ] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Accesspoint 4</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Neu Konfigurieren des Accesspoints</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Laufender Accesspoint</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
      <li>conf.yaml auf dem Accesspoint ändern.
      </li>
      <li>Laufendes Programm beenden.
      </li>
      <li>configure.sh erneut ausführen.
      </li>
      <li> Bei Bedarf Sensorstation ebenfalls neu starten.
      </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Accesspoint nimmt die neuen Daten für die Verbindung zum Webserver oder zur Sensorstation (zb.: Intervalzeiten) her.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td> Nach Änderung des Intervalls in der conf.yaml wurde das eingegebene Intervall nicht auf der Webseite angezeigt. </td>
  </tr>
  <tr><td></td>
    <td>

 - [ ] OK  
 - [ ] kosmetische Abweichungen
 - [X] mittlere Abweichungen
 - [ ] große Abweichungen
 - [ ] System unbenutzbar

</td>
  </tr>
</table>


##



# 6. Weitere Auffälligkeiten
 - Wenn sich ein User anmeldet, ergibt sich die Möglichkeit auf die Übersicht zu gelangen. Innerhalb dieser kommt eine "access denied" Nachricht. Dies ist leicht änderbar indem die rendered variable in header.xhtml hinzufügt und auf Rolle Gärtner, Admin überprüft.
 - Listen nicht immer filter- und sortierbar
 - Benennung auf dem Webserver nicht konsistent (Wechsel zwischen Deutsch und Englisch)
 - Beim Editieren des Dashboards kann eine SensorStation mehrmals dem Dashboard hinzugefügt werden. 
 - Um eine Verbindung zu einer SensorStation herzustellen muss der Regler Search connection aktiviert werden. Dieser deaktiviert sich automatisch, wenn die Verbindung erfolgreich hergestellt wurde. Jedoch ertönt der Signalton der SensorStation, der eine erfolgreiche Verbindung signalisiert, deutlich früher als dass die Verbindung hergestellt wurde. Das verleitet dazu, das Fenster zu schließen bevor der Search connection Regler sich deaktiviert hat was zu einer nicht erfolgreichen Verbindung führt.

Randfall:
 - Wenn ein User gelöscht wird und zur selben Zeit online ist, kann dieser sein Password ändern und somit wieder in der Datenbank vorhanden sein.

# 7. Tabellarische Aufstellung festgestellter Mängel

## 7.1 Grober Mangel

| Komponente | Mangel   |
|----------------|-----|
| Webserver | Deaktivierter Nutzer konnte sich noch anmelden 
| Webserver  |Pflanzendaten sind für User nicht zugänglich|
|Webserver |AuditLog fehlt|
|Webserver | Log-File am Webserver fehlt|
|Webserver | manche user(z.B: elvis) lassen sich nicht löschen|
|Webserver | AccessPoint (1) lässt sich nicht löschen|
|AccessPoint | Konzept für Ausfallsicherheit fehlt noch. |
|Pi | Konzept für Ausfallsicherheit fehlt noch.|


## 7.2 Mittelschwerer Mangel

| Komponente | Mangel   |
|----------------|-----|
|Webserver |Sensorstation werden nicht mit UUIDs als ID, wie in der Softwarebeschreibung gefordert |
|Webserver| Viele Ansichten lassen sich nicht sortieren und filtern (z.B.: "Manage Users"). | 
|Webserver | Es wird keine neue Sensorstation angelegt, obwohl die DipId verändert wurde. |
|Webserver/AccessPoint | Intervall, des AccessPoints wird auf der Seite mit 0s, auch wenn es in der conf.yaml umgestellt wurde |
|AccessPoint | Anmeldedaten des Admin stehen in Klartext in der conf.yaml. |




## 7.3 Geringfügiger Mangel

| Komponente | Mangel   |
|----------------|-----|
| Webserver |Bessere Benennung der beiden Felder bei der Passwortumbenennung (zweimal das neue Passwort oder einmal zum Bestätigen das alte Password eingeben, nicht sofort ersichtlich).|
|Webserver | nicht konsistente Benennung (Wechsel zwischen Deutsch und Englisch). |
|Webserver | Upper-limit kann geringer sein als lower-limit. |
|Webserver | Verbindung mit Arduino funktionierte nicht, wenn man das Kopplungsfenster zu früh (nach Erklingen des Tons) beendete.|
|Webserver | Klarere Benennung der Felder im "Passwort ändern" Tab. Beide heißen Passwort, deswegen ist die Bedeutung unklar |
| Webserver | Es gibt die Möglichkeit beliebig oft eine gewisse Sensorstation auf das Dashboard zu legen. Ist diese Funktionalität gewollt? |
|Webserver | Im Tab steht immer noch "skeleton"|
|Webserver/AccessPoint | Wird unter dem Reiter "Übersicht" immer als offline angezeigt.|
|Arduino | Acknowledgement-Button funktionierte nur bei mehrmaligen Drücken oder sehr zeitverzögert. |
|Arduino| Nach den 120s wird der Kopplungsmodus beendet, danach leuchtet die LED nicht mehr, obwohl der Modus aktiv ist.|






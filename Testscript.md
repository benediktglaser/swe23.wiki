
# Login User

**1 Testvorbereitung** Der Webserver wurde gestartet. **1.1 Testdaten** Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user1 | passwd | User |  |
| admin | passwd | Admin |  |

**2 Testprotokoll** Testdatum: Tester: Getestete Version: Testeingangskriterien erfüllt: Testumgebung:

**3 Testfälle**

|  **Login User**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von user1 ein.
| **Erwarteter Ergebniszustand:** | Der Nutzer ist angemeldet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|



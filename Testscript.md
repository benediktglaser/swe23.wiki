

# Login User

## 1 Testvorbereitung
Der Webserver wurde gestartet.
### 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

| **Nutzer** | **Passwort** | **Rolle** | **Anmerkung** |
|------------|--------------|-----------|---------------|
| user1 | passwd | User |  |
| admin | passwd | Admin |  |

## 2 Testprotokoll
Testdatum:
Tester:
Getestete Version:
Testeingangskriterien erfüllt:
Testumgebung:

## 3 Testfälle

|  **Login User**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Der Nutzer ist angemeldet. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Login Nutzer falsches Passwort**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt den username user1 ein. <br> 4. Der Nutzer gibt ein falsches Passwort an. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Login deaktivierter Nutzer**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von admin ein. <br> 4. Der Nutzer wählt den Raster Manage Users. <br> 5. Der Nutzer wählt bei user1 das Bearbeiten-Icon. <br> 6. Der Nutzer wählt den enabled-Haken ab. <br> 7. Der Nutzer klickt auf Save. <br> 8. Der Nutzer wählt den Raster Logout. <br> 9. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

|  **Login gelöschter Nutzer**  ||
|--|--|
| **Ausgangszustand** | Der Nutzer user1 ist ausgeloggt |
| **Aktion:** | 1. Der Nutzer gibt die URL localhost:8080 ein. <br> 2. Die Login-Maske erscheint. <br> 3. Der Nutzer gibt die Anmeldedaten von admin ein. <br> 4. Der Nutzer wählt den Raster Manage Users. <br> 5. Der Nutzer klickt bei user1 auf das Löschen-Icon. <br> 6. Der Nutzer bestätigt im aufscheinenden Pop-Up das Löschen. <br> 7. Der Nutzer wählt den Raster Logout. <br> 8. Der Nutzer gibt die Anmeldedaten von user1 ein. |
| **Erwarteter Ergebniszustand:** | Ein Textfeld Invalid password or username erscheint. |
|**Beobachtete Abweichungen:**||
|| O OK <br> O kosmetische Abweichungen<br> O mittlere Abweichungen<br> O große Abweichungen<br> O System unbenutzbar|

# Login
![grafik](https://user-images.githubusercontent.com/117589805/222985711-e81fd535-bbdc-49cd-83a5-4a9aa0aa505a.png)

Wird die Webseite vom THMStudyPlanner aufgerufen, gelangt der Benutzer zum Login-Bereich und das System zeigt das Login-Formular an. 
Existiert bereits ein Account, muss der User die richtigen Login-Daten eingeben. Sind die Daten korrekt, wird der Benutzer eingeloggt und die Mainpage geladen. 
Falls der User das Passwort zum bereits existierenden Account vergessen haben sollte, klickt dieser auf „Passwort vergessen“. Danach poppt ein Formular für das Setzen des neuen Passworts auf, welcher ausgefüllt und anschließend durch das Klicken auf den Absende-Button abgeschickt werden muss. Darauf folgend prüft das System, ob die eingegebene E-Mail in der Datenbank vorhanden ist oder nicht. Falls die E-Mail existiert, wird dem User ein Link für das Verändern des Passworts zugeschickt. 
Beim Setzen des Passworts wird der Benutzer aufgefordert, eine neue Eingabe für das Passwort zu tätigen. Die Gültigkeit dieser Eingabe wird dann geprüft. 
Ist diese invalide, muss der User ein neues Passwort eingeben, bis die Eingabe valide wird. 
Falls die Eingabe valide ist, wird das neue Passwort in der Datenbank abgespeichert und der User kann sich mit den neuen Login-Daten einloggen.
Falls ein User keinen Account angelegt haben sollte, muss dieser sich zunächst registrieren. Dafür muss in der Login-Maske auf „Registrieren“ geklickt werden, wonach ein Registrier-Formular eingeblendet wird. Hier müssen die geforderten Felder ausgefüllt und anschließend mit einem Klick auf den Registrier-Button abgesendet werden. Die Eingaben müssen valide sein, damit diese in der Datenbank abgespeichert werden können und ein neuer Account angelegt werden kann. 

# Mainpage
![grafik](https://user-images.githubusercontent.com/117589805/222985828-99d4decd-b690-4867-83f5-6c71f66d4672.png)

Zunächst wird geprüft, ob der Login Vorgang erfolgreich war oder nicht. War dieser nicht erfolgreich, kann der User nicht auf die Startseite gelangen, ist der Login erfolgreich, landet der User auf der Startseite.Sobald die Startseite beim User geladen worden ist, hat er verschiedene Unterkategorien, auf die er zugreifen kann. Diese wären eine Sidebar, den Planer, die Module Selection und die Option, auf sein Profil mit einer Mausaktion zu interagieren. Im Profil des Users kann zusätzlich auf den Planer und auf die Settings mit einer Mausaktion interagiert werden. Außerdem befindet sich hier die Logout Funktion, die den User wieder auf die Login-Maske führt.

## Sidebar
![grafik](https://user-images.githubusercontent.com/117589805/222985974-4c54a5c2-af01-4df9-9aaf-3759da5bdad2.png)

Auf der Webseite haben die User die Möglichkeit in einem Hamburger-Menü zu navigieren. Wird dieser angeklickt, öffnet sich eine Sidebar. In diesem können die Benutzer eine Auswahl zwischen den abonnierten Modulen und dem managen der To-Do’s treffen. 
Wird ein bestimmtes Modul ausgewählt, wird die jeweiligen Seite des Moduls aufgerufen und die Aktion beendet. 
Möchte der User auf die eigene To-Do Ansicht kommen,  muss dieser auf „Manage My To-Do’s“ klicken. Durch diese Aktion wird „Manage My To-Do’s“ aufgerufen und der User gelangt auf die To-Do-Seite. 
Klick der User außerhalb der Sidebar, wird dieser ausgeblendet und der User gelangt wieder auf die vorherige Seite.  

### Structured Manage My To Do's
![grafik](https://user-images.githubusercontent.com/117589805/222986102-ccced4fe-7130-4e95-8b94-ee45b2d43fee.png)

Im „Manage My To-Do’s“ hat der User die Wahl zwischen dem Anlegen oder Löschen eines Termins bzw. To-Do’s. 
Soll eine To-Do angelegt werden, muss der Benutzer auf den Plus-Button klicken, wodurch ein Formular aufgerufen wird. In diesem kann einer To-Do folgende Eigenschaften erteilt werden: eine Überschrift, Beschreibung, Datumsangabe, Uhrzeit und Priorität. 
Nachdem die Felder ausgefüllt worden sind, muss der User auf den Erstellen-Button klicken, damit die To-Do hinzugefügt werden kann. 
Soll dahingegen eine bereits existierende To-Do gelöscht werden, muss der User zunächst auf die jeweilige Checkbox der To-Do klicken. Nach dieser Aktion erscheint ein Mülleimer neben der To-Do, welcher für das Entfernen dieser angeklickt werden muss. 

### Module Selection
![grafik](https://user-images.githubusercontent.com/117589805/222985919-b8e7ded5-8119-4f65-a8de-ae3de2fc1ffa.png)

Der User hat zudem die Möglichkeit, sich in Module einzuschreiben bzw. diese zu abonnieren. Dafür wird die Module Selection angeklickt. Auf dieser Seite können Module ausgewählt werden, indem zum einen nach department und study program gefiltert wird und/oder eine Suche durch die Eingabe des Modulnamens getätigt wird. Danach werden die zutreffenden Module angezeigt, welche vom Benutzer ausgewählt werden können.

## Profile Icon
![grafik](https://user-images.githubusercontent.com/117589805/222985970-92afc61e-73ff-4f31-b363-2fb4484a85d4.png)

Der User kann in dem Header auf den Profile Icon klicken, wonach in einem Drop-Down Menü eine Auswahl zwischen dem Planner, Settings und Logout getroffen werden kann. Je nach Auswahl werden die entsprechenden Seiten aufgerufen und somit die Aktivität beendet. 
Falls der User keine Auswahl treffen sollte und außerhalb des Menüs klickt, wird das Menü geschlossen und die vorherige Seite angezeigt. 

### Go To My Planner
![grafik](https://user-images.githubusercontent.com/117589805/222985991-73c391ec-5e60-4fc3-9349-3268ba546ad9.png)

Der Benutzer hat die Möglichkeit den persönlichen Planer aufzurufen. Ist dieser geöffnet hat der User die Möglichkeit einen Termin anzulegen. Wird dazu entschieden ein Termin anzulegen, muss der Plus-Button angeklickt werden. Diese Aktion ruft die „Manage My To-Do’s“ auf, wodurch der Termin hinzugefügt werden kann. Wird gegen eine Terminanlegung entschieden, wird nur der Planner betrachtet und danach die Aktion beendet. 

### Logout
![grafik](https://user-images.githubusercontent.com/117589805/222985960-bc553922-9f70-4d2c-98b9-b6fd84be16b4.png)

Möchte der User sich aus seinem Account abmelden, muss zuerst der Profil Icon angeklickt werden. Der Logout-Button befindet sich nur unter diesem Bereich, um den Benutzern einen intuitiven Aufbau der Webseite anzubieten. Wird dort auf den Logout-Button geklickt, wird der aktuelle User aus seinem Account ausgeloggt und gelangt wieder zum Login Bereich. 


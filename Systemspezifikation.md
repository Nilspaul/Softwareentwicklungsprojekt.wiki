
**Technologien:**

1.Technologie: **HTML, CSS, JS**

2.Technologie: **Vue JS (Vuetify 3)**

2.Technologie: **MongoDB**

3.Technologie **MeteorJS**

**Kurzbeschreibung:**

Wir möchten eine Lernplattform entwickeln, die Studierenden ermöglicht, sich anzumelden und Module abonnieren zu können. Jedes Modul bietet einen eigenen Bereich für den Inhalt und die Möglichkeit, Notizen zu machen und abzuhaken. Die Studierenden können verschiedene Module von der Hochschule abonnieren. Unsere Plattform bietet somit eine personalisierte Lernumgebung und ermöglicht den Studierenden, sich auf die Inhalte ihrer gewählten Module zu konzentrieren.

#
## Inhaltsverzeichnis

1. Vorwort **S.10**

1. Product Backlog **S.10**

1. Sprint Backlogs **S.10**

  1. _1.Sprint_(30.01.2023 bis 05.02.2023) **S.10**
    1. _Ziel:_ [Hier Einfügen] **S.10**
    2. _Sprint 1:_ User Story **S.10**
    3. _Ausformulierung:_ User Story **S.10**

  2. _2.Sprint_ (06.02.2023 bis 12.02.2023) **S.10**
    1. _Ziel:_[Hier Einfügen] **S.10**
    2. _Sprint 2:_ User Story **S.10**
    3. _Ausformulierung:_ User Story **S.10**

  3. 3.Sprint (13.02.2023 bis 19.02.2023) **S.10**
    1. _Ziel:_ [Hier Einfügen] **S.10**
    2. _Sprint 3:_ User Story **S.10**
    3. _Ausformulierung:_ User Story **S.10**

  4. _4.Sprint_ (20.02.2023 bis 26.02.2023) **S.10**
    1. _Ziel:_ [Hier Einfügen] **S.10**
    2. _Sprint 4:_ User Story **S.10**
    3. _Ausformulierung:_ User Story **S.10**

  5. _5.Sprint_ ([Hier Einfügen]) **S.10**
    1. _Ziel:_[Hier Einfügen] **S.10**
    2. _Sprint 5:_ User Story **S.10**
    3. _Ausformulierung:_ User Story **S.10**

  6. _6.Sprint_ ([Hier Einfügen]) **S.10**
    1. _Ziel:_ [Hier Einfügen] **S.10**
    2. _Sprint:_ User Story **S.10**
    3. _Ausformulierung:_ User Story **S.10**

1. Literaturverzeichnis

## 1.

## Vorwort

Die vorliegende Systemspezifikation beschreibt, was der _THM Study Planner_ leisten kann und enthält eine detaillierte, konsistente und nachvollziehbare Beschreibung der Anforderung des Nutzers (Siehe: Siedersleben, 2003 S.11). Für die Systemspezifikation wurden Studenten befragt und in Zusammenarbeit die Anforderungen erstellt, die in User Story für jeden Sprint definiert und ausformuliert werden. Am Anfang jeden Sprints werden zudem Ziele festgelegt und schriftlich niedergelegt. Dieses Dokument bietet somit einen Einblick in den Entwicklungsprozess des Teams für die Applikation _THM Study Planner._

Für das Projekt haben wir uns für eine Spezifikation Schablone für agile Entwicklung nach Balzert (siehe: Balzert, 2009 S.497) entschieden, daher entfällt das typische Lasten- und

Pflichtenheft.

#
## 2.

## Product Backlog

Zu Beginn des Projektes wurden im Laufe einiger Teaminternen Meetings vor Entwicklungsbeginn Ideen gesammelt, welche Anwendungen und Voraussetzungen das Projekt für den Endanwender sowie die Entwickler besitzen soll. Die Grundlage daraus besteht, dass wir als Team sowohl Entwickler als auch Endanwender sind, da wir jede Rolle der Akteure einnehmen können. Diese Ideen wurden in User Stories umgesetzt und als Tabelle dokumentiert. Fortschritte des Projekts werden in sogenannten Sprints definiert. Dafür steht jeder Sprint für einen Zeitraum, in dem User-Storys verarbeitet und implementiert worden sind. Jede User-Story wird in der Tabelle des jeweiligen Sprints aufgelistet und im Anschluss schriftlich ausformuliert.

| Nr | Akteur | User Story |
| --- | --- | --- |
| 1 | Student | Als Student möchte ich einen individuellen Account erstellen und mich mit diesem auf der Website einloggen können |
| 2 | Student | Als Student möchte ich nach login meines Accounts auf die Hauptseite der Applikation verwiesen werden und einen Infotext vorfinden. |
| 3 | Student | Als Student möchte ich, dass die Applikation optisch dem Verwendungszweck entsprechend ist. |
| 4 | Student | Als Student möchte ich eine Navigation haben, in der verschiedene Module angezeigt werden. |
| 5 | Student | Als Student möchte ich eine Suchfunktion haben, in der ich nach verschiedenen Inhalten suchen kann. |
| 6 | Student | Als Student möchte ich ein Benutzericon haben, indem ich Informationen über die Applikation und Einstellungsmöglichkeiten habe. |
| 7 | Student | Als Student möchte ich eine leichte Möglichkeit haben, mich wieder ausloggen zu können. |
| 8 | Student | Als Student möchte ich in den Einstellungen Notifications erhalten über neue Inhalte meiner Module. |
| 9 | Student | Als Student möchte ich einen Burger-Button, durch den bei Interaktion eine Sidebar auf die Hauptseite hovert. |
| 10 | Student | Als Student möchte ich Module abonnieren können. |
| 11 | Student | Als Student möchte ich in der Sidebar Module sehen, zu der ich eine kurze Modulbeschreibung habe. |
| 12 | Student | Als Student möchte ich auf Module zugreifen können inklusive Inhalt |
| 13 | Student | Als Student möchte ich zwischen generellen Modulen und abonnierten Modulen filtern können. |
| 14 | Student | Als Student möchte ich eine To-Do Liste, in der ich To-Dos für meine gewählten Module erstellen kann. |
| 15 | Student | Als Student möchte ich in der To-Do Liste den Namen meines To-Do's, eine kurze Beschreibung sowie ein Fälligkeitsdatum haben. |
| 16 | Student | Als Student möchte ich übersichtlich To-Do´s erstellen können. |
| 17 | Student | Als Student möchte ich, dass meine Informationen (Login-Daten, abonnierte Module, To-Dos etc.) gespeichert werden. |
| 18 | Student | Als Student möchte ich mit anderen Nutzern in Kontakt treten können. |
| 19 | Teacher | Als Teacher möchte ich Inhalte der Module anpassen können. |
| 20 | Teacher | Als Teacher möchte ich bei Änderungen von Inhalten eine automatische Benachrichtigung an Studenten senden, die diesen abonniert haben. |
| 21 | Teacher | Als Teacher möchte ich News-Beiträge erstellen können. |
| 22 | Admin | Als Administrator möchte ich verschiedene Inhalte nachträglich ändern oder hinzufügen können. |
| 23 | Admin | Als Administrator möchte ich Nutzer Blacklisten können. |
| 24 | Admin | Als Administrator möchte ich neue Module hinzufügen können. |
| 25 | Admin | Als Administrator möchte ich neue Kategorien und Unterseiten erstellen können. |
| 26 | Admin | Als Administrator möchte ich Rollen zuweisen, inklusive Rechteverwaltung. |

#
## 3.

## Backlogs während der Entwicklung

Unsere User-Stories werden nach den Kriterien, Komplexität und Priorität kategorisiert und bewertet. Die Komplexität wird von 1 bis 4 bestimmt, dabei steht die 1 für eine einfache Aufgabenstellung und 3 für eine aufwändige und komplexe Aufgabe. Ähnlich verhält es sich bei der Aufgabenpriorisierung. Die Aufgabenpriorisierung wird aufgeteilt in Priorität 1,2,3,4. Dabei steht die 1 für die niedrigste Priorität und 3 für die höchste. Außerdem werden beide durch Farben markiert, die wie eine Ampel (🟢🟡🟠🔴) zu deuten sind. Somit ist 🔴 die höchste Priorität und Komplexität und 🟢 die niedrigste Priorität und am wenigsten komplexe Aufgabe.

![](RackMultipart20230303-1-5ta23i_html_8576aadfbb95ed4e.png)

## 3.1

## Sprint

## 1:

## _( 02.01.2023 - 09.01.2023 )_

## 3.1.1

## Ziel: Layouts

Der Fokus des ersten Sprints lag insbesondere darauf, Entwürfe für die Hauptseite und den Login Bereich zu sammeln und daraus Prototypen der dafür vorgesehenen GUI Elemente zu erstellen. Außerdem haben wir damit begonnen, ein Datenbanksystem an unsere Software anzubinden.

## 3.1.2

## Sprint

## 1

## : User Story

| Nr | User Story | Komplexität | Priorität |
| --- | --- | --- | --- |
| 1.1 | Erste Layout Entwürfe der Hauptseite | 1 🟢 | 4 🔴 |
| 1.2 | Erste Layout Entwürfe des Login Bereichs | 1 🟢 | 3 🟠 |
| 1.3 | Layoutentwurf Registrierung | 1 🟢 | 3 🟠 |
| 1.4 | Entwürfe für Einstellungsdialog | 1 🟢 | 1 🟢 |
| 1.5 | Layout Erweiterung der Hauptseite um Navigationselemente | 1 🟢 | 2 🟡 |
| 1.6 | Erstes Aufsetzen des Prototyps der Mainpage (keine Layoutanpassung vorhanden) | 2 🟡 | 4 🔴 |

## 3.1.3

## Ausformulierung: User Story

**1.1 Erste Layout Entwürfe der Hauptseite**

Zu Beginn haben wir uns als Team verschiedene Gedanken darüber gemacht, wie unsere Hauptseite sowohl optisch als auch funktional aufgebaut werden soll. Diese wurden in der Gruppe ausführlich besprochen und diskutiert, um alle Ideen zu einer zu verbinden.

**1.2 & 1.3 Erste Layout Entwürfe des Login Bereich & Registrierung**
 Nach Erstellung der Layouts der Hauptseite haben wir uns entschieden, dasselbe für unseren geplanten Login Bereich zu tun. Dort haben wir ebenso Ideen gesammelt, wie der Loginbereich für uns aussehen muss und verschiedene Entwürfe miteinander diskutiert werden. Dies geschah außerdem auch für die Registrierung, in der wir festgelegt haben, welche Informationen für die Registrierung notwendig sind und wie das Registrierungsformular aussehen soll.

**1.4 Entwürfe für Einstellungsdialog**

Darauffolgend haben wir Ideen gesammelt, um einen Entwurf zum Einstellungsdialog unserer Applikation erstellen zu können. Dieser beinhaltete sowohl die Funktionen, die wir in Zukunft zur Verfügung stellen wollen, als auch die Optik, die entsprechend zum Gesamtbild passen sollte.

**1.5 Layout Erweiterung der Hauptseite um Navigationselemente**

Zusätzlich wurde das Layout unserer Hauptseite auch um Navigationselemente erweitert, in denen die Ideen des Teams zusammengefasst und somit Entwürfe für die Navigation der Hauptseite entstanden sind.

**1.6**** Erstes Aufsetzen des Prototyps der Mainpage (keine Layoutanpassung
 vorhanden)**

Zum Ende unseres ersten Sprints haben wir einen Prototypen der Hauptseite(Mainpage) aufgesetzt, um die bis dahin gesammelten Ideen und Layoutkonzepte umzusetzen. Dieses beinhaltet jedoch noch nicht die Erweiterung um die Navigationselemente. Da dies nicht vollständig beendet wurde, wurde dieser Punkt auf einen weiteren Sprint verlegt.

## 3.2

## Sprint

## 2:

## _( 09.01.2023 - 16.01.2023 )_

## 3.2.1

## Ziel: Login und Registrierung

Das Ziel und damit auch der Fokus des zweiten Sprints bestand darin, weiter an unseren aufgesetzten Prototypen zu arbeiten und somit mit der Umsetzung der Layout-Ideen aus dem vorherigen Sprint fortzufahren. Dies beinhaltet sowohl die Optik, als auch teils funktionäre Inhalte. Außerdem war das Ziel, den Registrierungs- und Login Prozess zu implementieren.

## 3.2.2

## Sprint

## 2

## : User Story

| Nr | User Story | Komplexität | Priorität |
| --- | --- | --- | --- |
| 1.1 | Erster Prototyp des Login Bereichs ohne große Funktionalität | 1 🟢 | 3 🟠 |
| 1.2 | Genauere Umsetzung des Login-Layouts | 3 🟠 | 2 🟡 |
| 1.3 | Funktionalität für Login implementieren | 3 🟠 | 3 🟠 |
| 1.4 | Erster Prototyp der Registrierung | 4 🔴 | 4 🔴 |
| 1.5 | Layout Registrierung umsetzen | 2 🟡 | 2 🟡 |
| 1.6 | Layout der Registrierung anpassen und umsetzen | 1 🟢 | 2 🟡 |
| 1.7 | Funktionalität Registrierung implementieren | 3 🟠 | 4 🔴 |
| 1.8 | Anpassung des Main Page-Prototypen in Bezug auf die Layoutvorlagen | 1 🟢 | 1 🟢 |

## 3.2.3

## Ausformulierung: User Story

**1.1 Erster Prototyp des Login Bereichs ohne große Funktionalität**

In diesem Punkt wurde ein erster Prototyp des Login Bereich erstellt. Dieser wurde durch die Layout-Ideen des Teams implementiert. Dieser Bereich war zunächst nicht funktionär, sondern erfüllte ausschließlich den Zweck, einen optischen und Inhaltlichen Überblick zu erlangen.

**1.2 Genauere Umsetzung des Login-Layouts**

Nach der Umsetzung des Login-Layouts wurde dieser im Anschluss noch erweitert und genauer umgesetzt. Dies beinhaltet sowohl die Optik als auch den Inhalt.

**1.3**** Funktionalität für Login implementieren**

Nach der Anpassung haben wir uns um die gesamte Logik für die Nutzer Eingabeüberprüfung gekümmert und um die Weiterleitung des Users auf die Mainpage nach erfolgreichem Login.

**1.4**** Erster Prototyp der Registrierung**

Hier wurde ein erster Prototyp für die Registrierung erstellt. Dieser basiert auf die vorherigen Registrierung Layouts des Teams.

**1.5 & 1.6 Layout Registrierung umsetzen und anpassen**

Nach Erstellung des Prototyps für die Registrierung wurden weitere Anpassungen an der Optik des Registrierungsformular vorgenommen. Dadurch konnten vor allem optische Bugs behoben sowie die restlichen Layoutentwürfe umgesetzt werden.

**1.7 Funktionalität Registrierung implementieren**

Hier wurde aus dem noch nicht funktionierenden Registrierungssystem ein vollfunktionäres System implementiert.. Dies betrifft sowohl die Front- als auch die Backandlogik. Dafür haben wir eine Datenbank mit MongoDB aufgesetzt und aus den Informationen, die der User im Registrierungsformular eingibt, wurde ein Nutzer auf der Datenbank angelegt mit E-Mail Adresse und Passworteingabe für den Login und die individuelle Nutzung der Software.

**1.8 Anpassung des Main Page-Prototypen in Bezug auf die Layoutvorlagen**

Zum Ende des zweiten Sprints wurden noch weitere Anpassungen der Mainpage in Bezug auf die Layoutvorlagen vorgenommen. Vor Allem Farb Gestalterisch hatte dies große optische Auswirkungen auf unsere Software, da wir nun unsere Farben (Kennzeichnungsfarben der THM) mit in die Software implementiert haben.

## 3.3

## Sprint

## 3:

## _( 16.01.2023 - 23.01.2023 )_

## 3.3.1

## Ziel: Hauptfeatures I

Im dritten Sprint werden einige Hauptfeatures für den _THM Study Planner_ umgesetzt. Die Umsetzung des Einstellung-Dialogs, der Auslogg-Funktion und die Umsetzung der Modulübersicht sollen realisiert werden. Der erste Entwurf für den To-Do-Dialog wird verwirklicht. Der Nutzer soll sich zudem durch das Klicken von einem Auslogg-Button vom _THM Study Planner_ abmelden können. Module sollen eine Abonnier-Funktion erhalten.

## 3.3.2

## Sprint

## 3

## : User Story

🟢🟡🟠🔴 [Temporär zum kopieren]

| Nr | User Story | Komplexität | Priorität |
| --- | --- | --- | --- |
| 1.1 | Umsetzung des User-Icons und Auslogg-Funktion | 2 🟡 | 4 🔴 |
| 1.2 | Umsetzung des Einstellungen Dialogs | 3 🟠 | 2 🟡 |
| 1.3 | Entwurf für den To-Do-Dialog | 1 🟢 | 2 🟡 |
| 1.4 | Umsetzung der Modulübersicht mit Infotext in der Navigation | 1 🟢 | 3 🟠 |
| 1.5 | Prototyp für Modul-Filterfunktion implementiert (UI) | 2 🟡 | 1 🟢 |
| 1.6 | Abonnier-Funktion für Module | 3 🟠 | 2 🟡 |

## 3.3.3

## Ausformulierung: User Story

**1.1 Umsetzung des User-Icons und Auslogg-Funktion**

Hier wurde für den Nutzer die Möglichkeit geschaffen, sich durch das Klicken vom Auslogg-Button abmelden zu können. Zudem kann der Nutzer durch das Klicken des User-Icons zum nutzerspezifischen Bereich gelangen.

**1.2 Umsetzung des Einstellungen Dialogs**

Über der Auslogg-Funktion soll dem Nutzer die Möglichkeit geboten werden, Einstellungen "Settings" für den _THM Study Planner_ tätigen zu können.

**1.3 Entwurf für den To-Do-Dialog**

Hier wurde eine To-Do Liste hinzugefügt. Studierenden im _THM Study Planner_ soll das Studieren erleichtert werden. Durch diese Funktion erhält der Student ein weiteres Werkzeug, um erfolgreich zu lernen.

**1.4 Umsetzung der Modulübersicht mit Infotext in der Navigation**

In der Modulübersicht befinden sich Module, welche abonniert werden können. Wenn die Nutzer auf Modulen klicken, erscheint eine Inhaltsübersicht vom Modul, ein Subscribe-Button (Siehe 1.6) und eine Verlinkung "Mehr Inhalt entdecken!"auf das Modul.

**1.5 Prototyp für Modul-Filterfunktion implementiert (UI)**

Der Prototyp zum Filtern von Modulen soll implementiert werden. Dadurch werden die Nutzer in der Lage sein gezielt nach Modulen suchen zu können ohne

**1.6 Abonnier-Funktion für Module**

Neben der Umsetzung der Modulübersicht wurde gegen Ende des dritten Sprints die Möglichkeit implementiert, Module abonnieren zu können. Dadurch können die Studierenden Module folgen und Themengebiete dadurch kategorisieren. In den abonnierten Modulen befindet sich der Lerninhalt für das Modul.

## 3.4

## Sprint

## 4

## _( 23.01.2023 - 30.01.2023 )_

## 3.4.1

## Ziel: Hauptfeatures II

[Hier Text einfügen]

## 3.4.2

## Sprint

## 4

## : User Story

🟢🟡🟠🔴 [Temporär zum kopieren]

| Nr | User Story | Komplexität | Priorität |
| --- | --- | --- | --- |
| 1.1 | Umsetzung des ToDo-Layouts | 1 🟢 | 3 🟠 |
| 1.2 | Erweiterung des ToDo-Layouts um Progressbar | 2 🟡 | 3 🟠 |
| 1.3 | Umsetzung der Progressbar | 3 🟠 | 1 🟢 |
| 1.4 | Implementierung Datepicker für ToDos, logik für Formatierung | 3 🟠 | 4 🔴 |
| 1.5 | Implementierung weiterer Modulinhalte | 1 🟢 | 1 🟢 |
| 1.6 | Filterfunktion Funktionalität hinzugefügt | 3 🟠 | 2 🟡 |

## 3.4.3

## Ausformulierung: User Story

[Hier Text einfügen]

## 3.5

## Sprint

## 5

## _( Hier Einfügen )_

## 3.5.1

## Ziel: [Hier Einfügen]

[Hier Text einfügen]

## 3.5.2

## Sprint

## 5

## : User Story

🟢🟡🟠🔴 [Temporär zum kopieren]

| Nr | User Story | Komplexität | Priorität |
| --- | --- | --- | --- |
| 1.1 |
 | 1 🟢 | 4 🔴 |
| 1.2 |
 | 1 🟢 | 3 🟠 |
| 1.3 |
 | 1 🟢 | 4 🔴 |
| 1.4 |
 | 1 🟢 | 3 🟠 |
| 1.5 |
 | 2 🟡 | 2 🟡 |
| 1.6 |
 | 2 🟡 | 2 🟡 |

## 3.5.3

## Ausformulierung: User Story

[Hier Text einfügen]

## 4.

## Literaturverzeichnis
 ![](RackMultipart20230303-1-5ta23i_html_ca287e06e7d93dc7.png)

![](RackMultipart20230303-1-5ta23i_html_1df3aa310407eee0.png)


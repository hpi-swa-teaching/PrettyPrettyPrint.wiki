# Themenvorgaben:
---

## Anforderungen an das Softwaresystem

 Hierbei sollen die User Stories überblicksartig vorgestellt werden. Dabei
 sollte eine User Story exemplarisch für ein Requirements Tracing genutzt
 werden, d.h. wie wurde diese Anforderung im System (siehe Architektur und
 Funktionsweise) umgesetzt. Neben User Stories (als funktionale Anforderungen)
 möchten wir auch nicht-funktionale Anforderungen präsentiert bekommen wie sie
 in der Vorlesung eingeführt wurden.

### Notizen:
- **User Story für R.T.:** Wir können eigentlich nur Pragmas oder GUI nehmen...
- **Nicht-funktionale Anforderungen:**
  - Alles, was auf dem dev-Branch liegt, funktioniert.
  - Der User soll nicht merkbar lange auf Reaktion des Systems warten müssen. 
    - Z.B. *vor* zeitintensiven Operationen ein Waiting-Icon einblenden.
  - Der PPP soll einfach zu installieren / integrieren sein.

---

## Architektur und Funktionsweise des Gesamtsystems

 Dieser Teil ist ähnlich zu SWA, sollte aber im geringeren Umfang vorgestellt
 werden. Wie ist eure Architektur aufgebaut? Wie habt ihr dort Anforderungen
 integriert? Wie verhält sich euer System bei der Umsetzung einer Anforderung?
 Zeigt dazu mindestens einen dynamischen Ablauf entweder in Form von Code
 oder eines entsprechenden Diagramms.
 Falls ihr bestehende Systeme verwendet, wie sind diese in eurer Architektur
 eingebunden? Mit Hilfe einer exemplarischen User Story lassen sich die Punkte
 gut erklären, da so die Motivation für die Designs klar wird.

### Notizen:
#### Wie ist eure Architektur aufgebaut?
- Grobe Package- und Klassenstruktur
- Grundlegende Funktionsweise:
  - AST mit Parser (*PPPParser*) erstellen.
  - Mit Präprozessor zusätzliche Informationen sammeln.
  - Den AST mit Visitor (*PPPPrinter*) rekursiv abarbeiten.
  *- Falls wir noch ein Strategy-Pattern verwenden, sollten wir das hier auch erwähnen.*

#### Wie habt ihr dort Anforderungen integriert?
- **Pragmas:**
  - Neue Klasse *PPPPragmaHandler*.
  - Parser angepasst (*parsePragmaTokenStream:*).
  - Alle Nodes haben neue Methoden *isPragma* und *getAllPragmas* bekommen.
- **GUI:**
  - Neues Package (*PrettyPrettyPrint-UI*).
  - ToolBuilder verwendet.
  - Automatische Integration in den Apps-Browser beim Laden des Codes.(*registerToMenu*).
- **Help:**
  - Neues Package (*PrettyPrettyPrint-Help*).
  - Durch die Benennung des Packages und der Methoden werden die Help Topics automatisch in den Sqeak-Help-Browser integriert.
- **Edge-Case-Behandlung und maxLineLength:**
  - Größeres Refactoring:
    - Wir haben uns in Edge Cases und if-Abfragen verloren; deshalb lag ein Refactoring nahe.
    - Neue Klasse *PPPPreprocessor*.
    - Grundsätzliche Klärung der Umbruchregeln.

#### Wie verhält sich euer System bei der Umsetzung einer Anforderung?
- WTF?

#### Falls ihr bestehende Systeme verwendet, wie sind diese in eurer Architektur eingebunden?
- **Legacy:**
  - Zum PrettyPrettyPrinter existierte schon ein solides Grundgerüst.
- **Squeak Help:**
  - Neues Package (*PrettyPrettyPrint-Help*).
  - Durch die Benennung des Packages und der Methoden werden die Help Topics automatisch in den Sqeak-Help-Browser integriert.
- **PrettyPrint:**
  - Squeak unterstützt PrettyPrinting.
  - Um unseren Printer nutzen zu können, muss als Standard-PrettyPrinter-Klasse  unser *PPPPrinter* eingestellt werden (indem man – derzeitiger Stand – eine Methode manuell umschreibt).
- **Apps:**
  - Automatische Integration in den Apps-Browser beim Laden des Codes.
- **ToolBuilder:**
  - Für die GUI.
  - Obwohl wir einiges umschreiben mussten (Multi-Selection... 😤😡)

---

## Zugrunde gelegter Entwicklungsprozess sowie vorgenommene Anpassungen

 Welchen Prozess habt ihr genutzt und wie wurde er angepasst? Wie gut war er
 mit den vorhandenen Systemen, Kunden und ggf. Originalentwicklern vereinbar?
 Wo gab es Probleme bei der Umsetzung und was habt ihr dabei gelernt?
   Dabei sollt ihr auf _zwei Praktiken oder wichtige Thematiken_ des
 Entwicklungsprozesses eingehen. Eine dieser Themen haben wir euch schon
 zugeordnet, eine zweite könnt ihr frei wählen. Wir geben zu bedenken, dass,
 wenn alle als zweites Pair Programming oder Reverse Engineering wählen, die
 Vorträge doch etwas eintönig werden könnten.

### Notizen:
#### Welchen Prozess habt ihr genutzt und wie wurde er angepasst?
- Grundlegend an XP orientiert.
- Schwerpunkte:
  - Planning Game
    - Karteikarten und ZenHub
    - Schätzung per Hand (ohne Karten)
  - Pair Programming
  - Small Releases
  - Collective Code Ownership
    - Trotzdem hat nicht jede/r allen Code verstanden bzw. je gesehen.
    - Aber es war üblich und akzeptiert, kleine Schönheitsfehler fremden Codes direkt zu beheben.
  - Sustainable Development
- Wir haben aber nicht ganz XP gemacht, sondern uns auch einmal länger hingesetzt und Architektur-Überlegungen angestellt.
  - Spike (Value "Courage")
- User Stories wurden ggf. noch erweitert...

#### Wie gut war der Prozess mit den vorhandenen Systemen, Kunden und ggf. Originalentwicklern vereinbar?
- Multi-Selection des ToolBuilders hat Probleme gemacht.
- Keine größeren Probleme mit den Menschen.

#### Wo gab es Probleme bei der Umsetzung und was habt ihr dabei gelernt? 
Dabei sollt ihr auf zwei Praktiken oder wichtige Thematiken des Entwicklungsprozesses eingehen.

##### Thematik: Anwesenheit der Entwickler/innen – Timeslots für Teamtreffen waren schwer zu finden.
- Value "Communication"
- Principle "Reflection"
- Practice "Pair Programming"
- Practice "Sustainable Development"

##### On-site Customer war praktisch nicht wirklich möglich.
- Tom ist Hauptkunde, aber eben nicht *nur* unser Tutor...
- Abhilfe durch Telegram-Gruppe.

##### Wir haben uns in Edge Cases verlaufen.
- Value "Simplicity"
  -  Quick-and-Dirty per if-Abfrage lösen > vs. < zukünftige Probleme schnell und elegant lösen

##### Learnings:
- XP ist eine gute Idee; man sollte sich aber nicht dogmatisch daran festklammern:
  - Vorausschauendes Entwickeln ist manchmal doch ziemlich praktisch.
  - **Planning Game**:
    - Weil wir keinen On-site Customer hatten, haben wir uns die User Stories selbst ausgedacht und mit dem Kunden nur noch angepasst, falls nötig.
    - Wir haben uns anfangs stark verschätzt, sind aber mit der Zeit präzise geworden.
    - Für die Schätzung: Finger statt Zahlenkarten/Papier.
    - Für das Kundentreffen haben wir zusätzlich Karteikarten angefertigt, die auch gut angekommen sind.
  - **Pair Programming** ist gut, aber manchmal unnötig oder aus zeitlichen Gründen nicht möglich.
  - **On-site Customer** kann man nur umsetzen, wenn der Kunde nichts Besseres zu tun hat...

##### Vorschlag für die beiden Schwerpunktthemen:
- Planning Game (Pflicht)
- Anwesenheit der Entwickler/innen

---

## Konsequenzen der vorgenommenen Anpassungen (im System und im Prozess)

 Mussten größere Refactorings/Reengineerings durchgeführt werden? Wie viel
 Zeit habt ihr fürs Verstehen, Implementieren, Diskutieren etc. benötigt? Wie
 habt ihr Erfahrung und Wissen ausgetauscht? Wie leicht oder schwer war es mit
 dem bestehenden System zu arbeiten? Was waren die größten Probleme mit
 vorhandenen Altsystemen/Bibliotheken/Frameworks? Wie habt ihr Probleme gelöst
 (Werkzeuge, Vorgehensweisen, etc.)?

### Notizen:
#### Mussten größere Refactorings/Reengineerings durchgeführt werden?
- 


#### Wie viel Zeit habt ihr fürs Verstehen, Implementieren, Diskutieren etc. benötigt?



#### Wie habt ihr Erfahrung und Wissen ausgetauscht?



#### Wie leicht oder schwer war es mit dem bestehenden System zu arbeiten? Was waren die größten Probleme mit vorhandenen Altsystemen/Bibliotheken/Frameworks? Wie habt ihr Probleme gelöst (Werkzeuge, Vorgehensweisen, etc.)?




---

## Metriken und Projektverlauf

 Gebt uns einen Überblick über den Stand des Projekts anhand von relevanten
 Prozess- und Softwaremetriken, mindestens aber die Anzahl der Tests, die
 zugehörige Testabdeckung, und die investierte Zeit.
 Skizziert uns den zeitlichen Verlauf des Projektes mit Hilfe eines
 Zeitstrahls. Wann wurden welche User Stories umgesetzt? Was wird als nächstes
 entwickelt? Wie integrierte sich das Projekt ins Studium?

### Notizen:
#### Stand des Projekts anhand von relevanten Prozess- und Softwaremetriken
- Anzahl der Tests: 
  - Zugehörige Testabdeckung:
- Investierte Zeit:

#### Zeitlicher Verlauf des Projektes (Zeitstrahl):
- Wann wurden welche User Stories umgesetzt? 
- Was wird als nächstes entwickelt? 



#### Wie integrierte sich das Projekt ins Studium?


---

## Zusammenfassende Bewertung des Projekts

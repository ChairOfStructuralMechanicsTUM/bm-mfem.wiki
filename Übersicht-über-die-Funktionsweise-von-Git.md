# Struktur
Git kümmert sich um die Versionierung von Dateien und speichert neben ihrem Inhalt auch alle bisherigen Änderungen. Die versionierten Dateien liegen in einem sogenannten Repository. Es gibt ein *Remote Repository* auf github.com und ein *Local Repository* auf dem eigenen Rechner. Werden Dateien verändert, werden sie aber nicht sofort im lokalen Repository verändert, sondern nur in der *Sandbox*. Das bedeutet, dass alle Änderungen, die in der Sandbox vorgenommen wurden, zuerst ins lokale Repository übertragen werden müssen, bevor sie im Repository auf github.com veröffentlicht werden können. Umgekehrt müssen alle Änderungen am öffentlichen Repository in die Sandbox übernommen werden, wenn mit dem neuesten Stand gearbeitet werden soll.

![](https://syncandshare.lrz.de/dl/fiSW2Hcx3vp37ZmGraDZvJ8r/git.png)

# Grundbegriffe
* `commit` speichert die Änderungen aus der Sandbox im lokalen Repository
* `push` veröffentlicht den Stand des lokalen Repositorys und läd alle neuen Commits auf github.com hoch
* `fetch` läd den aktuellen Stand des Repositorys von github.com in das lokale Repository
* `pull` läd den aktuellen Stand des öffentlichen Repositorys direkt in die Sandbox
* `add` fügt eine nicht versionierte Datei zu Git hinzu
* *Branches* werden benutzt, um Änderungen am Code vorzunehmen, ohne den Stand im Hauptzweig (master branch) zu beeinträchtigen. Ist die Arbeit an einem Brach beendet, können alle Änderungen mit `merge` in den Hauptzweig eingefügt werden.

# Allgemeines
* Nach jedem Arbeitsschritt sollte der Stand committed werden. Dies kann bei späterer Fehlersuche helfen, weil der Stand jedes einzelnen Commits gespeichert ist.
* Für jedes neue Feature oder jeden Bugfix sollte ein eigener Branch erstellt werden.
* Sobald ein Feature fertig ist, sollte ein Pull Request erstellt werden, um das Feature für Alle verfügbar zu machen.
* Nicht mehr genutzte Branches sollten gelöscht werden.

# Branches in Matlab
Soll an einem Branch weitergearbeitet werden, der noch nicht im lokalen Repository existiert, müssen folgende Schritte durchgeführt werden:
* Einen *Fetch* durchführen, um den neuesten Stand des Repositorys zu bekommen.
* Im Menü *Source Control* auf *Branches* klicken.
* Den Remote Branch aus dem Drop-Down-Menü auswählen. Die Remote Branches sind durch *refs/remotes/origin/* gekennzeichnet.
* Auf den aktuellen Commit klicken.
* Unter *Name* den Namen eingeben und auf *Create* klicken. Der neue Branch ist nun auch lokal verfügbar, zu erkennen an dem grün hinterlegten Namen in der Baumstruktur.
* Den neu erstellten Branch aus dem Drop-Down-Menü auswählen und mit einem Klick auf *Switch* aktivieren.

Um zu erfahren, auf welchen Remote Branch gepusht wird, kann man sich den Status unter *Source Control -> View Details* anzeigen lassen. Unter *Git information* steht unter *Current branch* der aktivierte lokale Branch. In der letzten Zeile werden der Status und die Unterschiede zum Remote Repository angezeit (z.B. *Coincident with /origin/master*). Wichtig: der aktuelle Stand wird nur nach einem *Fetch* angezeigt.


# Workflow
Bei neuen Features und Änderungen sollte nach dem [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow) vorgegangen werden. Ein kompletter Workflow mit der Versionsverwaltung von Matlab sieht so aus:
1. Unter *Source Control -> Branches* einen neuen Branch erstellen. Als *Source* den gewünschten Stand auswählen und einen aussagekräftigen Namen eingeben. Nach der Erstellung unter *Branches* den Neuen auswählen und mit *Switch* aktivieren. Das Fenster kann nun geschlossen werden und alle weiteren Änderungen laufen unter dem neuen Branch.  
Soll an einem schon existierenden Remote Branch gearbeitet werden, muss zuerst in Matlab ein lokaler Branch auf Basis des Remote Branch erstellt werden. Dazu sucht man sich im Dropdown-Menü den gewünschten Branch (beginnend mit *refs/remotes/origin/*) und klickt auf den neuesten Commit. Unter *Name* kann jetzt der Name des lokalen Branchs eingegeben werden. Nach einem Klick auf *Create* ist der Branch lokal verfügbar und mit dem Remote Branch verknüpft (ob Alles geklappt hat, kann man unter *Source Control -> View Details* überprüfen).
2. Neues Feature implementieren. Wichtig: neue Dateien müssen mit *Souce Control -> Add to Git* hinzugefügt werden.
3. Änderungen ins lokale Repository speichern. Unter *Source Control -> View and Commit changes* die zu speichernden Dateien auswählen und einen Kommentar eingeben. Ein Klick auf *Commit* speichert den neuen Stand.
4. *Source Control -> Push* veröffentlicht alle Änderungen auf github.com
5. Wenn das Feature komplett ist und alle Änderungen ins öffentliche Repository gepusht wurden, kann auf github.com ein *Pull request* erstellt werden. Wird dieser von einem Administrator freigegeben, werden die Änderungen in den Master-Branch gespeichert und der Zweig kann gelöscht werden. In Matlab muss nun auch wieder der Master-Branch aktiviert werden.
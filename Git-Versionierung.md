# Git hinzufügen

Jetzt, da ein Frontend- und ein Backend-Projekt initial eingerichtet ist, sollte (spätestens) die Versionierung weiterer Änderungen eingerichtet werden.

> Die Server sollten nicht im Hintergrund laufen.

## Eclipse nutzen

![Git-Repository zum Teilen verwenden](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/add-git-to-project.png)

![Git-Repository zum Teilen verwenden](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/share-project.png)

* Rechtsklick auf das gewünschte Projekt und unter **Teams** > Share Project auswählen.

### Lokales Repository anlegen

* Create... wählen

  ![Konfigurierungs-Dialog für Git-Repository](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/create-remote.png)

* Namen des Repositories anpassen
  
  ![Dialogfenster für neues Repository](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/create-remote_newRepo.png)

* Finish

### Initial commit

Eclipse stellt eine separate _Perspective_ für die Arbeiten, die mit git vorgenommen werden.
* In der rechten oberen Ecke von Eclipse eine neue Perspective öffnen.
  
  ![Toolbar - Open Perspective](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/open-perspective.png)

* Git auswählen
  
  ![Dialog zum öffnen einer neuen Perspective für Git](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/add-git-perspective.png)

* Nun sollte das Blog-Repository erscheinen und für die initiale Versionierung bereit stehen.

  ![Ansicht der Git-Perspective mit Blog-Repository](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/new-git-Repo.png)

* In Eclipse erfolgen sämtliche commits mit Hilfe des staging-Prozesses. Um alle aktuellen Änderungen zu bestätigen, steht das Doppel-Plus-Zeichen zur Verfügung und _staged_ damit die Änderungen. Als commit-Message geben wir initial commit an.
  
  ![Ansicht der unbestätigten Änderungen](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/git-staging_initial.png)

  ![Ansicht der bestätigten Änderungen](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/initial-commit.png)


## Remote-Projekt anlegen 

Bevor wir den initial commit ausführen legen wir das Remote-Projekt an.
* Unter gitHub.com einloggen
* Neues Projekt/Repository anlegen


## Lokales Repository mit Remote verknüpfen

* Remote-Projekt aufrufen (gitHub / gitLab)
* URL zum Klonen kopieren

  > ssh: Bei Nutzung des ssh-Protokolls ist eine einmalige Konfiguration für die Verbindung erforderlich.<br/>
  >      Dazu werden SSH-Keys zwischen Remote-Server und Entwicklungsrechner ausgetauscht.<br/>
  > https: Für eine https-Verbindung werden Account-Credentials abgefragt.<br/>

* In Eclipse wartet der git-commit noch auf die Ausführung. Wir nutzen die Abkürzung über **Commit and Push...**.
  ![Git-Repository zum Teilen verwenden](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/commit-push_initial.png)
* Die URL aus der Zwischenablage fügen wir nun im Feld URI ein.
  ![Git-Repository zum Teilen verwenden](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Git/commit-push_initial_remote.png)

  > Alle anderen notwendigen Felder füllen sich automatisch aus der angegebenen URI.

* Unsere Credentials können wir in diesem Dialog ebenfalls mit angeben, was die zukünftigen commits erleichtert.
* Abschließend beenden wir den Dialog mit Next > Next > Finish.

  > Unter Umständen muss das lokale git noch ein **pull** und erneutes **push** ausführen, damit die beiden Repositories synchronisiert werden.
# Spring Boot

## Get Started (Eclipse)

Ein neues Projekt über die IDE Eclipse einrichten. Unter der Haube wird der [Spring Boot Initializr](https://spring.io/guides/gs/spring-boot/#scratch) verwendet.

### Was wird benötigt?
* Aktuelles JDK
* JDK 12
* Maven
* Eclipse

    > **Empfehlung: ** Download Eclipse for Java EE Web Developer unter https://www.eclipse.org/downloads/packages/ <br/>
    > Direktlink https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/2019-12/R/eclipse-jee-2019-12-R-win32-x86_64.zip

### Projekt anlegen
* Unter Help > Eclipse Marketplace... **Spring Tools 4**-Plugin installieren. (Ein Neustart der IDE kann erforderlich sein.)
* File > New > New Spring Starter Project öffnen

![Project Setup für Spring Boot](url)
* Project konfigurieren ( Name, Group, Artifact, Package )
* Next klicken
* Spring Boot Version festlegen (hier 2.2.4)
* Dependencies auswählen (hier unter **Template Engine** > Thymeleaf)
* Fertig

Das Projekt wird nun mit Hilfe der Initializr-API eingerichtet und kann nun in der Eclipse Workbench geöffnet werden.


***

> Error:  <br/>
> Sollte im frischen Projekt ein Fehler angezeigt werden, so muss das Maven-Projekt aktualisiert werden.  <br/>
> Der schnellste Weg ist durch Auswahl des Projekts (root) und drücken von **Alt + F5**. Anschließend sollte der Fehler verschwinden.

![Fehler in pom.xml angezeigt](url)

***

* pom.xml öffnen
  Sämtliche Versionen sollten unter dem Properties-Knoten gepflegt werden. Das ermöglicht eine zügige Aktualisierung der verwendeten Artefakte zu einem späteren Zeitpunkt.
* Neuere Java Version verwenden

  Unter `<properties>` >   <br/>
  `          <java.version>` die gewünschte Version eintragen.  <br/>
  > Zum aktuellen Zeitpunkt verwenden wir **12** als letzte stabile Version, welche von maven und spring unterstützt wird.

> Warning:  <br/>
> Sollte eine Warnung angezeigt werden, dass Build Path JRE 12 nicht gefunden wurde, muss das lokale JDK 12 für Eclipse bekannt gemacht werden.  <br/>

![Warnung, dass passende JRE nicht gefunden wurde](url)

<details>
<summary>JRE hinzufügen</summary>

1. S1

![Bild1](url)

2. S2

![Bild1](url)

3. S3

![Bild1](url)


</details>

***

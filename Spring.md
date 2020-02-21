# Spring Boot

[Get Started](#get-started-eclipse)
[Basics](#basics)
[Blog Project](#blog-project)

## Get Started (Eclipse)

Ein neues Projekt über die IDE Eclipse einrichten. Unter der Haube wird der [Spring Boot Initializr](https://spring.io/guides/gs/spring-boot/#scratch) verwendet.

### Was wird benötigt?
* Aktuelles JDK
* JDK 12
* Maven
* Eclipse

    > **Empfehlung:** Download Eclipse for Java EE Web Developer unter https://www.eclipse.org/downloads/packages/ <br/>
    >  <br/>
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

## Basics
Erste Schritte, um eine Spring Boot Application zu starten.
Zunächst legen wir uns in unserer Beispiel-Application _*Blog*_ ein neues Package _welcome_ an, welches die Aufgabe hat, alle Elemente zu bündeln, die mit der Landing-Page in Verbindung stehen.

**package-info.java**
```java
/**
 * Provides all elements that are necassary for support of welcome landing page.
 */
package de.tutorialmicroservices.blog.welcome;
```

> **Grundlagen der Package-Struktur:** <br/>
> Grundsätzlich gibt es zwei Varianten, wie man Java-Code sinnvoll organisieren kann. Zum Einen könnte eine _technisch_ 
> orientierte Strukturierung verwendet werden, um ähnliche geschichtete Funktionalität zusammenzufassen. Bei Verwendung des klassischen MVC-(oder MVVM-)Pattern könnte man also alle Models in einem Package zusammenfassen, alle Views in einem weiteren und die Controller in einem anderen. <br/>
> <br/>
> Alternativ kann der Code _fachlich strukturiert_ werden (Domain-Driven-Design). In diesem Fall werden fachliche Ketten innerhalb eines Packages gebündelt. So landen beispielsweise die Models, Views und Controller zum Anzeigen der Startseite in einem gemeinsamen Package. Insbesondere im Kontext von Microservices empfiehlt sich dieses vorgehen, da alle Elemente, die zur Erfüllung einer spezifischen Aufgabe erforderlich sind, beisammen liegen. Eine fachliche Strukturierung ist essentiell, um einen hohen Grad an Wiederverwendbarkeit zu erreichen.
> Außerdem sind die technische Ausrichtung einer Klasse oftmals durch konventionelle Namensgebung zu erkennen (Welcome**Controller**). Eine zusätzliche Markierung über die Packagenames ist daher wenig Nutzbringend.


### Was macht Spring Boot?

## Blog Project
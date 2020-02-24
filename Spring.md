# Spring Boot

* [Get Started](#get-started-eclipse)
* [Basics](#basics)
* [Blog Project](#blog-project)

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

![Project Setup für Spring Boot](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject.png)

* Projekt konfigurieren ( Name, Group, Artifact, Package )
* Next klicken
* Spring Boot Version festlegen (hier 2.2.4)
* Dependencies auswählen (hier unter **Template Engine** > Thymeleaf)
![Dependencies für Spring Boot Projekt](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_dependencies.png)
* Fertig

Das Projekt wird nun mit Hilfe der Initializr-API eingerichtet und kann nun in der Eclipse Workbench geöffnet werden.

***

> Error:  <br/>
> Sollte im frischen Projekt ein Fehler angezeigt werden, so muss das Maven-Projekt aktualisiert werden.  <br/>
> Der schnellste Weg ist durch Auswahl des Projekts (root) und drücken von **Alt + F5**. Anschließend sollte der Fehler verschwinden.

![Fehler in pom.xml angezeigt](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened.png)

***

* pom.xml öffnen
  Sämtliche Versionen sollten unter dem Properties-Knoten gepflegt werden. Das ermöglicht eine zügige Aktualisierung der verwendeten Artefakte zu einem späteren Zeitpunkt.
* Neuere Java Version verwenden

  Unter `<properties>` >   <br/>
  `          <java.version>` die gewünschte Version eintragen.  <br/>
  > Zum aktuellen Zeitpunkt verwenden wir **12** als letzte stabile Version, welche von maven und spring unterstützt wird.

> Warning:  <br/>
> Sollte eine Warnung angezeigt werden, dass Build Path JRE 12 nicht gefunden wurde, muss das lokale JDK 12 für Eclipse bekannt gemacht werden.  <br/>

![Warnung, dass passende JRE nicht gefunden wurde](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened_jre-warning.png)

<details>
<summary>JRE hinzufügen</summary>

1. Der schnellste Weg unter Eclipse geht über **Quick Fix** (Rechtsklick auf Warnung).

![Quick Fix für JRE-Warning auswählen](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened_jre-warning_QuickFix.png)

2. Eclipse bietet je nach Fehler oder Warnung gängige Behebungsmöglichkeiten. In diesem Fall reicht ein Klick auf **Finish* um die Projekt-Einstellungen editieren zu können.

![Quick Fix Auswahl](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened_jre-warning_QuickFix_2.png)

3. Üblicherweise dürfte die Warnung angezeigt werden, weil kein eindeutig kompatibles JRE gefunden wurde.

![Execution Environments aufgelistet](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened_jre-warning_QuickFix_jre-undetected.png)

4. Da uns nur unser Standard-JDK angezeigt wird, müssen wir die spezifizierte JDK 12 in Eclipse "installieren". Dazu wählen wir im linken Tree-Menü _Installed JREs_ aus und klicken dann auf **Add...**

![Installierte JRE´s](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened_jre-warning_QuickFix_installed-JRE.png)

5. Im nächsten Dialog wählen wir **Standard VM**.

![Add JRE Auswahlfenster](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened_jre-warning_QuickFix_installed-JRE_Add.png)

6. Und geben dann den Pfad zu unserem lokalen JDK 12 Verzeichnis an. Mit **Finish** ist fortan das JDK 12 auch in Eclipse verfügbar.

![JRE Definition Dialog](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened_jre-warning_QuickFix_installed-JRE_Add_JRE12.png)

7. Jetzt können wir wieder zurück zu _Execution Environments_ wechseln und sehen für unsere JavaSE-12 Environement unsere hinzugefügte jdk-12. Eclipse signalisiert uns dazu auch eine perfekte Übereinstimmung. Mit Bestätigung unserer Auswahl verschwindet unsere Warnung.

![Auswahl jdk-12 als kompatible JRE](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Setup/newSpringStarterProject_opened_jre-warning_QuickFix_choose_JRE12.png)


</details>

***

## Basics
Erste Schritte, um eine Spring Boot Application zu starten.

### Willkommens-Seite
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

Nun fügen wir unseren ersten Spring-Controller hinzu.

**WelcomeController.java**
```java
package de.tutorialmicroservices.blog.welcome;

import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.bind.annotation.RequestMapping;

@RestController
public class WelcomeController {

	@RequestMapping("/")
	public String index() {
		return "Greetings from Spring Boot!";
	}

}
```

Damit die importierten Annotations genutzt werden können muss das Artefakt in der pom.xml hinzugefügt werden.

```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
```

**BlogApplication.java**
```java
package de.tutorialmicroservices.blog;

import java.util.Arrays;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class BlogApplication {

	public static void main(String[] args) {
		SpringApplication.run(BlogApplication.class, args);
	}
        
        /**
	 * Prints out all beans found within the application context.
	 * 
	 * @param ctx	The application context holding the run configuration.
	 * @return	The cli-runner that prints beans from given {@link ctx}. 
	 */
	@Bean
	public CommandLineRunner printAllBeans(ApplicationContext ctx) {
		return args -> {

			System.out.println("Beans provided by Spring Boot Application:");

			var beanNames = ctx.getBeanDefinitionNames();
			
			Arrays.stream(beanNames).sorted().forEach(System.out::println);
		};
	}
}

```

Nun kann unsere triviale Spring Boot App gestartet werden.
* Rechtsklick auf das Projekt > Run As > Spring Boot App

![Screenshot mit Maven - Spring Boot Run](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Basics/Basics_run-Spring-Boot-App.png)

![Console Output von Spring Boot Run](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Basics/Basics_run-Spring-Boot-App_consoleOutput.png)

Das Spring Plugin, welches wir installiert haben, liefert uns auch ein nützliches Fenster-Element für unsere IDE. <br/>
Dieses aktivieren wir über Window > Show View > Other. <br/>
Innerhalb des Auswahlfensters ganz hinunter scrollen zum Knoten "Other". Durch ausklappen des Knotens zeigt sich der View Boot Dashboard, welchen wir auswählen.

![Boot Dashboard](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Basics/Basics_Boot-Dashboard.png)

Da wir den Server per Kommandozeile gestartet haben, sollte in dem Boot Dashboard ein grüner Pfeil vor Blog angezeigt sein und dahinter der Default-Port [8080] stehen. Das Dashboard bietet uns fortan einen komfortablen Weg, um unsere Spring-Application zu steuern. <br/>
Solange der Server läuft, können wir unsere Web-Application aufrufen:

* http://localhost:8080/
* Im Browser sollte dann _Greetings from Spring Boot!_ erscheinen.

    > Die Ausgabe haben wir im **WelcomeController** in der **_index_**-Methode definiert.

### Test what you do!

Je trivialer eine Anwendung scheint, um so lieber verzichtet man auf Dokumentation und Test. Es empfiehlt sich allerdings, gute Gewohnheiten aufzubauen, die bestenfalls automatisch in Fleisch und Blut über gehen. Erfahrungsgemäß ist dort, wo eine Dokumentation am Anfang fehlt, auch am Ende keine. Ähnliches gilt für Tests. Hat man erst einmal einen gewissen Funktionsumfang ohne Testabdeckung, ist die Wahrscheinlichkeit groß Test-Lücken beizubehalten. Und ehrlicherweise macht es nicht besonders viel Spaß am Ende einer Entwicklungsphase haufenweise Tests zu schreiben. <br/> 
Ein einfacher Lösungsansatz: Notwendiges vorab erledigen. <br/>
Im Bezug auf Tests landen wir damit im Test-Driven-Development. Also erstellen wir nun einen Test, der die erwarteten Ergebnisse für unsere Willkommensseite definiert.

**BlogApplicationTests.java**
```java
package de.tutorialmicroservices.blog;

import static org.hamcrest.Matchers.equalTo;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import org.junit.jupiter.api.Test;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.request.MockMvcRequestBuilders;

@SpringBootTest
@AutoConfigureMockMvc
class BlogApplicationTests {
	/**
	 * The welcome text that should be returned on index page.
	 */
	private static final String WELCOME_TEXT = "Willkommen im Microservices-Tutorial!";
	
	/**
	 * A mock to perform server requests.
	 */
	@Autowired
	private MockMvc mvc;

	/**
	 * Performs a request for the root index page and checks if a successful
	 * response is given where we are greeted with the welcome text of
	 * {@link WELCOME_TEXT}.
	 * 
	 * @throws Exception
	 */
	@Test
	public void getGreetingText() throws Exception {
		mvc.perform(MockMvcRequestBuilders.get("/").accept(MediaType.APPLICATION_JSON)).andExpect(status().isOk())
				.andExpect(content().string(equalTo(WELCOME_TEXT)));
	}
}

```
* Run BlogApplicationTests.java as JUnit Test
    > **Hinweis:** Unter Nutzung von Maven werden alle im Projekt definierten Tests in der Test-Phase automatisiert ausgeführt.

![Fehlgeschlagener Test der Willkommens-Seite](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Basics/Basics_TestFail.png)

Da wir einen anderen Text erwarten, als wir zuvor im WelcomeController realisiert haben, schlägt unser Test erwartungsgemäß fehl. Das sollte der Regelfall bei der testgetriebenen Entwicklung sein und kann den Fortschritt der Entwicklung indizieren. <br/>
Passen wir nun in unserem Controller die Realisierung entsprechend den Vorgaben an, so haben wir unseren ersten einfachen Test bei den nächsten Ausführungen bestanden.

![Erfolgreicher Test der Willkommens-Seite](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Spring/Basics/Basics_TestSucceed.png)

### Was macht Spring Boot?

## Blog Project
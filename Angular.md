# Angular Frontend für unsere Blog-Web-Application

* [Get Started](#get-started-eclipse)
* [Blog Project](#blog-project)

## Get Started (Eclipse)

Ein neues Projekt über die IDE Eclipse einrichten. 

### Was wird benötigt?
* Spring Project -> Blog
* Schritte aus der Anleitung zum Einrichten einer Spring-Boot-Application

    > evtl. muss Node.JS auf dem System installiert werden.

### Projekt anlegen
* Unter Help > Eclipse Marketplace... **Spring Tools 4**-Plugin installieren. (Ein Neustart der IDE kann erforderlich sein.)

  ![Plugin für Angular CLI](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/angular-plugin.png)

* File > New > New Project öffnen

  ![Project Setup für Angular Frontend](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/newProject_angular.png)

* Projekt konfigurieren 

  ![Einstellungen für Angular Frontend Projekt](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/newProject_angular_setup.png)

* Finish klicken

* Einige Zeit warten, bis der Node Package Manager alles installiert hat.

  ![Running npm install](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/newProject_angular_setup-running.png)

* Im Rahmen des Installationsverfahrens werden unter dem Frontend-Projekt weitere Ordner angelegt (e2e, src) und die default node-modules gefüllt.

  ![Generiertes Projekt für Angular Frontend](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/newProject_angular_setup-finished.png)

* Starten der Web-Application erfolgt über Rechtsklick auf das Projekt > **Run as** > Angular Web Application.

  ![Starten der Angular-Web-Application](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/run_angular-web-application.png)

* Solange der Frontend-Server nun läuft können wir unsere Seite unter http://localhost:4200 erreichen. Ohne weitere Änderungen sehen wir die Webseite, wie unter `app.component.html` vordefiniert.

  ![Starten der Angular-Web-Application](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/default_localhost.png)

## Blog Project verknüpfen

Im folgenden wollen wir das aufgesetzte Frontend-Projekt nutzen, um die Visualisierung unseres Backend-Projekts zu übernehmen.

* Passen wir `app.component.html` an, um unser gewünschtes Grundgerüst zu erhalten. Änderungen können live verfolgt werden, solange unser Frontend-Server-Prozess läuft. Das kann in Eclipse direkt passieren:

  ![Live-Edit von HTML in Eclipse](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/angular-live-edit.png)

    > Parallel oder alternativ können die Änderungen auch im geöffneten Browser deines Vertrauens nachverfolgt, bzw. auf diversen Browser-Instanzen getestet werden.

* Wir entfernen nun alles, außer den `style` Bereich, sowie die beiden `div`-Container _toolbar_ und _content_. Innerhalb des Contents lassen wir nur den ersten inneren `div`-Container "Highlight Card" übrig.

  ![Grundgerüst mit Toolbar](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/angular-edit-raw.png)

In unserer Toolbar wollen wir nun den Willkommenstext aus unserem Backend anzeigen lassen.

* In **app.component.html** ersetzen wir `<span>Welcome</span>`  daher mit `<span>{{ title }}</span>`
* Sinnvollerweise passen wir auch unsere Highlight Card im Content-Bereich an => `<span>App is running!</span>`

    > Der Titel wird nun aus dem TypeScript-Code ausgelesen und sowohl in der Toolbar, als auch im Browserfenster verwendet.

* In **app.component.ts** verändern wir die AppComponent Klasse daher wie folgt:
   Alt:
   ```typescript
      export class AppComponent {
        title = 'Blog-FE';
      }
   ```
   Neu:
   ```typescript
     import { Component } from '@angular/core';
     import { HttpClient } from '@angular/common/http';

     @Component({
       selector: 'app-root',
       templateUrl: './app.component.html',
       styleUrls: ['./app.component.css']
     })
     export class AppComponent {
       title: string;

       constructor(private http: HttpClient) {
         this.http.get('http://localhost:8080', { responseType: 'text' }).subscribe(data => {
           console.log('data received: ');
           console.log(data);
           this.title = data;
         });
      }
    }

   ```

* Der HttpClient wird dem Konstruktor als Parameter übergeben. Damit dies auch wie erwartet passiert, muss das Modul in `app.module.ts` importiert werden.

  ```typescript
  import { BrowserModule } from '@angular/platform-browser';
  import { HttpClientModule } from '@angular/common/http';
  import { NgModule } from '@angular/core';

  import { AppComponent } from './app.component';

  @NgModule({
    declarations: [
      AppComponent
    ],
    imports: [
      BrowserModule,
      HttpClientModule
    ],
    providers: [],
    bootstrap: [AppComponent]
  })
  export class AppModule { }
  ```
* Jetzt wird der Willkommensgruß aus dem Backend abgerufen und innerhalb der Toolbar angezeigt.

  ![Willkommen aus dem Backend](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/angular-edit-blog-welcome.png)

   > Enable Cross Origin Requests (CORS) <br/>
   > <br/>
   >  ![CORS-Fehler](https://github.com/MarkBroerkens/Tutorial_Microservices/blob/master/Resources/Angular/cors-error.png) <br/>
   ><br/>
   > Dazu muss im Backend unserer _index_-Methode die Annotation `@CrossOrigin(origins = "http://localhost:4200")` inklusive <br/> 
   > ihrer import-Funktion `import org.springframework.web.bind.annotation.CrossOrigin;` hinzugefügt und der Backend-Server <br/> 
   > neu gestartet werden. <br/>
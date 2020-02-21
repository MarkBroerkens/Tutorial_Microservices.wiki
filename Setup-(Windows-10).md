Im Folgenden findet ihr Anleitungen zum Einrichten einer Entwicklungsumgebung unter Windows 10. <br/>
Für die Konsolenbefehle ist die [git Bash](#git) zu empfehlen. Alle Anleitungen wurden in dieser durchgeführt.


## Get Started

<details>
<summary>Installation OpenShift</summary>

* https://developers.redhat.com/products/codeready-containers
* Registrierung
* Download for local machine (preconfigured container)
* extract to disk
* add PATH to environment variable
* use doc.pdf to get started

* `crc setup`
* allow admin 
    > On Error-Output
    > level=error msg="Unable to perform Hyper-V administrative commands. Please make sure to re-login or reboot your system"
    > add user-account to Hyper-V admin group (Computerverwaltung - Gruppen)
    > Hinweis: VPN Verbindung wird benötigt, wenn der Account in einer Remote-Domäne liegt.
* restart
* `crc setup` (success)


* download pull-secret.txt from redhat (https://cloud.redhat.com/openshift/install/crc/installer-provisioned)
* `crc start -p ~/Downloads/pull-secret.txt`
* allow network changes (add DNS-Server)

* `crc status` (ensure running)
* add "C:\Users\[username]\.crc\bin" to Path environement variable
* `crc console`
* allow unsafe certificate (browser opened)
* login "kubeadmin" with credentials from outputted info-log

    > Alternative:
    > `oc login -u _developer_ -p _developer_ https://api.crc.testing:6443 --insecure-skip-tls-verify`
    > `oc login -u _kubeadmin_ -p _outputted-Password_ https://api.crc.testing:6443 --insecure-skip-tls-verify`


    > Hinweis: `crc console --credentials` gibt die Zugangsdaten für den OpenShift-Server aus.

* `oc scale --replicas=1 statefulset --all -n openshift-monitoring; oc scale --replicas=1 deployment --all -n openshift-monitoring` startet Monitoring

</details>

<details>
<summary>Installation Docker</summary>

##### Docker

*  https://hub.docker.com/?overlay=onboarding
*  Direktlink: https://download.docker.com/win/stable/Docker%20Desktop%20Installer.exe
*  Use Linux-Containers
*  Enable "Windows Features aktivieren"
*  System-Neustart durchführen

    > **Hinweis:** Docker erfordert Hyper-V <br>
                   Aktivieren unter "Systemsteuerung" > ("Programme" >) "Programme und Features" > "Windows Features aktivieren oder deaktivieren" (in der Navigationsleiste links). 


</details>

<details>
<summary>Installation Git</summary>

##### Git
* https://gitforwindows.org
* Direktlink: https://github.com/git-for-windows/git/releases/download/v2.25.0.windows.1/Git-2.25.0-64-bit.exe

    > **Hinweis:** Git sollte durch die Docker-Installation automatisch mitinstalliert sein.<br>
                   `git --version` gibt die aktuelle Version aus, sofern die Installation erfolgreich war.


</details>

<details>
<summary>Installation Node.js</summary>

##### Node.js

* https://nodejs.org/en/download/
* Direktlink: https://nodejs.org/dist/v12.15.0/node-v12.15.0-x64.msi

    > `npm --version` zum testen, ob Installation erfolgreich war
    > ggf. muss ein neues Terminal nach der Installation geöffnet werden.
    
</details>

<details>
<summary>Installation JDK</summary>

##### JDK

* https://adoptopenjdk.net/?variant=openjdk13&jvmVariant=hotspot
* https://openjdk.java.net/install/
* https://www.oracle.com/technetwork/java/javase/downloads/index.html
* Direktlink: https://github.com/AdoptOpenJDK/openjdk13-binaries/releases/download/jdk-13.0.2%2B8/OpenJDK13U-jdk_x64_windows_hotspot_13.0.2_8.msi

    > `java -version` zum testen, ob Installation erfolgreich war
    > ggf. muss ein neues Terminal nach der Installation geöffnet werden. 

        
* Im Setup, wenn verfügbar Systemvariable "JAVA_HOME" setzen lassen
* Pfad manuell zu Umgebungsvariable hinzufügen:
    * Systemsteuerung\System und Sicherheit\System - *Erweiterte Systemeinstellungen* öffnen
    * *Umgebungsvariablen* öffnen
    * Unter Systemvariablen *Neu...* anlegen
        > ```
        > Variable = JAVA_HOME
        > Wert = Pfad zum installierten JDK
        > ```
    
    > `echo $JAVA_HOME` sollte den Pfad zur JDK ausgeben.

</details>

<details>
<summary>Installation Maven</summary>

##### Maven 

* https://maven.apache.org/download.cgi
* Direktlink: http://apache.mirror.digionline.de/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.zip

    > `mvn -v` zum testen, ob Installation erfolgreich war
    > ggf. muss ein neues Terminal nach der Installation geöffnet werden.

* Pfad zu Umgebungsvariable hinzufügen:
    * Systemsteuerung\System und Sicherheit\System - *Erweiterte Systemeinstellungen* öffnen
    * *Umgebungsvariablen* öffnen
    * Unter Systemvariablen *Neu...* anlegen
        > ```
        > Variable = MAVEN_HOME
        > Wert = Pfad zum installierten Maven-Root-Verzeichnis
        > ```
    * Unter Benutzervariablen *Path* öffnen 
    * *Neu*en Wert anlegen
        > ```
        > Wert = %MAVEN_HOME%\bin


</details>
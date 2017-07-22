## 1. Inhaltsverzeichnis

- [1. Inhaltsverzeichnis](#1-inhaltsverzeichnis)
- [2. Projektübersicht](#2-projektübersicht)
   - [2.1. Was ist TueGutes?](#21-was-ist-tuegutes)	
   - [2.2. Motivation und Ziele](#22-motivation-und-ziele)	
   - [2.3. Benutzergruppen](#23-benutzergruppen)	
- [3. Überblick über die Funktionalitäten](#3-%C3%9Cberblick-%C3%BCber-die-funktionalit%C3%A4ten)
   - [3.1. Allgemeiner Ablauf](#31-allgemeiner-ablauf)
   - [3.2. Registrierung & Login](#32-registrierung--login)
      - [3.2.1. Registrierung ohne einen Facebook-Account](#321-registrierung-ohne-einen-facebook-account)
      - [3.2.2. Registrierung über einen Facebook-Account](#322-registrierung-über-einen-facebook-account)
      - [3.2.3. Passwort vergessen](#333-passwort-vergessen)
   - [3.3. Das Nutzerprofil](#33-das-nutzerprofil)
      - [3.3.1. Sichtbarkeitseinstellungen](#331-sichtbarkeitseinstellungen)
      - [3.3.2. Profildaten bearbeiten](#332-profildaten-bearbeiten)
      - [3.3.3. Profil löschen](#333-profil-löschen)
   - [3.4. Gute Taten](#34-gute-taten)
      - [3.4.1. Eine gute Tat erstellen](#341-eine-gute-tat-erstellen)
      - [3.4.2. Bewerbung auf eine gute Tat](#342-bewerbung-auf-eine-gute-tat)
      - [3.4.3. Einen Kommentar zu einer guten Tat hinzufügen](#343-einen-kommentar-zu-einer-guten-tat-hinzufügen)
      - [3.4.4. Gute Tat schließen](#344-gute-tat-schließen)
   - [3.5. Allgemeine Funktionen](#35-allgemeine-funktionen)
      - [3.5.1. Suchfunktion](#351-suchfunktion)
      - [3.5.2. Kontaktformular](#352-kontaktformular)
- [4. Umsetzung und Implementierung](#4-umsetzung-und-implementierung)
   - [4.1. ACCESS](#41-access)	
   - [4.2. OpenStreetMap](#42-openstreetmap)
   - [4.3. Responsive Design](#43-responsive-design)
   - [4.4. Autovervollständigung der Straßennamen](#44-autovervollständigung-der-straßennamen)
   - [4.5. SocialMedia-Anbindung](#45-socialmedia-anbindung)
- [5. Installationsanleitung](#5-installationsanleitung)	
   - [5.1. Einleitung](#51-einleitung)	   
   - [5.2. Programmierrichtlinien](#52-programmierrichtlinien)	
   - [5.3. Grundaufbau und Programmiersprachen](#53-grundaufbau-und-programmiersprachen)	
      - [5.3.1. Grundaufbau](#531-grundaufbau)
      - [5.3.2. Programmiersprachen](#532-programmiersprachen)
   - [5.4. Prozessdokumentation: Einrichten von Redmine](#54-prozessdokumentation-einrichten-von-redmine)
   - [5.5. Versionsverwaltung: Einrichten von Git](#55-versionsverwaltung-einrichten-von-git)
   - [5.6. Datenbankmigration: Einrichten von Phinx](#56-datenbankmigration-einrichten-von-phinx)
   - [5.7. Konfiguration von Jenkins Jobs](#57-konfiguration-von-jenkins-jobs)
      - [5.7.1. Bedingungen](#571-bedingungen)
      - [5.7.2. Beispiel Entwicklersystem](#572-beispiel-entwicklersystem)
      - [5.7.3. Hinzufügen von weiteren Buildschritten](#573-hinzufügen-von-weiteren-buildschritten)
      - [5.7.4. Erstellen eines Jenkins Benutzers](#574-erstellen-eines-jenkins-benutzers)
- [6. Qualitätssicherung](#6-qualitätssicherung)
   - [6.1. Redmine](#61-redmine)
      - [6.1.1. Planung und Management](#611-planung-und-management)
      - [6.1.2. Issue-Tracking-System](#612-issue-tracking-system)
      - [6.1.3. Wiki und Forum](#613-wiki-und-forum)
      - [6.1.4. Repository](#614-repository)
      - [6.1.5. Berechtigungen](#615-berechtigungen)
   - [6.2. Jenkins](#62-jenkins)
      - [6.2.1. Motivation](#621-motivation)
      - [6.2.2. Struktur des Repositories](#622-struktur-des-repositories)
      - [6.2.3. Auslösen von Builds](#623-auslösen-von-builds)
   - [6.3. Git-Nutzung](#63-git-nutzung)
      - [6.3.1. Git Hooks](#631-git-hooks)
   - [6.4. Übergreifende Recherchearbeit](#64-%C3%9Cbergreifende-recherchearbeit)
   - [6.5. Selenium](#65-selenium)
   - [6.6. PHPDoc](#66-phpdoc)
   - [6.7. PHP Unit](#67-php-unit)
   - [6.8. Sicherheit](#68-sicherheit)
   - [6.9. Datenbankmigration](#69-datenbankmigration)
- [7. Fazit und Ausblick](#7-fazit-und-ausblick) 

***


## 2. Projektübersicht
### 2.1. Was ist TueGutes?

TueGutes ist ein Projekt der Hochschule Hannover. Die Idee hinter “TueGutes” ist einfach, den Menschen in deiner Umgebung mit guten Taten zu helfen, wie zum Beispiel im Haushalt zu helfen oder mal für jemanden den Einkauf zu erledigen. Denkbar wäre auch, Helfer für einen Umzug zu gewinnen oder jemanden zu finden, der Nachhilfe in einem bestimmten Thema geben kann. Dies soll durch unsere Website für jeden einfach und schnell möglich sein.
	
### 2.2. Motivation und Ziele	

Stell dir vor...  
du würdest dich heute entschließen, drei fremden Menschen etwas Gutes zu tun. 
Sie sind dir dankbar und helfen jeder wiederum drei Menschen ohne eine Gegenleistung zu erwarten. 
Es nimmt seinen Lauf und nach **nur 12 Tagen** wurde jedem Menschen in Hannover geholfen. 
Damit nicht genug. Die Botschaft verbreitet sich auf der ganzen Welt und nach **nur 21 Tagen** wurde jedem Menschen auf der ganzen Erde etwas Gutes getan. 
Ganz gleich welcher Religion er angehört und welche politische Meinung er vertritt.
Basierend auf dieser Vision entstand das Projekt "Tue Gutes in Hannover". Unser Ziel ist es, eine Internetplattform zu erstellen, auf der “gute Taten” vermittelt werden können. Jeder soll einfach nach Unterstützung fragen können oder anderen Leuten helfen.

### 2.3. Benutzergruppen

Im Betrieb eines sozialen Netzwerkes wie "Tue Gutes in Hannover" fallen neben der Wartung und Pflege der eigentlichen Plattform viele weitere Aufgaben an, die vor allem mit der Betreuung der eigentlichen Benutzer zu tun haben. So müssen beispielsweise – wie in den späteren Kapiteln beschrieben – neben dem Verwalten der Benutzeraccounts zum Beispiel Rechte vergeben, Anfragen beantwortet und gute Taten freigeschaltet werden. Um diese Aufgaben zu koordinieren unterscheiden wir bei TueGutes drei Arten von Nutzern:
- **Normale Nutzer:** Die eigentlichen Nutzer der Seite, die gute Taten erstellen, annehmen und ausführen.
- **Moderatoren:** Nutzer, die sich schon durch viele gute Taten verdient gemacht haben. Moderatoren wird zum Beispiel die Aufgabe anvertraut, gute Taten freizugeben.
- **Administratoren:** Administratoren haben alle Rechte, die auch Moderatoren haben. Vor allem sind sie aber dafür zuständig, Rechte an andere Nutzer zu vergeben und Einstellungen an der Webplattform selbst vorzunehmen.

## 3. Überblick über die Funktionalitäten

### 3.1. Allgemeiner Ablauf

![Allgemeiner Ablauf](http://img30.pixroute.com/i/01696/0qtzphh5qo88_t.jpg)
<img src="http://img30.pixroute.com/i/01696/0qtzphh5qo88_t.jpg" width="400">

### 3.2. Registrierung & Login
#### 3.2.1. Registrierung ohne einen Facebook-Account
#### 3.2.2. Registrierung über einen Facebook-Account
#### 3.2.3. Passwort vergessen
### 3.3. Das Nutzerprofil
#### 3.3.1. Sichtbarkeitseinstellungen
#### 3.3.2. Profildaten bearbeiten
#### 3.3.3. Profil löschen
### 3.4. Gute Taten
#### 3.4.1. Eine gute Tat erstellen
#### 3.4.2. Bewerbung auf eine gute Tat
#### 3.4.3. Einen Kommentar zu einer guten Tat hinzufügen
#### 3.4.4. Gute Tat schließen
### 3.5. Allgemeine Funktionen
#### 3.5.1. Suchfunktion
#### 3.5.2. Kontaktformular
## 4. Umsetzung und Implementierung
### 4.1. ACCESS	
### 4.2. OpenStreetMap
### 4.3. Responsive Design
### 4.4. Autovervollständigung der Straßennamen
### 4.5. SocialMedia-Anbindung
## 5. Installationsanleitung	
### 5.1. Einleitung	
### 5.2. Programmierrichtlinien	
### 5.3. Grundaufbau und Programmiersprachen	
#### 5.3.1. Grundaufbau
#### 5.3.2. Programmiersprachen
### 5.4. Prozessdokumentation: Einrichten von Redmine
### 5.5. Versionsverwaltung: Einrichten von Git
### 5.6. Datenbankmigration: Einrichten von Phinx
### 5.7. Konfiguration von Jenkins Jobs
#### 5.7.1. Bedingungen
#### 5.7.2. Beispiel Entwicklersystem
#### 5.7.3. Hinzufügen von weiteren Buildschritten
#### 5.7.4. Erstellen eines Jenkins Benutzers
## 6. Qualitätssicherung
### 6.1. Redmine
#### 6.1.1. Planung und Management
#### 6.1.2. Issue-Tracking-System
#### 6.1.3. Wiki und Forum
#### 6.1.4. Repository
#### 6.1.5. Berechtigungen
### 6.2. Jenkins
#### 6.2.1. Motivation
#### 6.2.2. Struktur des Repositories
#### 6.2.3. Auslösen von Builds
### 6.3. Git-Nutzung
#### 6.3.1. Git Hooks
### 6.4. Übergreifende Recherchearbeit
### 6.5. Selenium
### 6.6. PHPDoc
### 6.7. PHP Unit
### 6.8. Sicherheit
### 6.9. Datenbankmigration
## 7. Fazit und Ausblick


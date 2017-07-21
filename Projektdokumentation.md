## 1. Inhaltsverzeichnis

- [1. Inhaltsverzeichnis](#1-inhaltsverzeichnis)
- [2. Projektübersicht](#2-projektübersicht)
   - [2.1. Was ist TueGutes?](#21-was-ist-tuegutes)	
   - [2.2. Motivation und Ziele](#22-motivation-und-ziele)	
   - [2.3. Benutzergruppen](#23-benutzergruppen)	
- [3. Überblick über die Funktionalitäten](#3-%C3%9Cberblick-%C3%BCber-die-funktionalit%C3%A4ten)
   - [3.1. Allgemeiner Ablauf](#31-allgemeiner-ablauf)
   - [3.2. Registrierung & Login](#32-registrierung-&-login)
      - [3.2.1. Registrierung ohne einen Facebook-Account](#321-registrierung-ohne-einen-facebook-account)
      - [3.2.2. Registrierung über einen Facebook-Account](#322-registrierung-über-einen-facebook-account)
      - [3.2.3. Passwort vergessen](#333-passwort-vergessen)
   - [3.3. Das Nutzerprofil](#3.3-das-nutzerprofil)
      - [3.3.1. Sichtbarkeitseinstellungen](#3.3.1-sichtbarkeitseinstellungen)
      - [3.3.2. Profildaten bearbeiten](#3.3.2-profildaten-bearbeiten)
      - [3.3.3. Profil löschen](#3.3.3-profil-löschen)
   - [3.4. Gute Taten](#3.4-gute-taten)
      - [3.4.1. Eine gute Tat erstellen](#3.4.1-eine-gute-tat-erstellen)
      - [3.4.2. Bewerbung auf eine gute Tat](#3.4.2-bewerbung-auf-eine-gute-tat)
      - [3.4.3. Einen Kommentar zu einer guten Tat hinzufügen](#3.4.3-einen-kommentar-zu-einer-guten-tat-hinzufügen)
      - [3.4.4. Gute Tat schließen](#3.4.4-gute-tat-abschließen)
   - [3.5. Allgemeine Funktionen](#3.5-allgemeine-funktionen)
      - [3.5.1. Suchfunktion](#3.5.1-suchfunktion)
      - [3.5.2. Kontaktformular](#3.5.2-kontaktformular)
- [4. Umsetzung und Implementierung](#4-umsetzung-und-implementierung)
   - [4.1. ACCESS](#4.1-access)	
   - [4.2. OpenStreetMap](#4.2-openstreetmap)
   - [4.3. Responsive Design](#4.3-responsive-design)
   - [4.4. Autovervollständigung der Straßennamen](#4.4-autovervollständigung-der-straßennamen)
   - [4.5. SocialMedia-Anbindung](#4.5socialmedia-anbindung)
- [5. Installationsanleitung](#5.-installationsanleitung)	
   - [5.1. Einleitung](#5.1-einleitung)	   
   - [5.2. Programmierrichtlinien](#5.2-programmierrichtlinien)	
   - [5.3. Grundaufbau und Programmiersprachen](#5.3-grundaufbau-und-programmierrichtlinien)	
      - [5.3.1. Grundaufbau](#5.3.1-grundaufbau)
      - [5.3.2. Programmiersprachen](#5.3.2-programmiersprachen)
   - [5.4. Prozessdokumentation: Einrichten von Redmine](#5.4-prozessdokumentation:-einrichten-von-redmine)
   - [5.5. Versionsverwaltung: Einrichten von Git](#5.5-versionsverwaltung:-einrichten-von-git)
   - [5.6. Datenbankmigration: Einrichten von Phinx](#5.6-datenbankmigration:-einrichten-von-phinx)
   - [5.7. Konfiguration von Jenkins Jobs](#5.7-konfiguration-von-jenkins-jobs)
      - [5.7.1. Bedingungen](#5.7.1-bedingungen)
      - [5.7.2. Beispiel Entwicklersystem](#5.7.2-beispiel-entwicklersystem)
      - [5.7.3. Hinzufügen von weiteren Buildschritten](#5.7.3-hinzufügen-von-weiteren-buildschritten)
      - [5.7.4. Erstellen eines Jenkins Benutzers](#5.7.4-erstellen-eines-jenkins-benutzers)
- [6. Qualitätssicherung](#6-qualitätssicherung)
   - [6.1. Redmine](#6.1-redmine)
      - [6.1.1. Planung und Management](#6.1.1-planung-und-management)
      - [6.1.2. Issue-Tracking-System](#6.1.2-issue-tracking-system)
      - [6.1.3. Wiki und Forum](#6.1.3-wiki-und-forum)
      - [6.1.4. Repository](#6.1.4-repository)
      - [6.1.5. Berechtigungen](#6.1.5-berechtigungen)
   - [6.2. Jenkins](#6.2-jenkins)
      - [6.2.1. Motivation](#6.2.1-motivation)
      - [6.2.2. Struktur des Repositories](#6.2.2-struktur-des-repositories)
      - [6.2.3. Auslösen von Builds](#6.2.3-auslösen-von-builds)
   - [6.3. Git-Nutzung](#6.3-git-nutzung)
      - [6.3.1. Git Hooks](#6.3.1-git-hooks)
   - [6.4. Übergreifende Recherchearbeit](#6.4-übergreifende-Recherchearbeit)
   - [6.5. Selenium](#6.5-selenium)
   - [6.6. PHPDoc](#6.6-phpdoc)
   - [6.7. PHP Unit](#6.7-php-unit)
   - [6.8. Sicherheit](#6.8-sicherheit)
   - [6.9. Datenbankmigration](#6.9-datenbankmigration)
- [7. Fazit und Ausblick](#7-fazit-und-ausblick) 

***


## 2. Projektübersicht
### 2.1. Was ist TueGutes?	
### 2.2. Motivation und Ziele	
### 2.3. Benutzergruppen	
## 3. Überblick über die Funktionalitäten
### 3.1. Allgemeiner Ablauf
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


# Reqloom Desktop

> Windows-Client fuer datenbankzentriertes Anforderungsmanagement mit Projektvorlagen, Versionierung und spaeterer API-Synchronisation.

![Konzept-Screenshot von Reqloom Desktop](docs/images/reqloom.png)

## Projektstatus

Dieses Repository ist der geplante Startpunkt fuer **Reqloom Desktop**.  
Der Fokus der ersten produktiven Version liegt auf einem ruhigen, gut wartbaren Windows-Client fuer:

- Projektuebersicht
- Projektvorlagen
- Requirements Registry
- Versionierung von Work Items
- Kategorien, Tags und Prioritaeten
- externe Links und Hinweise
- Markdown-Export
- spaetere Synchronisation mit `api.sasd.de/reqloom`

## Technische Leitentscheidungen

- **UI:** WPF
- **Architekturstil:** MVVM
- **Sprache / Plattform:** C# / .NET
- **Erste Datenbankprovider:** SQL Server und MySQL
- **Spaeter moeglich:** SQLite, PostgreSQL, Oracle, Firebird
- **Langfristige Richtung:** Desktop-first, spaeter API-sync-faehig

## Geplanter V0.1-Schnitt

1. Projektuebersicht
2. Projekt anlegen und bearbeiten
3. Projekt aus Template erzeugen
4. Requirement-Registry
5. Requirement anlegen und versionieren
6. Hinweise, Kategorien, Tags und externe Links
7. Markdown-Export
8. Provider-Abstraktion fuer SQL Server und MySQL

## Projektvorlagen

Frueh geplante Vorlagen:

- Windows Desktop C#
- API PHP
- API Node.js
- Web MVC PHP
- Web App React/Node
- Datenbankprojekt
- Testprojekt

Ein Projekt soll spaeter auch selbst wieder als **Template gespeichert** werden koennen.

## Repository-Inhalt

```text
Reqloom.Desktop/
├─ README.md
├─ LICENSE
├─ .gitignore
└─ assets/
   └─ screenshots/
      └─ reqloom-desktop-overview-placeholder.png
```

## Screenshot-Hinweis

Der enthaltene Screenshot ist aktuell ein **konzeptioneller Platzhalter** fuer das Repository.  
Sobald die erste lauffaehige UI steht, sollte er durch einen echten Anwendungsscreenshot ersetzt werden.

## GitHub Description

Die vorgesehene Kurzbeschreibung fuer GitHub steht in [`repo_description_350.txt`](repo_description_350.txt).

## Lizenz

Aktuell ist das Repository mit der **MIT License** vorbereitet.  
Falls spaeter fuer Desktop + API eine staerkere Copyleft-Strategie gewuenscht ist, sollte die Lizenz **vor externen Beiträgen** neu bewertet werden.

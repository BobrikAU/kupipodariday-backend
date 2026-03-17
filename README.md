# KaufSchenkGib API

[Русский](./README.ru.md)

Lernprojekt von Yandex.Praktikum

## Projektziele

KaufSchenkGib ist ein Dienst, mit dem jeder registrierte Nutzer mitteilen kann, welches Wunschgeschenk er erhalten möchte, und zu einem Geschenk für einen anderen Nutzer beitragen kann, indem er den gewünschten Betrag angibt.

Ziel des Projekts ist die Entwicklung des Backends dieses Dienstes auf Basis der technischen Spezifikationen, der API-Beschreibung auf [SwaggerHub](https://app.swaggerhub.com/apis/zlocate/KupiPodariDay/1.0.0#/) und des bereitgestellten [Client-Codes](https://github.com/yandex-praktikum/kupipodariday-frontend).

Der Student war verpflichtet, die volle Funktionalität der Client-Seite des Dienstes sicherzustellen, einschließlich der Einhaltung bestimmter Bedingungen (z.B. muss die gesammelte Summe den Preis des Geschenks nicht übersteigen). Die Authentifizierung der Nutzer erfolgt mittels Benutzername und Passwort. Die Autorisierung erfolgt mittels JSON WebTokens.

## Lernziele des Projekts

Vertiefung der theoretischen Kenntnisse und Erwerb praktischer Fähigkeiten in der serverseitigen Entwicklung von Webanwendungen mit dem NestJS-Framework und der relationalen Datenbank PostgreSQL sowie in der Organisation der Client-Server-Interaktion.

## Verwendete Technologien

Node.js, NestJS, Express, TypeScript, TypeORM, PostgreSQL, Passport.js

### Befehle und Start

Folgende Befehle werden unterstützt:
`npm run start:dev` – Start des Projekts im Entwicklungsmodus mit Aktualisierungen beim Speichern von Codeänderungen.

`npm run build` – Start des Build-Prozesses vom Projekt für die Bereitstellung.

Im Entwicklungsmodus ist das Projekt unter https://localhost:3001 erreichbar.

Die Dateien für die Datenbankmigrationen befinden sich im Ordner database\migrations. Verwenden Sie den Befehl `npm run migrate:up`, um sie zu installieren.

Einige Projekteinstellungen, darunter auch sicherheitsrelevante, müssen in der .env-Datei des Stammvordners des Projekts festgelegt werden. Die Datei config.ts enthält Ersatzeinstellungen für den Fall, wenn die .env-Datei fehlt.

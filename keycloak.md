# Keycloak

**Zusammenfassung**: Open-Source-Identitäts- und Zugriffsmanagement. In MyMusic in Version 26.5 für Authentifizierung und Autorisierung vorgesehen.
**Quellen**: Tech Stack Anwendung.md, aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-08-17

---

## Verwendung in MyMusic

Keycloak 26.5 ist Teil des Tech Stacks (Quelle: Tech Stack Anwendung.md). Es läuft als Container-Ressource und wird über [[aspire-orchestrierung]] gestartet (`AddContainer()` mit offiziellem Image).

Die API-Verbindung zu Keycloak erfolgt über eine Env-Variable (`WithEnvironment()`) — Aspire injiziert die Authority URL nicht automatisch.

Konfigurationsentscheidungen (siehe [[aspire-orchestrierung]]):

- **Health Check**: HTTP-Check auf `/health/ready`, API wartet via `WaitFor()` auf Keycloak-Readiness.
- **Realm/Client-Import**: Per `--import-realm`-Flag beim Containerstart, JSON-Datei versioniert im Repository unter `/keycloak/`.
- **Admin-Credentials**: Aspire-Parameter mit `secret: true`, Wert über `dotnet user-secrets` im AppHost — kein Hardcode, kein Commit.
- **Datenvolume (Dev)**: Explizites Docker-Volume `mymusic-keycloak-data` auf `/opt/keycloak/data`, damit Benutzerkonten über Container-Neustarts hinweg erhalten bleiben. Weicht bewusst von Production ab, wo Keycloak an eine PostgreSQL-Datenbank angebunden wird (siehe [[backup-konzept]]).
- **Port-Konfiguration**: Feste Host-Ports `8080` (http) und `9000` (management) statt der von Aspire sonst zufällig vergebenen Ports — die Keycloak-URL bleibt dadurch über Neustarts hinweg stabil.
- **User-Profile-Schema**: Nur `username` und `email` sind Pflichtfelder, `firstName`/`lastName` nicht erforderlich (siehe [[sicherheitskonzept]]).
- **Login-Theme**: Die Anmeldeseite verwendet ein eigenes Theme `mymusic` (`keycloak/themes/mymusic/login/`, Parent-Theme `keycloak.v2`) im MyMusic-Design (Farben, Typografie, Markenzeichen). Ein zusätzlicher Bind-Mount macht das Theme-Verzeichnis im Container unter `/opt/keycloak/themes/mymusic` verfügbar. Die Anmeldeseite ist auf Deutsch (`internationalizationEnabled`, `supportedLocales: ["de"]`).
- **Service-Account-Client für den Admin-Bereich**: Eigener, dedizierter Client `mymusic-admin-service` (Client-Credentials-Grant, minimale `realm-management`-Rollen `view-users`/`query-users`/`manage-users` — `query-users` empirisch als zusätzlich nötig für die Benutzerliste ermittelt) — nicht die Bootstrap-Admin-Credentials des Realm-Imports. Der Client bekommt bewusst **kein** Secret im versionierten Realm-JSON (Keycloak generiert eines zufällig beim Import). Die API liest dieses Secret beim Start einmalig über die Keycloak Admin REST API aus, authentifiziert dafür transient mit den bestehenden Bootstrap-Admin-Credentials — kein zusätzliches Secret in User Secrets nötig. Schlägt das Laden fehl (z. B. Client noch nicht importiert), startet die API trotzdem, nur die Admin-Endpunkte bleiben bis zum nächsten erfolgreichen Start nicht funktionsfähig. Details und der empirische Befund zum Rollen-Mitglieder-Endpunkt: ADR 0016.

## Bezug zu CQRS

Queries vom Typ `GetAll` nehmen immer eine `userId` (Quelle: CQRS Framework.md). Diese `userId` stammt typischerweise aus dem authentifizierten Kontext, der durch Keycloak bereitgestellt wird.

## Verwandte Seiten

- [[cqrs-framework]]
- [[aspire-orchestrierung]]
- [[architektur-übersicht]]
- [[tech-stack-anwendung]]

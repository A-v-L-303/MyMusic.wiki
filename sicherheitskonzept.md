# Sicherheitskonzept

**Zusammenfassung**: Überblick aller sicherheitsrelevanten Themen für MyMusic als Webanwendung — was bereits entschieden ist und was noch geklärt werden muss.
**Quellen**: -
**Zuletzt aktualisiert**: 2026-08-31

---

## Status-Übersicht

| Thema | Status |
|---|---|
| Identity Provider (Keycloak) | entschieden |
| Grant Type / Auth Flow | entschieden (Authorization Code + PKCE) |
| Realm/Client-Konfiguration | entschieden (JSON Import) |
| Token-Lebensdauer | entschieden |
| JWT-Validierung im API Layer | entschieden (AddJwtBearer, sub-Claim) |
| Rollenkonzept | entschieden (User, Admin) |
| Benutzerprofil-Pflichtfelder (Keycloak) | entschieden (nur Benutzername + E-Mail) |
| Mandantentrennung | entschieden |
| HTTPS/TLS | entschieden (Production: Terminierung am Reverse Proxy) |
| CORS | entschieden |
| Input-Validierung | entschieden (FluentValidation, Pipeline-Decorator) |
| Secret Management | teilweise (lokal entschieden, Production offen) |
| Swagger in Production | entschieden (nur Admin-Rolle) |
| Rate Limiting | entschieden (100 req/min, global pro Benutzer) |
| Logging (kein PII/Token) | entschieden |
| Content Security Policy | entschieden (Grundlage) |

---

## Authentication & Authorization

**Keycloak** ist als Identity Provider entschieden ([[keycloak]]).

### Auth Flow

**Authorization Code + PKCE** für den Angular-Client. Kein Client Secret im Browser, kein Implicit Flow.

### Realm- und Client-Konfiguration

Realm und Client werden per **JSON-Import** eingerichtet — reproduzierbar und versionierbar. Nach einem Container-Neustart (Aspire) ist der Zustand damit wiederherstellbar.

### Token-Lebensdauer

| Token | Gültigkeit |
|---|---|
| Access Token | 5 Minuten |
| Refresh Token | 30 Minuten (Sliding Expiry) |
| SSO Session Max | 8 Stunden |

### JWT-Validierung im API Layer

Validierung über `AddAuthentication().AddJwtBearer()` in ASP.NET Core mit der Keycloak-Authority-URL. ASP.NET Core übernimmt automatisch die Prüfung von Signatur, Audience, Issuer und Expiry. Die `userId` wird aus dem **`sub`-Claim** (Keycloak-Standard) entnommen.

## Rollenkonzept

Zwei Rollen, als **Keycloak Realm Roles** vergeben. Die Rollenvergabe erfolgt direkt in der Keycloak-Admin-UI.

| Rolle | Rechte |
|---|---|
| User | Eigene Sammlung verwalten (CRUD auf eigene Daten) |
| Admin | Alle User-Rechte + Benutzer inkl. aller Benutzerdaten löschen |

Serverseitig durchgesetzt seit Block 7c: eine eigene Autorisierungs-Policy
(`AddAuthorizationBuilder().AddPolicy("Admin", ...)`) prüft die Rolle über den
rohen `realm_access`-Claim des JWT (nicht übersetzt, da `MapInboundClaims =
false` gesetzt ist). Die Admin-Endpunkte (`/api/admin/...`) verlangen diese
Policy zusätzlich zur Authentifizierung — vorher gab es serverseitig keine
Rollenprüfung, nur die clientseitige Ausblendung des Admin-Buttons (Block 7b).

## Benutzerprofil-Pflichtfelder

Beim Anlegen eines Benutzers sind nur **Benutzername** und **E-Mail** Pflichtfelder.
Vorname und Nachname sind nicht erforderlich — MyMusic ist eine private
Sammlungsverwaltung, für die kein echter Name benötigt wird.

## Mandantentrennung

### userId als Pflichtparameter

`userId` ist Pflichtparameter in allen Queries ([[cqrs-framework]]) und in allen Commands **außer** DeleteCommand.

### Ownership-Prüfung

Die Prüfung erfolgt im **Handler**:

1. Ressource per ID aus dem Repository laden
2. `resource.UserId` mit der `userId` des authentifizierten Benutzers vergleichen
3. Bei Mismatch: `NotFoundException` (HTTP 404) werfen — nicht 403, um die Existenz der Ressource nicht zu bestätigen

### Herkunft der userId

Die `userId` stammt immer aus dem **`sub`-Claim des JWT** (nie aus dem Request-Body oder Routing). Für Commands ohne `userId`-Parameter (DeleteCommand) wird die `userId` im Handler über einen injizierten `ICurrentUserService` bezogen, der `IHttpContextAccessor` kapselt.

## Transport & Frontend

**HTTPS/TLS**:

- **Lokal**: Keycloak läuft über HTTP (Aspire-internes Netzwerk, ausreichend für Entwicklung). ASP.NET Core nutzt das Dev-Zertifikat (`dotnet dev-certs https`).
- **Production**: TLS wird am Reverse Proxy terminiert; die interne Kommunikation zwischen den Containern läuft unverschlüsselt.

**CORS**: Policy wird per Environment gesteuert:

- **Development**: Alle `localhost`-Origins erlaubt (keine feste Port-Liste notwendig)
- **Production**: Explizite Whitelist der tatsächlichen Domains

Erlaubte Methoden: `GET`, `POST`, `PUT`, `DELETE`. Erlaubte Header: `Authorization`, `Content-Type`.

**Content Security Policy**: Schützt den Angular-Client gegen XSS.

- **Lokal**: CSP per `<meta http-equiv="Content-Security-Policy">` in `index.html` (Angular Dev Server unterstützt keine HTTP-Header-Konfiguration)
- **Production**: CSP per HTTP-Response-Header vom Webserver (bevorzugte Variante)

Mindest-Direktiven:

| Direktive | Wert |
|---|---|
| `default-src` | `'self'` |
| `script-src` | `'self'` |
| `style-src` | `'self'` |
| `connect-src` | `'self'` + Keycloak-URL + API-URL |
| `img-src` | `'self' data: blob:` |

Objekt-URLs (`URL.createObjectURL()`, genutzt für die Cover-Vorschau vor dem
Speichern — sowohl beim manuellen Datei-Upload als auch bei der
Discogs-Übernahme) erzeugen `blob:`-URLs, die vom Browser separat gegen
`img-src` geprüft werden und ohne `blob:` in der Direktive nicht rendern
(korrigiert am 2026-08-31, siehe ADR 0025, Nachtrag).

## API-Ebene

**Input-Validierung**: **FluentValidation** als Bibliothek, Validierung als **Pipeline-Decorator** vor dem Handler.

- Commands bleiben reine DTOs — keine Data Annotations auf Command-Klassen
- Pro Command eine eigene `AbstractValidator<T>`-Klasse
- Der Decorator läuft vor jedem Handler und wirft bei Validierungsfehler eine Exception (HTTP 400)

**Rate Limiting**: Globales Limit per authentifiziertem Benutzer (`userId` aus JWT) via eingebauter ASP.NET Core Middleware (`Microsoft.AspNetCore.RateLimiting`). Kein externes Paket notwendig.

- **Limit**: 100 Requests pro Minute pro Benutzer
- Bei Überschreitung: HTTP 429 (Too Many Requests)

**Swagger in Production**: Swagger-UI ist in Production nur für authentifizierte Benutzer mit **Admin-Rolle** erreichbar.

## Secret Management

Zu verwaltende Geheimnisse: Keycloak Admin-Credentials, PostgreSQL-Passwort. Kein Client Secret notwendig (Authorization Code + PKCE erfordert keins).

- **Lokal**: ASP.NET Core User Secrets (`dotnet user-secrets`) — Secrets liegen außerhalb des Projektverzeichnisses, nie im Git-Repository. Aspire unterstützt das nativ.
- **Production**: Environment Variables oder Docker Secrets (noch nicht final entschieden)

## Logging

[[serilog-seq]] ist vorgesehen. Zwei Maßnahmen gegen ungewolltes Logging von JWTs, Passwörtern oder personenbezogenen Daten:

- **Request-Logging**: `Authorization`- und `Cookie`-Header werden aus dem Serilog.AspNetCore Request-Log explizit ausgeschlossen
- **Konvention**: Keine rohen Request-Bodies oder DTOs loggen — nur explizit gewählte, strukturierte Log-Einträge

---

## Verwandte Seiten

- [[keycloak]]
- [[minimal-api]]
- [[cqrs-framework]]
- [[dotnet-aspire]]
- [[serilog-seq]]
- [[swagger]]
- [[nicht-funktionale-anforderungen]]

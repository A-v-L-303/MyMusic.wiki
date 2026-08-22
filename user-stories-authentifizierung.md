# User Stories: Authentifizierung (Angular-Login-Flow)

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für den Angular-seitigen Login-Flow (Authorization Code + PKCE, AuthGuard, HTTP-Interceptor), das MyMusic-Custom-Theme der Keycloak-Anmeldeseite und die Selbstregistrierung neuer Benutzer — schließt die in [[offene-themen]] genannte Lücke ("keine strukturierten Szenarien mit messbaren Abnahmekriterien") für diesen Teil von `01 Repos/MyMusic/TASK.md` Abschnitt 7.
**Quellen**: [[sicherheitskonzept]], [[navigation-konzept]], [[ui-ux-konzept]], [[fehler-und-ausnahmekonzept]], [[angular-projektstruktur]], [[glossar]], [[design-system-überblick]], `01 Repos/MyMusic/TASK.md` Abschnitt 7, Klärung mit dem Benutzer am 2026-08-09, Klärung mit dem Benutzer am 2026-08-20
**Zuletzt aktualisiert**: 2026-08-20

---

## Scope-Abgrenzung

`01 Repos/MyMusic/TASK.md` Abschnitt 7 ("Authentifizierung und Mandantentrennung") führt mehrere offene Punkte. Auf Wunsch des Projektinhabers wird zuerst nur der Teil umgesetzt, der Voraussetzung für die anstehenden Angular-CRUD-Slices ist — jede CRUD-Maske braucht ein gültiges Access Token, um die bereits per `.RequireAuthorization()` geschützten Endpunkte überhaupt aufrufen zu können. Diese Seite deckt entsprechend nur ab:

- Anmeldung über Keycloak (Authorization Code + PKCE)
- `AuthGuard` (Schutz der Angular-Routen)
- HTTP-Interceptor (automatisches Anhängen des Access Tokens)
- Token-Erneuerung und Sitzungsende (Refresh Token, Ablauf, Logout)
- Visuelle Gestaltung der Keycloak-Anmeldeseite im MyMusic-Design (Custom
  Theme) — technisch eine Keycloak-Theme-Ressource, kein Angular-Code; ob sie
  im selben Arbeits-Prompt wie der übrige Login-Flow oder als eigener Schritt
  umgesetzt wird, ist eine offene Frage für den Plan Mode, keine Frage der
  User Stories.
- Selbstregistrierung neuer Benutzer über Keycloak (US-AU9), inklusive
  automatischer Zuweisung der Realm-Rolle `User`.

**Nicht Teil dieser Seite** (bleiben eigene, spätere Punkte in `01 Repos/MyMusic/TASK.md` Abschnitt 7):

- Rollenkonzept (`User`/`Admin`) und `AdminGuard`/Admin-Tab
- Admin-Bereich (Benutzerverwaltung über die Keycloak Admin REST API)
- Swagger-UI-Freischaltung für die Admin-Rolle in Production
- Rate Limiting, CORS-Policy je Environment, Content Security Policy
- Dedizierte Sicherheitstests (nicht authentifiziert, fremde Daten, unbekannte IDs) — die Ownership-Prüfung (404 statt 403) selbst ist bereits je CRUD-Slice serverseitig umgesetzt (siehe [[sicherheitskonzept]]) und nicht Gegenstand dieser Seite.
- E-Mail-Verifizierung bei der Registrierung (im Projekt ist kein SMTP-Server konfiguriert) und der Passwort-Reset-Flow (bereits über Keycloak vorhanden, unverändert).

---

## Umsetzungsstand

US-AU1–US-AU7 sind seit Block 7a (`01 Repos/MyMusic/TASK.md` Abschnitt 7a, PR #41) umgesetzt und live im Browser mit einem echten Keycloak-Testbenutzer verifiziert: Anmeldung über ein echtes Keycloak-Formular, Rückkehr zur ursprünglich aufgerufenen URL, Sperrung geschützter Routen ohne Anmeldung, korrektes Access Token an einem echten API-Aufruf, Abmeldung beendet die reale Keycloak-Sitzung. Die zeitbasierten Teile von US-AU5 (stille Erneuerung nach Ablauf des Access Tokens) und US-AU6 (Redirect nach abgelaufener Sitzung) sind mangels praktikabler Wartezeit nur durch Unit-Tests abgedeckt, nicht live nachgewiesen.

US-AU8 (Keycloak-Custom-Theme) ist seit Block 7f (`01 Repos/MyMusic/TASK.md` Abschnitt 7f) umgesetzt und live im Browser geprüft: eigenes Theme `mymusic` statt Standard-Theme, Farben/Typografie aus den Design-Tokens (Light und Dark), `mark.svg` + Wortmarke „MyMusic" sichtbar.

US-AU9 (Registrierung) ist seit Block 7g (`01 Repos/MyMusic/TASK.md` Abschnitt 7g) umgesetzt und live im Browser geprüft: Registrierungsseite im MyMusic-Design (ohne zusätzliche Theme-Anpassung, da `register.ftl` das bestehende Theme aus US-AU8 automatisch übernimmt), neues Konto landet nach der Registrierung angemeldet in der App, automatische Zuweisung der Realm-Rolle `User` in der Keycloak-Admin-Konsole bestätigt. Das Formular fragt nur Benutzername, Passwort und E-Mail ab — `Vorname`/`Nachname` wurden aus Keycloaks User-Profile-Konfiguration entfernt, da sie in MyMusic nirgends verwendet werden (siehe US-AD1).

Live-Befund und Fix: Bei der ersten Live-Verifikation zeigte sich, dass der Registrieren-Button in der Kopfzeile (wie auch der bestehende Login-Button) über normale Navigation praktisch nicht klickbar war, da `app.routes.ts` (Block 0g) den Wurzelknoten mit `authGuard` schützte und `''` auf `/dashboard` redirectete — ein nicht angemeldeter Aufruf der App löste dadurch sofort die Weiterleitung zu Keycloak aus. Nach Rückfrage mit dem Projektinhaber behoben (siehe `docs/adr/0017-unbewachte-landing-route.md`): Der Wurzelpfad ist jetzt eine eigene, unbewachte `Landing`-Route; bereits angemeldete Benutzer landen weiterhin automatisch auf `/dashboard`, nicht angemeldete sehen die Kopfzeile mit klickbaren Registrieren-/Login-Buttons. Alle anderen Routen bleiben vollständig geschützt (US-AU3 unverändert). Live erneut mit dem echten In-App-Button verifiziert.

Technischer Fund bei der Live-Verifikation: Die verwendete Bibliothek (`angular-auth-oidc-client`, siehe `docs/adr/0010-angular-oidc-bibliothek.md`) verarbeitet den OIDC-Rücksprung nicht automatisch — ohne einen zusätzlichen App-Initializer wurde nie ein Token angefordert, was zu einer Endlosschleife zwischen Anwendung und Keycloak führte. Details und Fix im ADR-Nachtrag.

---

## US-AU1 — Anmeldung auslösen

Als nicht angemeldeter Benutzer möchte ich mich über Keycloak anmelden, damit ich meine Sammlung verwalten kann.

**Akzeptanzkriterien:**

- Ein Klick auf den Button "Login" in der Kopfzeile (siehe [[navigation-konzept]], Abschnitt "User-Bereich") leitet den Browser zu Keycloak weiter.
- Die Anmeldung läuft über [[glossar|Authorization Code + PKCE]]; es wird kein Client Secret im Browser verwendet und kein Implicit Flow genutzt (siehe [[sicherheitskonzept]]).
- Ruft ein nicht angemeldeter Benutzer eine geschützte Route direkt per URL auf, wird er ebenfalls zu Keycloak weitergeleitet (siehe US-AU3), ohne die Zielseite zuvor kurz zu sehen.

## US-AU2 — Rückkehr zur zuletzt besuchten Seite

Als Benutzer möchte ich nach der Anmeldung dort weitermachen, wo ich vorher war, damit ich nicht erneut navigieren muss.

**Akzeptanzkriterien:**

- Vor der Weiterleitung zu Keycloak wird die zuletzt besuchte URL gespeichert (siehe [[ui-ux-konzept]], Abschnitt "Login-Flow").
- Nach erfolgreicher Anmeldung landet der Benutzer genau auf dieser URL — nicht pauschal auf `/dashboard`.
- Ruft ein Benutzer mit noch gültiger Sitzung die Anwendung erneut auf (z. B. nach Browser-Neustart), wird er nicht zusätzlich zur Anmeldung aufgefordert.

## US-AU3 — Geschützte Routen ohne Anmeldung

Als nicht angemeldeter Benutzer soll ich keinen Zugriff auf fachliche Inhalte erhalten, damit fremde Daten geschützt bleiben.

**Akzeptanzkriterien:**

- Alle Routen außer dem Anmeldevorgang selbst sind durch den [[glossar|AuthGuard]] geschützt (siehe [[angular-projektstruktur]], Ordner `core/`).
- Ein Zugriffsversuch auf eine geschützte Route ohne gültiges Access Token führt zur Weiterleitung zu Keycloak, ohne dass die geschützten Inhalte zuvor sichtbar werden.

## US-AU4 — Access Token an API-Aufrufe anhängen

Als angemeldeter Benutzer möchte ich, dass meine Anfragen an die API automatisch authentifiziert werden, ohne dass ich oder eine Komponente das Token manuell handhaben muss.

**Akzeptanzkriterien:**

- Der [[glossar|HTTP-Interceptor]] hängt das Access Token bei jeder Anfrage an die MyMusic-API automatisch im `Authorization`-Header an.
- Kein Service und keine Komponente greift selbst auf das Token zu oder setzt den Header manuell.

## US-AU5 — Stillschweigende Token-Erneuerung

Als angemeldeter Benutzer möchte ich während der Nutzung nicht durch erneute Anmeldeaufforderungen unterbrochen werden, obwohl das Access Token nur 5 Minuten gültig ist.

**Akzeptanzkriterien:**

- Läuft das Access Token ab, während das Refresh Token noch gültig ist, wird automatisch ein neues Access Token beschafft, ohne dass sich der Benutzer erneut anmelden muss (siehe [[glossar|Refresh Token]]).
- Jede Nutzung setzt die 30-minütige Gültigkeit des Refresh Tokens zurück (Sliding Expiry, siehe [[sicherheitskonzept]], Token-Lebensdauer).
- Unabhängig von der Aktivität ist die SSO-Session spätestens nach 8 Stunden endgültig abgelaufen (siehe [[sicherheitskonzept]]).

## US-AU6 — Abgelaufene Sitzung während der Nutzung

Als Benutzer, dessen Sitzung während der Nutzung abläuft, möchte ich verständlich zur Anmeldung geführt werden, damit ich weiterarbeiten kann.

**Akzeptanzkriterien:**

- Ist sowohl das Access Token als auch das Refresh Token abgelaufen (oder die 8-Stunden-SSO-Session überschritten), liefert die API HTTP 401 auf den nächsten Aufruf.
- Ein HTTP 401 einer API-Antwort führt zur Weiterleitung auf die Login-Seite (siehe [[fehler-und-ausnahmekonzept]], Abschnitt "Berechtigungsfehler (HTTP 401 / 403)").
- Ein Browser-Konsolen-Log dieses Falls erscheint nur im Development-Modus (siehe [[fehler-und-ausnahmekonzept]]).

## US-AU7 — Abmelden

Als angemeldeter Benutzer möchte ich mich abmelden, damit niemand anderes an meinem Gerät auf meine Sammlung zugreifen kann.

**Akzeptanzkriterien:**

- Ein Klick auf den Button "Logout" in der Kopfzeile (siehe [[navigation-konzept]], Abschnitt "User-Bereich") beendet die Sitzung.
- Nach dem Logout sind geschützte Routen wieder nur nach erneuter Anmeldung erreichbar (siehe US-AU3).
- Nach dem Logout zeigt die Kopfzeile wieder den Button "Login" statt Username und Logout (siehe [[navigation-konzept]]).

## US-AU8 — Keycloak-Anmeldeseite im MyMusic-Design

Als Benutzer möchte ich, dass die Anmeldeseite wie ein Teil von MyMusic aussieht, damit der Anmeldevorgang nicht wie ein fremdes System wirkt.

**Akzeptanzkriterien:**

- Die Keycloak-Anmeldeseite verwendet ein eigenes Keycloak-Theme statt des Standard-Themes von Keycloak.
- Farben und Typografie der Anmeldeseite entsprechen den bestehenden Design-Tokens (siehe [[design-system-überblick]]).
- Das MyMusic-Markenzeichen (`mark.svg`) und die Wortmarke "MyMusic" erscheinen auf der Anmeldeseite.

Geklärt am 2026-08-09: Diese Anforderung war bisher in keiner Wiki-Seite dokumentiert (weder [[sicherheitskonzept]] noch [[design-system-überblick]] noch [[keycloak]] erwähnten ein Custom Theme für die Keycloak-Anmeldeseite) und wurde bei der Erstellung dieser Seite mit dem Projektinhaber ergänzt. Offen für den Plan Mode: technische Umsetzung (Keycloak-Theme-Verzeichnis, Einbindung in den Realm-Import unter `/keycloak/`, Verhältnis zu [[aspire-orchestrierung]]) sowie ob dies im selben Arbeits-Prompt wie US-AU1–US-AU7 oder als eigener Schritt umgesetzt wird.

## US-AU9 — Registrierung

Als neuer, noch nicht registrierter Benutzer möchte ich mich selbst ein Konto anlegen können, damit ich MyMusic ohne Umweg über einen Administrator nutzen kann.

**Akzeptanzkriterien:**

- Neben dem Button „Login" in der Kopfzeile (siehe [[navigation-konzept]], Abschnitt „User-Bereich") erscheint, nur wenn nicht angemeldet, zusätzlich ein Button „Registrieren".
- Ein Klick auf „Registrieren" leitet den Browser zu Keycloaks Registrierungsseite weiter (nicht zur Anmeldeseite).
- Die Registrierungsseite verwendet dasselbe Keycloak-Theme wie die Anmeldeseite (siehe US-AU8) — Farben, Typografie, Marke und Wortmarke entsprechen exakt der Anmeldeseite, keine eigenständige Gestaltung.
- Nach erfolgreichem Ausfüllen des Registrierungsformulars läuft derselbe technische Ablauf wie nach einer normalen Anmeldung ab (siehe US-AU1/US-AU4): Rücksprung in die Anwendung, gültiges Access Token, angemeldeter Zustand.
- Ein neu registrierter Benutzer erhält automatisch die Keycloak-Realm-Rolle `User` (siehe [[sicherheitskonzept]]) und kann seine Sammlung direkt verwalten, ohne dass ein Administrator die Rolle nachträglich manuell zuweisen muss.
- Das Registrierungsformular fragt ausschließlich Benutzername, Passwort und E-Mail ab — keine weiteren Pflichtfelder (Vor-/Nachname werden in MyMusic nirgends verwendet, siehe US-AD1).

Geklärt am 2026-08-20: Registrierung läuft ausschließlich über Keycloak selbst, kein eigenes Angular-Formular gegen einen neuen Backend-Endpunkt — folgt zwingend aus der bereits bestehenden Festlegung „Keycloak als alleiniger Identity Provider" ([[sicherheitskonzept]]). E-Mail-Verifizierung ist nicht Teil dieser Story, da im Projekt kein SMTP-Server konfiguriert ist (siehe „Nicht Teil dieser Seite" oben).

---

## Verwandte Seiten

- [[sicherheitskonzept]]
- [[navigation-konzept]]
- [[ui-ux-konzept]]
- [[fehler-und-ausnahmekonzept]]
- [[angular-projektstruktur]]
- [[keycloak]]
- [[glossar]]
- [[design-system-überblick]]
- [[offene-themen]]

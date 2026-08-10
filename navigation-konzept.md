# Navigation-Konzept

**Zusammenfassung**: Vollständige Planung der Navigationsstruktur — Tab-Leiste, Option-Dropdown, Suchfeld, User-Bereich, Admin-Tab und Responsive-Verhalten.
**Quellen**: Planungsdiskussion
**Zuletzt aktualisiert**: 2026-08-10

---

## Struktur (NavComponent)

`NavComponent` besteht aus zwei horizontalen Bereichen, die beide immer sichtbar sind:

| Bereich | Inhalt (links → rechts) |
|---|---|
| **Kopfzeile** | Logo · „MyMusic" · Suchfeld · Light/Dark-Toggle · Button „Admin" · Button „Username" · Button „Logout" |
| **Tab-Leiste** | Tab „Dashboard" · Tab „Records" · Tab „Option ▾" |

Buttons in der Kopfzeile: Label only, kein Icon — Ausnahme: der Light/Dark-Toggle ist ein Icon-Button ohne Label. Tabs in der Tab-Leiste: Icon + Label.

---

## Kopfzeile

Enthält von links nach rechts:

- App-Logo + Schriftzug "MyMusic" (links)
- Suchfeld (mittig/rechts, immer sichtbar)
- Light/Dark-Toggle — Icon-Button (Sonne/Mond, kein Label), schaltet zwischen Light- und Dark-Theme um; Auswahl wird in `localStorage` gespeichert (siehe [[ui-kit]])
- Button "Admin" — nur sichtbar für Rolle `admin`, Label only, kein Icon
- Button "Username" (eingeloggt) oder Button "Login" (nicht eingeloggt) — Label only, kein Icon
- Button "Logout" — Label only, kein Icon

Admin, Username/Login und Logout sind Buttons, keine Tabs. Der Light/Dark-Toggle ist ebenfalls ein Button, bildet aber als Icon-Button die Ausnahme vom Label-only-Muster der übrigen Kopfzeilen-Buttons.

---

## Tab-Leiste

Sitzt unterhalb der Kopfzeile, horizontal zentriert. Nimmt **nicht** die volle
verfügbare Breite ein — die Breite richtet sich am Inhalt aus (shrink-to-fit),
nicht an der vollen Fensterbreite und nicht am 1080px-Seiten-Container.
Alle Tabs haben dieselbe Breite (Geklärt am 2026-08-10).

Jeder Tab zeigt Icon + Label. Die Reihenfolge ist verbindlich:

| Position | Tab | Sichtbar für |
|---|---|---|
| 1 | Dashboard | alle angemeldeten Benutzer |
| 2 | Records | alle angemeldeten Benutzer |
| 3 | Option ▾ (Dropdown) | alle angemeldeten Benutzer |

### Option-Dropdown

Trigger: Klick (kein Hover). Enthält:

- Artists
- Labels
- Genres

Das Dropdown heißt "Option" — nicht "Verwaltung".

### Admin-Tab

Eigener Tab, sitzt rechts von den Haupt-Tabs, vor dem User-Bereich. Wird per Angular-`AdminGuard` ausgeblendet, wenn der eingeloggte Benutzer die Keycloak-Rolle `admin` nicht besitzt. Der Guard liest die Rolle aus dem JWT-Token — kein zusätzlicher Backend-Call.

**Funktion des Admin-Bereichs:**

- User-Liste anzeigen (Daten kommen aus Keycloak Admin REST API, serverseitig proxied)
- User löschen: löscht den Keycloak-Account und alle zugehörigen App-Daten kaskadierend
- Kein Lese-Zugriff auf Inhalte (Records, Artists usw.) anderer User

**Route**: `/admin` (neu, per `AdminGuard` geschützt)

**Backend-Anforderung**: Eigene Admin-Endpoints, die Keycloak Admin REST API wrappen und das kaskadierende Delete in der eigenen Datenbank auslösen. Kein Direktaufruf aus dem Frontend.

---

## Suchfeld

Das Suchfeld sitzt in der Kopfzeile, immer sichtbar. Es ist kein eigener Tab. Bei Eingabe und Bestätigung öffnet sich `/search?q=...` mit der kombinierten Ergebnisansicht.

Zugehörige Komponente: `SearchComponent` (Feature `search/`).

---

## User-Bereich

Rechts in der Kopfzeile, nach dem Admin-Tab:

| Zustand | Darstellung |
|---|---|
| Eingeloggt | `[Username]` (klickbar) + `[Logout-Button]` |
| Nicht eingeloggt | `[Login-Button]` |

Kein Avatar. Klick auf den Benutzernamen öffnet das Benutzerprofil-Modal (keine eigene Route).

### Benutzerprofil-Modal

Zeigt:

- Benutzername (schreibgeschützt)
- E-Mail (änderbar)
- Passwort ändern

Änderungen werden über Keycloak-API-Aufrufe ausgeführt.

---

## Responsive-Verhalten

| Viewport | Navigation |
|---|---|
| Desktop / Tablet | Icon + Label, alle Tabs sichtbar |
| Schmaler Viewport | Nur Icons, Hamburger-Menü für ausgeblendete Tabs |

---

## Logging-Zugang (Seq)

Seq wird nicht in die App-Navigation integriert. Zugang über Keycloak als OIDC-Provider für Seq — der Admin meldet sich mit seinen Keycloak-Credentials direkt bei Seq an. Voraussetzung: verwendete Seq-Lizenz muss OIDC unterstützen (prüfen).

---

## Routing-Ergänzung

Die folgende Route ergänzt die Routing-Tabelle in [[angular-projektstruktur]]:

| Pfad | Komponente | Bemerkung |
|---|---|---|
| `/admin` | `AdminComponent` | Nur Rolle `admin`; User-Verwaltung |

Das Benutzerprofil hat keine eigene Route — es wird als Modal in `NavComponent` geöffnet.

---

## Verwandte Seiten

- [[angular-projektstruktur]]
- [[keycloak]]
- [[sicherheitskonzept]]
- [[fehler-und-ausnahmekonzept]]
- [[ui-kit]]

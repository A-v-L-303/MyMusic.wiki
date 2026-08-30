# Navigation-Konzept

**Zusammenfassung**: Vollständige Planung der Navigationsstruktur — einzeilige Kopfzeile mit Brand, Navigation, Option-Dropdown, Suchfeld, Admin-Button, User-Bereich und Responsive-Verhalten.
**Quellen**: Planungsdiskussion, Klärung mit dem Benutzer am 2026-08-20, Klärung mit dem Projektinhaber am 2026-08-24
**Zuletzt aktualisiert**: 2026-08-29

---

## Struktur (NavComponent)

`NavComponent` besteht aus einem einzigen horizontalen Bereich, der immer sichtbar ist:

| Bereich | Inhalt (links → rechts) |
|---|---|
| **Kopfzeile** | Logo · „MyMusic" · Tab „Dashboard" · Tab „Records" · Tab „Option ▾" · Suchfeld · Light/Dark-Toggle · Button „Admin" · Button „Username" · Button „Logout" |

Buttons in der Kopfzeile: Label only, kein Icon — Ausnahme: der Light/Dark-Toggle ist ein Icon-Button ohne Label. Tabs in der Navigation: Icon + Label.

Geklärt am 2026-08-13: Kopfzeile und Tab-Leiste wurden zu einer einzigen Zeile zusammengeführt — die Navigation sitzt jetzt links in der Kopfzeile, direkt nach dem Brand-Logo, statt als eigene Zeile darunter.

---

## Kopfzeilen-Breite

Geklärt am 2026-08-13.

Der Kopfzeilen-**Hintergrund** (`.appbar`) bleibt randlos über die volle Fensterbreite, wie bisher. Der Kopfzeilen-**Inhalt** (Brand, Navigation, Suchfeld, rechte Button-Gruppe) sitzt dagegen in einem `max-width: 1080px`, horizontal zentrierten Container — exakt dieselbe Breite wie der `.page`-Seiteninhalt-Container (siehe [[ui-ux-konzept]], Abschnitt „Seiten-Layout: Tabellen-Slices"). Dadurch schließen Brand-Logo links und der letzte Button rechts optisch bündig mit dem Seiteninhalt darunter ab, statt an den Fensterrand zu stoßen.

Referenzmuster für die Anordnung (Struktur, nicht Farben/Optik): Kopfzeile der Bootstrap-Dokumentations-Website — Brand+Navigation links, Suche mittig, Icons/Buttons rechts, alles in einer randlosen Leiste mit breitenbegrenztem, zentriertem Inhalt.

---

## Kopfzeile

Enthält von links nach rechts:

- App-Logo + Schriftzug "MyMusic" (links)
- **Navigation** — Tab „Dashboard" · Tab „Records" · Tab „Option ▾" (Details siehe Abschnitt „Navigation" weiter unten)
- Suchfeld (immer sichtbar)
- Light/Dark-Toggle — Icon-Button (Sonne/Mond, kein Label), schaltet zwischen Light- und Dark-Theme um; Auswahl wird in `localStorage` gespeichert (siehe [[ui-kit]])
- Button "Admin" — nur sichtbar für Rolle `admin`, Label only, kein Icon
- Button "Username" (eingeloggt) oder Button "Login" (nicht eingeloggt) — Label only, kein Icon
- Button "Logout" — Label only, kein Icon

Admin, Username/Login und Logout sind Buttons, keine Tabs. Der Light/Dark-Toggle ist ebenfalls ein Button, bildet aber als Icon-Button die Ausnahme vom Label-only-Muster der übrigen Kopfzeilen-Buttons.

---

## Navigation

Sitzt links in der Kopfzeile, direkt nach dem Brand-Logo (Geklärt am 2026-08-13 — vorher eigene, zentrierte Tab-Leiste unterhalb der Kopfzeile). Alle Tabs haben dieselbe Breite (Geklärt am 2026-08-10).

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

---

## Suchfeld

Das Suchfeld sitzt in der Kopfzeile, immer sichtbar. Es ist kein eigener Tab. Bei Eingabe öffnet bzw. aktualisiert sich `/search?q=...` mit der Records-Ergebnisliste live, sobald der Benutzer beim Tippen kurz pausiert — eine Bestätigung durch die Enter-Taste ist nicht mehr nötig (Korrigiert am 2026-08-29; Details zu Auslösung, Validierung und leerem Suchfeld siehe [[suche]]).

Zugehörige Komponente: `SearchComponent` (Feature `search/`).

---

## Admin-Button

Geklärt am 2026-08-13: Admin ist ein Button, kein Tab — sitzt rechts in der Kopfzeile, vor dem User-Bereich, nicht Teil der Navigation links. Wird per Angular-`AdminGuard` ausgeblendet, wenn der eingeloggte Benutzer die Keycloak-Rolle `admin` nicht besitzt. Der Guard liest die Rolle aus dem JWT-Token — kein zusätzlicher Backend-Call.

**Funktion des Admin-Bereichs:**

- User-Liste anzeigen (Daten kommen aus Keycloak Admin REST API, serverseitig proxied)
- User löschen: löscht den Keycloak-Account und alle zugehörigen App-Daten kaskadierend
- Kein Lese-Zugriff auf Inhalte (Records, Artists usw.) anderer User

**Route**: `/admin` (neu, per `AdminGuard` geschützt)

**Backend-Anforderung**: Eigene Admin-Endpoints, die Keycloak Admin REST API wrappen und das kaskadierende Delete in der eigenen Datenbank auslösen. Kein Direktaufruf aus dem Frontend.

---

## User-Bereich

Rechts in der Kopfzeile, nach dem Admin-Button:

| Zustand | Darstellung |
|---|---|
| Eingeloggt | `[Username]` (klickbar) + `[Logout-Button]` |
| Nicht eingeloggt | `[Registrieren-Button]` + `[Login-Button]` |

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

Bezieht sich auf die Navigation in der Kopfzeile (siehe oben). Vor dem 2026-08-13 war dies die separate Tab-Leiste — inhaltlich unverändert, nur die Position hat sich geändert.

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
- [[ui-ux-konzept]]
- [[keycloak]]
- [[sicherheitskonzept]]
- [[fehler-und-ausnahmekonzept]]
- [[ui-kit]]

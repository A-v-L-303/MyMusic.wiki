# Nicht-funktionale Anforderungen (NFR)

**Zusammenfassung**: Geplante Qualitätsziele für MyMusic als produktive Multi-User-Webanwendung — Antwortzeiten, Skalierbarkeit, Verfügbarkeit, Browser-Kompatibilität, Responsiveness und Datenmenge.
**Quellen**: Planungsdiskussion, Klärung 2026-08-30
**Zuletzt aktualisiert**: 2026-08-30

---

## Antwortzeiten

Angestrebte Zielwerte, gemessen serverseitig (ohne Netzwerk-Overhead).

| Vorgang | p95 | p99 |
|---|---|---|
| CRUD (Create, Update, Delete) | < 200 ms | < 500 ms |
| List-Endpunkte mit Filter + Paginierung | < 300 ms | < 800 ms |
| Volltext-Suche | < 500 ms | < 1,5 s |
| Dashboard / Statistik-Aggregation | < 1 s | < 3 s |
| Album-Cover-Upload (max. 5 MB) | < 3 s | < 5 s |

Album-Cover werden als `BYTEA` direkt in [[postgresql]] gespeichert —
siehe [[tabellenschema]].

## Skalierbarkeit

Geplantes Ziel: mindestens 500 gleichzeitige Sessions stabil verarbeitbar.

Die API ist für horizontale Skalierung ausgelegt, da die Authentifizierung
stateless über JWT erfolgt ([[keycloak]], Authorization Code + PKCE).
Connection Pooling vor [[postgresql]] ist als Maßnahme geplant.

Datenbankindizes auf `user_id` in Kombination mit den jeweils gefilterten
Feldern sind als Voraussetzung für die Antwortzeitziele vorgesehen.

## Verfügbarkeit

| Ziel | Wert |
|---|---|
| Mindestziel | 99,5 % (~44 Stunden Ausfall/Jahr) |
| Angestrebtes Ziel | 99,9 % (~8,7 Stunden Ausfall/Jahr) |
| RPO (maximaler Datenverlust) | 24 Stunden |
| RTO (Wiederherstellungszeit) | 4 Stunden |

Health Checks sind in `MyMusic.ServiceDefaults` vorgesehen
([[aspire-orchestrierung]]) und gelten als Voraussetzung für diese Ziele.

## Browser-Kompatibilität

Geplante Unterstützung: letzte zwei Hauptversionen von Chrome, Firefox, Edge
und Safari. [[angular]] 22 setzt diese Einschränkung durch seine eigene
Browser-Support-Policy bereits durch. Internet Explorer und Legacy Edge
(EdgeHTML) sind nicht vorgesehen.

## Responsiveness

[[tailwind-css]] ist im Stack vorhanden und bildet die geplante technische
Grundlage für die Umsetzung.

| Breakpoint | Geplante Anforderung |
|---|---|
| ≥ 1280 px (Desktop) | Alle Views vollständig nutzbar |
| ≥ 768 px (Tablet) | Alle Views vollständig nutzbar; Tabellen dürfen horizontal scrollen |
| ≥ 375 px (Mobile) | Card-Ansicht (Records) vollständig nutzbar; Tabellen als vereinfachte Listen oder mit horizontalem Scroll |

## Datenmenge

Richtwerte pro Benutzer als Planungsgrundlage:

| Entität | Richtwert |
|---|---|
| Records | ~500–1.000 |
| Tracks pro Record | ~10 |
| Artists | ~1.000 |
| Labels | ~1.000 |
| Album-Cover | max. 5 MB pro Datei |

## Rate Limiting und Validierung

Bereits im [[sicherheitskonzept]] entschieden, hier zur Vollständigkeit:

- Rate Limiting: 100 Requests/Minute pro authentifiziertem Benutzer (HTTP 429 bei Überschreitung)
- Input-Validierung: FluentValidation als Pipeline-Decorator (HTTP 400 bei Fehler)

## Verwandte Seiten

- [[sicherheitskonzept]]
- [[tabellenschema]]
- [[aspire-orchestrierung]]
- [[postgresql]]
- [[entity-framework]]
- [[keycloak]]
- [[angular]]
- [[tailwind-css]]
- [[feature-roadmap]]

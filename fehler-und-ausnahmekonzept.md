# Fehler- und Ausnahmekonzept

**Zusammenfassung**: Definiert die Fehlerklassen der Anwendung MyMusic und legt fest, wie jede Klasse dem Benutzer präsentiert wird.
**Quellen**: Gespräch 2026-05-20
**Zuletzt aktualisiert**: 2026-05-20

---

## Fehlerklassen und Darstellung

### Validierungsfehler (HTTP 400)

Benutzer gibt ungültige Daten ein (Pflichtfeld leer, Wert außerhalb des erlaubten Bereichs).

- Darstellung: Inline direkt am betroffenen Eingabefeld
- Keine Modal-Unterbrechung
- Kein Browser-Konsolen-Log

### Nicht gefunden (HTTP 404)

Ressource existiert nicht oder wurde zwischenzeitlich gelöscht (z.B. direkter URL-Aufruf eines gelöschten Records).

- Darstellung: Modal mit domain-entitätsspezifischer Fehlermeldung (z.B. "Record nicht gefunden", "Artist nicht gefunden")
- Bestätigung: OK-Klick
- Browser-Konsolen-Log: nur im Development-Modus

### Konflikt (HTTP 409)

Doppelter Eintrag, z.B. Genre-Name bereits vorhanden.

- Darstellung: Modal mit Fehlermeldung
- Bestätigung: OK-Klick
- Browser-Konsolen-Log: nur im Development-Modus

### Berechtigungsfehler (HTTP 401 / 403)

Benutzer ist nicht eingeloggt, Token abgelaufen oder Rolle unzureichend.

- Darstellung: Weiterleitung auf die Login-Seite
- Browser-Konsolen-Log: nur im Development-Modus

### Serverfehler (HTTP 500)

Unerwarteter Fehler im Backend.

- Darstellung: Modal mit Fehlermeldung
- Bestätigung: OK-Klick
- Browser-Konsolen-Log: nur im Development-Modus

### Rate Limiting (HTTP 429)

Benutzer überschreitet das Limit von 100 Anfragen pro Minute (siehe [[sicherheitskonzept]]).

- Darstellung: Modal mit Fehlermeldung
- Bestätigung: OK-Klick
- Browser-Konsolen-Log: nur im Development-Modus

### Netzwerk- / Verbindungsfehler

API nicht erreichbar, Timeout.

- Darstellung: Modal mit Fehlermeldung und "Erneut versuchen"-Schaltfläche
- Browser-Konsolen-Log: nur im Development-Modus

### Externe API-Fehler (Discogs)

Discogs-API nicht erreichbar oder liefert kein Ergebnis.

- Darstellung: Modal mit spezifischer Meldung und Hinweis zur manuellen Eingabe
- Bestätigung: OK-Klick
- Browser-Konsolen-Log: nur im Development-Modus

---

## Browser-Konsolen-Log

Konsolen-Logging ist ausschließlich im **Development-Modus** aktiv. In Production erfolgt das Logging serverseitig über [[serilog-seq]].

---

## Verwandte Seiten

- [[sicherheitskonzept]]
- [[serilog-seq]]
- [[minimal-api]]

# Fehler- und Ausnahmekonzept

**Zusammenfassung**: Definiert die Fehlerklassen der Anwendung MyMusic und legt fest, wie jede Klasse dem Benutzer präsentiert wird.
**Quellen**: Gespräch 2026-05-20, Klärung 2026-07-29, Klärung 2026-08-07
**Zuletzt aktualisiert**: 2026-08-07

---

## Fehlerklassen und Darstellung

### Validierungsfehler (HTTP 400)

Benutzer gibt ungültige Daten ein (Pflichtfeld leer, Wert außerhalb des erlaubten Bereichs).

- Darstellung: Inline direkt am betroffenen Eingabefeld
- Keine Modal-Unterbrechung
- Kein Browser-Konsolen-Log

**Ausnahme Datei-Upload** (Klärung 2026-08-07, siehe [[user-stories-record]]
US-R8): Validierungsfehler bei einem Cover-Upload (falsches Format, Datei
größer als 5 MB) werden abweichend von der obigen Regel als **Modal**
dargestellt, nicht Inline — ein Datei-Upload hat kein klassisches
Eingabefeld, an dem ein Inline-Fehler sinnvoll platziert werden könnte.

### Nicht gefunden (HTTP 404)

Ressource existiert nicht oder wurde zwischenzeitlich gelöscht (z.B. direkter URL-Aufruf eines gelöschten Records).

- Darstellung: Modal mit domain-entitätsspezifischer Fehlermeldung (z.B. "Record nicht gefunden", "Artist nicht gefunden")
- Bestätigung: OK-Klick
- Browser-Konsolen-Log: nur im Development-Modus

### Konflikt (HTTP 409)

Doppelter Eintrag (z.B. Genre-Name bereits vorhanden) oder Löschung einer noch
referenzierten Ressource (z.B. Genre, das noch von `record_track`-Einträgen
verwendet wird, siehe [[user-stories-genre]]).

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
- [[user-stories-genre]]
- [[user-stories-record]]

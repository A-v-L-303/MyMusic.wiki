# Backup-Konzept

**Zusammenfassung**: Geplante Strategie zur Datensicherung und Wiederherstellung für MyMusic in der Production-Umgebung.
**Quellen**: Gespräch 2026-05-21
**Zuletzt aktualisiert**: 2026-05-21

---

## Zu sichernde Daten

Die einzige persistente Datenquelle ist [[postgresql]]. Alle Anwendungsdaten — Records, Tracks, Artists, Labels, Genres, Countries sowie Album-Cover (BYTEA) — sind dort gespeichert.

Keycloak nutzt ebenfalls eine PostgreSQL-Datenbank. Sie ist Teil desselben Backups.

Konfigurationsdateien (`docker-compose.yml`, `.env`) werden über das Git-Repository versioniert und benötigen kein separates Backup.

## Backup-Strategie

| Eigenschaft | Wert |
|---|---|
| Typ | Vollständiger Datenbank-Dump |
| Rhythmus | Täglich |
| Aufbewahrung | 7 tägliche, 4 wöchentliche Sicherungen |
| Verschlüsselung | Ja |
| Speicherort | Offsite (externer Speicher, vom Hosting-Anbieter unabhängig) |

Der RPO von 24 Stunden (siehe [[nicht-funktionale-anforderungen]]) wird durch den täglichen Rhythmus erfüllt.

## Wiederherstellung

Der RTO von 4 Stunden (siehe [[nicht-funktionale-anforderungen]]) gilt als Zielwert für eine vollständige Wiederherstellung aus einem Backup.

Restore-Tests sind verpflichtend und werden periodisch durchgeführt, um die Wiederherstellbarkeit zu gewährleisten.

## Verwandte Seiten

- [[deployment-konzept]]
- [[nicht-funktionale-anforderungen]]
- [[postgresql]]

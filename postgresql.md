# PostgreSQL

**Zusammenfassung**: Relationale Datenbank als Persistenzschicht in MyMusic. Zugriff erfolgt über [[entity-framework]] im Infrastructure Layer.
**Quellen**: Datenbank Änderung.md
**Zuletzt aktualisiert**: 2026-05-18

---

## Verwendung in MyMusic

MyMusic nutzt PostgreSQL als Datenbank (Quelle: Datenbank Änderung.md). Der Datenzugriff erfolgt im Infrastructure Layer über [[entity-framework]] als ORM. Die konkreten Repository-Implementierungen basieren auf dem [[repository-pattern]].

## Bezug zu Konzepten

- [[entity-framework]] - ORM für den Datenzugriff
- [[repository-pattern]] - Abstraktion über PostgreSQL
- [[architektur-übersicht]] - Layer-Einordnung

## Verwandte Seiten

- [[entity-framework]]
- [[repository-pattern]]
- [[architektur-übersicht]]
- [[tech-stack-anwendung]]

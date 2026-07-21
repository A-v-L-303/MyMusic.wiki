# Entity Framework

**Zusammenfassung**: ORM (Object-Relational Mapper) für .NET, eingesetzt in MyMusic für den Datenzugriff auf [[postgresql]].
**Quellen**: Datenbank Änderung.md
**Zuletzt aktualisiert**: 2026-05-18

---

## Verwendung in MyMusic

Entity Framework wird im Infrastructure Layer als ORM eingesetzt (Quelle: Datenbank Änderung.md). Es bildet die Brücke zwischen den Domain-Entitäten und der [[postgresql]]-Datenbank. Die konkreten Repository-Implementierungen des [[repository-pattern]] nutzen Entity Framework für alle Persistenzoperationen.

## Bezug zu Konzepten

- [[postgresql]] - zugrunde liegende Datenbank
- [[repository-pattern]] - Datenzugriffsabstraktion, die EF kapselt
- [[architektur-übersicht]] - Layer-Einordnung (Infrastructure Layer)
- [[onion-architektur]] - EF als äußerer Infrastructure-Layer

## Verwandte Seiten

- [[postgresql]]
- [[repository-pattern]]
- [[architektur-übersicht]]
- [[onion-architektur]]
- [[tech-stack-anwendung]]

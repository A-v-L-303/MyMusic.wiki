# Onion-Architektur

**Zusammenfassung**: Architekturmuster mit konzentrischen Layern, in dem Abhängigkeiten nur nach innen zeigen und der Domain-Kern unabhängig von Infrastruktur bleibt. In MyMusic Grundlage der Backend-Struktur.
**Quellen**: Architektur.md
**Zuletzt aktualisiert**: 2026-05-16

---

## Verwendung in MyMusic

Das Backend von MyMusic ist nach Onion-Architektur aufgebaut (Quelle: Architektur.md). Die konkrete Ausgestaltung in vier Layer ist in [[architektur-übersicht]] beschrieben:

- Core (Domain)
- Application
- Infrastructure
- API

## Prinzip

Abhängigkeiten zeigen von aussen nach innen. Der innerste Kern - die Domain - kennt keine Infrastruktur, kein UI, keine Frameworks. Application kapselt Use-Cases, Infrastructure stellt technische Implementierungen bereit, die API-Schicht exponiert die Anwendung nach aussen.

Konkrete Inhalte der Layer in MyMusic siehe [[architektur-übersicht]].

## Verwandte Seiten

- [[architektur-übersicht]]
- [[domain-driven-design]]
- [[cqrs]]
- [[repository-pattern]]

# FluentValidation

**Zusammenfassung**: Validierungsbibliothek für .NET. In MyMusic als Pipeline-Decorator vor jedem CQRS-Handler eingesetzt — Commands bleiben reine DTOs ohne DataAnnotations.
**Quellen**: CQRS Framework.md, Codierrichtlinien.md, Sicherheitskonzept (wiki)
**Zuletzt aktualisiert**: 2026-05-23

---

## Rolle im Stack

FluentValidation übernimmt die vollständige Input-Validierung auf der API-Ebene. DataAnnotations werden auf Command-Klassen nicht verwendet — Commands sind reine DTOs. Die gesamte Validierungslogik liegt in separaten Validator-Klassen.

Entschieden als Teil des [[sicherheitskonzept]]: Input-Validierung via FluentValidation als Pipeline-Decorator, HTTP 400 bei Validierungsfehler.

## Zusammenspiel mit CQRS

Die Validierung ist als **Pipeline-Decorator** implementiert — sie läuft **vor** dem eigentlichen Handler. Der Decorator ist in die Mediator-Pipeline eingehängt ([[cqrs-framework]]).

Ablauf bei einem Command:

1. Mediator empfängt Command
2. Pipeline-Decorator ruft den zugehörigen `AbstractValidator<T>` auf
3. Schlägt die Validierung fehl → Exception → HTTP 400 (kein Handler wird aufgerufen)
4. Besteht die Validierung → Handler wird aufgerufen

## Konventionen

- Pro Command eine eigene Klasse, die von `AbstractValidator<T>` erbt
- Naming: `{Command}Validator` — Beispiel: `CreateRecordCommandValidator`
- Fehlermeldungen sind **deutsch** (Konvention aus [[codierrichtlinien]])
- Keine DataAnnotations auf Command-Properties

## Testbarkeit

Validator-Klassen sind isoliert testbar — kein Handler, kein Repository notwendig. Prüfszenarien aus [[unit-tests]]:

- Hat jedes Command eine eigene Validator-Klasse?
- Liefern Validierungsfehler die erwarteten deutschen Fehlermeldungen?
- Werden Pflicht- und Formatbeschränkungen korrekt ausgelöst?

## Sicherheitsrelevanz

FluentValidation ist die erste Verteidigungslinie gegen invalide oder bösartige Eingaben. Einordnung im [[sicherheitskonzept]]: Input-Validierung — Status entschieden.

## Verwandte Seiten

- [[cqrs-framework]]
- [[sicherheitskonzept]]
- [[codierrichtlinien]]
- [[unit-tests]]
- [[minimal-api]]

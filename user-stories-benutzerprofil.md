# User Stories: Benutzerprofil

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für das Benutzerprofil-Modal (Klick auf den Username in der Kopfzeile) — Benutzername anzeigen, E-Mail ändern, Passwort ändern. Das Modal selbst ist bereits seit dem 2026-08-13 in [[navigation-konzept]] beschrieben, hatte aber bislang keine eigene User-Story-Seite und tauchte auch nicht in `01 Repos/MyMusic/TASK.md` als offener Punkt auf — dadurch wurde die Umsetzung vollständig vergessen, nicht bewusst zurückgestellt.
**Quellen**: [[navigation-konzept]], [[sicherheitskonzept]], [[keycloak]], [[fehler-und-ausnahmekonzept]], [[user-stories-authentifizierung]], `01 Repos/MyMusic/TASK.md`, Klärung mit dem Projektinhaber am 2026-08-28
**Zuletzt aktualisiert**: 2026-08-28

---

## Scope-Abgrenzung

[[navigation-konzept]] (Abschnitt „User-Bereich") legt fest: Ein Klick auf den Username öffnet ein Modal ohne eigene Route mit Benutzername (schreibgeschützt), E-Mail (änderbar) und Passwort ändern. Diese Seite deckt den fachlichen Inhalt dieses Modals ab.

**Nicht Teil dieser Seite** (an anderer Stelle bereits entschieden oder ausdrücklich außerhalb des Scopes):

- Benutzername ändern — laut [[navigation-konzept]] ausdrücklich schreibgeschützt.
- E-Mail-Verifizierung nach einer Änderung — im Projekt ist kein SMTP-Server konfiguriert, dieselbe Einschränkung gilt bereits für die Registrierung (siehe [[user-stories-authentifizierung]], US-AU9).
- Eigenständiges Löschen des eigenen Accounts (Self-Service-Delete) — existiert bislang nur im Admin-Bereich für fremde Accounts.
- Passwort-Reset bei vergessenem Passwort ohne aktive Sitzung („Passwort vergessen") — läuft unverändert über Keycloaks eigenen Flow, nicht über dieses Modal.

---

## Geklärt mit dem Projektinhaber (2026-08-28)

- **Keine erneute Passwort-Bestätigung vor der Änderung**: Weder für die E-Mail- noch für die Passwortänderung muss das aktuelle Passwort erneut eingegeben werden. Die bereits aktive, angemeldete Sitzung gilt als ausreichende Berechtigung — technisch identisch zu dem bereits bestehenden Admin-Reset über den Keycloak-Service-Account, hier nur auf den eigenen Account beschränkt.
- **Maximallängen**: Die E-Mail-Adresse darf höchstens 120 Zeichen lang sein, das neue Passwort höchstens 32 Zeichen — beides bewusst niedriger als zunächst technisch naheliegende Standardwerte (255 bzw. 100 Zeichen), da eine E-Mail-Adresse oder ein Passwort dieser Länge in der Praxis unrealistisch ist.

---

## US-BP1 — Benutzerprofil-Modal öffnen

Als angemeldeter Benutzer möchte ich meine Kontodaten einsehen können, um zu prüfen, mit welchem Konto ich angemeldet bin und diese bei Bedarf zu ändern.

**Akzeptanzkriterien:**

- Ein Klick auf den Username in der Kopfzeile (siehe [[navigation-konzept]], Abschnitt „User-Bereich") öffnet das Benutzerprofil-Modal — keine eigene Route.
- Das Modal zeigt den aktuellen Benutzernamen als reinen, schreibgeschützten Text (kein Eingabefeld, keine Speichern-Möglichkeit für dieses Feld).
- Das Modal zeigt die aktuell hinterlegte E-Mail-Adresse vorbefüllt in einem änderbaren Feld.
- Ein Schließen des Modals (z. B. Escape-Taste oder Klick außerhalb) verwirft nicht gespeicherte Eingaben, ohne eine Fehlermeldung zu zeigen.

## US-BP2 — E-Mail-Adresse ändern

Als angemeldeter Benutzer möchte ich meine E-Mail-Adresse selbst ändern können, damit meine Kontaktdaten aktuell bleiben, ohne einen Administrator einschalten zu müssen.

**Akzeptanzkriterien:**

- Nach dem Ändern der E-Mail-Adresse im Modal und Bestätigen wird die neue E-Mail-Adresse im Konto gespeichert, ohne dass das aktuelle Passwort erneut eingegeben werden muss (siehe „Geklärt mit dem Projektinhaber" oben).
- Eine leere oder nicht dem E-Mail-Format entsprechende Eingabe wird abgelehnt, die Fehlermeldung erscheint inline am Feld (siehe [[fehler-und-ausnahmekonzept]], Abschnitt „Validierungsfehler").
- Eine Eingabe von mehr als 120 Zeichen wird ebenso inline abgelehnt (siehe „Geklärt mit dem Projektinhaber" oben).
- Ist die eingegebene E-Mail-Adresse bereits einem anderen Konto zugeordnet, erscheint eine Konfliktmeldung im Modal (siehe [[fehler-und-ausnahmekonzept]], Abschnitt „Konflikt"); die Änderung wird nicht übernommen.
- Nach erfolgreicher Änderung zeigt das Modal die neue E-Mail-Adresse als aktuellen Wert.
- Es erfolgt keine E-Mail-Verifizierung (siehe „Scope-Abgrenzung" oben) — die neue Adresse ist sofort aktiv, ohne Bestätigungslink.

## US-BP3 — Passwort ändern

Als angemeldeter Benutzer möchte ich mein Passwort selbst ändern können, damit ich es regelmäßig oder nach einem Verdacht auf Kompromittierung aktualisieren kann.

**Akzeptanzkriterien:**

- Das Modal bietet ein Feld für das neue Passwort und ein zweites Feld zur Wiederholung.
- Stimmen beide Felder nicht überein, erscheint eine Fehlermeldung inline am Feld, ohne dass ein Server-Aufruf erfolgt.
- Das neue Passwort muss mindestens 8 Zeichen lang sein; eine kürzere Eingabe wird inline abgelehnt (siehe [[fehler-und-ausnahmekonzept]], Abschnitt „Validierungsfehler").
- Eine Eingabe von mehr als 32 Zeichen wird ebenso inline abgelehnt (siehe „Geklärt mit dem Projektinhaber" oben).
- Nach erfolgreicher Änderung kann sich der Benutzer bei einer künftigen Anmeldung nur noch mit dem neuen Passwort anmelden; das bisherige Passwort verliert sofort seine Gültigkeit.
- Die bestehende, aktive Sitzung bleibt nach der Passwortänderung gültig — kein erzwungener Logout (siehe „Geklärt mit dem Projektinhaber" oben).
- Das neue Passwort muss beim nächsten Login nicht erneut geändert werden (kein einmaliges/temporäres Passwort).

---

## Verwandte Seiten

- [[navigation-konzept]]
- [[sicherheitskonzept]]
- [[keycloak]]
- [[fehler-und-ausnahmekonzept]]
- [[user-stories-authentifizierung]]
- [[user-stories-admin]]
- [[glossar]]

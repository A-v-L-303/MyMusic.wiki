# Tabellenschema

**Zusammenfassung**: PostgreSQL DDL-Schema für alle MyMusic-Tabellen mit konkreten Datentypen, Constraints und Fremdschlüsselbeziehungen.
**Quellen**: ENTWURF-tabellenschema.md, Klärung 2026-07-29, Klärung 2026-08-07, Klärung Record/Tracks (2026-08-07), Klärung Sammlungsnummer (2026-08-31)
**Zuletzt aktualisiert**: 2026-08-31

---

## ENUM

```sql
CREATE TYPE record_format AS ENUM (
    'Album',
    'MaxiSingle',
    'Single',
    'EP',
    'Compilation',
    'CD-Album',
    'CD-MaxiSingle',
    'CD-Single',
    'CD-EP',
    'CD-Compilation'
);
```

```sql
CREATE TYPE record_condition AS ENUM (
    'Mint',
    'NM',
    'VG+',
    'VG',
    'G+',
    'G',
    'P'
);
```

---

## Tabellen

### country

Referenztabelle. Kein `user_id` — wird nicht benutzerspezifisch verwaltet.

```sql
CREATE TABLE country (
    id           INTEGER     GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    country_name VARCHAR(50) NOT NULL,
    country_code VARCHAR(3)  NOT NULL UNIQUE  -- ISO 3166-1 alpha-2 oder alpha-3
);
```

---

### artist

```sql
CREATE TABLE artist (
    id          INTEGER      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    artist_name VARCHAR(120) NOT NULL,
    user_id     UUID         NOT NULL,
    UNIQUE (user_id, artist_name)
);
```

---

### label

```sql
CREATE TABLE label (
    id          INTEGER      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    country_id  INTEGER      NOT NULL REFERENCES country(id),
    label_name  VARCHAR(60)  NOT NULL,
    information VARCHAR(255),
    user_id     UUID         NOT NULL,
    UNIQUE (user_id, label_name)
);
```

---

### genre

```sql
CREATE TABLE genre (
    id      INTEGER     GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    genre   VARCHAR(50) NOT NULL,
    user_id UUID        NOT NULL,
    UNIQUE (user_id, genre)
);
```

---

### record

```sql
CREATE TABLE record (
    id                 INTEGER        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    collection_number  INTEGER        NOT NULL,               -- fortlaufende Nummer je Benutzer, beginnend bei 1
    label_id           INTEGER        NOT NULL REFERENCES label(id),
    artist_id          INTEGER        REFERENCES artist(id),  -- nullable: Compilation/Sampler haben keinen Record-Artist
    album_cover        BYTEA,                                 -- Binärdaten des Covers; API-Layer liefert Base64 an den Client
    format             record_format     NOT NULL,
    album_name         VARCHAR(150)      NOT NULL,
    release_year       SMALLINT          NOT NULL,
    condition          record_condition  NOT NULL DEFAULT 'VG',
    information        VARCHAR(255),
    user_id            UUID              NOT NULL,
    UNIQUE (user_id, collection_number)
);
```

---

### record_track

```sql
CREATE TABLE record_track (
    id           INTEGER      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    record_id    INTEGER      NOT NULL REFERENCES record(id) ON DELETE CASCADE,
    artist_id    INTEGER      NOT NULL REFERENCES artist(id),  -- immer gesetzt: bei Compilation je Track, sonst gleich wie Record-Artist
    genre_id     INTEGER      NOT NULL REFERENCES genre(id) ON DELETE RESTRICT,
    track_name   VARCHAR(150) NOT NULL,
    record_side  VARCHAR(3)   NOT NULL DEFAULT '0',            -- '0' = keine Seite (z.B. CD); sonst 'A', 'B', '1', '2', ... (1-3 Zeichen, nur Buchstaben/Ziffern)
    track_number SMALLINT     NOT NULL,
    information  VARCHAR(255),
    user_id      UUID         NOT NULL,
    UNIQUE (record_id, record_side, track_number)
);
```

---

## Beziehungsübersicht

| Von          | Zu      | Spalte                 | Typ | Constraint                  |
|--------------|---------|------------------------|-----|-----------------------------|
| label        | country | label.country_id       | FK  | NOT NULL                    |
| record       | label   | record.label_id        | FK  | NOT NULL                    |
| record       | artist  | record.artist_id       | FK  | nullable                    |
| record_track | record  | record_track.record_id | FK  | NOT NULL, ON DELETE CASCADE |
| record_track | artist  | record_track.artist_id | FK  | NOT NULL                    |
| record_track | genre   | record_track.genre_id  | FK  | NOT NULL, ON DELETE RESTRICT|

---

## Begründungen

- **`INTEGER GENERATED ALWAYS AS IDENTITY` als PK**: Interne IDs sind einfache Ganzzahlen. Effizienter und einfacher in EF Core konfigurierbar als UUID.
- **`user_id UUID`**: Keycloak liefert User-IDs immer als UUID. PostgreSQL speichert `UUID` in 16 Bytes, EF Core mit Npgsql mappt automatisch auf `Guid`.
- **`VARCHAR(n)` statt `TEXT`**: Explizite Längenbegrenzung pro Feld.
- **`information VARCHAR(255)`**: Freitextfeld mit definierter Maximallänge, nullable.
- **`record.artist_id` nullable**: Compilations und Sampler haben keinen einzelnen Record-Artist — nur die Tracks haben je einen Artist.
- **`record_track.artist_id` NOT NULL**: Jeder Track hat immer einen Artist. Bei normalen Alben wird der Record-Artist hier wiederholt; bei Compilations ist es der jeweilige Track-Artist.
- **`record_side VARCHAR(3) DEFAULT '0'`**: String, da Seitenbezeichnung alphanumerisch sein kann (A, B, 1, 2, ...). Länge auf 1 bis 3 Zeichen begrenzt, nur Buchstaben oder Ziffern, keine Sonderzeichen (Klärung Record/Tracks, 2026-08-07 — ursprünglich VARCHAR(20) geplant, das war deutlich zu großzügig bemessen). Default '0' = keine Seite (z.B. CD).
- **`ON DELETE CASCADE` auf `record_track.record_id`**: Tracks sind ohne Record sinnlos — werden mitgelöscht.
- **`country` ohne `user_id`**: Länderliste ist global, nicht benutzerspezifisch.
- **`record_format` als ENUM**: Werte sind kontrolliert und endlich; verhindert Freitext-Chaos in der DB.
- **`record_condition` als ENUM**: Zustandsbewertung des physischen Tonträgers in absteigender Qualität: Mint, NM, VG+, VG, G+, G, P. Default `'VG'`, da unbekannte Zustände im mittleren Bereich angesiedelt werden. NOT NULL, da jeder Record bewertet sein muss.
- **`album_cover BYTEA`**: Speichert Bilddaten als PostgreSQL-Binärtyp. Effizienter als Base64-String in der DB (~25% weniger Speicher). EF Core mappt auf `byte[]`. Der API-Layer kodiert bei Bedarf nach Base64 für den Client.
- **`genre` `UNIQUE (user_id, genre)`**: Der Genre-Name muss nur innerhalb der Sammlung eines Benutzers eindeutig sein, nicht global — konsistent mit der sonst strikten Mandantentrennung (Klärung 2026-07-29, siehe [[genre]]).
- **`label` `UNIQUE (user_id, label_name)`**: Analog zu `genre` — der Label-Name muss nur innerhalb der Sammlung eines Benutzers eindeutig sein, nicht global (Klärung 2026-08-07, siehe [[label]]).
- **`artist` `UNIQUE (user_id, artist_name)`**: Analog zu `genre` und `label` — der Artist-Name muss nur innerhalb der Sammlung eines Benutzers eindeutig sein, nicht global (Klärung 2026-08-07, siehe [[artist]]).
- **`record_track.genre_id` `ON DELETE RESTRICT`**: Ein Genre, das noch von mindestens einem Track referenziert wird, darf nicht gelöscht werden — die Anwendung prüft das bereits vor dem Löschversuch im Handler und meldet HTTP 409; der DB-Constraint ist die zusätzliche Absicherung auf Datenbankebene (Klärung 2026-07-29, siehe [[user-stories-genre]]).
- **`record` ohne `UNIQUE`-Constraint auf die fachlichen Felder**: Anders als bei Genre, Label und Artist sind Duplikate bei Records bewusst erlaubt — ein Benutzer kann dasselbe Album mehrfach besitzen (z. B. zwei Pressungen), siehe [[user-stories-record]] (Klärung Record/Tracks, 2026-08-07).
- **`record` `UNIQUE (user_id, collection_number)`**: Sichert ab, dass die je Benutzer fortlaufend vergebene Sammlungsnummer innerhalb dieses Benutzers nicht doppelt vorkommt — Vergabelogik siehe ADR 0030 im Repository (Klärung Sammlungsnummer, 2026-08-31, siehe [[record]]).
- **`record_track` `UNIQUE (record_id, record_side, track_number)`**: Ein Tracklisten-Platz (Seite + Nummer) darf innerhalb eines Records nur einmal vergeben werden — verhindert z. B. zwei Tracks als „A1" auf demselben Record (Klärung Record/Tracks, 2026-08-07, siehe [[user-stories-record]]).

---

## Verwandte Seiten

- [[er-modell]]
- [[record]]
- [[record-track]]
- [[artist]]
- [[label]]
- [[genre]]
- [[country]]
- [[postgresql]]
- [[entity-framework]]
- [[user-stories-genre]]
- [[user-stories-label]]
- [[user-stories-artist]]
- [[user-stories-record]]

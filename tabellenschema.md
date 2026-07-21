# Tabellenschema

**Zusammenfassung**: PostgreSQL DDL-Schema für alle MyMusic-Tabellen mit konkreten Datentypen, Constraints und Fremdschlüsselbeziehungen.
**Quellen**: ENTWURF-tabellenschema.md
**Zuletzt aktualisiert**: 2026-05-23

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
    user_id     UUID         NOT NULL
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
    user_id     UUID         NOT NULL
);
```

---

### genre

```sql
CREATE TABLE genre (
    id      INTEGER     GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    genre   VARCHAR(50) NOT NULL,
    user_id UUID        NOT NULL
);
```

---

### record

```sql
CREATE TABLE record (
    id           INTEGER        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    label_id     INTEGER        NOT NULL REFERENCES label(id),
    artist_id    INTEGER        REFERENCES artist(id),        -- nullable: Compilation/Sampler haben keinen Record-Artist
    album_cover  BYTEA,                                       -- Binärdaten des Covers; API-Layer liefert Base64 an den Client
    format       record_format     NOT NULL,
    album_name   VARCHAR(150)      NOT NULL,
    release_year SMALLINT          NOT NULL,
    condition    record_condition  NOT NULL DEFAULT 'VG',
    information  VARCHAR(255),
    user_id      UUID              NOT NULL
);
```

---

### record_track

```sql
CREATE TABLE record_track (
    id           INTEGER      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    record_id    INTEGER      NOT NULL REFERENCES record(id) ON DELETE CASCADE,
    artist_id    INTEGER      NOT NULL REFERENCES artist(id),  -- immer gesetzt: bei Compilation je Track, sonst gleich wie Record-Artist
    genre_id     INTEGER      NOT NULL REFERENCES genre(id),
    track_name   VARCHAR(150) NOT NULL,
    record_side  VARCHAR(20)  NOT NULL DEFAULT '0',            -- '0' = keine Seite (z.B. CD); sonst 'A', 'B', '1', '2', ...
    track_number SMALLINT     NOT NULL,
    information  VARCHAR(255),
    user_id      UUID         NOT NULL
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
| record_track | genre   | record_track.genre_id  | FK  | NOT NULL                    |

---

## Begründungen

- **`INTEGER GENERATED ALWAYS AS IDENTITY` als PK**: Interne IDs sind einfache Ganzzahlen. Effizienter und einfacher in EF Core konfigurierbar als UUID.
- **`user_id UUID`**: Keycloak liefert User-IDs immer als UUID. PostgreSQL speichert `UUID` in 16 Bytes, EF Core mit Npgsql mappt automatisch auf `Guid`.
- **`VARCHAR(n)` statt `TEXT`**: Explizite Längenbegrenzung pro Feld.
- **`information VARCHAR(255)`**: Freitextfeld mit definierter Maximallänge, nullable.
- **`record.artist_id` nullable**: Compilations und Sampler haben keinen einzelnen Record-Artist — nur die Tracks haben je einen Artist.
- **`record_track.artist_id` NOT NULL**: Jeder Track hat immer einen Artist. Bei normalen Alben wird der Record-Artist hier wiederholt; bei Compilations ist es der jeweilige Track-Artist.
- **`record_side VARCHAR(20) DEFAULT '0'`**: String, da Seitenbezeichnung alphanumerisch sein kann (A, B, 1, 2, ...) und ein Album mehr als 8 Seiten haben kann. Default '0' = keine Seite (z.B. CD).
- **`ON DELETE CASCADE` auf `record_track.record_id`**: Tracks sind ohne Record sinnlos — werden mitgelöscht.
- **`country` ohne `user_id`**: Länderliste ist global, nicht benutzerspezifisch.
- **`record_format` als ENUM**: Werte sind kontrolliert und endlich; verhindert Freitext-Chaos in der DB.
- **`record_condition` als ENUM**: Zustandsbewertung des physischen Tonträgers in absteigender Qualität: Mint, NM, VG+, VG, G+, G, P. Default `'VG'`, da unbekannte Zustände im mittleren Bereich angesiedelt werden. NOT NULL, da jeder Record bewertet sein muss.
- **`album_cover BYTEA`**: Speichert Bilddaten als PostgreSQL-Binärtyp. Effizienter als Base64-String in der DB (~25% weniger Speicher). EF Core mappt auf `byte[]`. Der API-Layer kodiert bei Bedarf nach Base64 für den Client.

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

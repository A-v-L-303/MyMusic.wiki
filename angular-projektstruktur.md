# Angular Projektstruktur

**Zusammenfassung**: Feature-basierte Ordnerstruktur, Routing-Hierarchie und Komponentenhierarchie der Angular-22-Anwendung.
**Quellen**: -, Klärung Paginierung (2026-08-04), Klärung Dashboard-Top-N (2026-08-23), Klärung Dashboard-Kennzahlen (2026-08-24), Klärung mit dem Projektinhaber am 2026-08-24, Klärung mit dem Projektinhaber am 2026-08-25 (Block 10)
**Zuletzt aktualisiert**: 2026-08-25

---

## Prinzipien

Die Struktur orientiert sich am Feature-based Layout nach Deborah Kurata (modern-angular / swVehicles-switch):

- Jedes Feature ist ein eigenständiger Ordner unter `features/`
- Jedes Feature hat eine eigene `*.routes.ts`, die lazy in `app.routes.ts` eingebunden wird
- Alle Komponenten sind standalone
- State wird per Signals verwaltet
- Add/Edit-Formulare werden einheitlich als Modals realisiert — keine eigenen Edit-Routen

---

## Ordnerstruktur

```
src/app/
├── core/              -- App-weit: AuthGuard, HTTP-Interceptor, runtime-config
├── shared/            -- Wiederverwendbare UI-Komponenten (Paginierung, Filter-  Bar, Modal-Wrapper)
├── features/
│   ├── dashboard/
│   ├── records/
│   ├── artists/
│   ├── labels/
│   ├── genres/
│   └── search/
├── app.routes.ts      -- Root-Routing, lazy lädt jedes Feature
└── app.component.ts   -- Shell: Navigation + <router-outlet>
```

---

## Routing-Hierarchie

| Pfad | Komponente | Bemerkung |
|---|---|---|
| `/` | — | Redirect nach `/dashboard` |
| `/dashboard` | DashboardComponent | Statistik-Übersicht |
| `/records` | RecordsComponent | Card-Liste mit Filter und Paginierung |
| `/records/:id` | RecordDetailComponent | Detailansicht inkl. Track-Liste |
| `/artists` | ArtistsComponent | Tabellenansicht |
| `/labels` | LabelsComponent | Tabellenansicht |
| `/genres` | GenresComponent | Tabellenansicht |
| `/search` | SearchComponent | Records-Ergebnisliste, paginiert; URL: `/search?q=...` |
| `/admin` | AdminComponent | Nur Rolle `admin`; User-Verwaltung (Liste, Delete) |

Add/Edit erfolgt in allen Features über ein Modal — keine eigenen `/new`- oder `/edit`-Routen.

---

## Komponentenhierarchie

### Shell

```
AppComponent
├── NavComponent          -- Globale Navigation inkl. Suchfeld
└── <router-outlet>       -- Aktives Feature
```

### Feature: Records

```
RecordsComponent               -- Feature-Shell, hält Signal-State
├── RecordFilterComponent      -- Filter-Leiste (Name, Artist, Label, Jahr, Land)
├── RecordListComponent        -- Card-Grid + Paginierung
│   └── RecordCardComponent    -- Einzelne Card
└── RecordFormComponent        -- Add/Edit als Modal
```

```
RecordDetailComponent          -- Detailansicht
└── TrackListComponent         -- Track-Liste
    └── TrackFormComponent     -- Add/Edit als Modal (inline)
```

### Feature: Artists

```
ArtistsComponent
├── ArtistFilterComponent      -- Filter nach Name, Label
├── ArtistTableComponent       -- Tabelle + Paginierung
└── ArtistFormComponent        -- Add/Edit als Modal
```

### Feature: Labels

```
LabelsComponent
├── LabelFilterComponent       -- Filter nach Name, Land
├── LabelTableComponent        -- Tabelle + Paginierung
└── LabelFormComponent         -- Add/Edit als Modal
```

### Feature: Genres

```
GenresComponent
├── GenreFilterComponent       -- Filter nach Name
├── GenreTableComponent        -- Tabelle + Paginierung
└── GenreFormComponent         -- Add/Edit als Modal
```

### Feature: Dashboard

```
DashboardComponent
├── StatTileComponent (×4)     -- Kennzahlen: Records/Artists/Labels/Genres gesamt
├── FormatChartComponent       -- Anzahl Records je Format
├── TopArtistsComponent        -- Top 10 Artists nach Anzahl Records
├── TopLabelsComponent         -- Top 10 Labels nach Anzahl Records
└── YearDistributionComponent  -- Balkendiagramm Erscheinungsjahr
```

### Feature: Search

```
SearchComponent                -- Records-Ergebnisliste (/search?q=...)
└── SearchResultRecordsComponent   -- Card-Raster wie Records, paginiert, voll editierbar
```

Card-Raster statt Tabelle, damit auch Treffer über Track-Artist oder Genre
(nur auf `record_track` vorhanden) über die Detailansicht bis zur Tracklist
nachvollziehbar bleiben — siehe [[suche]], Abschnitt „Darstellung"
(Klärung mit dem Projektinhaber am 2026-08-25, nach Zwischenkorrektur
auf Tabelle am selben Tag).

---

## Verwandte Seiten

- [[angular]]
- [[architektur-übersicht]]
- [[ziele]]
- [[feature-roadmap]]
- [[keycloak]]
- [[tailwind-css]]
- [[suche]]

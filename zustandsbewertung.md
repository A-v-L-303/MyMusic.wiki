# Zustandsbewertung

**Zusammenfassung**: Beschreibung der Zustandsstufen für Tonträger (Vinyl, CD) nach dem Goldmine-Standard, wie er auf Discogs verwendet wird.
**Quellen**: Wie Sie den Zustand von Tonträgern bewerten.md
**Zuletzt aktualisiert**: 2026-05-28

---

Die Zustandsbewertung folgt dem **Goldmine-Standard**, der von Discogs für den Marktplatz verwendet und um CD-spezifische Kriterien erweitert wurde. In [[record]] wird der Zustand eines Tonträgers im Feld `condition` erfasst.

## Stufen

### Mint (M)

**Vinyl**: In jeglicher Hinsicht perfekt. Wurde mit Sicherheit nie abgespielt, möglicherweise noch eingeschweißt. Sollte nur mit äußerster Vorsicht vergeben werden.

**CD**: Perfekt. Keine Kratzer, ungespielt, möglicherweise noch eingeschweißt. Booklet/Hülle ohne jede Abnutzung.

---

### Near Mint (NM)

**Vinyl**: Eine fast perfekte Platte, mit großer Wahrscheinlichkeit nie abgespielt. Spielt ohne Nebengeräusche. Keine sichtbaren Gebrauchsspuren; Hülle ohne Knicke, Seam-Splits oder Stanzmarkierungen.

**CD**: Fast perfekt. Keine offensichtlichen Gebrauchsspuren; kann gespielt worden sein, wurde dabei jedoch äußerst pfleglich behandelt.

---

### Very Good Plus (VG+)

Entspricht im Allgemeinen ca. **50 % des Near-Mint-Wertes**.

**Vinyl**: Leichte Abspielspuren, jedoch vom Vorbesitzer sorgsam behandelt. Makel sind kosmetischer Natur und beeinträchtigen die Wiedergabe nicht. Geringe Oberflächengeräusche oder sehr leichte Kratzer sind möglich, mindern das Hörerlebnis aber nicht. Bildcover und Innenhüllen leicht abgenutzt, Ecken leicht angestoßen.

**CD**: Wenige leichte Abriebspuren oder Kratzer. Der Tonträger wurde abgespielt, aber nicht verschlissen.

---

### Very Good (VG)

Entspricht im Allgemeinen ca. **25 % des Near-Mint-Wertes**.

**Vinyl**: Oberflächengeräusche während leiserer Passagen sowie an Anfang und Ende eines Stückes hörbar; übertönen die Musik jedoch nicht. Sichtbarer Rillenverschleiß, leichte tastbare Kratzer. Labels können Aufkleber oder Beschriftungen aufweisen.

**CD**: Mehrere geringfügige Schrammen oder einige deutlichere Kratzer. Offensichtlich abgespielt, jedoch weniger sorgfältig als VG+.

---

### Good (G) / Good Plus (G+)

Entspricht im Allgemeinen ca. **10–15 % des Near-Mint-Wertes**.

**Vinyl**: Spielt durch ohne zu springen, jedoch mit deutlichen Oberflächengeräuschen, Kratzern und sichtbarem Rillenverschleiß. Plattenhülle mit Seam Splits, Ring Wear, Beschriftungen oder Kleberesten.

**CD**: Viele Schrammen und Kratzer vorhanden. Spielt ohne Probleme durch, wurde insgesamt sehr nachlässig behandelt.

---

### Poor (P)

Entspricht im Allgemeinen ca. **0–5 % des Near-Mint-Wertes**.

**Vinyl**: Platte zerbrochen oder stark verzogen; lässt sich nicht ohne zu springen oder zu hängen abspielen. Hülle an allen Kanten durchstoßen, durch Abnutzung oder Beschriftungen schwer beeinträchtigt.

**CD**: Einzelne oder alle Stücke möglicherweise nicht abspielbar.

---

## UI-Darstellung

| Kontext | Darstellung |
|---|---|
| RecordForm (Formular) | Dropdown mit allen Stufen, Default: VG |
| RecordCard | Feld mit aktuellem Wert |
| Detailseite `/records/:id` | Feld mit aktuellem Wert |

---

## ENUM-Mapping

| Wert  | Bezeichnung      |
|-------|------------------|
| Mint  | Mint (M)         |
| NM    | Near Mint (NM)   |
| VG+   | Very Good Plus   |
| VG    | Very Good        |
| G+    | Good Plus        |
| G     | Good             |
| P     | Poor             |

Reihenfolge absteigend nach Qualität. Im [[tabellenschema]] als `record_condition` ENUM definiert. Default: `VG`.

## Verwandte Seiten

- [[record]]
- [[tabellenschema]]
- [[er-modell]]
- [[feature-roadmap]]
- [[ui-ux-konzept]]

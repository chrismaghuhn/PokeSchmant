# Pokeschmont — Creature Design Framework
**Arbeitstitel: Pokeschmont** *(wegen „Poke-" vor Release umbenennen)*
**Phase 1 Design Spec** | 2026-06-06

---

## 1. Spiel-Grundrahmen

**Genre:** 2D-Monster-Sammelspiel (Godot)
**Setting:** Fantasy-Mittelalter — Wälder, Burgen, Katakomben, verfluchte Orte
**Ton:** Düster, komplex, lore-schwer. Keine klaren Gut/Böse-Grenzen. Moralische Graubereiche.
**Zielgruppe:** Erwachsene

---

## 2. Typen-System (C+)

Jede Kreatur hat genau **eine Herkunft** und **eine Natur**.

### Herkunft (12 Regionen) — Welttyp
Bestimmt Lebensraum, Evolutionsorte, NPC-Reaktionen, Spezialboni und Questbindung.
Kein Einfluss auf normale Kampf-Matchups.

**Begrenzungsregel:** Herkunftsboni sind kontextuell und selten (Gebietsboni, NPC-Reaktionen, Evolutionsbedingungen, Quest-Zugänge, einzelne passive Sonderregeln). Sie erzeugen **keine zweite allgemeine Schwächen-/Resistenz-Matrix**. Das C+-System bleibt so unüberladen.

| Herkunft | Bedeutung |
|---|---|
| Kronlande | Burgen, Städte, Dörfer, Straßen, Ritter, Adel, Wachen |
| Tiefwald | Alte Wälder, Hexenhaine, Jäger, Feenreste, Naturgeister |
| Hochfels | Gebirge, Minen, Klippen, Zwerge, Steinwesen |
| Moorbruch | Sümpfe, Krankheit, Verfall, Irrlichter, giftige Kreaturen |
| Sturmküste | Meer, Klippen, Fischerorte, Wracks, Stürme |
| Unterreich | Katakomben, Höhlen, Krypten, Tunnel, blinde Kreaturen |
| Aschefeld | Alte Schlachtfelder, verbrannte Dörfer, Kriegsruinen |
| Heiligtum | Kirchen, Klöster, Reliquien, Engelhaftes, falsche Heilige |
| Altreich | Vergessene Ruinen, antike Magie, Golems, verlorene Zivilisation |
| Himmelsgrat | Hohe Türme, Wind, Greife, Sterne, göttliche Nähe |
| Schleierland | Verfluchte Orte, Nebel, Geister, Zwischenwelt |
| Hof der Dornen | Feenadel, schöne aber grausame Kreaturen, Verträge, Täuschung |

### Natur (12 Typen) — Kampftyp
Bestimmt Schwächen, Resistenzen und STAB-Bonus für Attacken.

| Natur | Bedeutung |
|---|---|
| Bestie | Körperlich, instinktiv, Zähne/Klauen, Jagdverhalten |
| Hüter | Schutz, Wache, Treue, Territorium, Verteidigung |
| Verderbnis | Seuche, Mutation, Fäulnis, körperliche Korruption |
| Geschmiedet | Konstrukt, Golem, Rüstung, Waffe, künstlich belebt |
| Echo | Geister, Seelenreste, Erinnerungen, Untote, Spuk |
| Arkan | Magie, Runen, Ritual, Wissen, Beschwörung |
| Verflucht | Tragisches Schicksal, Strafe, gebrochener Eid, Fluchmal |
| Sakral | Heilig, falsch-heilig, Reliquien, Kirche, Engelhaftes |
| Verschlagen | Täuschung, Hinterhalt, Feenlogik, Diebe, Manipulation |
| Adelssippe | Stolz, Blutlinie, Herrschaft, Duelle, höfische Monster |
| Schwarm | Viele Körper, Kolonie, Parasiten, Insekten, Masse statt Individuum |
| Urtümlich | Sehr alt, roh, vor-menschlich, titanisch, naturgewaltig |

---

## 3. Stats & Attacken

### 4-Stat-System

| Stat | Bedeutung |
|---|---|
| Vitalität | Wie viel Schaden die Kreatur aushält |
| Gewalt | Wie stark direkte Angriffe treffen |
| Widerstand | Wie gut sie Schaden, Kontrolle und Flüche abwehrt |
| Tempo | Wie früh sie handelt, wie gut sie ausweicht, wie schnell sie wirkt |

Kein separater Sp.Angriff. Tiefe kommt durch Attacken-Tags.

### Attacken-Tags

| Tag | Wirkung |
|---|---|
| Körperlich | Direkter Schaden, skaliert stark mit Gewalt |
| Ritual | Magischer/okkult-technischer Effekt; nutzt oft feste Basiswerte oder Widerstand-Teilignorierung. Gewalt ist Nebenrolle, nicht Hauptfaktor. |
| Fluch | Debuffs, Schaden über Zeit, Risiko/Belohnung-Mechaniken |
| Instinkt | Biss, Klaue, Jagd, Blutung, schnelle Bestienangriffe |
| Waffe | Klinge, Lanze, Hammer, Rüstungstechnik, Duellangriffe |
| Gebet/Siegel | Support, Schutz, Reinigung, Bann, Kontrolle |

**Wichtig:** Ritual skaliert bewusst nicht primär mit Gewalt, damit Gewalt nicht alle anderen Stats dominiert. Magie-lastige Kreaturen bleiben auch ohne hohe Gewalt relevant.

---

## 4. Roster-Struktur

**Gesamt: 152 Kreaturen**

| Kategorie | Linien | Kreaturen | Notiz |
|---|---|---|---|
| 3-stufige Linien | 28 | 84 | Inkl. 4 Alte Blutlinien |
| 2-stufige Linien | 22 | 44 | Häufige Wildkreaturen, Spezialisten |
| Einzelkreaturen | — | 16 | Ikonische Wesen, keine Evolution |
| Legendäre/Mythische | — | 8 | Einmalige Lore-Kreaturen, Endgame |
| **Gesamt** | | **152** | |

**Alte Blutlinien (4):** Normale fangbare 3-Stufen-Linien, aber sehr selten, stark und lore-relevant. Kein separater Legendär-Status — trainierbar, entwickelbar.

**Entscheidungsabhängige Formen:** ~10–15 Kreaturen/Formen durch Spielerentscheidungen (Fluch brechen, Seele opfern, Fraktion wählen). Meist alternative Evolutionspfade, nicht komplett andere Kreaturen.

---

## 5. Starter-Dreieck

**Prinzip:** Drei Pfade repräsentieren Weltmächte und moralische Pfade — kein klares Gut/Böse.

| Starter-Pfad | Herkunft | Natur | Thema | Kampfrolle | Lichtseite | Schattenseite |
|---|---|---|---|---|---|---|
| Krone | Kronlande | Hüter | Ordnung, Pflicht, Schutz | Tank / defensiv | Schutz, Stabilität, Gemeinschaft | Kontrolle, Unterdrückung, Lügen |
| Wildnis | Tiefwald | Bestie | Freiheit, Instinkt, Überleben | Angreifer / physisch schnell | Freiheit, Stärke, Wahrheit des Lebens | Grausamkeit, Chaos, Recht des Stärkeren |
| Schleier | Schleierland | Echo | Wahrheit, Tod, Schuld, verbotene Macht | Trickser / Debuffs / Magie | Erinnerung, Wahrheit, Erlösung | Fluch, Besessenheit, Machtmissbrauch |

**Stat-Fokus:**
- Krone: Vitalität + Widerstand
- Wildnis: Gewalt + Tempo
- Schleier: Tempo + Status/Fluch

**Evolutionen der Starter:**
- Stufe 1 → Stufe 2: normales Level
- Stufe 2 → Stufe 3: Level + Story-Ritual (Rittereid / Jagdritual / Seelen-Entscheidung)

---

## 6. Evolutions-System

| Evolutionsart | Anteil | Beispiel |
|---|---|---|
| Level-Evolution | ~60–65% | Basis → Stufe 2 bei Level 16, Final bei Level 34 |
| Ort-basiert | ~10% | Entwickelt sich nur in Krypten, Tiefwald, Ruinen |
| Item-/Relikt-basiert | ~10% | Dornenkrone, Grablicht, Rostsiegel, Heiligenwachs |
| Entscheidungs-basiert | ~10% | Spieler reinigt, bindet, opfert oder entfesselt |
| Zustands-/Verhaltens-basiert | ~5–10% | Nach vielen Nachtkämpfen, nach erlittenem Schaden, nach besiegten Gegnern |

**Prinzip:** Alle Sonderbedingungen werden an Lore und Herkunft/Natur gebunden. Beispiele:

| Kreatur-Typ | Bedingung |
|---|---|
| Unterreich + Echo | Entwickelt sich in einer Krypta nach Mitternacht |
| Tiefwald + Verflucht | Entwickelt sich, wenn der Spieler den Fluch nicht bricht |
| Kronlande + Geschmiedet | Entwickelt sich mit einem alten Wappensiegel |
| Heiligtum + Sakral | Entwickelt sich durch Reinigung an einem Reliquiar |
| Moorbruch + Verderbnis | Entwickelt sich, nachdem sie Gift/Seuche überlebt hat |
| Hof der Dornen + Verschlagen | Entwickelt sich nach einem angenommenen Feenvertrag |

---

## 7. Natur-Matchup-Prinzipien

**Regel:** Jede Natur hat ~2 Stärken, ~2 Schwächen, Rest neutral. Vollständige Matrix nach den ersten 30–50 Kreaturen.

| Natur | Stark gegen | Schwach gegen | Design-Logik |
|---|---|---|---|
| Bestie | Verschlagen, Arkan | Hüter, Geschmiedet | Instinkt zerreißt Trickser und Magier, scheitert an Disziplin und Rüstung |
| Hüter | Bestie, Verderbnis | Arkan, Verflucht | Schutz hält rohe Gewalt zurück, bricht gegen Rituale und Schuld |
| Verderbnis | Hüter, Sakral | Geschmiedet, Urtümlich | Fäulnis verdirbt Ordnung und Glauben, aber Metall und Uraltes widersteht |
| Geschmiedet | Bestie, Schwarm | Verderbnis, Arkan | Rüstung schlägt Fleisch und Masse, rostet an Seuche, wird durch Magie geknackt |
| Echo | Geschmiedet, Adelssippe | Sakral, Verschlagen | Geister umgehen Körper und Blutlinien-Stolz, werden durch Riten oder List gebunden |
| Arkan | Hüter, Geschmiedet | Bestie, Sakral | Magie knackt Verteidigung, ist anfällig gegen Instinkt und heilige Ordnung |
| Verflucht | Sakral, Adelssippe | Hüter, Echo | Flüche entweihen Heiligkeit und Blutlinien, werden durch Treue/alte Seelen getragen |
| Sakral | Echo, Verflucht | Verderbnis, Arkan | Bannt Tote und Flüche, kann korrumpiert oder durch verbotene Magie gebrochen werden |
| Verschlagen | Sakral, Hüter | Bestie, Schwarm | List unterwandert Ordnung, aber Instinkt und Masse lassen sich schwer austricksen |
| Adelssippe | Verschlagen, Bestie | Echo, Verflucht | Blutlinie schlägt niedere Tricks und Tiere, aber Schuld/Geister holen alte Häuser ein |
| Schwarm | Arkan, Verflucht | Geschmiedet, Urtümlich | Masse überrennt Magier, wird durch Stahl und uralte Naturgewalt gestoppt |
| Urtümlich | Verderbnis, Schwarm | Adelssippe, Arkan | Das Alte widersteht Fäulnis und Masse, wird durch Herrschaftsrituale oder hohe Magie gebunden |

---

## 8. Phase 1 Workflow

### Phase 1A: Anker-First (~31–35 Kreaturen)

| Anker | Anzahl | Zweck |
|---|---|---|
| 3 Starter-Linien (je 3 Stufen) | 9 | Gesicht des Spiels |
| 4 Alte Blutlinien (je 3 Stufen) | 12 | Seltene starke Nicht-Legendäre |
| 4–6 Legendäre/Mythische | 4–6 | Weltmythos und Endgame |
| 6–8 ikonische Einzelkreaturen | 6–8 | Düstere Signature-Monster |

### Phase 1B: Herkunft für Herkunft (~117–121 Kreaturen)

Kronlande → Tiefwald → Hochfels → Moorbruch → Sturmküste → Unterreich → Aschefeld → Heiligtum → Altreich → Himmelsgrat → Schleierland → Hof der Dornen

Jede Herkunft erhält ~10–15 Kreaturen. Keine erzwungene Gleichverteilung.

---

## Kreaturen-Template

Für jede Kreatur wird folgendes definiert:

```
Name:
Herkunft:
Natur:
Evolutionslinie: (Stufe 1 → Stufe 2 → Stufe 3 oder n/a)
Evolutionsbedingung:
Visuelle Beschreibung: (Form, Farben, markante Merkmale)
Größe & Körperbau:
Persönlichkeit & Lore:
Lebensraum:
Stat-Schwerpunkt: (Vitalität / Gewalt / Widerstand / Tempo)
Besondere Merkmale:
```

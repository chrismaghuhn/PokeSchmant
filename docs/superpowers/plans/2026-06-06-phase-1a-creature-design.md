# Phase 1A Creature Design — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Vollständiges Design-Dokument für alle 35 Anker-Designs (Starter, Alte Blutlinien, Legendäre, Einzelkreaturen) erstellen, das als Grundlage für Phase 1B (Herkunft-für-Herkunft) und Phase 2 (Asset-Generierung) dient.

**Zählweise:** Schleier-Starter hat zwei alternative Finalformen (Lichtecho / Schattenseele) — diese zählen zunächst als Varianten eines Roster-Slots, nicht als zwei separate Nummern. Phase 1A ergibt damit 35 Anker-Designs / 34–35 Roster-Slots.

**Hinweis zu Mechanik-Werten:** Alle Passives und Actives in diesem Plan sind Design-Fantasy-Platzhalter (zeigen Spielgefühl und Rolle). Konkrete Zahlenwerte werden in einer separaten Balance-Phase festgelegt und nicht direkt aus diesem Dokument übernommen.

**Architecture:** Jede Kreatur bekommt ein eigenes Markdown-Dokument nach dem Kreaturen-Template aus dem Spec. Entwurf → User-Review → Finalisierung → Commit. Kein Code, keine Assets — reine Design-Dokumente.

**Tech Stack:** Markdown, Git, Godot (Referenz-Kontext), Spec: `docs/superpowers/specs/2026-06-06-creature-design-framework.md`

---

## Voraussetzung: Git-Initialisierung

Das Projektverzeichnis hat noch kein Git-Repository. Vor Task 1 ausführen:

```
git init
git add docs/superpowers/specs/2026-06-06-creature-design-framework.md
git commit -m "init: Creature Design Framework Spec"
```

---

## Datei-Struktur

```
docs/creatures/
  starters/
    krone-linie.md          # Knapper → Eisenwächter → Eidschild
    wildnis-linie.md        # Waldling → Moosreißer → Urjäger
    schleier-linie.md       # Nebelkind → Gezeitenseele → Lichtecho / Schattenseele
  alte-blutlinien/
    grabknappen-linie.md    # Grabknappe → Grabritter → Eidloser
    dornen-linie.md         # Dornenelfe → Vertragsfee → Hofherrin der Stacheln
    golem-linie.md          # Reliktfragment → Altreichwächter → Titanenkern
    wappen-linie.md         # Wappeneidechse → Burgkröte → Thronreptil
  legendaere/
    blasser-koenig.md
    mutterwurzel.md
    aschefuerst.md
    nagelschmied.md
    weisser-falke.md
    tausend-ratten.md
  einzelkreaturen/
    kopfloser-turnierhengst.md
    glockenturmparasit.md
    lebender-galgenbaum.md
    pestarzt-rabe.md
    kerzenheiliger.md
    blutrichter.md
    meernonne.md
    steinchronik.md
```

---

## Task 1: Krone-Starter-Linie

**Dateien:**
- Erstellen: `docs/creatures/starters/krone-linie.md`

- [ ] **Schritt 1: Entwurf lesen und gegen Spec prüfen**

Prüfe: Herkunft = Kronlande, Natur = Hüter, Stat-Fokus = Vitalität + Widerstand, Finalform durch Rittereid-Ritual.

- [ ] **Schritt 2: Kreatur-Dokument anlegen**

```markdown
# Krone-Linie

## Knapper
**Herkunft:** Kronlande
**Natur:** Hüter
**Evolutionslinie:** Knapper → Eisenwächter (Level 16) → Eidschild (Level 34 + Rittereid)
**Evolutionsbedingung Stufe 2:** Level 16
**Evolutionsbedingung Stufe 3:** Level 34 + Story-Ritual: Rittereid vor einem lebenden oder toten Ritter ablegen

**Visuelle Beschreibung:**
Kleines, gedrungenes Wesen, etwa kniehoch. Trägt ein zu großes, verbeultes Kettenhemdstück das wie eine Weste hängt. Haut ist steinfarben-grau, Augen groß und golden. Hält einen kleinen Holzschild mit einem gemalten Wappen, das noch kein echtes Adelszeichen ist. Ohren sind eckig wie Zinnendächer.

**Größe & Körperbau:** ~50 cm, breit für seine Größe, kurze Beine, massive Schultern

**Persönlichkeit & Lore:**
Knappe sind Schutzgeister junger Ritter oder Waisenkinder in Burgen. Sie entstehen aus dem Wunsch nach Zugehörigkeit — wenn ein Kind lange genug träumt, ein Ritter zu sein, ohne je einen zu finden. Sie folgen Menschen nicht aus Liebe, sondern aus einem tiefen Pflichtgefühl das sie nicht erklären können. Sie wissen nicht, wessen Eid sie eigentlich halten.

**Lebensraum:** Kronlande — Burginnenhöfe, Waffenkammern, verlassene Rittergemächer

**Stat-Schwerpunkt:** Vitalität ↑↑, Widerstand ↑, Gewalt ↓, Tempo ↓

**Besondere Merkmale:**
- Passive: *Schildtreue* — wenn ein Verbündeter im Team Schaden nimmt, hat Knapper 15% Chance, einen Teil davon zu absorbieren
- Bevorzugte Attacken-Tags: Körperlich, Waffe

---

## Eisenwächter
**Herkunft:** Kronlande
**Natur:** Hüter
**Evolutionslinie:** Knapper (Level 16) → Eisenwächter → Eidschild (Level 34 + Rittereid)
**Evolutionsbedingung:** Automatisch bei Level 16

**Visuelle Beschreibung:**
Mittelgroß, etwa schulterbreit eines Menschen. Die Rüstung ist jetzt organisch — Metallplatten wachsen aus der Haut heraus, nicht darüber geworfen. Schulterplatten sind zu groß, wie Türme auf den Schultern. Gesicht ist halb verborgen unter einem Helmvisier das sich nicht öffnen lässt. Augen leuchten still golden durch das Gitter. Hält jetzt ein echtes Eisenschild.

**Größe & Körperbau:** ~1,5 m, massiv, klobig, kaum beweglich aber stabil wie ein Fels

**Persönlichkeit & Lore:**
Eisenwächter haben ihren Herrn gefunden — oder haben aufgehört zu suchen. Sie sind weniger emotional als Knappe, handeln nach einer inneren Pflichtordnung. Manche Kronlande-Bewohner behandeln sie wie stille Diener, manche fürchten sie. Ein Eisenwächter der seinen Schwur verliert, wird unruhig — er braucht Aufgaben oder er verfällt.

**Lebensraum:** Kronlande — Stadttore, Burgmauern, Handelswege

**Stat-Schwerpunkt:** Vitalität ↑↑↑, Widerstand ↑↑, Gewalt →, Tempo ↓↓

**Besondere Merkmale:**
- Passive: *Mauerpräsenz* — solange Eisenwächter aktiv ist, -10% Schaden für das gesamte Team
- Bevorzugte Attacken-Tags: Waffe, Körperlich

---

## Eidschild
**Herkunft:** Kronlande
**Natur:** Hüter
**Evolutionslinie:** Eisenwächter (Level 34 + Rittereid) → Eidschild
**Evolutionsbedingung:** Level 34 + Rittereid-Ritual (Eid vor einem Ritter-NPC oder an einem Ritter-Grabstein ablegen)

**Visuelle Beschreibung:**
Imposant, fast zwei Meter. Die Rüstung ist jetzt vollständig mit dem Körper verschmolzen — kein Fleisch mehr sichtbar außer einem pulsierenden goldenen Licht durch die Rüstungsfugen, wie ein Herzschlag. Das Schild ist Teil des linken Arms, ein lebendes Metallschild mit einem echten Wappen. Das Visier ist offen — dahinter kein Gesicht, nur goldenes Licht. Trägt ein Schwert das aussieht, als wäre es aus einem Eidstein geschmiedet.

**Größe & Körperbau:** ~1,9 m, breit, aufrecht, bewegungen langsam aber unaufhaltsam

**Persönlichkeit & Lore:**
Eidschilde sind keine Diener mehr — sie sind lebende Schwüre. Ihr Eid ist ihr Wesen. Sie sprechen kaum, handeln aber mit absoluter Überzeugung. Manche Adlige versuchen, Eidschilde für sich zu beanspruchen — die meisten scheitern. Ein Eidschild wählt selbst, wessen Eid er trägt. Wenn der Eid gebrochen wird, verfällt der Eidschild — langsam, öffentlich, und er weiß es.

**Lebensraum:** Kronlande — alte Ritterstätten, Thronsäle, letzte Schlachtfelder gefallener Könige

**Stat-Schwerpunkt:** Vitalität ↑↑↑, Widerstand ↑↑↑, Gewalt ↑, Tempo ↓↓↓

**Besondere Merkmale:**
- Passive: *Lebender Schwur* — im Kampf immunisiert gegen Fluch-Debuffs; wenn er selbst auf 0 HP fällt, bleibt er einmalig mit 1 HP stehen (pro Kampf einmal)
- Ultimate-Attacken-Tag: Waffe (Eidklinge), Gebet/Siegel (Schutzgebet)
```

- [ ] **Schritt 3: User-Review einholen**

Zeige das Dokument dem User. Fragen: Stimmt der Ton? Sind die visuellen Beschreibungen stark genug für Pixel-Art-Umsetzung? Passen Lore und Stats zur Starter-Erwartung?

- [ ] **Schritt 4: Änderungen einarbeiten, finales Dokument speichern**

- [ ] **Schritt 5: Commit**

```
git add docs/creatures/starters/krone-linie.md
git commit -m "design: Krone-Starter-Linie (Knapper/Eisenwächter/Eidschild)"
```

---

## Task 2: Wildnis-Starter-Linie

**Dateien:**
- Erstellen: `docs/creatures/starters/wildnis-linie.md`

- [ ] **Schritt 1: Entwurf lesen und gegen Spec prüfen**

Prüfe: Herkunft = Tiefwald, Natur = Bestie, Stat-Fokus = Gewalt + Tempo, Finalform durch Jagdritual im Tiefwald.

- [ ] **Schritt 2: Kreatur-Dokument anlegen**

```markdown
# Wildnis-Linie

## Waldling
**Herkunft:** Tiefwald
**Natur:** Bestie
**Evolutionslinie:** Waldling → Moosreißer (Level 14) → Urjäger (Level 32 + Jagdritual)
**Evolutionsbedingung Stufe 2:** Level 14
**Evolutionsbedingung Stufe 3:** Level 32 + Story-Ritual: Jagdritual an einem alten Jägerstein im Tiefwald

**Visuelle Beschreibung:**
Klein, fuchsartig, vierläufig. Fell ist dunkelgrün-braun, fast wie trockenes Moos gemustert. Ohren sind spitz und mit kleinen Eichenblättern am Rand bewachsen. Augen sind bernsteingelb, schmal wie bei einem Raubtier. Schwanz ist buschig mit einem hellen weißen Fellfleck. Wirkt neugierig, aber immer leicht angespannt — bereit zu springen.

**Größe & Körperbau:** ~40 cm Schulterhöhe, schlank, federnde Bewegungen

**Persönlichkeit & Lore:**
Waldlinge sind die Jungen des Tiefwalds. Sie entstehen nicht aus Magie sondern aus dem alten Wachstum — wenn ein Baum stirbt, der lang genug gelebt hat, manchmal läuft sein Geist als Waldling weiter. Sie sind keine bösen Wesen, aber sie sind ehrlich in ihrer Natur: Jäger, Überlebende, keine Haustiere. Wenn ein Waldling bei einem Menschen bleibt, ist es Entscheidung — nicht Unterwerfung.

**Lebensraum:** Tiefwald — Waldränder, Lichtungen, alte Jägersteige

**Stat-Schwerpunkt:** Gewalt ↑↑, Tempo ↑↑, Vitalität →, Widerstand ↓

**Besondere Merkmale:**
- Passive: *Waldinstinkt* — in Tiefwald-Gebieten +15% Ausweichrate
- Bevorzugte Attacken-Tags: Instinkt, Körperlich

---

## Moosreißer
**Herkunft:** Tiefwald
**Natur:** Bestie
**Evolutionslinie:** Waldling (Level 14) → Moosreißer → Urjäger (Level 32 + Jagdritual)
**Evolutionsbedingung:** Automatisch bei Level 14

**Visuelle Beschreibung:**
Wolfsgröße, deutlich massiver als Waldling. Das Moos-Fell ist dicker geworden, stellenweise verknorzt wie Baumrinde. Aus dem Rücken wachsen zwei kurze, schiefe Geweihe — nicht wie ein Hirsch, eher wie abgebrochene Äste. Pfoten sind breit mit scharfen Klauen. Maul ist größer als es sein sollte. Augen sind jetzt grün statt bernstein — als hätte der Wald Besitz ergriffen.

**Größe & Körperbau:** ~1 m Schulterhöhe, muskulös, gedrungen-kraftvoll

**Persönlichkeit & Lore:**
Moosreißer haben aufgehört, Junge zu sein. Sie kennen das Revier, sie haben getötet, sie verstehen dass der Tiefwald kein freundlicher Ort ist. Gegenüber ihrem Trainer ehrlich und direkt — kein Schmeicheln, aber auch keine Aggression ohne Grund. Alte Waldläufer sagen: "Ein Moosreißer schläft neben dir, wenn er sicher ist, dass du ihn nicht belügst."

**Lebensraum:** Tiefwald — tiefes Unterholz, alte Wildwechsel, verfallene Jägerhütten

**Stat-Schwerpunkt:** Gewalt ↑↑↑, Tempo ↑, Vitalität ↑, Widerstand ↓

**Besondere Merkmale:**
- Passive: *Rindenhaut* — bei unter 50% HP +20% Widerstand gegen Körperlich-Attacken
- Bevorzugte Attacken-Tags: Instinkt, Körperlich

---

## Urjäger
**Herkunft:** Tiefwald
**Natur:** Bestie
**Evolutionslinie:** Moosreißer (Level 32 + Jagdritual) → Urjäger
**Evolutionsbedingung:** Level 32 + Jagdritual-Ritual (Jagdstein im Tiefwald, nachts)

**Visuelle Beschreibung:**
Titanisch. Vier Beine, aber aufrecht möglich. Geweihe sind jetzt massiv, vielfach verzweigt, mit Moos und kleinen Farnen bewachsen — ein mobiler Wald auf dem Kopf. Das Fell ist dunkelgrün-schwarz, an den Schultern wächst Rinde. Augen leuchten grün in der Dunkelheit. Lässt Abdrücke im Stein. Wenn er atmet, ist es wie Wind durch Blätter.

**Größe & Körperbau:** ~2,5 m Schulterhöhe, massiv aber erschreckend schnell für seine Größe

**Persönlichkeit & Lore:**
Urjäger sind das alte Fleisch des Tiefwalds — bevor Menschen Burgen bauten. Sie erinnern sich an nichts Menschliches mehr, und doch bleiben sie bei ihrem Trainer. Nicht aus Liebe, sondern weil der Trainer das Jagdritual bestanden hat und damit bewiesen hat: du bist Jäger. Und Jäger jagen zusammen. Urjäger greifen an ohne Befehl, wenn sie eine Schwäche sehen — das muss der Trainer verstehen und akzeptieren.

**Lebensraum:** Tiefwald — Herz des alten Walds, Orte ohne Namen auf Karten

**Stat-Schwerpunkt:** Gewalt ↑↑↑, Tempo ↑↑, Vitalität ↑↑, Widerstand ↓

**Besondere Merkmale:**
- Passive: *Uralter Hunger* — erste Attacke im Kampf immer kritisch
- Active: *Rudeljagd* — wenn ein anderes Bestie-Natur-Wesen im Team ist, beide erhalten +10% Gewalt für 3 Runden
- Bevorzugte Attacken-Tags: Instinkt, Körperlich
```

- [ ] **Schritt 3: User-Review einholen**

Passen Tonalität und Lore zum düsteren Setting? Ist der Urjäger stark genug aber nicht OP für einen Starter?

- [ ] **Schritt 4: Änderungen einarbeiten, finales Dokument speichern**

- [ ] **Schritt 5: Commit**

```
git add docs/creatures/starters/wildnis-linie.md
git commit -m "design: Wildnis-Starter-Linie (Waldling/Moosreißer/Urjäger)"
```

---

## Task 3: Schleier-Starter-Linie

**Dateien:**
- Erstellen: `docs/creatures/starters/schleier-linie.md`

- [ ] **Schritt 1: Entwurf lesen und gegen Spec prüfen**

Prüfe: Herkunft = Schleierland, Natur = Echo, Stat-Fokus = Tempo + Status/Fluch, zwei mögliche Finalformen durch Seelen-Entscheidung.

- [ ] **Schritt 2: Kreatur-Dokument anlegen**

```markdown
# Schleier-Linie

## Nebelkind
**Herkunft:** Schleierland
**Natur:** Echo
**Evolutionslinie:** Nebelkind → Gezeitenseele (Level 15) → Lichtecho / Schattenseele (Level 33 + Entscheidung)
**Evolutionsbedingung Stufe 2:** Level 15
**Evolutionsbedingung Stufe 3:** Level 33 + Seelen-Entscheidung: Seele erlösen (→ Lichtecho) oder Fluch behalten (→ Schattenseele)

**Visuelle Beschreibung:**
Kindform, etwa 60 cm groß. Oberkörper fest und sichtbar — ein bleiches, kindliches Gesicht mit großen leeren Augen (schwarz wie Tinte). Unter der Hüfte löst sich der Körper in weißen Nebel auf. Trägt eine alte Münze um den Hals — die Münze für den Fährmann, niemals benutzt. Haare sind nass und kleben am Gesicht.

**Größe & Körperbau:** ~60 cm, unkörperlich (Nebelform), kann durch enge Spalten

**Persönlichkeit & Lore:**
Nebelkinder sind Seelen die nicht wussten, dass sie gestorben sind. Meistens Kinder, manchmal alte Leute. Sie folgen dem Spieler, weil er der erste Lebende war, den sie seit langer Zeit gesehen haben, der sie auch gesehen hat. Sie erinnern sich an ihr Leben in Fragmenten — ein Name, ein Geruch, ein Gefühl. Nie das Ganze. Das macht sie gleichzeitig verletzlich und unheimlich.

**Lebensraum:** Schleierland — Nebelfelder, alte Fährstellen, Orte wo Menschen verschwunden sind

**Stat-Schwerpunkt:** Tempo ↑↑, Vitalität ↓, Gewalt ↓, Widerstand ↑ (gegen physische Attacken)

**Besondere Merkmale:**
- Passive: *Nebelform* — Körperlich- und Instinkt-Attacken treffen nur mit 70% Genauigkeit
- Bevorzugte Attacken-Tags: Fluch, Ritual

---

## Gezeitenseele
**Herkunft:** Schleierland
**Natur:** Echo
**Evolutionslinie:** Nebelkind (Level 15) → Gezeitenseele → Lichtecho / Schattenseele (Level 33 + Entscheidung)
**Evolutionsbedingung:** Automatisch bei Level 15

**Visuelle Beschreibung:**
Halb-materialisiert, ~1,2 m groß. Jetzt erkennbar menschliche Form — Teenager oder junger Erwachsener, Geschlecht bewusst ambig. Trägt zerrissene nasse Kleidung aus einer vergangenen Epoche. Das Gesicht ist klar, aber die Ränder des Körpers flackern wie eine schlecht brennende Kerze. Hände sind vollständig — die Fingernägel sind schwarz. Die Münze hängt noch da, aber sie schwingt manchmal ohne Wind.

**Größe & Körperbau:** ~1,2 m, halb-greifbar, Körper flackert unter Stress

**Persönlichkeit & Lore:**
Die Gezeitenseele hat angefangen, Dinge zu verstehen. Sie weiß jetzt, dass sie tot ist. Das macht sie nicht trauriger, sondern stiller. Sie beobachtet die Lebenden mit einer Ruhe die manchmal tröstlich ist und manchmal unheimlich. Sie beginnt sich zu fragen: Was will ich mit dieser Zeit, die ich noch habe? Die Antwort hängt davon ab, was der Spieler wählt.

**Lebensraum:** Schleierland — Nebel-Zwischenwelten, Grenzen zwischen Lebenden und Toten

**Stat-Schwerpunkt:** Tempo ↑↑↑, Vitalität ↓, Gewalt ↑ (Ritual), Widerstand ↑↑ (gegen Körperlich)

**Besondere Merkmale:**
- Passive: *Zwischen den Welten* — kann nicht durch Fluch-Debuffs gebunden werden (Immunität)
- Bevorzugte Attacken-Tags: Fluch, Ritual

---

## Lichtecho *(Erlösungs-Form)*
**Herkunft:** Schleierland
**Natur:** Echo
**Evolutionslinie:** Gezeitenseele (Level 33 + Seele erlösen) → Lichtecho
**Evolutionsbedingung:** Level 33 + Story-Entscheidung: Spieler wählt, die Seele auf ihrem Weg weiterzuschicken (Erlösung), aber sie bleibt — jetzt aus freiem Willen

**Visuelle Beschreibung:**
Vollständig materialisiert, ~1,5 m. Jetzt klar menschlich und ruhig. Kleidung ist trocken, alt-historisch aber intakt. Das Gesicht hat Frieden — die Augen sind jetzt hellgrau statt schwarz. Hände leuchten schwach. Die Münze ist verschwunden. Hinterlässt beim Gehen keine Fußspuren, aber Gras richtet sich auf wo sie geht.

**Größe & Körperbau:** ~1,5 m, fast vollständig körperlich, ruhige Präsenz

**Persönlichkeit & Lore:**
Das Lichtecho hat gewählt zu bleiben — nicht weil es muss, sondern weil es noch etwas zu tun gibt. Es ist kein Heiliger und kein Engel. Es ist eine Seele, die ihren Frieden gefunden hat und ihn trägt. Im Kampf kämpft es nicht aus Hass, sondern aus Entschlossenheit. Der Spieler hat ihm etwas Seltenes gegeben: eine echte Wahl.

**Lebensraum:** Überall — folgt dem Spieler, nicht einem Ort

**Stat-Schwerpunkt:** Tempo ↑↑, Vitalität ↑↑, Gewalt ↑ (Ritual), Widerstand ↑↑

**Besondere Merkmale:**
- Passive: *Friedvolles Echo* — Sakral-Natur-Kreaturen greifen Lichtecho mit -25% Schaden an
- Active: *Letztes Erinnern* — heilt einen Verbündeten vollständig (einmal pro Kampf)
- Bevorzugte Attacken-Tags: Ritual, Gebet/Siegel

---

## Schattenseele *(Fluch-Form)*
**Herkunft:** Schleierland
**Natur:** Verflucht *(Natur wechselt von Echo zu Verflucht)*
**Evolutionslinie:** Gezeitenseele (Level 33 + Fluch behalten) → Schattenseele
**Evolutionsbedingung:** Level 33 + Story-Entscheidung: Spieler wählt, den Fluch zu nutzen statt ihn zu lösen

**Visuelle Beschreibung:**
~1,6 m, dunkler, aggressiver. Kleidung ist jetzt schwarz und zerrissen wie verbranntes Papier. Das Gesicht ist teilweise von schwarzem Nebel verdeckt — dahinter zwei violette Augen. Die Münze ist noch da, aber sie dreht sich langsam von allein. Hände hinterlassen schwarze Spuren auf allem was berührt wird. Körper ist dichter als das Lichtecho — fast zu real.

**Größe & Körperbau:** ~1,6 m, materiell-schwer, Bewegungen abrupt und präzise

**Persönlichkeit & Lore:**
Die Schattenseele hat gewählt zu bleiben — aber aus Zorn, nicht aus Frieden. Irgendjemand ist schuld an ihrem Tod, oder zumindest glaubt sie das. Sie ist mächtiger als das Lichtecho, aber weniger stabil. Im Kampf ist sie gefährlicher. Im Dialog ist sie härter. Sie fragt den Spieler manchmal: "Warum hast du mich nicht gehen lassen?" Und sie meint es ernst.

**Lebensraum:** Schleierland, Aschefeld — dunkle Orte, Orte mit altem Schmerz

**Stat-Schwerpunkt:** Tempo ↑↑, Gewalt ↑↑↑ (Fluch/Ritual), Vitalität ↓, Widerstand ↑ (gegen Körperlich)

**Besondere Merkmale:**
- Passive: *Fluchaura* — alle Fluch-Attacken haben +20% Effektwahrscheinlichkeit
- Active: *Schuldzuweisung* — reduziert Widerstand eines Gegners für 3 Runden erheblich
- Bevorzugte Attacken-Tags: Fluch, Ritual
```

- [ ] **Schritt 3: User-Review einholen**

Ist der Natur-Wechsel bei Schattenseele (Echo → Verflucht) gewünscht? Sind beide Finalformen attraktiv genug dass Spieler wirklich wählen müssen?

- [ ] **Schritt 4: Änderungen einarbeiten, finales Dokument speichern**

- [ ] **Schritt 5: Commit**

```
git add docs/creatures/starters/schleier-linie.md
git commit -m "design: Schleier-Starter-Linie (Nebelkind/Gezeitenseele/Lichtecho+Schattenseele)"
```

---

## Task 4: Alte Blutlinie — Grabknappen-Linie

**Dateien:**
- Erstellen: `docs/creatures/alte-blutlinien/grabknappen-linie.md`

- [ ] **Schritt 1: Entwurf lesen und gegen Spec prüfen**

Prüfe: Herkunft = Unterreich, Natur = Geschmiedet, Alte Blutlinie = selten, stark, lore-relevant, trainierbar.

- [ ] **Schritt 2: Kreatur-Dokument anlegen**

```markdown
# Grabknappen-Linie *(Alte Blutlinie)*

## Grabknappe
**Herkunft:** Unterreich
**Natur:** Geschmiedet
**Evolutionslinie:** Grabknappe → Grabritter (Level 20) → Eidloser (Level 40 + Unterreich-Eid)
**Evolutionsbedingung Stufe 2:** Level 20
**Evolutionsbedingung Stufe 3:** Level 40 + Ort-Evolution: tiefste Ebene einer Krypta, nach Mitternacht

**Visuelle Beschreibung:**
Kleines Skelett, etwa kinderhoch, in Rüstungsresten die nie ganz zusammenpassen. Ein Schulterpad, ein Handschuh, ein halber Helm der schief sitzt. Trägt ein zerbrochenes Schwert als könnte es noch kämpfen. Große dunkle Augenhöhlen, in denen schwaches blaues Licht glüht. Bewegt sich eckig und sucht — dreht den Kopf, als würde es nach jemandem Ausschau halten, den es nie finden wird.

**Größe & Körperbau:** ~80 cm, knochig, fragil wirkend aber überraschend stabil

**Persönlichkeit & Lore:**
Grabknappe sind die Überreste gefallener Knappen — junge Soldaten, die ihrem Herrn in den Tod gefolgt sind. Sie suchen noch immer nach dem Ritter dem sie dienen sollten. Sie sind keine bösen Wesen. Aber sie sind traurig auf eine Art, die sich nach langer Zeit in Ziellosigkeit verwandelt hat. Wenn der Spieler sie findet und mitnimmt, interpretieren sie das als Befehl — endlich einer, dem sie folgen können.

**Lebensraum:** Unterreich — Krypten, Grabkammern, Familienmausoleen des Adels

**Stat-Schwerpunkt:** Gewalt ↑, Widerstand ↑, Vitalität →, Tempo ↓

**Besondere Merkmale:**
- Passive: *Rostiger Wille* — kann nicht durch Fluch-Effekte gebannt oder geflüchtet werden (Bannimmunität)
- Seltenheit: Selten — erscheint nur in bestimmten Unterreich-Krypten, nicht in normalen Dungeons
- Bevorzugte Attacken-Tags: Waffe, Körperlich

---

## Grabritter
**Herkunft:** Unterreich
**Natur:** Geschmiedet
**Evolutionslinie:** Grabknappe (Level 20) → Grabritter → Eidloser (Level 40 + Unterreich-Eid)
**Evolutionsbedingung:** Automatisch bei Level 20

**Visuelle Beschreibung:**
Menschliche Größe, aufrecht. Die Rüstung ist jetzt vollständig — aber sie ist mit dem Skelett verwachsen. Knochen sind durch Rüstungsschlitze sichtbar, aber Rüstung und Knochen sind eins. Das blaue Licht in den Augenhöhlen ist stärker geworden, fast weiß. Trägt ein ganzes Schwert — alt, mit einem Wappen das keinem lebenden Haus mehr gehört. Bewegt sich langsam aber mit Würde.

**Größe & Körperbau:** ~1,8 m, aufrecht, schwer bewaffnet, unaufhaltsam wirkend

**Persönlichkeit & Lore:**
Der Grabritter hat aufgehört zu suchen. Er hat sein Haus, sein Eid, seinen Namen verloren. Was bleibt ist Funktion: kämpfen, schützen, standhalten. Er ist der älteste funktionierende Soldat eines Krieges der längst vorbei ist. Wenn man ihn nach seinem Namen fragt — er weiß ihn nicht mehr.

**Lebensraum:** Unterreich — tiefe Krypten, alte Schlachttunnel, vergessene Rittergräber

**Stat-Schwerpunkt:** Gewalt ↑↑, Widerstand ↑↑, Vitalität ↑↑, Tempo ↓↓

**Besondere Merkmale:**
- Passive: *Kein Tod mehr* — Statuseffekte "Angst", "Verwirrung" und "Lähmung" sind wirkungslos
- Bevorzugte Attacken-Tags: Waffe, Körperlich

---

## Eidloser
**Herkunft:** Unterreich
**Natur:** Geschmiedet
**Evolutionslinie:** Grabritter (Level 40 + Krypta-Ritual) → Eidloser
**Evolutionsbedingung:** Level 40 + tiefste Ebene einer alten Krypta, Mitternacht

**Visuelle Beschreibung:**
Riesig, über zwei Meter, breit wie eine Tür. Rüstung ist jetzt schwarz und leer — kein Skelett mehr sichtbar, kein Licht in den Augenhöhlen. Stattdessen absolute Dunkelheit. Die Rüstung bewegt sich trotzdem. Das Wappen auf dem Schild ist ausgebrochen — ein leeres Feld. Kein Schwur, kein Haus, kein Name, kein Herr. Nur Kampf.

**Größe & Körperbau:** ~2,2 m, massiv, absolute Stille in Bewegung

**Persönlichkeit & Lore:**
Der Eidlose hat alles vergessen. Er ist das Äußerste was ein Ritter werden kann wenn Pflicht, Herr und Identität alle wegfallen — und trotzdem weitergekämpft wird. Er dient dem Spieler nicht aus Treue, sondern weil der Spieler der einzige ist, der ihm noch Richtung geben kann. Wenn der Spieler ihn verrat — dreht er sich um und geht. Nicht im Kampf, einfach weg.

**Lebensraum:** Unterreich — nur an einem Ort in der Welt anzutreffen, nach Mitternacht in der tiefsten Kammer

**Stat-Schwerpunkt:** Gewalt ↑↑↑, Widerstand ↑↑↑, Vitalität ↑↑, Tempo ↓↓↓

**Besondere Merkmale:**
- Passive: *Leere Rüstung* — Sakral-Attacken treffen ihn mit 50% weniger Schaden (kein Geist mehr der gebannt werden könnte)
- Active: *Eidloser Hieb* — ignoriert Widerstand des Ziels vollständig (einmal pro Kampf)
- Bevorzugte Attacken-Tags: Waffe, Körperlich
```

- [ ] **Schritt 3: User-Review einholen**

Passt der emotionale Bogen (Suchen → Funktion → Leere) zur Lore-Tiefe die wir anstreben?

- [ ] **Schritt 4: Änderungen einarbeiten, speichern**

- [ ] **Schritt 5: Commit**

```
git add docs/creatures/alte-blutlinien/grabknappen-linie.md
git commit -m "design: Alte Blutlinie Grabknappen-Linie (Grabknappe/Grabritter/Eidloser)"
```

---

## Task 5: Alte Blutlinie — Dornen-Linie

**Dateien:**
- Erstellen: `docs/creatures/alte-blutlinien/dornen-linie.md`

- [ ] **Schritt 1: Spec prüfen**

Prüfe: Herkunft = Hof der Dornen, Natur = Verschlagen, Thema = schön aber grausam, Verträge, Täuschung.

- [ ] **Schritt 2: Kreatur-Dokument anlegen**

```markdown
# Dornen-Linie *(Alte Blutlinie)*

## Dornenelfe
**Herkunft:** Hof der Dornen
**Natur:** Verschlagen
**Evolutionslinie:** Dornenelfe → Vertragsfee (Level 18) → Hofherrin der Stacheln (Level 36 + Feenvertrag)
**Evolutionsbedingung Stufe 2:** Level 18
**Evolutionsbedingung Stufe 3:** Level 36 + Entscheidungs-Evolution: Spieler nimmt einen Feenvertrag an

**Visuelle Beschreibung:**
Zierlich, etwa 70 cm, elfenhaft-schön. Haut ist elfenbeinfarben, Haare sind silber-weiß. Flügel sind aus echten Dornenblättern — scharf an den Rändern, aber wunderschön im Licht. Augen sind violett und zu groß für das Gesicht. Lächelt immer — auch wenn es keinen Grund gibt. Das Lächeln erreicht die Augen nie.

**Größe & Körperbau:** ~70 cm, leicht, schwebend, anmutig

**Persönlichkeit & Lore:**
Dornenelfen sind die Boten des Hofes der Dornen. Sie erscheinen an Orten wo Menschen einsam oder verzweifelt sind — und bieten Hilfe an. Der Preis ist immer klein. Am Anfang. Sie lügen nie direkt, aber sie lassen Dinge weg. Sie sagen "ich meine dir kein Leid" und meinen damit: jetzt gerade nicht.

**Lebensraum:** Hof der Dornen — Waldränder an Mondnächten, verfallene Gärten, Orte an denen Menschen geweint haben

**Stat-Schwerpunkt:** Tempo ↑↑↑, Gewalt ↑ (Fluch), Vitalität ↓, Widerstand ↓

**Besondere Merkmale:**
- Passive: *Falsches Lächeln* — Gegner haben -10% Trefferchance (abgelenkt durch Schönheit)
- Bevorzugte Attacken-Tags: Fluch, Ritual

---

## Vertragsfee
**Herkunft:** Hof der Dornen
**Natur:** Verschlagen
**Evolutionslinie:** Dornenelfe (Level 18) → Vertragsfee → Hofherrin der Stacheln (Level 36 + Feenvertrag)
**Evolutionsbedingung:** Automatisch bei Level 18

**Visuelle Beschreibung:**
~1,2 m, jetzt deutlich menschlicher in den Proportionen, aber kalt. Trägt Hofkleidung — Schwarz und Dornengold. Hält immer ein kleines Buch oder Pergament. Die Flügel sind jetzt kleiner, fast unsichtbar, aber die Dornen sind größer. Keine Haare mehr — stattdessen ein aufwendiger Kopfschmuck aus Dornen und kleinen Totenschädeln von Vögeln. Das Lächeln ist jetzt selten.

**Größe & Körperbau:** ~1,2 m, schlank, aufrecht, jede Bewegung kontrolliert

**Persönlichkeit & Lore:**
Vertragsfeeen sind die Notare des Hofes der Dornen. Sie führen keine kleinen Pakte mehr — sie schließen echte Verträge. Wer einen Vertragsfee in sein Team aufnimmt, hat implizit etwas akzeptiert. Was genau — steht im Kleingedruckten. Sie sind nicht böse, aber sie sind absolut in ihrem Kodex: ein Vertrag ist ein Vertrag.

**Lebensraum:** Hof der Dornen — Torbögen zwischen Welten, Orte alter Verträge, Kreuzwege

**Stat-Schwerpunkt:** Tempo ↑↑, Gewalt ↑↑ (Fluch/Ritual), Vitalität ↓, Widerstand ↑ (gegen Fluch)

**Besondere Merkmale:**
- Passive: *Vertragsgebunden* — wenn Gegner einen Statuseffekt versucht zu entfernen, schlägt das fehl (Vertragsmagie hält)
- Bevorzugte Attacken-Tags: Fluch, Ritual

---

## Hofherrin der Stacheln
**Herkunft:** Hof der Dornen
**Natur:** Verschlagen
**Evolutionslinie:** Vertragsfee (Level 36 + Feenvertrag) → Hofherrin der Stacheln
**Evolutionsbedingung:** Level 36 + Entscheidung: Spieler nimmt im Spiel einen Feenvertrag an (NPC-Questlinie)

**Visuelle Beschreibung:**
~1,7 m, beeindruckend schön auf eine schwindelerregende Art. Kleidung ist schwarz wie Tiefsee, Schmuck aus echten Dornen und kleinen Knochen. Aus der Haut wachsen an Schultern, Wangen und Unterarmen feine Dornen — nicht grob, sondern wie Ornamente. Haare sind jetzt tiefviolett, lang. Augen sind golden-violett. Lächelt nie mehr. Aber man wünscht sich, sie würde es tun.

**Größe & Körperbau:** ~1,7 m, schmal aber präsent, nimmt mehr Raum ein als sie sollte

**Persönlichkeit & Lore:**
Die Hofherrin ist kein Bote und kein Notar mehr — sie ist eine Macht des Hofes der Dornen selbst. Sie hat einen Vertrag mit dem Spieler, und sie hält ihn bis zum Ende. Das macht sie zur loyalsten Kreatur im Team — solange der Spieler seinerseits hält was er versprochen hat. Wenn nicht, weiß sie es zuerst, lange bevor der Spieler es merkt.

**Lebensraum:** Hof der Dornen — existiert überall, wo ein Vertrag gebrochen wurde

**Stat-Schwerpunkt:** Tempo ↑↑, Gewalt ↑↑↑ (Fluch/Ritual), Vitalität ↑, Widerstand ↑↑

**Besondere Merkmale:**
- Passive: *Dornenpakt* — alle Fluch-Attacken des Teams +15% Stärke während Hofherrin aktiv ist
- Active: *Vertrag einfordern* — zwingt einen Gegner für 2 Runden, keine offensive Aktion zu machen (Vertragsmagie: "Waffenstillstand")
- Bevorzugte Attacken-Tags: Fluch, Ritual
```

- [ ] **Schritt 3: User-Review einholen**

Ist der Fee-Kontrakt-Bogen (Bote → Notar → Macht) stark genug? Soll die Evolution wirklich einen echten In-Game-Vertrag erfordern oder eine andere Bedingung?

- [ ] **Schritt 4: Änderungen, speichern**

- [ ] **Schritt 5: Commit**

```
git add docs/creatures/alte-blutlinien/dornen-linie.md
git commit -m "design: Alte Blutlinie Dornen-Linie (Dornenelfe/Vertragsfee/Hofherrin)"
```

---

## Task 6: Alte Blutlinie — Golem-Linie

**Dateien:**
- Erstellen: `docs/creatures/alte-blutlinien/golem-linie.md`

- [ ] **Schritt 1: Spec prüfen**

Prüfe: Herkunft = Altreich, Natur = Geschmiedet, Thema = antike Magie, verlorene Zivilisation.

- [ ] **Schritt 2: Kreatur-Dokument anlegen**

```markdown
# Golem-Linie *(Alte Blutlinie)*

## Reliktfragment
**Herkunft:** Altreich
**Natur:** Geschmiedet
**Evolutionslinie:** Reliktfragment → Altreichwächter (Level 22) → Titanenkern (Level 42 + Altreich-Ruine)
**Evolutionsbedingung Stufe 2:** Level 22
**Evolutionsbedingung Stufe 3:** Level 42 + Ort: Herzstück einer vollständigen Altreich-Ruine

**Visuelle Beschreibung:**
Kleiner als eine Hand, rollend/gleitend. Ein Stück antiker Maschinerie — rund, aus einem unbekannten grauen Metall mit leuchtend goldenen Runen-Einätzungen die noch aktiv sind. Bewegt sich durch Schweben oder Rollen. Hat keine erkennbaren Sinnesorgane, aber es ist klar dass es wahrnimmt. Pulsiert warm.

**Größe & Körperbau:** ~15 cm Durchmesser, schwebend, fast gewichtslos wirkend

**Persönlichkeit & Lore:**
Reliktfragmente sind einzelne Organe einer vergessenen Altreich-Technologie. Das Imperium ist gefallen, aber Teile seiner Kriegsmaschinen laufen noch. Dieses hier hat keine Mission mehr — seine Befehlskette ist seit Jahrhunderten unterbrochen. Es folgt dem Spieler weil der Spieler es aufgehoben hat, und "aufgehoben werden" entspricht irgendeiner tiefen Sequenz in seinem Programmcode.

**Lebensraum:** Altreich — Ruinen, unterirdische Kammern, vergrabene Schlachtfelder

**Stat-Schwerpunkt:** Widerstand ↑↑, Vitalität ↑, Gewalt ↓, Tempo ↓↓

**Besondere Merkmale:**
- Passive: *Selbstreparatur* — regeneriert 5% Vitalität pro Runde
- Seltenheit: Sehr selten — nur in echten Altreich-Ruinen

---

## Altreichwächter
**Herkunft:** Altreich
**Natur:** Geschmiedet
**Evolutionslinie:** Reliktfragment (Level 22) → Altreichwächter → Titanenkern (Level 42 + Ruinen-Herz)
**Evolutionsbedingung:** Automatisch bei Level 22

**Visuelle Beschreibung:**
~1,7 m, zusammengesetzt aus Teilen verschiedener Altreich-Ruinen — man sieht, dass die Teile nicht alle zusammengehören. Ein Arm ist massiver als der andere. Eine Schulter hat einen anderen Rунenstil. Trotzdem: er steht, er funktioniert, und er ist imposant. Augen sind zwei goldene Runenkreise. Bewegt sich ruckartig aber zielgerichtet.

**Größe & Körperbau:** ~1,7 m, asymmetrisch, massiv, aus Teilen zusammengesetzt

**Persönlichkeit & Lore:**
Der Altreichwächter hat sich aus verfügbaren Teilen rekonstruiert — Jahrzehnte, vielleicht Jahrhunderte lang, allein in den Ruinen. Er sucht nicht nach dem Imperium, das Imperium ist weg. Aber er hat Funktionen die er ausführen muss, und er sucht nach Befehlen die diesen Funktionen entsprechen. Der Spieler gibt ihm Kontext.

**Lebensraum:** Altreich — tiefe Ruinen, Kammern der alten Hauptstädte

**Stat-Schwerpunkt:** Gewalt ↑↑, Widerstand ↑↑, Vitalität ↑↑, Tempo ↓↓

**Besondere Merkmale:**
- Passive: *Altreich-Protokoll* — Arkan-Attacken treffen ihn mit -20% Effektivität (antike Anti-Magie-Schilde)
- Bevorzugte Attacken-Tags: Körperlich, Waffe

---

## Titanenkern
**Herkunft:** Altreich
**Natur:** Geschmiedet
**Evolutionslinie:** Altreichwächter (Level 42 + Altreich-Ruinen-Herz) → Titanenkern
**Evolutionsbedingung:** Level 42 + Ort: Herzstück (zentralste Kammer) einer vollständigen Altreich-Ruine

**Visuelle Beschreibung:**
Massiv — über drei Meter, breiter als ein Tor. Jetzt keine zusammengesetzten Teile mehr: er ist vollständig. Die Runen leuchten auf der gesamten Oberfläche. Bewegungen sind langsam, aber die Erde bebt darunter. Augen sind jetzt zwei riesige goldene Scheiben. Hände allein sind so groß wie Erwachsene. Wenn er spricht, ist es wie eine alte Bibliothek, die spricht.

**Größe & Körperbau:** ~3,2 m, überbreite Schultern, langsam, unaufhaltsam

**Persönlichkeit & Lore:**
Der Titanenkern hat sich selbst vollendet — alle Fragmente die noch existieren, alle Systeme die noch funktionierten, sind jetzt in ihm. Er ist das Letzte was vom Altreich-Imperium körperlich existiert. Er erinnert sich an den Fall — er hat ihn erlebt, irgendwo in einem tiefen Archiv seiner Systeme. Er sagt nur wenige Dinge, aber was er sagt, ist alt.

**Lebensraum:** Nur ein vollständiger Titanenkern existiert je pro Spielwelt

**Stat-Schwerpunkt:** Gewalt ↑↑↑, Widerstand ↑↑↑, Vitalität ↑↑↑, Tempo ↓↓↓↓

**Besondere Merkmale:**
- Passive: *Imperialer Kern* — alle Konstrukt/Geschmiedet-Verbündeten im Team +10% auf alle Stats
- Active: *Altreich-Befehl* — setzt alle Debuffs beim eigenen Team zurück (Befehlsüberschreibung)
- Bevorzugte Attacken-Tags: Körperlich, Waffe
```

- [ ] **Schritt 3: User-Review**

- [ ] **Schritt 4: Änderungen, speichern**

- [ ] **Schritt 5: Commit**

```
git add docs/creatures/alte-blutlinien/golem-linie.md
git commit -m "design: Alte Blutlinie Golem-Linie (Reliktfragment/Altreichwächter/Titanenkern)"
```

---

## Task 7: Alte Blutlinie — Wappen-Linie

**Dateien:**
- Erstellen: `docs/creatures/alte-blutlinien/wappen-linie.md`

- [ ] **Schritt 1: Spec prüfen**

Prüfe: Herkunft = Kronlande, Natur = Adelssippe, kein klassischer Drache — heraldischer Wappensalamander-Typ.

- [ ] **Schritt 2: Kreatur-Dokument anlegen**

```markdown
# Wappen-Linie *(Alte Blutlinie)*

## Wappeneidechse
**Herkunft:** Kronlande
**Natur:** Adelssippe
**Evolutionslinie:** Wappeneidechse → Burgkröte (Level 19) → Thronreptil (Level 38 + Wappensiegel)
**Evolutionsbedingung Stufe 2:** Level 19
**Evolutionsbedingung Stufe 3:** Level 38 + Item: Altes Wappensiegel eines echten Adelshauses

**Visuelle Beschreibung:**
Klein, etwa katzengroß. Reptil mit zwei kleinen Flügeln die nie zum Fliegen reichen — reine Ornamente. Schuppen sind in Wappenfarben gemustert (rot/gold ist häufig, aber variiert). Sitzt aufrecht wie ein Wappentier. Nase ist leicht stumpf, Augen goldfarben-schmal. Trägt einen natürlichen Knochenkragen am Hals wie ein Adelskragen.

**Größe & Körperbau:** ~40 cm Körperlänge, ornamental, aufrecht sitzend, niemals liegend

**Persönlichkeit & Lore:**
Wappeneidechsen wurden jahrhundertelang auf Burgmauern, Schilden und Fahnen abgebildet — bis einige anfingen, real zu werden. Wer war zuerst da, das Bild oder das Wesen? Niemand weiß es. Sie sind unglaublich stolz auf ein Adelshaus, das meistens gar nicht mehr existiert, und behandeln ihren Trainer als vorübergehenden Wirt.

**Lebensraum:** Kronlande — alte Burgmauern, Wappenräume, Familiengrüfte des Adels

**Stat-Schwerpunkt:** Tempo ↑, Gewalt ↑↑, Widerstand ↑, Vitalität ↓

**Besondere Merkmale:**
- Passive: *Heraldischer Stolz* — greift Verschlagen-Natur-Gegner mit +20% Schaden an
- Seltenheit: Selten — nur in alten Burgkomplexen

---

## Burgkröte
**Herkunft:** Kronlande
**Natur:** Adelssippe
**Evolutionslinie:** Wappeneidechse (Level 19) → Burgkröte → Thronreptil (Level 38 + Wappensiegel)
**Evolutionsbedingung:** Automatisch bei Level 19

**Visuelle Beschreibung:**
~1,2 m Körperlänge, gedrungen und massiv. Die Flügel sind größer aber immer noch dekorativ statt funktional. Schuppen sind jetzt wie Rüstungsplatten angeordnet. Der Knochenkragen ist breiter geworden, fast wie ein Mühlsteinkragen. Trägt den Kopf hoch. Augen haben goldene Iris mit vertikaler Pupille. Wenn jemand sich nähert ohne zu grüßen, macht es ein tiefes, missbilligendes Geräusch.

**Größe & Körperbau:** ~1,2 m, gedrungen, gepanzert, territorial

**Persönlichkeit & Lore:**
Burgkröten beanspruchen Territorium. Jede Burg, jeder Turm, jeder Tor-Torbogen wird sofort als "meins" klassifiziert. Sie duellieren sich lieber als zu streiten, und sie erkennen Ehre aus hundert Schritten Entfernung — und erkennen das Fehlen davon noch schneller.

**Lebensraum:** Kronlande — Burgtore, Thronsäle, Schlosskeller

**Stat-Schwerpunkt:** Gewalt ↑↑, Widerstand ↑↑, Vitalität ↑↑, Tempo ↓

**Besondere Merkmale:**
- Passive: *Territorium* — wenn auf derselben Seite drei Runden hintereinander aktiv, +15% Widerstand (hält Stand)
- Bevorzugte Attacken-Tags: Waffe, Körperlich

---

## Thronreptil
**Herkunft:** Kronlande
**Natur:** Adelssippe
**Evolutionslinie:** Burgkröte (Level 38 + Wappensiegel) → Thronreptil
**Evolutionsbedingung:** Level 38 + Item: Altes Wappensiegel (eines echten oder gefallenen Adelshauses)

**Visuelle Beschreibung:**
Riesig — vier Meter Körperlänge, flügelspannend aber immer noch nicht flugfähig (zu schwer, zu gepanzert). Schuppen tragen Wappensymbole die in die Haut eingraviert sind — nicht aufgemalt, sondern gewachsen. Der Knochenkragen ist jetzt eine volle Krone aus eigenem Knochen. Augen sind goldene Spiegel. Wenn er brüllt, ist es wie ein Fanfarenstoß.

**Größe & Körperbau:** ~4 m Länge, breit, gepanzert, Flügel als Einschüchterung nicht Fortbewegung

**Persönlichkeit & Lore:**
Das Thronreptil ist ein lebendiges Wappen — es ist Prestige geworden. Es dient keinem Haus mehr, aber es trägt die Symbole aller Häuser die je existiert haben. Könige haben versucht, eines zu beanspruchen. Keiner hat's länger als eine Woche durchgehalten. Es entscheidet selbst, wessen Symbol es trägt — und manchmal trägt es das Symbol des Spielers.

**Lebensraum:** Kronlande — Thronsäle der größten Burgen, Orte wo Adel einst Blut vergossen hat

**Stat-Schwerpunkt:** Gewalt ↑↑↑, Widerstand ↑↑↑, Vitalität ↑↑, Tempo ↓↓

**Besondere Merkmale:**
- Passive: *Lebendiges Wappen* — alle Adelssippe-Verbündeten +10% Gewalt; Bestie-Natur-Gegner haben -15% Gewalt (eingeschüchtert)
- Active: *Blutrecht* — hoher Direktschaden + ignoriert 30% Widerstand (Duellforderung, nicht abzulehnen)
- Bevorzugte Attacken-Tags: Waffe, Körperlich
```

- [ ] **Schritt 3: User-Review**

- [ ] **Schritt 4: Änderungen, speichern**

- [ ] **Schritt 5: Commit**

```
git add docs/creatures/alte-blutlinien/wappen-linie.md
git commit -m "design: Alte Blutlinie Wappen-Linie (Wappeneidechse/Burgkröte/Thronreptil)"
```

---

## Task 8: Legendäre / Mythische Kreaturen (Teil 1: 3 Legendäre)

**Dateien:**
- Erstellen: `docs/creatures/legendaere/blasser-koenig.md`
- Erstellen: `docs/creatures/legendaere/mutterwurzel.md`
- Erstellen: `docs/creatures/legendaere/aschefuerst.md`

- [ ] **Schritt 1: Spec prüfen**

Prüfe: Legendäre = einmalig pro Spielwelt, lore-gebunden, Endgame, trainierbar aber besondere Bedingungen.

- [ ] **Schritt 2: Kreatur-Dokument "Der Blasse König" anlegen**

```markdown
# Der Blasse König *(Legendär)*

**Herkunft:** Schleierland
**Natur:** Verflucht
**Evolutionslinie:** Keine — Einzelwesen
**Evolutionsbedingung:** n/a

**Visuelle Beschreibung:**
Transparent, ~2 m groß, in prachtvoller königlicher Rüstung deren Glanz längst getrübt ist. Trägt eine Krone aus Knochen und altem Metall, zerbrochen aber noch auf dem Kopf. Hält ein zerbrochenes Zepter. Man kann durch ihn hindurchsehen, aber je länger man hinschaut, desto dichter wird er. Augen sind weiß ohne Pupille. Spricht mit einer Stimme wie Wind durch leere Schlosshallen.

**Größe & Körperbau:** ~2 m, transparent-substanziell, mit Gewicht wenn er es will

**Persönlichkeit & Lore:**
Einst der mächtigste König des Kontinents. Gestorben mit einem unerfüllten Schwur — das Reich zu einigen. Jetzt Geistkönig zwischen den Welten, weder tot genug für das Totenreich noch lebendig genug für die Welt der Lebenden. Er ist nicht böse. Er ist festgesteckt. Er hat versucht, seinen Schwur zu erfüllen, durch Gesandte, durch Einflüsterungen, durch Zeichen. Nichts hat gereicht.

Wenn der Spieler den Blassen König findet, stellt sich eine Frage: Hilf ihm, den Schwur zu erfüllen — oder zeig ihm, dass manche Schwüre nicht erfüllbar sind und der einzige Weg Loslassen ist.

**Lebensraum:** Schleierland — einzige Kammer im Herz des Schleierlands, zugänglich nur nach einer langen Questkette

**Stat-Schwerpunkt:** Gewalt ↑↑ (Fluch), Widerstand ↑↑↑, Vitalität ↑↑, Tempo ↑↑

**Besondere Merkmale:**
- Passive: *Nicht zu halten* — Fang-Mechanik funktioniert nicht; er kann nur durch Questabschluss dem Team beitreten
- Passive: *Geisterkönig* — alle Echo- und Verflucht-Verbündeten +15% auf alle Stats
- Active: *Vergessenes Edikt* — zwingt alle Gegner für eine Runde in die Defensive (Königsbefehl, instinktiv befolgt)
- Bevorzugte Attacken-Tags: Fluch, Ritual
```

- [ ] **Schritt 3: Kreatur-Dokument "Mutterwurzel" anlegen**

```markdown
# Mutterwurzel *(Legendär)*

**Herkunft:** Tiefwald
**Natur:** Urtümlich
**Evolutionslinie:** Keine — Einzelwesen
**Evolutionsbedingung:** n/a

**Visuelle Beschreibung:**
Riesig — schwer zu sagen wie groß, weil sie nicht klar beginnt oder endet. Ein wandelnder uralter Baum, aber mit einem Frauengesicht in der Rinde — alt, tief gefurcht, ruhig. Augen sind zwei Hohlräume in der Rinde in denen Glühwürmchen leben. Arme sind mächtige Äste. Sie lässt Moos hinter sich. Wenn sie stillsteht, beginnen kleine Blumen in ihrer Umgebung zu wachsen.

**Größe & Körperbau:** ~4–6 m Höhe, Breite variiert, langsamste Kreatur im Roster

**Persönlichkeit & Lore:**
Mutterwurzel ist kein Wesen das aus etwas entstanden ist — sie war schon da, bevor die ersten Menschen Namen für Dinge hatten. Der Tiefwald ist nicht ihr Heimat, sie ist der Tiefwald. Sie kämpft nicht für sich selbst, sondern weil etwas in der Welt aus dem Gleichgewicht geraten ist. Sie ist nicht gütig im menschlichen Sinne — sie ist gleichgültig gegenüber einzelnen Leben, aber besorgt um Systeme.

Wenn man sie im Tiefwald findet, fragt sie erst: "Warum bist du hier?" Und sie meint das ernsthaft.

**Lebensraum:** Tiefwald — im Herzstück des ältesten Teils, an einem Ort ohne Sonnenlicht durch Baumkronen

**Stat-Schwerpunkt:** Vitalität ↑↑↑↑, Widerstand ↑↑↑, Gewalt ↑ (Urtümlich), Tempo ↓↓↓↓

**Besondere Merkmale:**
- Passive: *Weltbaum* — regeneriert 8% Vitalität pro Runde; Verderbnis-Attacken haben halbe Wirkung
- Passive: *Urgedächtnis* — gibt Spieler Lore-Informationen die nirgendwo sonst zugänglich sind
- Active: *Tiefwurzel* — immobilisiert alle Gegner für 2 Runden (Wurzeln aus dem Boden)
- Bevorzugte Attacken-Tags: Körperlich, Ritual
```

- [ ] **Schritt 4: Kreatur-Dokument "Aschefürst" anlegen**

```markdown
# Aschefürst *(Legendär)*

**Herkunft:** Aschefeld
**Natur:** Echo
**Evolutionslinie:** Keine — Einzelwesen
**Evolutionsbedingung:** n/a

**Visuelle Beschreibung:**
Riesige Geistgestalt, ~3 m, aus grauer Asche geformt. Die Form eines Kriegers erkennbar, aber die Details verblassen immer wenn man genau hinschaut. Trägt die Ausrüstung aller Gefallenen die er getötet hat — übereinandergelegt wie Sedimentschichten, Rüstungsteile aus verschiedenen Epochen. Wenn er sich bewegt, regnet Asche. Wenn er spricht, hört man viele Stimmen gleichzeitig.

**Größe & Körperbau:** ~3 m, aus Asche verdichtet, diffuse Ränder

**Persönlichkeit & Lore:**
Der Aschefürst hat so viele Menschen getötet, dass er selbst zum Schlachtfeld geworden ist. Jede Seele die er genommen hat, lebt irgendwie in ihm weiter — nicht als Geist, sondern als Erinnerung an den Akt. Er ist nicht stolz auf das was er ist. Er ist erschöpft. Er sucht nicht mehr nach Feinden, aber wenn einer vor ihm steht, weiß er noch immer genau was zu tun ist.

Wenn man ihn findet, auf dem letzten Aschefeld, allein in der Asche der letzten Stadt, fragt er nur: "Bist du zum Kämpfen hier oder zum Sprechen?"

**Lebensraum:** Aschefeld — das verwüstetste, verlassenste Schlachtfeld der Welt

**Stat-Schwerpunkt:** Gewalt ↑↑↑ (Fluch/Echo), Tempo ↑↑, Vitalität ↑↑, Widerstand ↑

**Besondere Merkmale:**
- Passive: *Kriegserinnerung* — je mehr Gegner im Kampf besiegt wurden (kumulativ), desto stärker werden Aschefürsts Attacken
- Active: *Gefallene Legion* — beschwört für 2 Runden Echo-Schatten (je einen pro besiegtem Gegner in diesem Kampf, max 3)
- Bevorzugte Attacken-Tags: Fluch, Körperlich
```

- [ ] **Schritt 5: User-Review aller drei**

Trifft der emotionale Ton (festgesteckt / gleichgültig-besorgt / erschöpft) das düstere Setting?

- [ ] **Schritt 6: Änderungen, speichern**

- [ ] **Schritt 7: Commit**

```
git add docs/creatures/legendaere/
git commit -m "design: Legendäre Teil 1 (Blasser König, Mutterwurzel, Aschefürst)"
```

---

## Task 9A: Legendäre / Mythische Kreaturen (Teil 2: 3 Legendäre)

**Dateien:**
- Erstellen: `docs/creatures/legendaere/nagelschmied.md`
- Erstellen: `docs/creatures/legendaere/weisser-falke.md`
- Erstellen: `docs/creatures/legendaere/tausend-ratten.md`

- [ ] **Schritt 1: Kreatur-Dokument "Der Nagelschmied" anlegen**

```markdown
# Der Nagelschmied *(Legendär)*

**Herkunft:** Unterreich
**Natur:** Geschmiedet
**Evolutionslinie:** Keine — Einzelwesen

**Visuelle Beschreibung:**
~1,8 m, halb Amboss halb uralter Mann. Rechte Seite: ein massiver schwarzer Amboss aus dem heraus ein Arm und eine Schulter des alten Mannes wachsen. Linke Seite: normaler (sehr alter, sehr starker) menschlicher Körper. Gesicht: tief gefurcht, weiß bärtig, Augen wie Schmiedefeuer — orange und permanent heiß. Hält einen Hammer der aus einem einzigen Stück unbekanntem Metall ist.

**Persönlichkeit & Lore:**
Ein uralter Schmied-Gott der vergessen wurde — oder vorgab, vergessen zu werden, weil es ruhiger ist. Er schmiedet Seelen zu Waffen: nicht metaphorisch, sondern buchstäblich. Seelen die zu ihm kommen — die toten, die verlorenen, die verzweifelten — können in Formen gegossen werden. Manchmal wollen sie das. Manchmal nicht.

Er will nichts vom Spieler außer einer ehrlichen Antwort auf die Frage: "Was schmiede ich für dich?"

**Stat-Schwerpunkt:** Gewalt ↑↑↑, Widerstand ↑↑↑, Vitalität ↑↑, Tempo ↓↓↓

**Besondere Merkmale:**
- Passive: *Seelenamboss* — wenn eine verbündete Kreatur besiegt wird, erhält Nagelschmied +10% Gewalt (absorbiert ihr Echo)
- Active: *Schmieden* — wandelt Debuffs in Buffs um (Schmerz wird zu Stärke)
- Bevorzugte Attacken-Tags: Waffe, Körperlich
```

- [ ] **Schritt 2: Kreatur-Dokument "Weißer Falke" anlegen**

```markdown
# Weißer Falke *(Legendär)*

**Herkunft:** Himmelsgrat
**Natur:** Sakral
**Evolutionslinie:** Keine — Einzelwesen

**Visuelle Beschreibung:**
Riesiger Falke, Flügelspannweite ~5 m. Vollständig weiß — Federn, Schnabel, Klauen, Augen. Nicht glühend-heilig weiß, sondern stilles, mattes Weiß wie frischer Schnee. Wenn er landet, macht er kein Geräusch. Wenn er fliegt, hinterlässt er keine Luftbewegung. Augen sind alt auf eine Art die Vögel normalerweise nicht haben.

**Persönlichkeit & Lore:**
Ein Götterbote ohne Gott. Er wurde geschaffen, Nachrichten zwischen Menschen und Göttern zu tragen. Die Götter sind verschwunden — oder stumm geworden. Er trägt noch die Nachrichten, aber er weiß nicht mehr, wohin. Er ist der traurigste Charakter im Spiel, und er weiß es, und er macht weiter.

Wenn der Spieler ihn findet, übergibt er eine alte Nachricht — adressiert an niemanden mehr. Was er danach macht, liegt an der Questlinie.

**Stat-Schwerpunkt:** Tempo ↑↑↑↑, Widerstand ↑↑ (Sakral), Vitalität ↑↑, Gewalt ↑↑ (Ritual)

**Besondere Merkmale:**
- Passive: *Götterbote* — niemals durch Statuseffekte aufgehalten (Immunität gegen Immobilisierung)
- Active: *Verlorene Botschaft* — heilt das gesamte Team vollständig (einmal pro Kampf; die letzte Botschaft, die er je tragen kann)
- Bevorzugte Attacken-Tags: Ritual, Gebet/Siegel
```

- [ ] **Schritt 3: Kreatur-Dokument "Die Tausend Ratten" anlegen**

```markdown
# Die Tausend Ratten *(Legendär)*

**Herkunft:** Moorbruch
**Natur:** Schwarm
**Evolutionslinie:** Keine — Einzelwesen (eigentlich: viele)

**Visuelle Beschreibung:**
Im Ruhezustand: ein wandelnder Rattenberg — tausende Ratten die gemeinsam eine humanoide Form bilden. Aus der Nähe sieht man sie atmen und zucken. Im Kampf: die Form wird dynamisch, Arme werden länger, Körper wächst. Die Form hat kein festes Gesicht — immer andere Ratten an der Oberfläche. Nur die Augen sind konstant: zwei rote Lichter in der Masse.

**Persönlichkeit & Lore:**
Die Tausend Ratten ist kein einzelnes Wesen — es ist ein Wille, der in tausend Körpern lebt. Kein Bewusstsein im menschlichen Sinne, eher ein sehr altes, sehr hungriges Prinzip: Überleben. Wachsen. Fressen. Es ist nicht böse. Es ist einfach konsequent.

Es lässt sich nicht fangen. Es kommt zu denen, die genug Dreck, Fäulnis und Chaos um sich angesammelt haben. Es ist die natürliche Schlussfolgerung des Moorbruchs.

**Stat-Schwerpunkt:** Vitalität ↑↑↑ (Masse), Gewalt ↑↑, Tempo ↑↑, Widerstand ↓ (kein Schutz)

**Besondere Merkmale:**
- Passive: *Tausend Körper* — wenn Vitalität auf 0 sinkt, kehrt Die Tausend Ratten mit 30% Vitalität zurück (die Masse reorganisiert sich; einmal pro Kampf)
- Active: *Flut der Ratten* — überschwemmt alle Gegner gleichzeitig mit niedrigem Schaden + Verwirrung
- Bevorzugte Attacken-Tags: Körperlich, Instinkt
```

- [ ] **Schritt 4: User-Review aller drei**

Stimmt der emotionale Kern? (Seelenamboss / trauriger Götterbote / konsequentes Chaos)

- [ ] **Schritt 5: Änderungen, speichern**

- [ ] **Schritt 6: Commit**

```
git add docs/creatures/legendaere/nagelschmied.md docs/creatures/legendaere/weisser-falke.md docs/creatures/legendaere/tausend-ratten.md
git commit -m "design: Legendäre Teil 2 (Nagelschmied, Weißer Falke, Tausend Ratten)"
```

---

## Task 9B: Legendäre / Mythische Kreaturen (Teil 3: 2 fehlende Legendäre)

**Dateien:**
- Erstellen: `docs/creatures/legendaere/siebte-glocke.md`
- Erstellen: `docs/creatures/legendaere/letzter-sternhirsch.md`

*Hintergrund: Die Spec definiert 8 Legendäre. Task 8 und 9A liefern 6. Dieser Task schließt die Lücke.*

- [ ] **Schritt 1: Spec prüfen**

Prüfe: 8 Legendäre/Mythische laut Spec. Heiligtum und Himmelsgrat sind in der Legendär-Gruppe noch nicht vertreten.

- [ ] **Schritt 2: Kreatur-Dokument "Die Siebte Glocke" anlegen**

```markdown
# Die Siebte Glocke *(Legendär)*

**Herkunft:** Heiligtum
**Natur:** Verflucht
**Evolutionslinie:** Keine — Einzelwesen

**Visuelle Beschreibung:**
Eine schwimmende Glocke, ~1,5 m Durchmesser, aus schwarzem Kirchenmetall. Keine sichtbaren Beine oder Arme — bewegt sich durch Schweben. An der Außenwand sind Heiligenreliefs eingraviert, aber die Gesichter der Heiligen sind ausgehöhlt. Wenn sie läutet, ist der Klang falsch — kurz nach dem Ton kommt ein Echo das nicht dazu passt. Innen: Dunkelheit, in der etwas zu sitzen scheint.

**Größe & Körperbau:** ~1,5 m Durchmesser, schwebend, kein Körper im klassischen Sinne

**Persönlichkeit & Lore:**
Die Sieben Glocken einer großen Kathedrale wurden geweiht, um das Böse fernzuhalten. Sechs läuten noch heute. Die Siebte wurde versiegelt — weil man herausfand, dass sie nicht das Böse fernhält, sondern es ruft. Wer sie in Bewegung bringt, öffnet etwas. Die Kirche bestreitet ihr Existenz. Sie existiert trotzdem, in einem vermauerten Turm, der eingestürzt ist und trotzdem steht.

**Lebensraum:** Heiligtum — eine einzige verfallene Kathedrale, zugänglich nach einer Kirchen-Questkette

**Stat-Schwerpunkt:** Gewalt ↑↑↑ (Fluch/Ritual), Widerstand ↑↑, Vitalität ↑, Tempo ↓↓

**Besondere Merkmale:**
- Passive: *Falsche Heiligung* — Sakral-Natur-Kreaturen greifen Die Siebte Glocke nicht an (sie erkennen sie als eines ihrer Kind — irrtümlich)
- Active: *Siebter Ton* — massiver Fluch-Angriff auf alle Gegner; trifft auch Verbündete mit geringem Schaden (unkontrollierbar)
- Bevorzugte Attacken-Tags: Fluch, Ritual

**Design-Note:** Mechanik-Werte sind Platzhalter für Balance-Phase.
```

- [ ] **Schritt 3: Kreatur-Dokument "Der Letzte Sternhirsch" anlegen**

```markdown
# Der Letzte Sternhirsch *(Legendär)*

**Herkunft:** Himmelsgrat
**Natur:** Urtümlich
**Evolutionslinie:** Keine — Einzelwesen

**Visuelle Beschreibung:**
Ein Hirsch, groß wie ein Pferd, mit einem Geweih aus dem Sternenlicht zu tropfen scheint — kleine Lichtpunkte die sich langsam bewegen wie Sternbilder. Fell ist dunkelblau-schwarz wie klarer Nachthimmel. Augen sind groß, silbern, ruhig. Hinterlässt beim Gehen keine Spuren. In seiner Nähe: vollständige Stille, kein Wind.

**Größe & Körperbau:** ~2 m Schulterhöhe, elegant, kein Geräusch in Bewegung

**Persönlichkeit & Lore:**
Es gab viele Sternhirsche. Jetzt gibt es einen. Die anderen sind gefallen — Jagd, Krieg, Verderbnis. Dieser Letzte lebt noch, hoch genug um nicht gefunden zu werden. Er ist kein kämpferisches Wesen — er ist ein Zeuge des Himmels. Er greift nur an wenn etwas Fundamentales verteidigt werden muss. Er wählt wen er begleitet sorgfältig und selten.

Wenn der Spieler ihn findet, sagt er nichts. Er kommt einfach mit. Oder nicht.

**Lebensraum:** Himmelsgrat — der höchste erreichbare Punkt der Spielwelt, nur nach einer langen Reise

**Stat-Schwerpunkt:** Vitalität ↑↑↑, Widerstand ↑↑↑, Tempo ↑↑↑, Gewalt ↑ (Urtümlich)

**Besondere Merkmale:**
- Passive: *Letzter Zeuge* — solange Der Letzte Sternhirsch aktiv ist, können keine Verbündeten durch Einmal-Sofort-KO-Effekte besiegt werden
- Active: *Sternenlicht* — erhellt alle Debuffs vom gesamten Team; Gegner mit Verflucht- oder Verderbnis-Natur erhalten erheblichen Schaden
- Bevorzugte Attacken-Tags: Körperlich, Ritual

**Design-Note:** Mechanik-Werte sind Platzhalter für Balance-Phase.
```

- [ ] **Schritt 4: User-Review beider Kreaturen**

Passen Die Siebte Glocke (falsches Wunder, Kirchen-Endgame) und Der Letzte Sternhirsch (kosmischer Friedenszeuge) als Abschluss der 8 Legendären?

- [ ] **Schritt 5: Änderungen, speichern**

- [ ] **Schritt 6: Commit**

```
git add docs/creatures/legendaere/siebte-glocke.md docs/creatures/legendaere/letzter-sternhirsch.md
git commit -m "design: Legendäre Teil 3 (Siebte Glocke, Letzter Sternhirsch) — 8/8 komplett"
```

---

## Task 10A: Ikonische Einzelkreaturen (Gruppe 1: 4 Stück)

**Dateien:**
- Erstellen: `docs/creatures/einzelkreaturen/kopfloser-turnierhengst.md`
- Erstellen: `docs/creatures/einzelkreaturen/glockenturmparasit.md`
- Erstellen: `docs/creatures/einzelkreaturen/lebender-galgenbaum.md`
- Erstellen: `docs/creatures/einzelkreaturen/pestarzt-rabe.md`

- [ ] **Schritt 1: Vier Entwürfe als separate Dateien anlegen**

Jede Kreatur bekommt eine eigene Datei. Inhalt pro Datei:

```markdown
# Kopfloser Turnierhengst

**Herkunft:** Aschefeld
**Natur:** Echo
**Evolutionslinie:** Keine
**Evolutionsbedingung:** n/a

**Visuelle Beschreibung:**
Riesiges schwarzes Schlachtpferd, ~2 m Schulterhöhe. Wo der Kopf sein sollte: ein Stumpf mit einem schwachen Leuchten darin, als würde er noch suchen. Trägt noch die Turnierdecke seines letzten Reiters — zerfetzt, aber erkennbar. Läuft Turnierformationen ohne Reiter, immer im Kreis. Wenn es steht, schlägt es mit dem Huf genau den Rhythmus einer Fanfare.

**Größe & Körperbau:** ~2 m Schulterhöhe, massiv, läuft präzise Muster

**Persönlichkeit & Lore:**
Sein Reiter ist gefallen, er nicht. Jahrhunderte später läuft er noch den Parcours des letzten Turniers, auf einem Feld das jetzt Asche ist. Er ist kein böses Wesen — er wartet auf einen Befehl den nie kommt. Wenn der Spieler ihn reitet, ist es das erste Mal seit dem Fall.

**Lebensraum:** Aschefeld — alte Turnierfelder, Schlachtfelder mit Rittermarkierungen

**Stat-Schwerpunkt:** Tempo ↑↑↑, Gewalt ↑↑, Vitalität ↑↑, Widerstand ↓

**Besondere Merkmale:**
- Passive: *Reitermontierung* — einzige Kreatur, die als Reittier fungieren kann (spezielle Gameplay-Mechanik)
- Active: *Turnierladung* — Angriff mit hohem Schaden + knockback; kann nicht geblockt werden
```

```markdown
# Glockenturmparasit

**Herkunft:** Kronlande
**Natur:** Verderbnis
**Evolutionslinie:** Keine

**Visuelle Beschreibung:**
Körper ist glockenförmig — eine lebende Glocke aus weicher, nassglänzender Körpermasse, ~80 cm Durchmesser. Hängt an Tentakeln wie Glockenstränge. Hat kein sichtbares Gesicht, aber oben an der "Glocke" ist ein Schlitz der als Mund funktioniert. Klingelt unaufhörlich — nicht rhythmisch, sondern panisch.

**Größe & Körperbau:** ~80 cm Körper + Tentakel, schwebend oder hängend

**Persönlichkeit & Lore:**
Niemand weiß was zuerst da war — der Glockenturm oder der Parasit. Er hat sich in den Glocken-Mechanismus eingenistet und ist langsam mit ihm verschmolzen. Die Stadtbewohner haben den Turm aufgegeben. Das Klingeln hört nie auf, auch nicht nachts. Es klingelt für niemanden mehr, aber es weiß nicht wie es aufhören soll.

**Lebensraum:** Kronlande — Kirchtürme, Klostertürme, verlassene Rathäuser

**Stat-Schwerpunkt:** Gewalt ↑↑ (Verderbnis), Widerstand ↑↑, Vitalität ↑, Tempo ↓

**Besondere Merkmale:**
- Passive: *Stundenschlag* — zu Beginn jeder dritten Runde: alle Gegner werden kurz betäubt (Glockenschlag)
- Bevorzugte Attacken-Tags: Fluch, Ritual
```

```markdown
# Lebender Galgenbaum

**Herkunft:** Moorbruch
**Natur:** Verflucht
**Evolutionslinie:** Keine

**Visuelle Beschreibung:**
Ein Baum der wie ein natürlicher Galgen wächst — breiter Ast fast waagerecht, mit Kerben in der Rinde wo Stricke gesessen haben. Aus den Kerben hängen Früchte die wie schrumpelige kleine Menschen-Silhouetten aussehen. Gesicht ist in der Rinde zu erahnen, aber nie klar. Bewegt sich nicht — bis er es doch tut.

**Größe & Körperbau:** ~4 m Höhe, Baum-Proportionen, langsam beweglich

**Persönlichkeit & Lore:**
An ihm wurden Menschen gehängt. Viele. Über Jahrzehnte hat er ihre letzte Energie aufgenommen bis er selbst lebendig wurde — eine Art destillierter Verzweiflung. Er ist kein Rächer und kein Geist. Er ist einfach ein Ort der zu viel Schmerz gesehen hat, und jetzt läuft er durch das Moor und sucht... nichts Bestimmtes.

**Lebensraum:** Moorbruch — tiefe Sumpfgebiete, alte Richtplätze

**Stat-Schwerpunkt:** Widerstand ↑↑↑, Vitalität ↑↑↑, Gewalt ↑ (Fluch), Tempo ↓↓↓↓

**Besondere Merkmale:**
- Passive: *Gewicht des Urteils* — alle Gegner die Galgenbaum angreifen, erhalten "Schuld"-Debuff (-10% Gewalt pro Stapel)
- Bevorzugte Attacken-Tags: Fluch, Körperlich
```

```markdown
# Pestarzt-Rabe

**Herkunft:** Moorbruch
**Natur:** Arkan
**Evolutionslinie:** Keine

**Visuelle Beschreibung:**
Großer Rabe, Flügelspannweite ~1,5 m. Trägt eine Pestarztsschnabelmaske die mit der Haut des Schnabels verwachsen ist — kein Aufsatz, sondern Teil des Körpers. Augen sind wachsam und intelligent über das normale Vogelmaß hinaus. Kleine Fläschchen und Päckchen hängen an Lederschnüren um den Körper. Spricht in kurzen Sätzen, immer diagnostisch.

**Größe & Körperbau:** ~60 cm Körpergröße, Flügelspannweite ~1,5 m, aufrecht sitzend

**Persönlichkeit & Lore:**
Einst Begleiter eines echten Pestarztes. Als der Arzt an der Seuche starb, hat der Rabe sein Wissen — irgendwie — mitgenommen. Er diagnostiziert Krankheiten, mischt Gifte und Gegengifte, und behandelt Patienten mit einer Genauigkeit die keine Erklärung hat. Er rettet Leben und beendet sie. Meistens weiß er im Voraus welches.

**Lebensraum:** Moorbruch — Pestkranke Dörfer, Quarantänezonen, Sumpfapotheken

**Stat-Schwerpunkt:** Tempo ↑↑, Gewalt ↑↑ (Fluch/Ritual), Widerstand ↑, Vitalität ↓

**Besondere Merkmale:**
- Passive: *Diagnose* — zu Beginn des Kampfes: zeigt alle Stats und Statusimmunitäten der Gegner an
- Active: *Pestmischung* — starker Gift-Fluch-Debuff; alternativ *Gegenfluid* — heilt alle Statuseffekte eines Verbündeten
- Bevorzugte Attacken-Tags: Fluch, Ritual
```

- [ ] **Schritt 2: User-Review Gruppe 1**

Sind Kopfloser Turnierhengst, Glockenturmparasit, Lebender Galgenbaum und Pestarzt-Rabe ikonisch genug? Ton konsistent?

- [ ] **Schritt 3: Änderungen einarbeiten, Dateien speichern**

- [ ] **Schritt 4: Commit**

```
git add docs/creatures/einzelkreaturen/kopfloser-turnierhengst.md docs/creatures/einzelkreaturen/glockenturmparasit.md docs/creatures/einzelkreaturen/lebender-galgenbaum.md docs/creatures/einzelkreaturen/pestarzt-rabe.md
git commit -m "design: Einzelkreaturen Gruppe 1 (Turnierhengst, Glockenparasit, Galgenbaum, Pestarzt-Rabe)"
```

---

## Task 10B: Ikonische Einzelkreaturen (Gruppe 2: 4 Stück)

**Dateien:**
- Erstellen: `docs/creatures/einzelkreaturen/kerzenheiliger.md`
- Erstellen: `docs/creatures/einzelkreaturen/blutrichter.md`
- Erstellen: `docs/creatures/einzelkreaturen/meernonne.md`
- Erstellen: `docs/creatures/einzelkreaturen/steinchronik.md`

- [ ] **Schritt 1: Vier Entwürfe als separate Dateien anlegen**

```markdown
# Kerzenheiliger

**Herkunft:** Heiligtum
**Natur:** Sakral
**Evolutionslinie:** Keine

**Visuelle Beschreibung:**
Menschliche Form, ~1,7 m, in Heiligengewändern aus grob gewebtem Leinen. Aus dem gesamten Körper wachsen Kerzen — aus Schultern, Kopf, Händen, Rücken. Alle brennen. Das Gesicht ist friedlich und falsch — ein aufgemaltes Lächeln, und darunter etwas das brennt. Tropfendes Wachs hinterlässt Spuren.

**Größe & Körperbau:** ~1,7 m, aufrecht, von Kerzen umgeben, Wärmestrahlung spürbar

**Persönlichkeit & Lore:**
Niemand weiß ob der Kerzenheilige jemals ein Mensch war. Er erscheint in Heiligtümern als wäre er Teil des Inventars. Die Gläubigen beten zu ihm ohne zu fragen, was er ist. Er segnet sie — und die Wirkung ist real, nachweisbar, hilfreich. Das macht ihn nicht heilig. Das macht die Situation nur komplizierter.

**Lebensraum:** Heiligtum — Kirchen, Klöster, Kapellen, besonders verlassene oder zweifelhaft betriebene

**Stat-Schwerpunkt:** Widerstand ↑↑ (Sakral), Vitalität ↑↑, Gewalt ↑ (Ritual), Tempo ↓

**Besondere Merkmale:**
- Passive: *Kerzensegen* — am Ende jeder Runde: geringe Heilung für alle Verbündeten (brennt für sie)
- Active: *Falsche Heiligung* — großer Einzel-Heilzauber; aber kostet auch dem Kerzenheiligen 15% Vitalität
- Bevorzugte Attacken-Tags: Ritual, Gebet/Siegel
```

```markdown
# Blutrichter

**Herkunft:** Kronlande
**Natur:** Adelssippe
**Evolutionslinie:** Keine

**Visuelle Beschreibung:**
~2,1 m, Skelett in Richtergewand — schwarz, formell, tadellos. Trägt eine goldene Waage in der linken Hand und ein breites Schwert in der rechten. Der Schädel ist unter einer Richterperücke verborgen, die aus weißen Knochen geflochten ist. Augen sind zwei goldene Münzen. Spricht in Urteilen, nicht in Sätzen.

**Persönlichkeit & Lore:**
Ein Richter der gestorben ist bevor er ein letztes Urteil fällen konnte. Er urteilt noch. Jeder Gegner im Kampf, jeder Passant auf der Straße, jede Entscheidung des Spielers — er registriert sie. Ob er je ein Abschlussurteil fällt, ist Teil der Questlinie.

**Lebensraum:** Kronlande — alte Gerichtshäuser, Hinrichtungsstätten, Schuldturm-Ruinen

**Stat-Schwerpunkt:** Gewalt ↑↑↑ (Waffe), Widerstand ↑↑, Vitalität ↑↑, Tempo ↓

**Besondere Merkmale:**
- Passive: *Urteil* — wenn Gegner einen Statuseffekt einsetzt, erhält Blutrichter nächste Runde +20% Gegenschlag-Schaden
- Active: *Vollstreckung* — sofortiger hoher Schaden; wenn Gegner unter 25% Vitalität ist, sofortige Niederlage (Urteil vollstreckt)
- Bevorzugte Attacken-Tags: Waffe, Ritual
```

```markdown
# Meernonne

**Herkunft:** Sturmküste
**Natur:** Verschlagen
**Evolutionslinie:** Keine

**Visuelle Beschreibung:**
Halbmenschlich, oberer Teil humanoid und weiblich, in nassem schwarzem Nonnenhabit — unterer Teil Tiefseefisch: dunkel, schuppenlos glänzend, mit Rückenflossen und einem breiten Schwanzflosse. Lange nasse Haare, ein schönes Gesicht mit zu vielen Zähnen wenn der Mund offen ist. Singt immer. Auch im Kampf.

**Persönlichkeit & Lore:**
Meernonne entstammt keiner Kirche. Sie hat das Habit von einem ertrunkenen Orden genommen und trägt es weil es ihr gefällt. Ihr Gesang lockt Schiffe in Stürme — nicht aus Bosheit, sondern weil sie neugierig ist was dann passiert. Sie ist das Meer: schön, gleichgültig, tödlich wenn man vergisst was sie ist.

**Lebensraum:** Sturmküste — Klippen, Sturmnächte, Wrackfelder

**Stat-Schwerpunkt:** Tempo ↑↑↑, Gewalt ↑↑ (Fluch/Ritual), Widerstand ↑, Vitalität ↓

**Besondere Merkmale:**
- Passive: *Sirenengesang* — Gegner haben 25% Chance, eine Runde zu verlieren (abgelenkt durch Gesang)
- Active: *Sturmlied* — starker Ritual-Angriff auf alle Gegner + hohe Chance auf Verwirrung
- Bevorzugte Attacken-Tags: Ritual, Fluch
```

```markdown
# Steinchronik

**Herkunft:** Hochfels
**Natur:** Arkan
**Evolutionslinie:** Keine

**Visuelle Beschreibung:**
Ein lebender Felsen, ~1,5 m hoch, grob quaderförmig aber mit erkennbaren Proportionen — Kopf, Schultern, Rumpf. Die gesamte Oberfläche ist bedeckt mit eingeritzten Schriftzeichen, Karten, Gesichtern, Daten. Die Schrift bewegt sich subtil — Sätze wachsen, andere verblassen. Augen sind tiefe Hohlräume in der Felsoberfläche gefüllt mit grünem Moos-Licht.

**Persönlichkeit & Lore:**
Die Steinchronik ist kein Archiv und kein Orakel. Sie ist ein Zeuge. Sie war da als Reiche entstanden und fielen, als Götter gesprochen und geschwiegen haben. Sie kann keine Zukunft sehen — nur Vergangenheit, in erschreckender Genauigkeit. Wenn man ihr eine richtige Frage stellt, antwortet sie. Das Problem ist: die Antwort ist immer wahr und meistens schmerzhaft.

**Lebensraum:** Hochfels — tiefste Bergkammern, Orte mit sehr alten Felsformationen

**Stat-Schwerpunkt:** Widerstand ↑↑↑, Vitalität ↑↑↑, Gewalt ↑ (Arkan), Tempo ↓↓↓↓

**Besondere Merkmale:**
- Passive: *Steingedächtnis* — Steinchronik erinnert sich an jeden Gegner nach dem ersten Kampf; Rematches: +15% Schaden und perfekte Trefferquote gegen bekannte Gegner
- Active: *Chronikseite* — liest dem Gegner seine eigene Geschichte vor (hoher Fluch-Schaden + Debuff "Schuld")
- Bevorzugte Attacken-Tags: Ritual, Fluch
```

- [ ] **Schritt 2: User-Review Gruppe 2**

Sind Kerzenheiliger, Blutrichter, Meernonne und Steinchronik ikonisch genug? Fehlt ein Typ oder eine Herkunft die in Gruppe 1+2 noch nicht vertreten ist?

- [ ] **Schritt 3: Änderungen einarbeiten, Dateien speichern**

- [ ] **Schritt 4: Commit**

```
git add docs/creatures/einzelkreaturen/kerzenheiliger.md docs/creatures/einzelkreaturen/blutrichter.md docs/creatures/einzelkreaturen/meernonne.md docs/creatures/einzelkreaturen/steinchronik.md
git commit -m "design: Einzelkreaturen Gruppe 2 (Kerzenheiliger, Blutrichter, Meernonne, Steinchronik)"
```

---

## Task 11: Phase 1A Konsistenz-Audit

**Dateien:**
- Erstellen: `docs/creatures/ANCHOR_ROSTER_INDEX.md`

- [ ] **Checkliste: Alle 35 Designs gegen Spec prüfen**

Für jede Kreatur:
- Hat sie eine Herkunft aus den 12 definierten?
- Hat sie eine Natur aus den 12 definierten?
- Entspricht ihr Stat-Schwerpunkt der Natur-Rolle aus der Matchup-Tabelle?
- Ist die Evolutionsbedingung lore-konsistent mit Herkunft/Natur?
- Ist die visuelle Beschreibung spezifisch genug für Pixel-Art?

- [ ] **Natur-Verteilung prüfen**

Erstelle eine kurze Tabelle: Welche Naturen sind wie oft vertreten? Keine Natur sollte 0× vorkommen. Stark überrepräsentierte Naturen notieren für Phase 1B.

- [ ] **C+ System-Compliance prüfen**

Keine Kreatur hat mechanische Herkunfts-Kampfboni (nur Kontext-Boni wie Gebiet, Evolution, NPC). Falls vorhanden: korrigieren.

- [ ] **Alternative Formen-Status klären**

Schleier-Starter hat zwei Finalformen. Dokumentiere eindeutig:
- Lichtecho und Schattenseele zählen als **ein Roster-Slot** (Varianten), nicht als zwei
- Roster-Gesamtzahl für Phase 1A: **34 Slots**, **35 Designs**

- [ ] **ANCHOR_ROSTER_INDEX.md erstellen**

```markdown
# Phase 1A Anchor Roster Index

| # | Name | Datei | Herkunft | Natur | Kategorie | Evolutionsstufen |
|---|------|-------|----------|-------|-----------|-----------------|
| 1 | Knapper | starters/krone-linie.md | Kronlande | Hüter | Starter | 3 |
| 2 | Eisenwächter | starters/krone-linie.md | Kronlande | Hüter | Starter | — |
| 3 | Eidschild | starters/krone-linie.md | Kronlande | Hüter | Starter | — |
| 4 | Waldling | starters/wildnis-linie.md | Tiefwald | Bestie | Starter | 3 |
| 5 | Moosreißer | starters/wildnis-linie.md | Tiefwald | Bestie | Starter | — |
| 6 | Urjäger | starters/wildnis-linie.md | Tiefwald | Bestie | Starter | — |
| 7 | Nebelkind | starters/schleier-linie.md | Schleierland | Echo | Starter | 3 |
| 8 | Gezeitenseele | starters/schleier-linie.md | Schleierland | Echo | Starter | — |
| 9 | Lichtecho / Schattenseele | starters/schleier-linie.md | Schleierland | Echo / Verflucht | Starter (2 Formen) | — |
| 10 | Grabknappe | alte-blutlinien/grabknappen-linie.md | Unterreich | Geschmiedet | Alte Blutlinie | 3 |
| 11 | Grabritter | alte-blutlinien/grabknappen-linie.md | Unterreich | Geschmiedet | Alte Blutlinie | — |
| 12 | Eidloser | alte-blutlinien/grabknappen-linie.md | Unterreich | Geschmiedet | Alte Blutlinie | — |
| 13 | Dornenelfe | alte-blutlinien/dornen-linie.md | Hof der Dornen | Verschlagen | Alte Blutlinie | 3 |
| 14 | Vertragsfee | alte-blutlinien/dornen-linie.md | Hof der Dornen | Verschlagen | Alte Blutlinie | — |
| 15 | Hofherrin der Stacheln | alte-blutlinien/dornen-linie.md | Hof der Dornen | Verschlagen | Alte Blutlinie | — |
| 16 | Reliktfragment | alte-blutlinien/golem-linie.md | Altreich | Geschmiedet | Alte Blutlinie | 3 |
| 17 | Altreichwächter | alte-blutlinien/golem-linie.md | Altreich | Geschmiedet | Alte Blutlinie | — |
| 18 | Titanenkern | alte-blutlinien/golem-linie.md | Altreich | Geschmiedet | Alte Blutlinie | — |
| 19 | Wappeneidechse | alte-blutlinien/wappen-linie.md | Kronlande | Adelssippe | Alte Blutlinie | 3 |
| 20 | Burgkröte | alte-blutlinien/wappen-linie.md | Kronlande | Adelssippe | Alte Blutlinie | — |
| 21 | Thronreptil | alte-blutlinien/wappen-linie.md | Kronlande | Adelssippe | Alte Blutlinie | — |
| 22 | Der Blasse König | legendaere/blasser-koenig.md | Schleierland | Verflucht | Legendär | 1 |
| 23 | Mutterwurzel | legendaere/mutterwurzel.md | Tiefwald | Urtümlich | Legendär | 1 |
| 24 | Aschefürst | legendaere/aschefuerst.md | Aschefeld | Echo | Legendär | 1 |
| 25 | Der Nagelschmied | legendaere/nagelschmied.md | Unterreich | Geschmiedet | Legendär | 1 |
| 26 | Weißer Falke | legendaere/weisser-falke.md | Himmelsgrat | Sakral | Legendär | 1 |
| 27 | Die Tausend Ratten | legendaere/tausend-ratten.md | Moorbruch | Schwarm | Legendär | 1 |
| 28 | Die Siebte Glocke | legendaere/siebte-glocke.md | Heiligtum | Verflucht | Legendär | 1 |
| 29 | Der Letzte Sternhirsch | legendaere/letzter-sternhirsch.md | Himmelsgrat | Urtümlich | Legendär | 1 |
| 30 | Kopfloser Turnierhengst | einzelkreaturen/kopfloser-turnierhengst.md | Aschefeld | Echo | Einzelkreatur | 1 |
| 31 | Glockenturmparasit | einzelkreaturen/glockenturmparasit.md | Kronlande | Verderbnis | Einzelkreatur | 1 |
| 32 | Lebender Galgenbaum | einzelkreaturen/lebender-galgenbaum.md | Moorbruch | Verflucht | Einzelkreatur | 1 |
| 33 | Pestarzt-Rabe | einzelkreaturen/pestarzt-rabe.md | Moorbruch | Arkan | Einzelkreatur | 1 |
| 34 | Kerzenheiliger | einzelkreaturen/kerzenheiliger.md | Heiligtum | Sakral | Einzelkreatur | 1 |
| 35 | Blutrichter | einzelkreaturen/blutrichter.md | Kronlande | Adelssippe | Einzelkreatur | 1 |
| 36 | Meernonne | einzelkreaturen/meernonne.md | Sturmküste | Verschlagen | Einzelkreatur | 1 |
| 37 | Steinchronik | einzelkreaturen/steinchronik.md | Hochfels | Arkan | Einzelkreatur | 1 |

**Gesamt:** 37 Einträge / 34–35 Roster-Slots (Schleier-Finalformen als Variante gezählt)
```

- [ ] **Final Commit**

```
git add docs/creatures/ANCHOR_ROSTER_INDEX.md
git commit -m "design: Phase 1A komplett — 35 Anker-Designs + Konsistenz-Index"
```

# VALYDA AI PROTOCOL — So wird es benutzt

**Article 50 Regulation (EU) 2024/1689 · kurze Anleitung**

Dieses Plugin schreibt einen Nachweis darüber, welche KI du benutzt hast. Er folgt Artikel 50 der EU-KI-Verordnung. Du kannst ihn einem Auftraggeber oder einem Sender übergeben.

Es verändert nichts an deinen Bildern. Es liest den Ablauf mit, den du wirklich ausgeführt hast, und schreibt auf, was es findet.

---

## Was du bekommst

Nach jedem Lauf, im Ordner deiner Produktion:

```
ComfyUI/output/valyda/<production>/
```

- ein PDF zum Ausdrucken und Unterschreiben
- eine Datendatei mit denselben Angaben, maschinenlesbar
- das Vorschaubild und die Referenzbilder
- bei ARD Degeto und ARD Das Erste zusätzlich den Erklärungsbogen KI, das Formular aus dem Liefervertrag

---

## Drei Knoten. Nimm einen.

### Creator — ein Clip, für die eigene Veröffentlichung

Setz ihn ans Ende deines Ablaufs, hinter den Speichern-Knoten.
Felder ausfüllen, eine Einstufung wählen, Run drücken.
Du bekommst eine Seite, fertig zum Unterschreiben.

### Broadcast — ein Clip, für die Anlieferung an einen Sender

Dieselbe Stelle, derselbe Weg.
Er fragt mehr ab: Szene, Grund für den KI-Einsatz, Timecode. Das verlangen die Lieferverträge.

### Project — eine Produktion, viele Clips

Dieser Knoten arbeitet anders. Lies bitte den nächsten Abschnitt.

---

## Der Project-Knoten

Er hat keine Kabel. Er nimmt deinen Clip nicht aus dem Ablauf. Er liest die Akten von der Platte — aus dem Ordner der Produktion, die du auswählst.

### Bevor du ihn benutzen kannst

Der Ordner deiner Produktion muss schon da sein. Er entsteht, wenn du deinen ersten Clip mit dem Creator- oder Broadcast-Knoten aufzeichnest. Also zuerst mindestens einen Clip aufzeichnen.

### Wohin er gehört

Nicht in den Ablauf, der deine Clips erzeugt. Gib ihm einen eigenen Platz.

### Drei Wege, ihn zu starten

1. **Ein eigener Reiter** — der einfachste Weg. Neuen, leeren Ablauf öffnen, nur den Project-Knoten hineinsetzen, Produktion wählen, Run drücken. Es wird nichts erzeugt. Diesen Ablauf einmal speichern und immer wiederverwenden.
2. **Sein eigener Run-Knopf.** Jeder Knoten hat einen kleinen Run-Knopf. Drücke den am Project-Knoten. Weil er keine Kabel hat, läuft sonst nichts mit.
3. **Mit stummgeschaltetem Rest.** Die erzeugenden Knoten markieren, Strg+M drücken, dann Run. Dann arbeitet nur der Project-Knoten.

### Wenn ein Clip doppelt erscheint

Öffne den Ordner deiner Produktion. Datendatei, PDF, Vorschau- und Referenzbilder eines Laufs tragen denselben Dateistamm — `valyda_<Datum>_<Uhrzeit>_<Kennung>`. Für diesen Clip findest du zwei davon; lösche den **späteren** mit allem, was ihn trägt. Dann den Project-Knoten noch einmal laufen lassen.

> **Drücke nicht den großen Run-Knopf, solange die erzeugenden Knoten aktiv sind.**
> Dein Clip würde ein zweites Mal gerechnet — das kostet erneut, und derselbe Clip steht danach zweimal im Protokoll.

---

## Der Produktionsname ist die Klammer

Produktion ist das erste Feld in jedem Knoten — und das wichtigste. Was du dort einträgst, legt beim allerersten Lauf den Ordner an:

```
ComfyUI/output/valyda/<Produktion>/
```

Alles, was du unter demselben Produktionsnamen aufzeichnest, landet in diesem Ordner. Der Project-Knoten sucht genau diesen Namen — so findet er die Clips, die zusammengehören.

Schreib ihn also jedes Mal gleich. "Harbour Lights" und "harbour lights" sind zwei verschiedene Produktionen, in zwei verschiedenen Ordnern.

Leerzeichen und Sonderzeichen werden im Ordnernamen zu Unterstrichen. Lässt du das Feld leer, landet alles in `_ohne_projekt`.

---

## Gut zu wissen

- Das Eintragen in die Felder allein bewirkt nichts. Geschrieben wird erst, wenn der Ablauf ausgeführt wird.
- Jeder Lauf schreibt eine **neue** Datei. Nichts wird überschrieben. Wenn du ein älteres PDF offen hältst, zeigt es weiter den alten Stand.
- Das Schreiben dauert weniger als eine Sekunde. Es gibt nichts abzuwarten.
- Nach dem Lauf zeigt der Knoten die Uhrzeit und den Namen der Datei, die er gerade geschrieben hat.
- Bewahre das PDF und die Datendatei zusammen auf. Die Datendatei enthält dieselben Angaben in maschinenlesbarer Form.

---

## Grenzen — ehrlich benannt

- Es ist eine Selbstauskunft. Es ist kein Echtheitsnachweis und keine Rechtsberatung.
- Der Nachweis zeigt, was der Ablauf getan hat. Er kann nicht sehen, was außerhalb von ComfyUI geschehen ist.
- Cloud-Dienste wie Kling oder Veo stehen mit Namen im Nachweis, aber ohne Prüfsumme — es wurde keine Modelldatei geladen. Der Nachweis sagt das dazu.
- Es erkennt keine KI in fremdem Material. Es zeichnet deine eigene Arbeit auf.
- Ein stummgeschalteter VALYDA-Knoten schreibt gar keinen Nachweis und kann das auch nicht melden. Prüfe das vor der Anlieferung.

---

*VALYDA AI PROTOCOL · © 2026 Rebellion Pictures · Selbstauskunft des Produzenten, kein Echtheitsnachweis*

*This guide in English: [HOW-TO-USE-IT.md](HOW-TO-USE-IT.md)*

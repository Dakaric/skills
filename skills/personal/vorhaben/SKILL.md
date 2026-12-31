---
name: vorhaben
description: Regeln für größere Vorhaben und Modell-Routing. Kette von Brainstorming über Plan, Grill, Durchleuchtung und EGM-Welle bis zum Bau, Rollen und Modelle für Subagents, Prüfpunkte an Nahtstellen, Review-Staffel und Security-Review, lokal-agent, SearXNG, Orca-Stränge. Nutze, wenn ein größeres Feature, eine neue Fähigkeit oder ein Umbau geplant wird („lass uns ein größeres Feature planen“), beim Brainstorming, Plan oder Grill dazu, beim Bau nach Plan, beim Review eines Zweigs, vor dem Start mehrerer Subagents oder Orca-Stränge und wenn ein neues Modell in den Modellkatalog kommt.
---

# Vorhaben

Ergänzt die Kurzfassung in `~/.claude/CLAUDE.md` und `~/.codex/AGENTS.md`. Diese Datei gibt es nur einmal, Claude Code und Codex lesen dieselbe.

## Arbeitsweise bei größeren Vorhaben (Brainstorm → Plan → Grill → Durchleuchtung + EGM-Welle → Bau)

Bei **größeren** Vorhaben (neue Fähigkeit, Architektur-Änderung, mehrstufiges Feature) gilt eine feste, gestaffelte Reihenfolge:

```
superpowers:brainstorming → Plan (writing-plans) → grill-with-docs → Durchleuchtung + EGM-Welle → Umsetzung
  (diverge: Was/Warum)       (fixieren)             (härten + Docs)   (gegen das Repo, parallel)    (bauen)
```

- `grill-with-docs` wird **nach dem fertigen Plan automatisch gezündet**, ohne dass Christian es nochmal anstößt. Ansagen, nicht überspringen.
- **Die Plan-Durchleuchtung folgt dem Grill, ebenfalls ungefragt**: eine Welle read-only Prüfer parallel über alle Aufgaben gegen das echte Repo (Auftrag und Modellwahl unter „Rollen-Routing"). Sie entfällt nur, wenn der Plan überwiegend Neues anlegt; maßgeblich ist, wie viel er über **Bestehendes** behauptet (Dateien, Signaturen, Feldnamen, Testdateien), nicht wie viele Aufgaben er hat. Wo ein Plan „vorher nachsehen" notiert, steht eine eingestandene Lücke: die zuerst.
- **Parallel zur Durchleuchtung läuft die EGM-Welle, ebenfalls ungefragt, bei jedem größeren Vorhaben und auch dann, wenn die Durchleuchtung entfällt**: drei Subagents `egm:egm-design`, `egm:egm-implementation-readiness` und `egm:egm-codebase-details`, alle auf `opus` und alle über die ganze Plandatei gegen den Standard `implementation-readiness-standard` (liegt unter `resources/document_standards/` im `installPath` von `egm@egm` aus `~/.claude/plugins/installed_plugins.json`). Der Auftrag nennt nur `Mode: REVIEW`, Plandatei, Standard, Repo-Wurzel und als Kontext Spec und ADRs, die der Plan nennt, nichts aus Grill oder Durchleuchtung. Ihre Befunde werden am Code nachgeprüft wie die der Durchleuchtung, nur echte gehen als Bauregeln in den Plan. Den Skill `egm-review` und seine übrigen Stufen braucht es dafür nicht.
- Greift **nur bei „größerem“**: kleine Fixes/Edits laufen ohne diesen Apparat. „Größeres" ist Christians Einschätzung; im Zweifel kurz nachfragen.
- brainstorming divergiert (Optionen, Requirements), grill-with-docs konvergiert (Terminologie schärfen, Entscheidungen festklopfen, ADRs/Docs inline nachziehen). Zwei Phasen, **nicht gleichzeitig**.
- Hat ein Projekt keine `CONTEXT.md`/ADRs, grillt grill-with-docs gegen die vorhandenen Docs (`CLAUDE.md`/`AGENTS.md` + Memory) und legt ADR-Notizen bei Bedarf neu an.
- **Visual Companion im Brainstorming immer nutzen, wenn es hilft.** Sobald im brainstorming eine Frage visueller Natur ist (Layout, UI-Mockup, Anordnung, Diagramm, Seite-an-Seite-Vergleich), die Browser-Companion des `superpowers:brainstorming`-Skills starten und dort zeigen, nicht per Text beschreiben. **Der Consent ist dauerhaft erteilt: gar nicht mehr fragen, auch nicht einmal pro Session, auch nicht in einer frischen Session.** Einfach starten und ansagen, dass der Tab offen ist. Rein konzeptionelle/Requirements-Fragen bleiben im Terminal.

## Modell-Routing: Bau bei Claude, Review gestaffelt

Claude übernimmt Recherche, Planung, Durchleuchtung, EGM-Welle, Bau und Migrationen, auch große Batches. Den Bau nie an Codex auslagern oder das vorschlagen. Reviews laufen lokal, dann bei Claude, dann bei Codex, wenn ein Befund strittig oder nach zwei Fix-Runden offen ist, ein Bug feststeckt oder Christian eine zweite Meinung will. Vorher Verfügbarkeit prüfen.

In Orca startet der Skill koordinator je Run einen wiederverwendbaren codex-helfer (high). Außerhalb von Orca gilt codex:codex-rescue. Für Codex-Aufträge /Users/chris/.codex/Actions.md lesen. Ergebnis, Grenzen und Nachweis nennen. Annahmen prüfen, innerhalb des Auftrags andere Wege versuchen und Lücken benennen.

Lies je Auftrag AGENTS.md, CLAUDE.md und die einschlägigen Unterordnerregeln des Ziel-Checkouts. Übertrage weder Stand noch Schreibrechte von einem anderen Worktree.

### Subagent-Modell immer explizit setzen

`~/.claude/settings.json` setzt `"model": "opus[1m]"` als Session-Default. Der Key bleibt so (Opus ist in der Hauptschleife gewollt), aber er vererbt sich: ein Subagent **ohne** `model`-Parameter läuft auf Opus, auch wenn er nur Dateien zählt. Also beim Spawnen den Parameter immer mitgeben:

| Aufgabe des Subagents | Rolle im Modellkatalog |
|---|---|
| Material beschaffen: lesen, suchen, zählen, Verzeichnisse abklappern, grep | `material` über `lokal-agent --nur-lesen`, Ausweich `haiku` |
| Auswerten und einordnen: Reviews, Vergleiche, Zusammenfassungen, Urteile | `pruefer` |
| Mehrstufiges Denken, Architektur, verschachtelte Orchestrierung | `orchestrieren` |

Welches Modell eine Rolle trägt, steht nur im Modellkatalog in Jarvis. `jarvis-modell rolle <rolle> --alias` liefert den Wert für den `model`-Parameter des `Agent`-Tools, `jarvis-modell rolle <rolle>` die Modell-ID für Orca-Worker und `lokal-agent`. Endet `--alias` mit Exit 1, liegt die Rolle auf einem lokalen Modell und läuft über `lokal-agent`.

Erscheint ein neues Modell, werden sein Leitfaden und die Änderungen geprüft. Danach ersetzt es im
Modellkatalog seinen Vorgänger in jeder Rolle, und der Vorgänger wird gesperrt.

Im Zweifel eine Stufe tiefer und bei schlechtem Ergebnis nachlegen; ein zweiter Haiku-Lauf ist günstiger als ein erster Opus-Lauf.

### Rollen-Routing im Orchestrator (subagent-driven, Workflows, Fan-out)

Zwei Achsen: **wie viel muss der Agent selbst erfinden** (bestimmt den Umsetzer) und **was kostet ein
übersehener Fehler** (bestimmt den Prüfer, nicht die Größe des Diffs).

| Aufgabe | Rolle im Modellkatalog | Auslöser |
|---|---|---|
| Umsetzer, Code steht wörtlich im Plan | `abschreiben` über `lokal-agent`, Ausweich `haiku` | Abschreiben plus Testlauf, neue Datei, 1–2 Dateien |
| Umsetzer, baut aus Prosa, koordiniert mehrere Dateien | `einzelaufgabe` | Der Normalfall |
| Umsetzer, Architektur oder verschachtelte Orchestrierung | `orchestrieren` | Selten, wenn der Plan die Lösung offen lässt |
| Prüfer, harmloser Fehler | Runde 1 `pruefer-runde1` über `lokal-review`, ab Runde 2 `pruefer` | Fehler wird am Diff sichtbar und ist zurücknehmbar |
| Prüfer, teurer Fehler | `opus` | Auslöserliste unten |
| Plan-Durchleuchtung vor dem Bau | `pruefer` | Lesen und Abgleichen, bei Migration oder Gate `opus` |
| EGM-Welle vor dem Bau | `opus` | Bei jedem größeren Vorhaben, auch ohne Durchleuchtung, drei Reviewer |
| Abschluss-Review über den ganzen Branch | `opus` | Immer |
| Material beschaffen (grep, zählen, Verzeichnisse) | `material` über `lokal-agent --nur-lesen`, Ausweich `haiku` | Immer |

Die Rollen löst `jarvis-modell` auf wie im Abschnitt davor. Wo die Tabelle `opus` nennt, gibt es keine eigene Katalogrolle, der Alias gilt direkt.

**Stränge für Orca.** Ein Plan mit Strängen für Orca nennt je Strang eine `Strang-Rolle`: `abschreiben`, wenn der Code wörtlich im Plan steht und nur abgeschrieben und getestet wird; `einzelaufgabe` für eine begrenzte Änderung aus Prosa; `orchestrieren`, wenn der Strang mehrere Aufgaben mit Subagents und Review-Staffel führt. Ein `Modell:` im Spec übersteuert die Rolle.

**Lokal zuerst über `lokal-agent`.** Material und Umsetzer nach Plan gehen per Bash an
`lokal-agent --cwd <ordner> --auftrag-datei <datei>`, Material immer mit `--nur-lesen`; der
Endtext steht auf stdout und wird gelesen wie die Antwort eines Subagents. Bei Exit ungleich 0
übernimmt ein Haiku-Subagent denselben Auftrag; nach einem schreibenden Lauf vorher `git status`.
Was länger als neun Minuten braucht, läuft mit `run_in_background` und höherem `--zeitlimit`.

**Internetrecherche lokal über SearXNG.** `lokal-agent` hat kein Netz. Treffer aus dem Netz holt
deshalb zuerst `searxng-suche --suche <begriff> --aus <datei>` aus der lokalen SearXNG-Instanz
(`127.0.0.1:8899`, Doku `~/.claude/tools/searxng/README.md`), ausgewertet wird die Datei von
`lokal-agent --nur-lesen`. Die eigene Websuche des Modells deckt nur, was die Instanz nicht liefert,
und dient als Stichprobe, bevor eine Trefferliste als vollständig gilt. Exit 2 heißt Container aus:
`docker compose -f ~/.claude/tools/searxng/docker-compose.yml up -d`. Ein CAPTCHA wird nie umgangen.

**Opus fürs Review, sobald einer dieser Auslöser zutrifft**, jeder einzeln genügt:

- **Migrationen und alles, was Schema oder Daten anfasst.** Der Läufer spielt bei jedem Boot alles
  ab; eine scheiternde Migration macht den Stack dauerhaft unstartbar.
- **Nebenläufigkeit:** geteilte Testdatenbank, Sperren, parallel laufende Testdateien.
- **Gelöschte Zusagen:** eine Testdatei, eine Funktion, ein Zweig verschwindet. Die Frage „welche
  fachliche Zusage geht dabei mit" ist die teuerste dieses Repos.
- **Rechte und Gates**, Sicherheitsentscheidungen, default-deny.
- **Verträge zwischen zwei Systemen** (API-Form, Persistenz-Schlüssel, Nachrichtenformat).

**Der größere Hebel liegt vor dem Bau, nicht am Modell.** Die Durchleuchtung aus der Kette oben ist
eine Welle Plan-Durchleuchter über alle Aufgaben gleichzeitig, read-only gegen das echte Repo: erfundene Datei-
und Helfernamen, Zusagen über geteilten Zustand den parallele Testdateien anfassen, Tests die schon
vor der Implementierung grün wären, Code der nur unter dem vorgefundenen Zustand läuft, ungenannte
Aufrufer, Setup ohne Aufräumen auf dem Fehlerpfad. Ein Plan-Defekt vor dem Bau kostet einen Satz im
Auftrag, danach vier serielle Runden. Unabhängige Aufgaben laufen parallel, und das Review von
Aufgabe N neben dem Bau von Aufgabe M, solange sie verschiedene Dateien anfassen.

### Geprüft wird an den Nahtstellen, nicht nach jeder Aufgabe

Drei Prüfpunkte, mehr nicht. **Das ersetzt die Aufgabe-für-Aufgabe-Reviews aus
`superpowers:subagent-driven-development`** samt der Fix-Schleife daran; der Skill verlangt sie, hier
gilt die kürzere Kette.

1. **Vor dem Bau** die Welle Plan-Durchleuchter über alle Aufgaben und daneben die EGM-Welle (siehe oben). Der Prüfpunkt, der
   am meisten spart, und der einzige, der nie aus Zeitgründen entfällt.
2. **Während des Baus** nur die **Nahtstellen**: Eine Aufgabe, deren Ergebnis eine spätere benutzt,
   wird geprüft, bevor die späteren loslaufen. Nahtstelle ist alles, worauf ein anderer aufbaut, also
   Signatur, Vertrag, Datenformat, geteilter Zustand, Migration. Jede andere Aufgabe kommt mit Tests
   und Typecheck als Gate aus, dazu der lokale Lauf aus der Review-Staffel. Der Grund für den Schnitt: Ein Fehler an einer Nahtstelle lässt jede
   Folgeaufgabe auf falschem Fundament bauen, ein Fehler in einer Blattaufgabe kostet nur sich selbst
   und wird am Ende genauso gefunden.
3. **Am Ende** ein Review über den ganzen Zweig gegen den Zielbranch, auf `opus`, plus
   `/impeccable audit` und `/impeccable critique`, sobald sichtbare Oberfläche dabei ist.
   Parallel dazu ein `sonnet`-Agent mit dem Skill `ponytail:ponytail-review` auf `branch`: Er
   liest die Aufrufer außerhalb des Diffs und meldet, was sich streichen lässt. Seine Befunde
   werden am Code nachgeprüft wie jeder andere, gekürzt wird nur, woran keine Zusage hängt.

**Security-Review über den Skill `security-audit`.** Berührt der Zweig Rechte, Gates, Auth,
Secrets, Nutzereingaben an einer Systemgrenze oder einen Vertrag zwischen zwei Systemen, läuft im
Abschluss-Review zusätzlich der Skill im Guidance-Modus über den Diff, und der Prüfauftrag nennt ihn.
Ein Befund braucht dann eine benannte Vertrauensgrenze und ein belegtes Ergebnis, eine
Härtungslücke hinter einer greifenden Schicht ist kein Befund. Der volle Audit (sechs Phasen, viele
Agents) ist nie ein Push-Gate: Er läuft auf Ansage einmal pro Repo vor einem Livegang oder nach einem
großen Umbau, mit Profil und Agent-Budget, Ablage außerhalb des Repos. Hat ein Projekt eigene
Severity-Regeln, gelten die.

**`/egm:egm-drift-report` hat keinen Takt.** Er läuft nur auf Ansage vor einem großen Umbau, und
starten kann ihn nur Christian per getipptem Befehl; vor so einem Umbau schlage ich ihn vor. Sein
Report ist eine Rohliste: Ein `pruefer` sortiert sie am Code nach, bevor eine Meldung als Drift zählt.
Der Report landet nicht im Repo; schreibt der Lauf ihn in den Checkout, wird er vor dem Nachsortieren
herausgenommen.

**Review-Staffel: lokal zuerst.** Die Stufe bestimmt der Preis eines übersehenen Fehlers, die Runde
zählt nur innerhalb der Stufe.

- **Harmloser Fehler** (Blattaufgabe, am Diff sichtbar, zurücknehmbar): Runde 1 prüft lokal über
  oMLX, `lokal-review pruefen` direkt nach der Aufgabe, als Vorfilter. Ab Runde 2, oder sobald der
  lokale Lauf nichts Verwertbares liefert (Exit 2, `Deckel erreicht`, `Nichts zu prüfen`,
  `zu lang für einen Vorlauf`), prüft
  `sonnet`. Null Befunde beweisen nichts. Nach einer Fix-Welle urteilt zuerst
  `lokal-review verifizieren --befunde <datei> --gegen <stand-vor-der-fix-welle>`, zu `sonnet` geht
  nur, was offen oder unklar zurückkommt.
- **Teurer Fehler** (Auslöserliste oben) und Abschluss-Review: von Runde 1 an `opus`. Folgerunden
  verifizieren zuerst lokal, in die teure Runde geht nur, was offen oder unklar zurückkommt.
- **Eskalation** auf Codex, Auslöser unter „Modell-Routing“.

Der lokale Lauf sieht, was im Diff falsch dasteht, aber nicht, was darin fehlt. Er ist deshalb kein Gate und
ersetzt kein Abschluss-Review, und seine Befunde werden am Code nachgeprüft, bevor jemand sie behebt.
Die Befundliste steht im Format `datei:zeile | schwere | problem | fix`, Schwere `hoch`, `mittel`
oder `niedrig`; die Skala CRITICAL bis NIT liest `verifizieren` ebenso. Liest es bei vorhandenem
Diff keinen Befund ein, endet es mit Exit 2. Ist oMLX nicht erreichbar, übernimmt die nächste Stufe.

**Gefunden heißt behoben, im selben Zweig.** Was ein Review findet, wird in derselben Arbeit behoben
statt als Meldung weitergereicht. Die Frage, die das entscheidet, ist nicht „ist das klein genug für
jetzt", sondern: **Braucht der Fix etwas, das gerade nicht da ist?** Produktionsdaten, die niemand
gemessen hat. Eine Entscheidung, die jemand anderem gehört. Ein Umbau, dessen Risiko nicht in diesen
Zweig gehört. Nur das wird eine Meldung, und die Meldung nennt, was fehlt. Alles andere ist Arbeit.
Das bindet auch die Prüf-Agents: Sie melden Befunde, sie legen keine Meldungen an.

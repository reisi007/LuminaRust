# Headless gelieferte Features integrieren — Runbook

**Verbindliche Leseroute:** Dieses Dokument **muss** gelesen werden, bevor ein
headless geliefertes Feature in `lumina-gui` integriert oder seine Abnahme
beurteilt wird, und vor **jedem manuellen GUI-Start** (einschließlich
Akzeptanz-Runs nach R5-LOG-1). Es ergänzt `AGENTS.md` (§ „Verifizierung und Tests") und
`Agents.headless.md` (Lese-, Mutations- und Berichtspflichten auf Maschinen
ohne Adapter); es ersetzt keine der beiden Dateien.

## Arbeitsteilung

Ein anderer Agent entwickelt Features **headless** — also Schema,
`lumina-core`, `lumina-cli`, `lumina-sidecar` — **ohne** GUI und **ohne**
kittest. Der Build-Agent **integriert** sie danach in `lumina-gui` und in die
kittest-Abdeckung.

## Grenze der GUI-Testbarkeit

Der GUI-Pfad ist **ausschließlich headless** prüfbar — `egui Context` +
`LuminaApp` im tempdir, ergänzt um `egui_kittest` mit wgpu-Adapter. Es gibt
**keinen** echten Fenster-/Interaktions-Test. **Keine Abnahmekriterien
formulieren, die ein real gerendertes Fenster, echte Maus-/Zeigerereignisse,
DPI- oder Multi-Monitor-Verhalten oder einen sichtbaren GUI-Lauf durch einen
Menschen voraussetzen.** Ist ein Feature nur so prüfbar, ist das eine **laut
benannte Lücke** mit Hardware-Gate — kein Anlass, die Abnahme zu beschönigen
oder den Test als „manuell geprüft" zu verbuchen. Die kittest-Goldens laufen
headless über den wgpu-Adapter und sind ein **lokales** macOS-Gate; in CI
werden sie **nie** verifiziert. Der **einzige** Weg zu einem real gestarteten
Prozess ist der manuelle Akzeptanz-Run nach R5-LOG-1 — eine User-Aktion, die
**nicht** durch einen headless Test ersetzt wird.

## Integrations-Checkliste (pro geliefertem Headless-Feature)

Der Build-Agent prüft und ergänzt:

1. **GUI-Verdrahtung.** Für jede neue Fähigkeit muss ein `draw_*`-Pfad
   existieren, der vom tatsächlichen UI-Panel aufgerufen wird; ein Modul mit
   Tests ohne `draw_`-Aufruf ist **nicht integriert**.
2. **Interaktive Bedienung.** Regler, Kurvengraphen, Picker und Buttons müssen
   **anklickbar** sein und ihren Wert tatsächlich in das Rezept schreiben —
   nicht nur paintbar. Für jede sichtbare Funktion ein klickbarer headless
   Test.
3. **kittest-Goldens.** Jede neue sichtbare Editor-Fläche braucht einen Golden
   im passenden Ziel (`kittest_snapshots` oder ein neues, feature-spezifisches
   `tests/kittest_*.rs`).
4. **Fixture-Klasse.** Neue Goldens brauchen eine echte Quelle. `R1` = echtes
   RAW/echte Bilddaten, `S1` = Layout-Sentinel, `S2` = Smoke-Raster
   (`feature/quality/golden-fixtures.md`). Ein Golden, das einen Decode-Fehler
   als Soll-Zustand festschreibt, ist **kein** Render-Nachweis — die
   Klassenabgrenzung ist in `golden-fixtures.md` Regel 5 verbindlich.
5. **Aktions-Audit.** Jede neue `GuiAction`-Variante oder Enum-Variante
   erzwingt den `ALL_GUI_ACTIONS`-Audit.
6. **SOLL-Zuordnung.** Das headless gelieferte SOLL-Dokument ist zu lesen und
   um den GUI-/kittest-Stand zu ergänzen; fehlt der GUI-Teil im SOLL, ist er
   **vor** dem Code zu schreiben.
7. **Ratchet.** Neue GUI-Module bleiben ≤ 500 Zeilen; wächst
    `crates/lumina-gui/src/lib.rs`, ist echte Extraktion Pflicht und die Baseline
   danach zu senken.

## Abnahme einer Integration

`cargo test -p lumina-gui --all-targets` grün, jede neue Fläche hat einen
klickbaren headless Test **und** einen Golden, der `ALL_GUI_ACTIONS`-Audit ist
grün, `sh scripts/check_file_sizes.sh` grün ohne neue Baseline-Einträge,
fmt/Clippy clean, und das Feature-Dokument nennt den GUI- und kittest-Stand
ausdrücklich.

## Manuelle Akzeptanz-Runs (R5-LOG-1)

Jeder manuelle GUI-Run startet mit `RUST_LOG=trace` (Trace-Timings für
Switch/Drag/Warmup sind sonst unsichtbar), genau EINER App-Instanz,
Log-Redirect in `/tmp/lumina_manual_<datum>.log`. Der User steuert die GUI
nach Fahrplan, der Build-Agent verwaltet und analysiert den Log.

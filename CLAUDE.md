# Anforderungsbuch

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/` (Kette L1–L4, Schritte 1–11, gemeinsame Blöcke, Beispielmodus, Arbeitsweise). Werkzeug mit Maik durchgehen: Skill `werkzeug-durchgehen`. Ruhiger Aufbau, Bewegung und Lesbarkeit: Skill `usability`.

## Was es ist

Schritte **3 (System L1·L2)** und **5 (Interfaces · L3 · L4)**, SWE.1. Je Auftrag (Issue): L1 aus dem Issue-Freitext klar formulieren, passende L2 mit ihren L3/L4 finden (Vorschläge TF-IDF ohne KI: `vsFinden`, `vsKette`) oder neu anlegen, Signale und Signalgruppen (= SystemInterfaces) an L2–L4 hängen, Funktions-Tag `fn` an der L4 setzen.

## Wichtige Stellen

- Lesekopie für alle: `wb-anforderungsbuch-data`.
- Eingänge: `wb-anf-fn` (fn aus FE/CC), `wb-anf-neu` (Vorlage aus dem Schaltplan → „Neue L…“, `auVorlage`), `wb-anf-zeige` (Sprung zu einer ID).
- Ausgänge: `wb-sif-neu` (neue Signalgruppe → Schaltplan `sp-sysif`), `sp-rq-zeige` („Im Schaltplan“ an L2–L4).
- Reiter „Gedächtnis“: Block `WBGedaechtnis`, IndexedDB `wb-gedaechtnis`, Signal `wb-gedaechtnis-stand`; Umschalter „Kundenanforderungen“ (`kaSammeln`, `kaBuendeln`, `kaAnlegen`, `kaCsv`), L2 mit `deckt:[L1-IDs]`.
- Export nach DOORS per **CSV** (nicht ReqIF), Signalgruppen als eigene CSV.
- `WBBefund`: ⚑ an Lücken → Notiz oder Workitem.

## Maiks Vorlieben hier

- Erst zur klaren L1 auffordern, dann L2 vorschlagen. Wenig Text.
- Anforderungsbuch und Schaltplan bleiben getrennte Werkzeuge, aber mit Sprüngen in beide Richtungen.

## Immer

- Gemergt wird erst nach Maiks ausdrücklichem „Merge“.
- Allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`) prüfen, mit Beispieldaten und mit echten Daten.

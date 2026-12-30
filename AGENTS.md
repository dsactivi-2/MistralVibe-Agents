# Regeln für KI-Agenten

## Repository-Zweck

Dieses Repository verwaltet eine menschlich geprüfte Artefakt-Bibliothek, Architecture Decision Records und einen Issues-Überblick.

## Vor Änderungen lesen

- `artifacts/README.md`
- `artifacts/INDEX.md`
- `docs/adr/README.md`
- `ISSUES.md`

## Artefakte behandeln

1. Analysiere und bewerte neue Artefakte anhand der vier Kriterien aus `artifacts/README.md`.
2. Erkläre Stärken, Schwächen, Risiken, Abhängigkeiten und deine Empfehlung.
3. Warte auf die ausdrückliche Entscheidung des Nutzers.
4. Bei **„verwerfen“** darfst du keine Bibliotheksdatei anlegen oder den Index verändern.
5. Bei **„in die Bibliothek aufnehmen“** verwendest du `artifacts/TEMPLATE.md`, vergibst die nächste freie ID und aktualisierst `artifacts/INDEX.md`.

## Weitere Arbeitsregeln

- Antworte auf Deutsch, wenn der Nutzer Deutsch verwendet.
- Halte Änderungen klein und auf den aktuellen Auftrag begrenzt.
- Bewahre fremde Änderungen und überschreibe vorhandene Einträge nicht ohne Grund.
- Niemals Geheimnisse oder Zugangsdaten committen.
- Dokumentiere architektonische Entscheidungen in `docs/adr/`.
- Pflege neue und geänderte Issues in `ISSUES.md` nach.
- Prüfe vor einem Commit die geänderten Dateien, Markdown-Links und Index-Verweise.

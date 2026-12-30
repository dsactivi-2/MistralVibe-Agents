# 0001: Artefakt-Bibliothek mit menschlicher Freigabe

- **Status:** accepted
- **Datum:** 2026-12-30

## Kontext

Der Nutzer möchte Artefakte zunächst analysieren, bewerten und erklärt bekommen. Erst anschließend soll er entscheiden, ob ein Artefakt verworfen oder in eine dauerhafte Bibliothek aufgenommen wird.

## Entscheidung

Die Bibliothek wird als versionierte Markdown-Struktur im Repository geführt. Neue Artefakte werden erst nach ausdrücklicher Nutzerfreigabe unter `artifacts/` abgelegt und in `artifacts/INDEX.md` eingetragen. Die Bewertung verwendet die Kriterien Relevanz, Qualität, Zuverlässigkeit und Wiederverwendbarkeit.

## Alternativen

- **Automatische Aufnahme:** abgelehnt, weil der Nutzer die endgültige Entscheidung behalten möchte.
- **Ausschließlich chatbasierte Speicherung:** abgelehnt, weil Ergebnisse dann nicht versioniert und nicht im Repository nachvollziehbar wären.

## Konsequenzen

- Jede Aufnahme ist im Git-Verlauf nachvollziehbar.
- Der Nutzer behält die Kontrolle über den Bibliotheksbestand.
- Die Pflege erfordert nach der Freigabe einen zusätzlichen Datei- und Index-Eintrag.
- Verworfene Artefakte werden nicht im Repository archiviert.

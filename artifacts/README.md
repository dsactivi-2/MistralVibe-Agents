# Artefakt-Bibliothek

Die Bibliothek sammelt geprüfte Artefakte wie Prompts, Workflows, Agentendefinitionen, Skripte, Konzepte und technische Dokumente.

## Prüfprozess

1. **Eingabe:** Du stellst ein Artefakt bereit.
2. **Analyse:** Ich erkläre Zweck, Inhalt, Stärken, Schwächen, Risiken und Abhängigkeiten.
3. **Bewertung:** Ich bewerte vier Kriterien jeweils von 1 bis 5 und begründe die Bewertungen.
4. **Entscheidung:** Du entscheidest ausdrücklich mit **„verwerfen“** oder **„in die Bibliothek aufnehmen“**.

Ohne deine ausdrückliche Aufnahme wird das Artefakt nicht in die Bibliothek übernommen.

## Bewertungsskala

| Wert | Bedeutung |
| --- | --- |
| 1 | Unzureichend; grundlegende Überarbeitung erforderlich |
| 2 | Schwach; erhebliche Mängel oder Risiken |
| 3 | Brauchbar; mit bekannten Einschränkungen |
| 4 | Gut; geringfügige Verbesserungen möglich |
| 5 | Sehr gut; klar, belastbar und gut wiederverwendbar |

Bewertet werden:

- **Relevanz:** Passt das Artefakt zum verfolgten Zweck?
- **Qualität:** Ist es vollständig, verständlich und sauber aufgebaut?
- **Zuverlässigkeit:** Sind Annahmen und Ergebnisse nachvollziehbar und robust?
- **Wiederverwendbarkeit:** Lässt sich das Artefakt in anderen Kontexten sicher einsetzen?

Die Gesamtbewertung ist das arithmetische Mittel der vier Einzelbewertungen.

## Dateistruktur

- `INDEX.md` listet ausschließlich aufgenommene Artefakte.
- `TEMPLATE.md` ist die Vorlage für neue Bibliothekseinträge.
- Aufgenommene Artefakte erhalten den Dateinamen `NNNN-kurzer-name.md` mit fortlaufender ID.

## Regeln

- Keine Zugangsdaten, Tokens, privaten Schlüssel oder sonstigen Geheimnisse aufnehmen.
- Quelle und Nutzungsrechte des Artefakts müssen geklärt sein.
- Wesentliche Änderungen werden im Eintrag und im Index dokumentiert.
- Fachlich oder architektonisch bedeutsame Entscheidungen werden zusätzlich als ADR festgehalten.

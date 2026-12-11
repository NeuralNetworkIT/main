# Programmierung und Datenbanken

Eigenständig formulierte Lernnotiz.

## Algorithmik

Variablen speichern Werte, Bedingungen steuern Entscheidungen, Schleifen wiederholen Anweisungen. Beim Schreibtischtest werden Variablen und Ausgaben schrittweise für konkrete Eingaben verfolgt.

Ein Compiler übersetzt Programmcode in eine andere Darstellung; ein Interpreter führt Programme anhand ihrer Darstellung aus. Reale Sprachimplementierungen können beide Ansätze kombinieren.

## Relationale Datenbanken

Ein Primärschlüssel identifiziert einen Datensatz eindeutig. Ein Fremdschlüssel referenziert einen passenden Schlüssel einer Tabelle und unterstützt referenzielle Integrität.

Ein ER-Modell beschreibt Entitäten, Attribute und Beziehungen; Kardinalitäten beschreiben die möglichen Anzahlen beteiligter Entitäten. Normalisierung reduziert vermeidbare Redundanzen und Änderungsanomalien.

## Beispiel

```sql
SELECT k.name, b.bestellnummer
FROM kunden AS k
JOIN bestellungen AS b ON k.id = b.kunden_id;
```

Der INNER JOIN liefert hier die Kunden mit passenden Bestellungen. Namen und Tabellen sind fiktiv.

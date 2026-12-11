# Repository-Architektur

## Ziel

Ein gemeinsames, versioniertes Lernarchiv für IT und Daten- und Prozessanalyse. Der Aufbau übernimmt die grundlegende Verzeichnisstruktur des vorhandenen Obsidian-Vaults. Die Inhalte bleiben auch ohne Obsidian direkt auf GitHub lesbar.

## Geplante Verzeichnisse

Die folgenden Inhaltsverzeichnisse werden erst beim ersten passenden Beitrag angelegt. Keine Platzhalterdateien, leeren Ordner oder separaten README-Dateien ohne konkreten Mehrwert erstellen. Die zentrale README dient als Einstieg; dieses Dokument definiert die Ablagepfade auch dann, wenn sie noch nicht existieren. Alle Lernmaterialpfade in diesem Dokument beziehen sich auf das Repository-Hauptverzeichnis.

```text
main/
├── README.md
├── AGENTS.md
├── docs/
│   ├── ARCHITECTURE.md
│   └── CONTRIBUTING.md
├── CLAUDE.md
├── .github/copilot-instructions.md
├── .gitignore
├── 01_AP1/
│   ├── Vorbereitung/      # Lernnotizen, Lernfelder LF01–LF06
│   ├── Aufgaben/          # eigene Übungs- und Recall-Aufgaben
│   └── Originalpruefungen/ # Terminübersicht; nur freigegebene Originale
├── 02_AP2/                 # LF07–LF12
├── 03_Praktikum_LF13/       # nur öffentliche, anonymisierte Vorlagen
├── 04_Live_und_Labs/        # fachübergreifende Praxis
└── 99_System/              # Vorlagen, Quellenverweise, Assets, Tools
```

Die Zuordnung AP1/AP2 folgt dem vorhandenen Lernarchiv; sie ersetzt keine offizielle Prüfungsstoffübersicht.

## AP1: Einordnung

- **Vorbereitung/**: Erklärungen, Lernzettel, Formeln und thematische Notizen. Darunter die Lernfeldordner.
- **Aufgaben/**: Übungsaufgaben und Recall-Dateien; bei Bedarf dieselbe Lernfeldstruktur verwenden. Lösungen klar von Aufgaben trennen.
- **Originalpruefungen/**: Prüfungstermine und rechtmäßig öffentlich verfügbare Quellen. Originalprüfungen nur mit dokumentierter Veröffentlichungsfreigabe; keine Scans ohne Freigabe. Eigene Übungen niemals als Originalprüfung ausgeben.
- Thematisch verwandte Dokumente sind nicht automatisch Duplikate. Bei gleicher Funktion und gleichem Inhalt die bessere Version behalten oder ergänzen. Lernnotiz und passende Übung dürfen beide bestehen.

## Lernfelder

- LF01 – Betriebliches Grundwissen: `01_AP1/Vorbereitung/LF01_Betriebliches_Grundwissen/`
- LF02 – IT-Arbeitsplätze und Kundenanforderungen: `01_AP1/Vorbereitung/LF02_IT_Arbeitsplaetze_und_Kundenanforderungen/`
- LF03 – Clients in Netzwerken: `01_AP1/Vorbereitung/LF03_Clients_in_Netzwerken/`
- LF04 – IT-Grundschutz und Schutzbedarfsprozesse: `01_AP1/Vorbereitung/LF04_IT_Grundschutz_und_Schutzbedarfsprozesse/`
- LF05 – Grundlagen der Anwendungsentwicklung und Datenverwaltung: `01_AP1/Vorbereitung/LF05_Grundlagen_Anwendungsentwicklung_Daten_verwalten/`
- LF06 – IT-Service: `01_AP1/Vorbereitung/LF06_IT_Service/`
- LF07 – Cyber-physische Systeme: `02_AP2/LF07_Cyber_physische_Systeme/`
- LF08 – Systemübergreifende Anwendungsentwicklung: `02_AP2/LF08_Systemuebergreifende_Anwendungsentwicklung/`
- LF09 – Netzwerke und Dienste: `02_AP2/LF09_Netzwerke_und_Dienste/`
- LF10 – Werkzeuge des maschinellen Lernens: `02_AP2/LF10_Werkzeuge_des_maschinellen_Lernens/`
- LF11 – Prozessmanagement: `02_AP2/LF11_Prozessmanagement/`
- LF12 – Kundenspezifische Prozess- und Datenanalyse: `02_AP2/LF12_Kundenspezifische_Prozess_und_Datenanalyse/`

## Ablage und Benennung

- Eine Notiz gehört primär in genau ein Lernfeld und in den passenden AP1-Bereich (Vorbereitung oder Aufgaben). Verweise aus anderen Lernfeldern über relative Links.
- Innerhalb eines Lernfelds bei Bedarf Unterordner für Themen, Übungen oder Assets anlegen; bestehende Ordner aus dem Vault zuerst prüfen.
- Neue Dateinamen aussagekräftig und konsistent in ASCII mit Unterstrichen, z. B. `SQL_Joins.md`, `Uebung_IP_Subnetting.md`. Bestehende Namen nicht ohne Linkprüfung ändern.
- Markdown-Dateien verwenden UTF-8 und eine eindeutige H1-Überschrift. Quellen am Ende verlinken. Bilder und andere Anhänge möglichst nah am zugehörigen Dokument in `assets/` ablegen.
- Vorhandene Obsidian-Wikilinks bei Migration nicht blind ersetzen. Für neue Notizen relative Markdown-Links bevorzugen, da diese in GitHub und Obsidian funktionieren.
- Fachübergreifende Quellenverweise in `99_System/Quellen/`; Vorlagen in `99_System/Vorlagen/`; überprüfte Hilfsskripte in `99_System/Tools/`.
- Keine persönlichen Obsidian-Konfigurationen, Plugindateien oder privaten Lernfortschrittsdaten versionieren. Git ignoriert nur passende unversionierte Dateien; es prüft keine Inhalte.
- Keine vollständigen Lehrbücher oder fremden Prüfungen ohne Veröffentlichungsfreigabe. Eigene Zusammenfassungen und erlaubte Links bevorzugen.

## Git-Workflow

`main` ist der gemeinsame stabile Branch. Beiträge erfolgen in Themenbranches (z. B. `docs/sql-joins`) mit Pull Request und menschlicher Prüfung. Die Regeln gelten auch für KI-generierte Änderungen. Änderungen der Architektur benötigen Zustimmung der Maintainer.

Keine kostenpflichtigen Dienste oder automatisierten Workflows sind für diese Architektur erforderlich.

# Beitragsregeln

Danke für deinen Beitrag zu NeuralNetworkIT. Menschen und KI-Agenten arbeiten nach denselben Regeln.

## Vor dem Beitrag

- [AGENTS.md](AGENTS.md) und [ARCHITECTURE.md](ARCHITECTURE.md) lesen.
- Repository nach bereits vorhandenen Inhalten durchsuchen.
- Lernfeld und passende Ablage auswählen: AP1-Vorbereitung oder AP1-Aufgaben.
- Prüfen, ob die Veröffentlichung erlaubt ist. Dieses Repository ist öffentlich.

## Git-Workflow

1. Aktuellen Stand von `main` abrufen.
2. Themenbranch anlegen: z. B. `docs/sql-joins`, `fix/netzwerk-notiz` oder `lab/python-beispiel`.
3. Nur notwendige Dateien ändern und prüfen.
4. Verständlichen Commit erstellen, z. B. `docs: SQL-Joins erklaeren`.
5. Pull Request öffnen: Zweck, betroffene Lernfelder, Quellen, geprüfte Inhalte und offene Fragen angeben.
6. Einen anderen Mitwirkenden oder Maintainer um Review bitten. Maintainer führen den Merge durch.

Wer keine Schreibrechte hat, kann einen Fork verwenden und einen Pull Request öffnen. Keine direkten Änderungen an `main` im normalen Beitragsworkflow.

## Neue Lernbereiche

Wenn ein neuer Lernbereich entsteht, ergänze im selben Pull Request die [Startseite](../.github/README.md): Unter Schnellzugriff einen direkten Link zum neuen Ordner mit kurzer Beschreibung hinzufügen. Bestehende Einträge nicht doppelt anlegen; bei Umbenennungen oder Löschungen die betroffenen Links korrigieren. Einzelne Dateien innerhalb eines bestehenden Lernbereichs benötigen keinen eigenen Schnellzugriff.

## Qualitätscheck

- [ ] Ablage und Dateiname entsprechen der Architektur.
- [ ] Keine unnötigen Duplikate oder überschriebenen fremden Inhalte.
- [ ] Inhalte verständlich, fachlich geprüft und bei Bedarf belegt.
- [ ] Links und Anhänge funktionieren.
- [ ] Neue Lernbereiche sind unter Schnellzugriff auf der Startseite verlinkt.
- [ ] Keine persönlichen Daten, Geheimnisse oder nicht freigegebenen Fremdmaterialien.
- [ ] Keine unnötigen großen Dateien, neuen Abhängigkeiten oder kostenpflichtigen Dienste.
- [ ] KI-unterstützte Inhalte wurden vor dem Merge von einem Menschen geprüft.

## Öffentliche Daten

Keine personenbezogenen Informationen, privaten E-Mail-Adressen in Dokumenten, privaten Berichtshefte, Arbeitgeberunterlagen, geschützten Prüfungsmaterialien oder Lehrbuchkopien ohne Freigabe. Verwende bei öffentlichen Commits möglichst die GitHub-noreply-Adresse. Ein versehentlich veröffentlichtes Geheimnis muss umgehend widerrufen und dem Maintainer gemeldet werden; einfaches Löschen reicht nicht.

## Architektur und Kosten

Änderungen an zentralen Regeln, Repository-Einstellungen, Zugriffsrechten und kostenrelevanten Funktionen bedürfen der Zustimmung der Maintainer. GitHub Actions, Git LFS, Codespaces und kostenpflichtige Integrationen sind nicht Bestandteil des Beitragsworkflows.

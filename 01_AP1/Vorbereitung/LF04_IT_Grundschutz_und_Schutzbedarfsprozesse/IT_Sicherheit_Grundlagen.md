# IT-Sicherheit und Datenschutz

Eigenständig formulierte Lernnotiz.

Die drei klassischen Schutzziele sind Vertraulichkeit (nur Berechtigte erhalten Zugriff), Integrität (Daten bleiben korrekt und unverfälscht) und Verfügbarkeit (Systeme und Daten sind bei Bedarf nutzbar).

## Typische Maßnahmen

- Berechtigungen nach dem Minimalprinzip, Mehrfaktorauthentifizierung und sichere Updates.
- Datensicherung mit regelmäßig getesteter Wiederherstellung.
- Verschlüsselung gespeicherter Daten und Kommunikationsverbindungen.
- Physischer Zutrittsschutz und Trennung von Netzbereichen.

Symmetrische Verschlüsselung verwendet einen gemeinsamen geheimen Schlüssel. Asymmetrische Verfahren verwenden ein Schlüsselpaar. Eine digitale Signatur dient zur Überprüfung der Authentizität und Integrität; sie verschlüsselt den Inhalt nicht automatisch. Hashfunktionen bilden Daten auf einen Wert fester Länge ab; Hashing und Verschlüsselung sind unterschiedliche Verfahren.

Passwörter sollten nicht reversibel verschlüsselt als Standardverfahren gespeichert werden, sondern mit einem geeigneten Passwort-Hashverfahren und individuellen Salts.

# Elektrotechnik, PoE und USV

Eigenständig formulierte Zusammenfassung gemeinsamer Themen aus Vault und Unterrichtsmaterial LF3.3. Rechenbeispiele dienen nur dem Lernen, nicht als Anleitung für Arbeiten an Netzspannung.

## Grundformeln

| Größe | Formel | Einheit |
| --- | --- | --- |
| Spannung | U = R × I | V |
| Strom | I = U / R | A |
| Widerstand | R = U / I | Ω |
| Leistung bei Gleichstrom | P = U × I | W |
| Energie | E = P × t | Wh bei W und h |
| Wirkungsgrad | η = P_ab / P_zu | dimensionslos |
| Stromkosten | Energie in kWh × Preis pro kWh | EUR |

## Reihen- und Parallelschaltung

Reihe: gleiche Stromstärke durch alle Elemente; Spannungen und Widerstände addieren sich.

Parallel: gleiche Spannung an allen Zweigen (U_ges = U_1 = U_2); Teilströme addieren sich. Für positive Widerstände gilt 1/R_ges = 1/R_1 + 1/R_2 + … . Bei mindestens zwei endlichen positiven Widerständen ist der Gesamtwiderstand kleiner als der kleinste Einzelwiderstand.

**Korrektur gegenüber einer gelieferten Unterrichtsnotiz:** Bei Parallelschaltung werden die Spannungen nicht addiert.

## Leitungswiderstand und PoE

Für einen Leiter gilt R = ρ × l / A. Bei einem einfachen Hin- und Rückleiter muss die gesamte Stromweglänge berücksichtigt werden. Mehrere gleichartige parallel geschaltete Adern reduzieren den Widerstand des jeweiligen Leiterabschnitts. Bei bekanntem Schleifenwiderstand gilt ΔU = I × R und P_verlust = I² × R.

PoE (Power over Ethernet) ermöglicht Stromversorgung und Datenübertragung über Ethernet. Für eine reale Auslegung müssen Standard, Leistungsklasse, Gerätespezifikation und Kabel berücksichtigt werden.

## USV und Akkus

Eine USV überbrückt Stromausfälle und schützt je nach Bauart vor weiteren Netzstörungen. VFD (typisch Offline), VI (typisch Line-Interactive) und VFI (typisch Online-Doppelwandler) unterscheiden sich im Verhalten gegenüber Eingangsnetz und Frequenz.

Ideale Akkuenergie: E = U × Kapazität in Ah. Näherungsweise Laufzeit = nutzbare Energie in Wh / Last in W; Wirkungsgrad, Entladekurve, Alterung und Herstellerangaben berücksichtigen.

[Passende Übungen](../../../Aufgaben/LF03_Clients_in_Netzwerken/Elektrotechnik_Uebungen.md)

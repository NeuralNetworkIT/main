# Netzwerkgrundlagen

Eigenständig formulierte Lernnotiz.

| Begriff | Aufgabe |
| --- | --- |
| MAC-Adresse | Adressierung auf der Sicherungsschicht |
| IPv4 / IPv6 | Logische Adressierung und Weiterleitung zwischen Netzen |
| DHCP | Automatische Vergabe von Netzwerkkonfiguration |
| DNS | Auflösung von Namen in Adressen und weitere DNS-Daten |
| ARP | Auflösung einer IPv4-Adresse in eine MAC-Adresse im lokalen Netz |
| SSH | Verschlüsselte Fernverbindung |
| Switch | Weiterleitung von Ethernet-Frames, typischerweise anhand von MAC-Adressen |
| Router | Weiterleitung von IP-Paketen zwischen Netzen |

## IPv4-Subnetting

IPv4 besitzt 32 Bits. Bei einem Präfix /26 verbleiben 6 Hostbits: 64 Adressen, in einem gewöhnlichen Broadcast-Subnetz 62 nutzbare Hostadressen. Netz- und Broadcast-Adresse werden nicht als normale Hostadressen vergeben.

## Fehlersuche

Unter Windows zeigt `ipconfig /all` die Netzwerkkonfiguration. Mit `ping` lässt sich die Erreichbarkeit auf IP-Ebene prüfen, sofern ICMP nicht gefiltert wird. `arp -a` zeigt vorhandene IPv4-ARP-Zuordnungen. Eine fehlende Ping-Antwort allein beweist keinen Geräteausfall.

IPv6 verwendet 128 Bits und für die Nachbarerkennung Neighbor Discovery statt ARP.

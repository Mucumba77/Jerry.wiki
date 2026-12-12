# Jerry – Handbuch

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Home)

Jerry ist eine selbst gehostete Verwaltungs- und Monitoring-Anwendung für Apache Tomcat. Sie wird als WAR in dem Tomcat installiert, den sie überwacht. Dieses Wiki beschreibt **Jerry 2.4.0** und richtet sich an Administratoren, Operatoren und Entwickler.

## Neu in 2.4.0

- [Störungszeitachse und Diagnose](https://github.com/Mucumba77/Jerry/wiki/Stoerungszeitachse-und-Diagnose) führt von einer Warnung über den Deployment-Vergleich zu Poolwerten und Logs. Die automatische Diagnose ist standardmäßig aus.
- Im [SQL-Arbeitsplatz](https://github.com/Mucumba77/Jerry/wiki/Datenquellen-und-SQL) kannst du abgelaufene Tabs mit dem Entwurf neu verbinden und für Produktionsumgebungen zusätzliche Bestätigungen einschalten.
- Der [Upgrade-Vergleich](https://github.com/Mucumba77/Jerry/wiki/Betrieb-und-Fehlerbehebung) vergleicht zwei Tomcat-Inventare lokal im Browser.

[WARs und Prüfsummen](https://github.com/Mucumba77/Jerry/releases/tag/v2.4.0)

![Jerry-Dashboard in einer Testumgebung](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/dashboard.png)

_Alle Aufnahmen zeigen Jerry 2.4.0 auf Tomcat 8.5.100 mit Java 8 und Beispieldaten._

## Einstieg

1. [[Installation]] – passende WAR auswählen, bereitstellen und anmelden.
2. [Sicherheit und Rollen](https://github.com/Mucumba77/Jerry/wiki/Sicherheit-und-Rollen) – Benutzer, Rechte und sicheren Zugriff einrichten.
3. [[Konfiguration]] – Datenverzeichnis, Log-Pfade und Grenzen festlegen.
4. [Oberfläche und Monitoring](https://github.com/Mucumba77/Jerry/wiki/Oberflaeche-und-Monitoring) – Dashboard, Diagramme, Metriken und Warnungen verstehen.

## Funktionen

- [Anwendungen und Frameworks](https://github.com/Mucumba77/Jerry/wiki/Anwendungen-und-Frameworks): Anwendungen, Sessions, JSPs, JMX, Spring, Quartz, JMS-Clients und Hibernate.
- [HTTP-, JMS- und SQL-Instrumentierung](https://github.com/Mucumba77/Jerry/wiki/HTTP-JMS-und-SQL-Instrumentierung): optionale Messung ausgehender Clients und JDBC-Aufrufe im Anwendungscode.
- [Datenquellen und SQL](https://github.com/Mucumba77/Jerry/wiki/Datenquellen-und-SQL): Connection Pools, SQL-Editor, Transaktionen, Vervollständigung und CSV.
- [Logs und Diagnose](https://github.com/Mucumba77/Jerry/wiki/Logs-und-Diagnose): Log-Explorer, Threads, Cluster, Zertifikate und Systemdiagnose.
- [Betrieb und Fehlerbehebung](https://github.com/Mucumba77/Jerry/wiki/Betrieb-und-Fehlerbehebung): Sicherung, Upgrade, Grenzen und typische Fehler.
- [Entwicklung und Tests](https://github.com/Mucumba77/Jerry/wiki/Entwicklung-und-Tests): Module, Build, Testumgebung und Beiträge.

## Wichtige Grundlagen

- Jerry bringt **keinen Standardbenutzer und kein Standardpasswort** mit. Die Anmeldung und Rollen kommen aus dem Tomcat-Realm.
- SQL-Befehle verwenden die Rechte des Datenbankkontos der ausgewählten Verbindung. Pro SQL-Tab wird eine eigene Verbindung verwendet; Autocommit ist beim Öffnen ausgeschaltet.
- Basis-Monitoring ist Standard. Erweitertes Monitoring wird pro Anwendung eingeschaltet; Diagnose ist zeitlich begrenzt.
- JMS-Monitoring betrifft die lokalen Clients der Anwendung. Jerry liest keine ActiveMQ-Broker-Queue-Tiefen und startet keinen Broker.
- Zusatzfunktionen und providerabhängige Werte hängen von Tomcat, JVM, JDBC-Treiber und Anwendung ab. Vor dem Produktiveinsatz im eigenen Zielsystem prüfen.

## Links

- [Downloads und Release Notes](https://github.com/Mucumba77/Jerry/releases)
- [Projekt und README](https://github.com/Mucumba77/Jerry)
- [Weitere Screenshots mit Testdaten](https://github.com/Mucumba77/Jerry/blob/main/docs/SCREENSHOTS.md)
- [Fehler oder Verbesserung melden](https://github.com/Mucumba77/Jerry/issues)
- [Apache License 2.0 und Drittanbieterhinweise](https://github.com/Mucumba77/Jerry/blob/main/NOTICE.md)

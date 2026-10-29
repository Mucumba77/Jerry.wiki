# Entwicklung, Build und Tests

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Development-and-Testing)

## Module

| Modul | Aufgabe |
| --- | --- |
| `jerry-core` | SQL, Logs, Historie, Monitoring-Profile, Warnungen, Audit und Konfiguration. |
| `jerry-tomcat85` | Tomcat-/Catalina-Integration; der historische Modulname gilt auch für die anderen Builds. |
| `jerry-web` | Servlet-Endpunkte, Authentifizierungs-/CSRF-Grenzen und Lebenszyklus. |
| `jerry-instrumentation` | Optionaler Adapter für instrumentierte Anwendungen. |
| `frontend` | React/TypeScript, CodeMirror, Tabellen und Diagramme. |

Jerry wird eigenständig entwickelt; PSI Probe war eine funktionale Referenz. Ein lokaler Referenz-Checkout ist weder Build-Eingabe noch Teil des Releases.

## Bauen

Für den Quellbuild werden JDK 8, Maven 3.9 und Node.js 22 oder neuer benötigt. Node.js ist im laufenden Tomcat nicht erforderlich. Windows:

```powershell
$env:JAVA_HOME = 'C:/Pfad/zum/jdk8'
./build.ps1
```

Linux/macOS:

```sh
export JAVA_HOME=/pfad/zum/jdk8
sh build.sh
```

Der Build kompiliert den Java-8-/`javax`-Quellstand und verwendet das offizielle Apache-Jakarta-Migrationstool für die Jakarta-Artefakte. Die versionierten WARs und Prüfsummen liegen danach in `dist/`. Das Windows-Paketierungsskript erzeugt zusätzlich ein Gesamtpaket mit Dokumentation, Lizenzhinweisen und Quellarchiv. Die Ziel-WARs benötigen die Java-Versionen aus [[Installation]], nicht zwingend JDK 8 als Laufzeit.

## Prüfungen

Der Maven-Reactor führt Java-Tests aus. Die Frontend- und Vervollständigungsprüfungen lassen sich zusätzlich aus dem Projektverzeichnis starten:

```sh
node --test scripts/testenv/history-charts.test.mjs scripts/testenv/connector-traffic.test.mjs scripts/testenv/i18n.test.mjs scripts/testenv/sql-completion.test.mjs
```

Die isolierte Windows-Tomcat-8.5-Testumgebung und ihre Voraussetzungen sind in [TESTUMGEBUNG.md](https://github.com/Mucumba77/Jerry/blob/main/docs/TESTUMGEBUNG.md) beschrieben. `scripts/testenv/platforms.ps1` prüft fünf Tomcat-Familien mit lokalen Fixtures; `verify-modern-adapter.ps1` prüft Spring 6 und Jakarta JMS. `verify-sql-completion.cjs` prüft den SQL-Editor im Browser und benötigt zusätzlich Playwright und Chromium. Tests nutzen synthetische Daten und sind keine Produktivlast-Benchmarks oder Abnahme für jede Kombination von Datenbank, Logger und Cluster.

## Beiträge und Übersetzungen

Java-Code bleibt Java-8-kompatibel; öffentliche APIs erhalten englische Javadoc, wichtige Lebenszyklus-/Concurrency-Entscheidungen werden erklärt. Die Oberflächentexte liegen in lokalen Sprachkatalogen unter `frontend/src/locales`; fehlende Übersetzungen können auf Deutsch zurückfallen. Maschinell unterstützte Texte sollten menschlich geprüft werden. SQL-Texte, Benutzerdaten, Kennungen und Zugangsdaten nicht als Übersetzungsmaterial an Dienste senden.

[CONTRIBUTING.md](https://github.com/Mucumba77/Jerry/blob/main/CONTRIBUTING.md), [Architektur](https://github.com/Mucumba77/Jerry/blob/main/docs/ARCHITECTURE.md) und [Lizenzhinweise](https://github.com/Mucumba77/Jerry/blob/main/NOTICE.md) enthalten weitere Details. Keine Zugangsdaten, Produktivlogs, Datenbankdateien oder lokale `.tools`-Artefakte committen.

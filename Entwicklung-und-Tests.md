# Entwicklung, Build und Tests

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Development-and-Testing)

## Module

| Modul | Aufgabe |
| --- | --- |
| `jerry-core` | SQL, Logs, Historie, Monitoring-Profile, Warnungen, Audit und Konfiguration. |
| `jerry-tomcat85` | Tomcat-/Catalina-Integration; der historische Modulname gilt auch für die anderen Builds. |
| `jerry-tomcat11` | Nativer Jakarta-Build für Servlet 6.1 mit Java 17. |
| `jerry-web` | Servlet-Endpunkte, Authentifizierungs-/CSRF-Grenzen und Lebenszyklus. |
| `jerry-instrumentation` | Optionaler Adapter für instrumentierte Anwendungen. |
| `frontend` | React/TypeScript, CodeMirror, Tabellen und Diagramme. |

Jerry wird eigenständig entwickelt; PSI Probe war eine funktionale Referenz. Ein lokaler Referenz-Checkout ist weder Build-Eingabe noch Teil des Releases.

## Bauen

Für den Quellbuild werden JDK 8, JDK 17, Maven 3.9 und Node.js 22 oder neuer benötigt. Node.js ist im laufenden Tomcat nicht erforderlich. Windows:

```powershell
$env:JAVA_HOME = 'C:/Pfad/zum/jdk8'
$env:JAVA17_HOME = 'C:/Pfad/zum/jdk17'
./build.ps1
```

Linux/macOS:

```sh
export JAVA_HOME=/pfad/zum/jdk8
export JAVA17_HOME=/pfad/zum/jdk17
sh build.sh
```

Der Build verwendet Java 8 und `javax` für Tomcat 8.5 und 9. Für Tomcat 10 konvertiert das Apache-Migrationswerkzeug die WAR. Das Maven-Profil `tomcat11` kompiliert die native WAR mit JDK 17. In `dist/` liegen die versionierten WARs, Prüfsummen und drei Adapter-JARs. Unter Windows erstellt das Build-Skript zusätzlich ein ZIP mit Quellcode und Dokumentation.

## Prüfungen

Der Maven-Reactor führt Java-Tests aus. Die Frontend- und Vervollständigungsprüfungen lassen sich zusätzlich aus dem Projektverzeichnis starten:

```sh
node --test scripts/testenv/*.test.mjs
```

Die isolierte Windows-Tomcat-8.5-Testumgebung und ihre Voraussetzungen sind in [TESTUMGEBUNG.md](https://github.com/Mucumba77/Jerry/blob/main/docs/TESTUMGEBUNG.md) beschrieben. `scripts/testenv/platforms.ps1` prüft fünf Tomcat-Familien mit lokalen Fixtures; `verify-modern-adapter.ps1` prüft Spring 6 und Jakarta JMS. `verify-sql-completion.cjs` prüft den SQL-Editor im Browser und benötigt zusätzlich Playwright und Chromium. Tests nutzen synthetische Daten und sind keine Produktivlast-Benchmarks oder Abnahme für jede Kombination von Datenbank, Logger und Cluster.

Für Releases baut GitHub Actions die Distributionen und testet die fünf WARs auf den jeweiligen Tomcat-Plattformen. `verify-240.cjs` prüft mit Chromium unter anderem die Zeitachse, den lokalen Inventarvergleich, SQL und schmale Ansichten. Der Release-Job prüft die SHA-256-Werte der getesteten WARs vor der Veröffentlichung.

## Beiträge und Übersetzungen

Gemeinsamer Code bleibt Java-8-kompatibel. Dokumentiere öffentliche APIs mit englischer Javadoc und erkläre Entscheidungen zu Lebenszyklus und Nebenläufigkeit. Die Oberflächentexte liegen in lokalen Sprachkatalogen unter `frontend/src/locales`; fehlende Übersetzungen können auf Deutsch zurückfallen. Maschinell unterstützte Texte sollten menschlich geprüft werden. SQL-Texte, Benutzerdaten, Kennungen und Zugangsdaten nicht als Übersetzungsmaterial an Dienste senden.

[CONTRIBUTING.md](https://github.com/Mucumba77/Jerry/blob/main/CONTRIBUTING.md), [Architektur](https://github.com/Mucumba77/Jerry/blob/main/docs/ARCHITECTURE.md) und [Lizenzhinweise](https://github.com/Mucumba77/Jerry/blob/main/NOTICE.md) enthalten weitere Details. Keine Zugangsdaten, Produktivlogs, Datenbankdateien oder lokale `.tools`-Artefakte committen.

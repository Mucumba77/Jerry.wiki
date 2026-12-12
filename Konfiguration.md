# Jerry konfigurieren

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Configuration)

Jerry liest beim Start optional eine UTF-8-Datei unter `$CATALINA_BASE/conf/jerry.properties`. Die kommentierte [Vorlage im Repository](https://github.com/Mucumba77/Jerry/blob/main/docs/jerry.properties.example) enthält die verfügbaren Beispiele. Fehlt die Datei, gelten die eingebauten Standardwerte.

## Speicherort und Übersteuerung

```text
-Djerry.config=/absoluter/pfad/jerry.properties
-Djerry.data.dir=/absoluter/pfad/jerry-data
```

Einzelne Properties können als JVM-Systemproperty mit dem Präfix `jerry.` gesetzt werden, zum Beispiel `-Djerry.monitor.interval.seconds=15`. Ein Systemproperty hat Vorrang vor dem Eintrag in der Datei. In Konfigurationswerten unter Windows möglichst `/` statt `\` verwenden. Änderungen an der Datei werden beim Start eingelesen; danach Jerry neu starten.

`data.dir` ist standardmäßig `$CATALINA_BASE/data/jerry`. Dort liegen unter anderem Konfigurationen und Benutzerdaten; temporäre SQL-Ergebnisse sind keine dauerhafte Sicherung. `logs.roots` legt lesbare Log-Wurzeln fest, mehrere Pfade werden mit `|` getrennt. Standard ist `$CATALINA_BASE/logs`.

```properties
data.dir=C:/Tomcat/data/jerry
logs.roots=C:/Tomcat/logs|D:/application-logs
https.required=true
```

`https.required=true` nur verwenden, wenn Tomcat die ursprüngliche Verbindung als HTTPS erkennt. Die JVM muss auf die freigegebenen Verzeichnisse zugreifen können. Pfade außerhalb der erlaubten Log-Wurzeln werden abgewiesen.

## Überwachung

| Einstellung | Standard | Bedeutung |
| --- | ---: | --- |
| `monitor.interval.seconds` | 10 | Intervall des gemeinsamen Collectors. |
| `monitor.raw.hours` | 24 | Aufbewahrung der Detailwerte in Stunden. |
| `monitor.history.days` | 30 | Aufbewahrung aggregierter Historie in Tagen. |
| `monitor.disk.mb` | 256 | Gemeinsames Speicherlimit für die Historie. |
| `monitor.pool.interval.seconds` | 30 | Abfrageintervall beobachteter Pools; Bereich 10–300 Sekunden. |
| `monitor.auto.seconds` | 60 | Dauer der automatischen Diagnose in Sekunden, 10–300. Die Freigabe erfolgt pro Anwendung. |
| `monitor.diagnostic.maxSeconds` | 900 | Höchstdauer einer Diagnose. |
| `monitor.diagnostic.maxApplications` | 2 | Maximale Zahl gleichzeitiger Diagnosen. |
| `monitor.diagnostic.samplePercent` | 1 | Stichprobe erfolgreicher Requests; Fehler werden bevorzugt erfasst. |
| `monitor.diagnostic.eventsPerApplication` | 100 | Begrenzung der Einzelereignisse je Anwendung. |
| `monitor.extended.operations` | 64 | Begrenzte Anzahl aggregierter Operationsgruppen. |
| `monitor.application.budgetMs` | 1000 | Zeitbudget für Anwendungsscans zwischen Zugriffen. |

Die Diagnose- und Collector-Einstellungen begrenzen zusätzliche Arbeit, garantieren aber keinen festen Overhead. [[Oberflaeche-und-Monitoring]] und [[HTTP-JMS-und-SQL-Instrumentierung]] erläutern die Wirkung.

## SQL und Logs

| Einstellung | Standard | Wirkung |
| --- | --- | --- |
| `environment.name` | `Tomcat` | Anzeigename für diese Instanz. |
| `environment.production` | `false` | Bestätigung vor dem Öffnen und Verwenden schreibfähiger SQL-Verbindungen. |
| `sql.open.workers` | `4` | Parallele Verbindungsversuche, einstellbar von 2 bis 16. |
| `sql.open.timeout.seconds` | `15` | Wartezeit für einen Verbindungsaufbau in Sekunden, 1 bis 120. |
| `sql.history.enabled` | `true` | Persönlicher Verlauf mit vollständigem SQL-Text und Literalen. |
| `sql.history.days` | `30` | Aufbewahrung von 1 bis 365 Tagen. Bereinigung beim Laden und Speichern. |

Verwende pro Umgebung ein getrenntes `data.dir`. Die Bezeichnung allein trennt keine Daten. Gespeicherte Skripte bleiben vom Verlauf unabhängig.

Wichtige Standardwerte: `sql.workers=4`, `sql.sessions.max=16`, `sql.sessions.perSource=4`, `sql.idle.minutes=5`, `sql.transaction.minutes=15`, `sql.queryTimeout.max=600` und `sql.export.rows.max=1000000`. Ergebnisgrößen, Spool-Platz und Zelllängen sind ebenfalls begrenzt; maßgeblich ist die Vorlage.

Für Logs gibt es u. a. `logs.depth`, `logs.page.kb`, `logs.archive.mb`, `logs.cache.mb`, `logs.search.seconds` und `logs.search.output.mb`. Für eigene Zeitstempel lassen sich `logs.timestamp.pattern`, `logs.timestamp.regex` und `logs.timestamp.locale` konfigurieren; die **erste Regex-Gruppe** muss den Zeitstempel enthalten. `logs.timezone` legt bei Bedarf die Zeitzone fest.

`threads.forceStop.enabled` und `wrapper.restart.enabled` sind standardmäßig `false`. Nur bewusst und nach Prüfung der Betriebsfolgen aktivieren.

## Direkte JDBC-Datenquelle

Neben Tomcat-JNDI-Ressourcen kann eine direkte Verbindung konfiguriert werden. Ein passender JDBC-Treiber muss für die verwendete Java-/Tomcat-Laufzeit verfügbar sein; üblicherweise liegt er im gemeinsamen Tomcat-`lib`.

```properties
datasource.reporting.driver=org.postgresql.Driver
datasource.reporting.url=jdbc:postgresql://db.example.internal:5432/reporting
datasource.reporting.user=reporting_reader
datasource.reporting.password=env:JERRY_REPORTING_PASSWORD
datasource.reporting.readOnlyEnforced=true
```

Dies ist ein Beispiel: Datenbank, Benutzer und Umgebungsvariable müssen in der eigenen Umgebung existieren. `readOnlyEnforced=true` nur setzen, wenn das Konto **datenbankseitig** auf Lesen beschränkt ist. Werte mit `env:NAME` werden aus der entsprechenden Umgebungsvariable des Tomcat-Prozesses gelesen; eine fehlende Variable verursacht einen Fehler. Siehe [[Datenquellen-und-SQL]].

## Anwendungsspezifisches JMX

Für gemeinsame Classloader können JMX-ObjectName-Muster pro Anwendungs-ID in `monitor.jmx.ANWENDUNGS_ID.patterns` hinterlegt werden. Die konkrete ID zeigt der JMX-Reiter der Anwendung; Muster mit `|` trennen. Einzelheiten und ein alternatives `web.xml`-Beispiel stehen in [[Anwendungen-und-Frameworks]].

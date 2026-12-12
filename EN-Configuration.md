# Configuring Jerry

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Konfiguration)

At startup Jerry optionally reads a UTF-8 file at `$CATALINA_BASE/conf/jerry.properties`. The commented [repository template](https://github.com/Mucumba77/Jerry/blob/main/docs/jerry.properties.example) contains configuration examples. If the file is absent, Jerry uses its built-in defaults.

## Location and overrides

```text
-Djerry.config=/absolute/path/jerry.properties
-Djerry.data.dir=/absolute/path/jerry-data
```

Individual settings can be supplied as JVM system properties with the `jerry.` prefix, for example `-Djerry.monitor.interval.seconds=15`. A system property overrides the file entry. On Windows, prefer `/` in configuration paths rather than `\`. File changes are read at startup, so restart Jerry after editing them.

`data.dir` defaults to `$CATALINA_BASE/data/jerry`. It contains configuration and user data; temporary SQL results are not a durable backup. `logs.roots` defines readable log roots, separated by `|`. Its default is `$CATALINA_BASE/logs`.

```properties
data.dir=C:/Tomcat/data/jerry
logs.roots=C:/Tomcat/logs|D:/application-logs
https.required=true
```

Use `https.required=true` only when Tomcat recognizes the original connection as HTTPS. The JVM must be able to access the configured directories. Paths outside the allowed log roots are rejected.

## Monitoring

| Setting | Default | Meaning |
| --- | ---: | --- |
| `monitor.interval.seconds` | 10 | Interval of the shared collector. |
| `monitor.raw.hours` | 24 | Retention of detailed measurements, in hours. |
| `monitor.history.days` | 30 | Retention of aggregated history, in days. |
| `monitor.disk.mb` | 256 | Shared disk limit for history. |
| `monitor.pool.interval.seconds` | 30 | Sampling interval for observed pools; range 10–300 seconds. |
| `monitor.auto.seconds` | 60 | Automatic diagnostic duration in seconds, 10–300. Opt in separately per application. |
| `monitor.diagnostic.maxSeconds` | 900 | Maximum duration of a diagnostic run. |
| `monitor.diagnostic.maxApplications` | 2 | Maximum number of simultaneous diagnostics. |
| `monitor.diagnostic.samplePercent` | 1 | Sample percentage of successful requests; errors are preferentially captured. |
| `monitor.diagnostic.eventsPerApplication` | 100 | Limit on individual events per application. |
| `monitor.extended.operations` | 64 | Limit on aggregated operation groups. |
| `monitor.application.budgetMs` | 1000 | Time budget for application scans between accesses. |

Diagnostic and collector settings bound additional work but do not guarantee a fixed overhead. See [Interface and monitoring](https://github.com/Mucumba77/Jerry/wiki/EN-Interface-and-Monitoring) and [HTTP, JMS and SQL instrumentation](https://github.com/Mucumba77/Jerry/wiki/EN-HTTP-JMS-and-SQL-Instrumentation).

## SQL and logs

| Setting | Default | Effect |
| --- | --- | --- |
| `environment.name` | `Tomcat` | Display name for the instance. |
| `environment.production` | `false` | Requires confirmation before opening and using writable SQL connections. |
| `sql.open.workers` | `4` | Parallel connection attempts, configurable from 2 to 16. |
| `sql.open.timeout.seconds` | `15` | Connection acquisition timeout in seconds, from 1 to 120. |
| `sql.history.enabled` | `true` | Personal history contains SQL text and literals. |
| `sql.history.days` | `30` | Retain history for 1–365 days. Cleanup runs on load and save. |

Give each environment a separate `data.dir`. Changing the label alone does not isolate data. Saved scripts are separate from history.

Important defaults include `sql.workers=4`, `sql.sessions.max=16`, `sql.sessions.perSource=4`, `sql.idle.minutes=5`, `sql.transaction.minutes=15`, `sql.queryTimeout.max=600` and `sql.export.rows.max=1000000`. Result size, spool storage and cell length are also limited; consult the template for details.

Log settings include `logs.depth`, `logs.page.kb`, `logs.archive.mb`, `logs.cache.mb`, `logs.search.seconds` and `logs.search.output.mb`. For custom timestamps, use `logs.timestamp.pattern`, `logs.timestamp.regex` and `logs.timestamp.locale`; the **first regex group** must contain the timestamp. `logs.timezone` can set a time zone if needed.

`threads.forceStop.enabled` and `wrapper.restart.enabled` default to `false`. Enable them only deliberately, after assessing the operational consequences.

## Direct JDBC data source

In addition to Tomcat JNDI resources, a direct connection can be configured. A compatible JDBC driver must be available to the Java/Tomcat runtime, typically in Tomcat's shared `lib` directory.

```properties
datasource.reporting.driver=org.postgresql.Driver
datasource.reporting.url=jdbc:postgresql://db.example.internal:5432/reporting
datasource.reporting.user=reporting_reader
datasource.reporting.password=env:JERRY_REPORTING_PASSWORD
datasource.reporting.readOnlyEnforced=true
```

This is an example: the database, user and environment variable must exist in your environment. Set `readOnlyEnforced=true` only if the account is actually restricted to reads **by the database**. Values beginning with `env:NAME` are read from the Tomcat process's environment; a missing variable causes an error. See [Data sources and SQL](https://github.com/Mucumba77/Jerry/wiki/EN-Data-Sources-and-SQL).

## Application-specific JMX

For shared classloaders, configure JMX ObjectName patterns per application ID in `monitor.jmx.APPLICATION_ID.patterns`. The JMX tab shows the actual ID; separate patterns with `|`. Details and an alternative `web.xml` example are in [Applications and frameworks](https://github.com/Mucumba77/Jerry/wiki/EN-Applications-and-Frameworks).

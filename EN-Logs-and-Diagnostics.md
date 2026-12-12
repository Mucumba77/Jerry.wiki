# Logs and diagnostic tools

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Logs-und-Diagnose)

## Log Explorer

From [Incident timeline and diagnostics](https://github.com/Mucumba77/Jerry/wiki/EN-Incident-Timeline-and-Diagnostics), carry over the full time window or one minute on either side of a sample. Select the log files and start the search. Check timestamp parsing and the configured time zone if results are missing.

Log Explorer shows current and older files under Jerry's allowed log roots. Select files to browse or search several marked files together. Rotated and `.gz` files are supported; live tail applies to current uncompressed files. Multiline stack traces can be viewed as related entries.

![Log Explorer showing a carrier warning and a successful retry in orders.log](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/logs.jpg)

Search, file size, cache, output and duration are bounded. Large archives may produce a truncation or limit notice. Only paths inside configured roots are allowed; path and symlink escapes are blocked. ISO and JULI timestamps are recognized; additional formats can be defined in [Configuration](https://github.com/Mucumba77/Jerry/wiki/EN-Configuration). Logs can contain sensitive data and are subject to local access and privacy requirements.

## Logger levels

Administrators can inspect and change supported logger levels at runtime. Jerry supports JUL and attempts to address existing application Logback/Log4j implementations; availability depends on classes, classloaders and provider. Runtime changes can increase log volume and affect application configuration.

## Threads and deadlocks

The thread view shows JVM states, available CPU counters, locks and deadlocks. Open a stack trace when more detail is needed. Interrupting or forcibly stopping a thread can affect transactions or internal application state. Forced stop is disabled by default and additionally protected as an administrative action.

## Cluster

The cluster view shows available membership, manager and replication counters. Values and rates depend on the actual cluster and manager implementation. Unsupported values remain empty or unavailable; Jerry does not create artificial cluster traffic.

## Certificates and truststores

Administrators can inspect available connector key/truststores and the system truststore for certificates, validity and fingerprints. Jerry needs read access and, where necessary, the store configuration provided by the container. Not every connector or store type exposes every value.

## System & Diagnostics

This view includes system/JVM information, local threshold rules and an administrative **Quick Check**. The check examines available adapters and platform data, the data directory, stopped applications, deadlocks and selected monitoring/SQL resources. It does not replace a complete functional or production load test. Wrapper restart requires an existing supported wrapper and explicit configuration; it is disabled by default.

See [Operations and troubleshooting](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting) for missing values and other common problems.

See [Upgrade comparison](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting) under **System & Diagnostics** to compare two Tomcat inventories.

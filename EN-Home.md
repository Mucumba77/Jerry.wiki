# Jerry user guide

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki)

Jerry is a self-hosted administration and monitoring application for Apache Tomcat. It is distributed as a WAR and runs inside the Tomcat instance it manages. This wiki documents **Jerry 2.4.0** for administrators, operators and developers.

## New in 2.4.0

- [Incident timeline and diagnostics](https://github.com/Mucumba77/Jerry/wiki/EN-Incident-Timeline-and-Diagnostics) connects alerts to deployments, pools and logs. Automatic diagnosis is disabled by default.
- The [SQL workspace](https://github.com/Mucumba77/Jerry/wiki/EN-Data-Sources-and-SQL) keeps your draft when reconnecting an expired tab and can ask for confirmation in production.
- [Upgrade comparison](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting) compares two Tomcat inventories locally in your browser.

[WARs and checksums](https://github.com/Mucumba77/Jerry/releases/tag/v2.4.0)

![Jerry dashboard in a test environment](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/dashboard.jpg)

_All screenshots show Jerry 2.4.0 running on Tomcat 8.5.100 with Java 8 and sample data._

## Getting started

1. [Installation](https://github.com/Mucumba77/Jerry/wiki/EN-Installation) — choose the right WAR, deploy it and sign in.
2. [Security and roles](https://github.com/Mucumba77/Jerry/wiki/EN-Security-and-Roles) — configure users, permissions and secure access.
3. [Configuration](https://github.com/Mucumba77/Jerry/wiki/EN-Configuration) — set data and log directories and operational limits.
4. [Interface and monitoring](https://github.com/Mucumba77/Jerry/wiki/EN-Interface-and-Monitoring) — understand the dashboard, charts, metrics and alerts.

## Features

- [Applications and frameworks](https://github.com/Mucumba77/Jerry/wiki/EN-Applications-and-Frameworks): applications, sessions, JSPs, JMX, Spring, Quartz, JMS clients and Hibernate.
- [HTTP, JMS and SQL instrumentation](https://github.com/Mucumba77/Jerry/wiki/EN-HTTP-JMS-and-SQL-Instrumentation): optional measurement of outbound clients and JDBC calls in application code.
- [Data sources and SQL](https://github.com/Mucumba77/Jerry/wiki/EN-Data-Sources-and-SQL): connection pools, the SQL editor, transactions, completion and CSV.
- [Logs and diagnostics](https://github.com/Mucumba77/Jerry/wiki/EN-Logs-and-Diagnostics): Log Explorer, threads, clusters, certificates and system diagnostics.
- [Operations and troubleshooting](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting): backups, upgrades, limits and common problems.
- [Development and testing](https://github.com/Mucumba77/Jerry/wiki/EN-Development-and-Testing): modules, builds, test environments and contributions.

## Essentials

- Jerry ships with **no default user or password**. Authentication and roles come from the Tomcat Realm.
- SQL statements run with the privileges of the selected database account. Each SQL tab has its own connection; autocommit is off when the connection opens.
- Basic monitoring is the default. Extended monitoring is enabled per application, and diagnostic mode is time-limited.
- JMS monitoring concerns local clients inside the application. Jerry does not report ActiveMQ broker queue depth or start a broker.
- Provider-dependent values and optional features depend on Tomcat, the JVM, JDBC drivers and the application. Verify them in the target environment before production use.

## Links

- [Downloads and release notes](https://github.com/Mucumba77/Jerry/releases)
- [Project and README](https://github.com/Mucumba77/Jerry)
- [More screenshots using test data](https://github.com/Mucumba77/Jerry/blob/main/docs/SCREENSHOTS.md)
- [Report an issue or request an improvement](https://github.com/Mucumba77/Jerry/issues)
- [Apache License 2.0 and third-party notices](https://github.com/Mucumba77/Jerry/blob/main/NOTICE.md)

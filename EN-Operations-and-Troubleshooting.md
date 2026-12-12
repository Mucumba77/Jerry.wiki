# Operations, backups and troubleshooting

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Betrieb-und-Fehlerbehebung)

## Compare two Tomcat installations

Both instances need Jerry 2.4 or later and administrator access.

1. Open **System & Diagnostics → Upgrade comparison** on the original instance. Check the preview and download the inventory.
2. Open the same view on the target and select the file. The browser compares it locally.
3. Review differences in Java, Tomcat, Servlet API, connectors, JNDI names, pool limits and monitoring integration. Test application startup and load separately.

The example compares the running Tomcat 8.5 instance with a sample Tomcat 11 inventory file. The differences cover Java, the Servlet API and Tomcat.

![Local inventory compared with a sample Tomcat 11 file](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/upgrade-comparison.jpg)

For a new application version on one instance, use [Incident timeline and diagnostics](https://github.com/Mucumba77/Jerry/wiki/EN-Incident-Timeline-and-Diagnostics) to compare measurements before and after the deployment.

## Operations and backups

- Finish open SQL work before upgrading. Uncommitted transactions and active diagnostic windows do not transfer to another process.
- Back up the external `jerry.properties`, any Jerry Context descriptor and the configured `data.dir` according to your backup and secret-protection policies. Personal scripts and SQL history may be stored there in plaintext. Temporary SQL result files are not durable archives.
- Monitor free space and configured history/SQL limits. The Tomcat service must be able to read allowed logs.
- Keep diagnostics short and measure overhead with realistic load. Optional instrumentation, Hibernate statistics and administration operations have workload-dependent costs.
- Choose a supported Tomcat for new installations. Legacy WARs are intended for existing environments with fixed constraints.

## Common problems

### Login fails or the page does not open after login

Jerry has no bundled password. Check the user, password and at least one `jerry-*` role in the **active Tomcat Realm**. An account in an unused `tomcat-users.xml` is not sufficient. With `https.required=true`, check proxy/connector configuration and whether Tomcat recognizes HTTPS. Local test accounts are not intended for production.

### Deployment or startup fails

Check the WAR against the exact Tomcat family and minimum Java version; do not mix `javax` and `jakarta`. Inspect startup logs, the effective Context's `privileged="true"` and write permission on `data.dir`. An external Context descriptor can override the WAR's setting. See [Installation](https://github.com/Mucumba77/Jerry/wiki/EN-Installation).

### Data source or pool values are missing

Check whether the resource exists in the selected host/context, the driver is compatible and visible to Tomcat, and a connection can be established. Pool values depend on the provider and its management attributes. An unavailable value is not zero. History starts after the pool is discovered; earlier measurements cannot be reconstructed.

### SQL access is denied or tables are missing

Check Jerry roles and database privileges separately. `jerry-sql-read` works only with explicitly configured accounts that the database actually restricts to reading. Check both the connection schema and schema browser selection; the latter does not automatically set the JDBC schema. Driver metadata and database permissions affect tables and completion. Refresh the schema browser after DDL. After a script error, check the transaction state and roll back if necessary.

### Hibernate, Spring, Quartz or JMS values are missing

Enable **Extended** for the context, wait for a collector run and check that the components are initialized in supported Spring contexts. Hibernate statistics must be enabled in the application. Quartz history begins only when Jerry attaches its listener. JMS shows local clients, not broker queue depth. Individual HTTP/JMS/JDBC timing requires the integration described in [Instrumentation](https://github.com/Mucumba77/Jerry/wiki/EN-HTTP-JMS-and-SQL-Instrumentation).

### A JMX bean is missing

Check the administrator role. The bean must be registered in the platform MBeanServer of the same JVM and associated with the context. For shared classloaders, configure a precise ObjectName pattern; separate MBeanServers and other JVMs are not searched. Sensitive attribute names and complex values are restricted or omitted. See [Applications and frameworks](https://github.com/Mucumba77/Jerry/wiki/EN-Applications-and-Frameworks).

### Logs or charts are missing data

Check `logs.roots`, file permissions, rotation, search and archive limits. Live tail does not apply to `.gz`. History contains only measurements since collection began and within retention/storage limits; gaps and counter resets cannot be reconstructed. Some counters restart at zero when the process restarts.

## Before reporting an issue

Record Tomcat, Java and Jerry versions/WAR, JDBC/pool/framework providers, expected and actual behavior, and steps to reproduce. Remove credentials, SQL, URLs and other sensitive information from logs and screenshots before sharing them. Use the [issue tracker](https://github.com/Mucumba77/Jerry/issues).

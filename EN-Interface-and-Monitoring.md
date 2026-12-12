# Interface and monitoring

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Oberflaeche-und-Monitoring)

## Navigation and preferences

The sidebar provides access to the dashboard, applications, incident timeline, memory and GC, request processors, connectors, threads, cluster, SQL, data sources, Log Explorer, certificates and system diagnostics. Depending on the view, tables offer filters, sorting and column options. Use the header to choose a language and light or dark theme. Language selection is stored locally in the browser; translations are machine-assisted, and some dynamic messages may remain in their original language.

![Dashboard](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/dashboard.jpg)

## Dashboard and history

The dashboard summarizes instance health, local alerts, JVM heap, request throughput, busy connector workers and process CPU. Selecting an application opens its details if your role permits that view.

Set the range for all charts at the top of the page. Choose 15 minutes, 1, 6, 12 or 24 hours, or 7 or 30 days. The browser remembers the selection. Bands show stored minima and maxima. Rates are weighted by observed time. Missing values appear as `—`. CSV contains the displayed samples with UTC timestamps and resolution when available.

Use the arrow keys and Home/End to select chart points. The default collection interval is ten seconds; retention and limits are described in [Configuration](https://github.com/Mucumba77/Jerry/wiki/EN-Configuration).

## Memory and GC

The view displays heap and non-heap, JVM memory pools, available buffers and garbage-collector counts, history and peaks where the JVM exposes them. GC time and counts are cumulative JVM counters; they do not start retroactively at the beginning of the selected chart period.

## Request processors and connectors

Request processors provide a snapshot of active Tomcat requests, including phase, thread, method, duration, URI and available byte/client values. Depending on the application, these details may be sensitive.

![Connector view](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/connectors.jpg)

The connector view compares completed requests, errors, durations and upload/download rates. Select a connector to see its history and transfer volume. Totals are cumulative Tomcat counters since connector start or reset; period volumes are derived from differences in **available** history. Detected restarts and counter resets are not shown as negative traffic. Short spikes between samples can be missed, and Ethernet/TCP/TLS overhead is not included.

Connector thread pools show busy threads and connections. A shared executor is shown separately; its workers may also perform other tasks. Unsupported metrics are shown as unavailable.

## Local threshold alerts

Under **System & Diagnostics**, administrators can configure rules for JVM heap, already observed connection pools and HTTP error rates. Settings include thresholds, trigger/recovery delays, hysteresis and a minimum request count for the error rate. Evaluation uses the latest measurement interval. Missing values or too few requests do not simply clear existing alerts; the interface marks unavailable measurements. Changing rules or restarting begins evaluation again, while settings are retained.

Alerts are local to Jerry; it does not send email or external notifications for them. Pool history begins once Jerry has discovered a pool. Background collection does not borrow database connections.

## Three modes per application

Investigate a warning with [Incident timeline and diagnostics](https://github.com/Mucumba77/Jerry/wiki/EN-Incident-Timeline-and-Diagnostics). In **Extended** mode administrators can opt individual applications into automatic diagnosis. It is off by default.

Under **Applications → application → Monitoring**, an administrator can select:

1. **Basic:** the default, with shared JVM, request, connector and available pool metrics; no additional application-specific detail events.
2. **Extended:** enabled per application, with aggregated Servlet/Quartz durations and detected framework components; this persistent selection survives restart.
3. **Diagnostic:** limited individual events for a bounded time. When it expires or is stopped, the previous Basic/Extended setting resumes; diagnostics do not continue after restart.

![Monitoring modes](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/application-monitoring.jpg)

P95/P99 are histogram **upper bounds** since the beginning of the measurement window, not exact percentiles for the globally selected chart period. Buffers and collector budgets are bounded; details may be dropped under load. Additional overhead depends on throughput and components and should be measured under representative load. See [Applications and frameworks](https://github.com/Mucumba77/Jerry/wiki/EN-Applications-and-Frameworks) and [Instrumentation](https://github.com/Mucumba77/Jerry/wiki/EN-HTTP-JMS-and-SQL-Instrumentation).

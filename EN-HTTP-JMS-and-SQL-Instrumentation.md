# Optional HTTP, JMS and SQL monitoring

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/HTTP-JMS-und-SQL-Instrumentierung)

Incoming Servlet requests and detected Quartz executions can be captured in **Extended** without an additional client adapter. Outbound HTTP, local JMS clients and JDBC calls must be deliberately integrated **in the monitored application**. Jerry does not automatically replace its clients or data sources.

## Choose the adapter

The [releases](https://github.com/Mucumba77/Jerry/releases) include adapter JARs; the application view also offers downloads. The application supplies its Servlet, JMS and, where needed, Spring APIs. Use only the appropriate variant per application:

| Adapter 2.1.2 | Servlet | JMS |
| --- | --- | --- |
| `jerry-instrumentation-2.1.2-javax.jar` | `javax.servlet` | `javax.jms` |
| `jerry-instrumentation-2.1.2-jakarta.jar` | `jakarta.servlet` | `jakarta.jms` |
| `jerry-instrumentation-2.1.2-jakarta-servlet-javax-jms.jar` | `jakarta.servlet` | `javax.jms` |

The first two generally suit Tomcat 8.5/9 and 10/11 respectively. The third supports Jakarta Servlets with an older `javax.jms` client. The adapter and Jerry must have the same major version. Verify provider and Spring compatibility in the target system, especially for proprietary casts and `unwrap`.

Examples use classes in `de.mucumba.jerry.instrumentation` and the `ServletContext` of **the monitored application**. After integrating, deploy the application and enable **Extended** for its context in Jerry. The connection state appears there shortly afterwards. In Basic, the adapter generates no additional operation measurements; Diagnostic adds bounded, time-limited individual events.

## JDBC

Wrap the `DataSource` actually used by Hibernate, Spring JDBC or other application code before passing it on:

```java
DataSource monitored = JerryMonitor.dataSource(servletContext, existingDataSource);
// Pass monitored to the JdbcTemplate or EntityManagerFactory.
```

The adapter measures JDBC `execute*` calls, not connection acquisition or result-set reading. SQL text and parameters are not recorded. The adapter opens no connection by itself. Vendor-specific APIs or `unwrap` may bypass the wrapper.

## JMS

```java
ConnectionFactory monitored = JerryMonitor.connectionFactory(servletContext, existingFactory);
// Use monitored in sending clients and listener containers.
```

The adapter measures sends, synchronous receives and listener executions of the wrapped **local** clients. A `receive(timeout)` duration includes waiting time. Messages and contents are not stored. No ActiveMQ broker metrics or queue depths are queried.

## Spring RestTemplate

```java
RestTemplate client = new RestTemplate();
client.getInterceptors().add(new JerryHttpInterceptor(servletContext));
```

The interceptor measures until response status, not until the response body is fully read. Other HTTP clients can be explicitly wrapped in a scope:

```java
JerryMonitor.Scope scope = JerryMonitor.begin(servletContext, "HTTP_OUTBOUND", "GET");
try {
    // Perform the HTTP call and pass its actual status.
    scope.finish(statusCode);
} catch (Exception error) {
    scope.failed();
    throw error;
}
```

Recorded data includes allowed methods, status and duration, not URLs, headers or bodies. A mode change during a call may discard its measurement.

## Overhead and limits

In Basic, installed adapters add a small local check. Extended counts and aggregates instrumented operations; Diagnostic adds bounded individual events and prioritizes errors. Group and buffer limits prevent unlimited recording. This is not a fixed performance guarantee: measure overhead and driver behavior at representative throughput. Further examples and variants are in the [instrumentation reference](https://github.com/Mucumba77/Jerry/blob/main/docs/instrumentation.md).

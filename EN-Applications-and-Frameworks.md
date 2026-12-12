# Applications, JMX and frameworks

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Anwendungen-und-Frameworks)

## Manage applications

The **Applications** page lists deployed contexts with host, state, sessions, request counters and monitoring mode. Open a context to see its details. Depending on your role and Tomcat capabilities, start, stop, reload, WAR deployment and undeployment may be available; these operations affect running applications. Jerry does not manage itself in the same way as another application.

![Deployed applications with state, monitoring mode and request counters](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/applications.jpg)

Detail tabs show context and initialization parameters, servlet/filter mappings, attributes, sessions, JSPs, configuration and monitoring. Session attribute values are displayed with limits; reported sizes are estimates, not exact heap measurements. Operators can perform permitted session actions. JSP features depend on Jasper and the Tomcat work directory.

![Example application monitoring](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/application-monitoring.jpg)

## After deployment

Jerry waits up to three additional seconds for the context to start after the deployer returns. If startup is unconfirmed, check the context state and startup log first. The WAR and a stopped context may remain. Use [Incident timeline and diagnostics](https://github.com/Mucumba77/Jerry/wiki/EN-Incident-Timeline-and-Diagnostics) to compare the intervals around deployment.

Under **Monitoring**, an administrator can enable automatic diagnosis for an extended application. Switching to **Basic** removes the opt-in.

## Spring and Quartz

Enable **Extended** for the application and wait for the next collector run. Jerry examines existing Spring web application contexts and already initialized singletons; it does not instantiate lazy beans. Supported Spring executor pools show values such as active threads and queued tasks.

A detected Quartz scheduler shows state, active jobs and counters for this JVM node. The bounded execution history starts only after Jerry registers its listener; it is not a global cluster or JobStore history. Misfires, job errors and successes are distinguished; job parameters and payloads are not stored.

## JMS and ActiveMQ clients

The component view can detect supported local Spring JMS listeners and show their state, destination, active consumers and configured limits. It makes **no broker connection** and does not provide ActiveMQ broker queue depth. Timing of individual send/receive calls requires the optional adapter described in [Instrumentation](https://github.com/Mucumba77/Jerry/wiki/EN-HTTP-JMS-and-SQL-Instrumentation).

![Spring and Quartz components](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/application-components.jpg)

![Local JMS listener, Spring executor and Hibernate statistics](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/application-jms.jpg)

## Hibernate and Spring JPA

Jerry can read existing Hibernate statistics but does not enable them. To use this feature:

1. Enable **Extended** for the context in Jerry.
2. Set `hibernate.generate_statistics=true` in the application and restart the application. For Spring Boot:

   ```properties
   spring.jpa.properties.hibernate.generate_statistics=true
   ```

3. Wait for the collector under **Monitoring → Hibernate · existing statistics**. A detected factory with statistics disabled is shown accordingly.

In classic Spring Hibernate configuration, put the setting in `hibernateProperties`; for Spring JPA, use the existing factory bean's `jpaProperties`. Jerry detects supported direct SessionFactories and Spring Hibernate/JPA factory beans or proxies in initialized Spring contexts when the native factory uses Hibernate. A JMX export is not needed for this table. Other providers and factories outside supported Spring contexts are not generally discovered. Counters apply since statistics started, not retroactively to the global chart period. Hibernate statistics can add overhead; measure it under your workload.

## Application JMX beans

Under **Applications → application → JMX**, administrators can read locally registered MBeans and simple attributes. Jerry queries the **platform MBeanServer in the same JVM**, not arbitrary external or separately created MBeanServers. The view loads on open, selection and explicit refresh; it does not continuously poll detailed attributes in the background.

Beans are associated through the webapp classloader or matching ObjectName properties such as `host` and `context`/`path`. With a shared classloader, the monitored application can declare a precise pattern in its `web.xml`:

```xml
<context-param>
  <param-name>jerry.jmx.patterns</param-name>
  <param-value>your.domain:application=your-app,*</param-value>
</context-param>
```

Alternatively, use the application ID shown in the JMX tab in `monitor.jmx.APPLICATION_ID.patterns=...` in `jerry.properties`. Up to 16 ObjectName patterns can be separated with `|`. Choose narrow patterns and restart the application, or restart Jerry when changing Jerry's own configuration.

At most 64 simple attributes are read per detail view; complex values are omitted. Obviously sensitive attribute names such as `password`, `token`, `secret`, `credential`, `privateKey`, `apiKey` and `url` are blocked before invoking the getter. This is not complete secret detection. Jerry provides no JMX writes or operation invocation here. Bean count, worker count and waiting time are bounded; a blocking foreign getter can still occupy a reader until it returns.

## Why is a table empty?

Enable Extended, wait for the collector and verify that the component is supported, initialized and registered in this application. Enable Hibernate statistics in the application; for JMX, check registration and ObjectName ownership. Jerry does not initialize lazy beans or start Hibernate statistics or external brokers on its own. See [Operations and troubleshooting](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting).

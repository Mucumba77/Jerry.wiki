# Anwendungen, JMX und Frameworks

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Applications-and-Frameworks)

## Anwendungen verwalten

Unter **Anwendungen** listet Jerry die bereitgestellten Contexts mit Host, Status, Sessions, Request-Zählern und Monitoring-Betriebsart. Ein Kontext öffnet seine Detailansicht. Je nach Rolle und Tomcat-Fähigkeiten stehen Start, Stop, Reload, WAR-Deployment und Undeployment zur Verfügung; diese Eingriffe betreffen laufende Anwendungen. Jerry verwaltet sich nicht selbst wie eine fremde Anwendung.

![Bereitgestellte Anwendungen mit Status, Monitoring-Modus und Requests](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/applications.png)

Die Detailreiter zeigen unter anderem Context- und Initialisierungsparameter, Servlet-/Filter-Mappings, Attribute, Sessions, JSPs, Konfiguration und Monitoring. Session-Attributwerte werden begrenzt dargestellt; angezeigte Größen sind Schätzungen, keine exakte Heap-Analyse. Operatoren können berechtigte Session-Aktionen ausführen. JSP-Funktionen hängen von Jasper und dem Tomcat-Work-Verzeichnis ab.

![Beispiel für Anwendungsüberwachung](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/application-monitoring.png)

## Nach einem Deployment

Jerry wartet nach der Rückmeldung des Deployers bis zu drei weitere Sekunden auf die Bestätigung, dass der Context gestartet ist. Bleibt die Bestätigung aus, prüfe zuerst den Status und das Startprotokoll. Die WAR und ein gestoppter Context können erhalten bleiben. Prüfe die [Störungszeitachse und Diagnose](https://github.com/Mucumba77/Jerry/wiki/Stoerungszeitachse-und-Diagnose) für einen Vorher-Nachher-Vergleich.

Unter **Monitoring** kann ein Administrator für eine erweiterte Anwendung die automatische Diagnose aktivieren. Ein Wechsel zu **Basis** entfernt diese Freigabe.

## Spring und Quartz

Für die Anwendung **Erweitert** aktivieren und den nächsten Collector-Lauf abwarten. Jerry untersucht vorhandene Spring-WebApplicationContexts und bereits initialisierte Singletons. Lazy Beans werden nicht erzeugt. Unterstützte Spring-Executor-Pools zeigen unter anderem aktive Threads und wartende Aufgaben.

Ein erkannter Quartz-Scheduler zeigt Zustand, aktive Jobs und Zähler dieses JVM-Knotens. Die begrenzte Ausführungshistorie beginnt erst, nachdem Jerry seinen Listener registriert hat. Sie ist keine globale Cluster- oder JobStore-Historie. Ein Misfire, ein Jobfehler und ein Erfolg werden getrennt gekennzeichnet; Job-Parameter und Payloads werden nicht gespeichert.

## JMS und ActiveMQ als Client

Die Komponentenansicht kann unterstützte lokale Spring-JMS-Listener erkennen und deren Zustand, Destination, aktive Consumer sowie konfigurierte Grenzen anzeigen. Sie stellt **keine Brokerverbindung** her und liefert keine Queue-Tiefe des ActiveMQ-Brokers. Laufzeiten einzelner Sendungen oder Empfänge benötigen den optionalen Adapter in [[HTTP-JMS-und-SQL-Instrumentierung]].

![Spring- und Quartz-Komponenten](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/application-components.png)

![Lokaler JMS-Listener, Spring-Executor und Hibernate-Statistik](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/application-jms.png)

## Hibernate und Spring JPA

Jerry kann vorhandene Hibernate-Statistiken lesen, schaltet sie aber nicht selbst ein. Vorgehen:

1. In Jerry für den betreffenden Context **Erweitert** aktivieren.
2. In der Anwendung `hibernate.generate_statistics=true` setzen und die Anwendung neu starten. Beispiel für Spring Boot:

   ```properties
   spring.jpa.properties.hibernate.generate_statistics=true
   ```

3. In **Monitoring → Hibernate · vorhandene Statistik** den Collector-Lauf abwarten. Eine erkannte Factory mit deaktivierter Statistik zeigt entsprechend keinen aktiven Statistikbetrieb.

Bei klassischer Spring-Hibernate-Konfiguration den Schlüssel in `hibernateProperties`, bei Spring JPA in `jpaProperties` des vorhandenen Factory-Beans setzen. Jerry erkennt unterstützte direkte SessionFactories und Spring-Hibernate-/JPA-FactoryBeans beziehungsweise -Proxys in bereits initialisierten Spring-Kontexten, sofern die native Factory Hibernate verwendet. Ein JMX-Export ist für diese Tabelle nicht nötig. Andere Provider und außerhalb unterstützter Spring-Kontexte verwaltete Factories werden nicht generell erkannt. Statistikzähler gelten seit ihrem Start, nicht rückwirkend für den globalen Diagrammzeitraum. Die zusätzliche Hibernate-Statistik kann Aufwand verursachen; unter eigener Last prüfen.

## JMX-Beans der Anwendung

Unter **Anwendungen → Anwendung → JMX** können Administratoren lokal registrierte MBeans und einfache Attribute lesen. Jerry durchsucht den **Platform-MBeanServer derselben JVM**, nicht beliebige externe oder separat erzeugte MBeanServer. Die Anzeige lädt beim Öffnen, Auswählen und gezielten Aktualisieren; sie führt kein fortlaufendes Hintergrundpolling für die Detailattribute aus.

Beans werden über den Webapp-Classloader oder passende ObjectName-Eigenschaften wie `host` und `context`/`path` zugeordnet. Bei gemeinsamem Classloader kann die überwachte Anwendung in ihrer `web.xml` ein präzises Muster bekannt geben:

```xml
<context-param>
  <param-name>jerry.jmx.patterns</param-name>
  <param-value>eure.domain:application=eure-app,*</param-value>
</context-param>
```

Alternativ die auf dem JMX-Reiter angezeigte Anwendungs-ID in `monitor.jmx.ANWENDUNGS_ID.patterns=...` in `jerry.properties` verwenden. Es sind bis zu 16 mit `|` getrennte ObjectName-Muster möglich. Ein möglichst enges Muster wählen und die betreffende Anwendung beziehungsweise bei Jerry-Konfiguration Jerry neu starten.

Es werden höchstens 64 einfache Attribute pro Detailansicht gelesen; komplexe Werte bleiben aus. Offensichtlich sensible Attributnamen wie `password`, `token`, `secret`, `credential`, `privateKey`, `apiKey` oder `url` werden vor dem Getter-Aufruf gesperrt. Das ist keine vollständige Geheimniserkennung. Jerry bietet hier weder JMX-Schreibzugriff noch Operationsaufrufe. Die Zahl der Beans, Arbeiter und Wartezeit ist begrenzt; ein blockierender fremder Getter kann trotzdem einen Lesearbeiter bis zu seiner Rückkehr belegen.

## Warum bleibt eine Tabelle leer?

Erweitert aktivieren, Collector-Lauf abwarten und prüfen, ob die Komponente unterstützt, bereits initialisiert und in dieser Anwendung registriert ist. Bei Hibernate die Statistik aktivieren; bei JMX Registrierung und ObjectName-Zuordnung prüfen. Jerry initialisiert keine Lazy Beans und startet weder Hibernate-Statistik noch externe Broker selbst. Siehe [[Betrieb-und-Fehlerbehebung]].

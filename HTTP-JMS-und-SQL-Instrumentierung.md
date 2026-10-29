# Optionales HTTP-, JMS- und SQL-Monitoring

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-HTTP-JMS-and-SQL-Instrumentation)

Eingehende Servlet-Requests und erkannte Quartz-Ausführungen können in **Erweitert** ohne zusätzlichen Client-Adapter erfasst werden. Ausgehende HTTP-Aufrufe, lokale JMS-Clients und JDBC-Aufrufe müssen dagegen bewusst **in der überwachten Anwendung** angebunden werden. Jerry ersetzt nicht automatisch deren Clients oder Datenquellen.

## Passenden Adapter wählen

Die [Releases](https://github.com/Mucumba77/Jerry/releases) enthalten passende JARs; die Anwendungsansicht bietet ebenfalls einen Download. Die Anwendung stellt Servlet-, JMS- und gegebenenfalls Spring-APIs selbst bereit. Pro Anwendung nur die passende Variante verwenden:

| Adapter 2.1.1 | Servlet | JMS |
| --- | --- | --- |
| `jerry-instrumentation-2.1.1-javax.jar` | `javax.servlet` | `javax.jms` |
| `jerry-instrumentation-2.1.1-jakarta.jar` | `jakarta.servlet` | `jakarta.jms` |
| `jerry-instrumentation-2.1.1-jakarta-servlet-javax-jms.jar` | `jakarta.servlet` | `javax.jms` |

Die ersten beiden Varianten passen typischerweise zu Tomcat 8.5/9 beziehungsweise 10/11. Die dritte unterstützt Jakarta-Servlets mit älterem `javax.jms`-Client. Adapter und Jerry müssen dieselbe Hauptversion haben. Die genaue Provider-/Spring-Kompatibilität im Zielsystem prüfen, insbesondere bei proprietären Casts und `unwrap`.

Alle Beispiele verwenden Klassen aus `de.mucumba.jerry.instrumentation` und den `ServletContext` **der überwachten Anwendung**. Nach Integration die Anwendung deployen und in Jerry **Erweitert** für diesen Context aktivieren. Der Verbindungsstatus erscheint dort nach kurzer Zeit. In Basis erzeugt der Adapter keine zusätzlichen Operationsmessungen; Diagnose ergänzt zeitlich begrenzte Einzelereignisse.

## JDBC

Die tatsächlich verwendete `DataSource` vor Übergabe an Hibernate, Spring JDBC oder anderen Anwendungscode umschließen:

```java
DataSource monitored = JerryMonitor.dataSource(servletContext, existingDataSource);
// monitored an JdbcTemplate oder EntityManagerFactory übergeben
```

Gemessen werden JDBC-`execute*`-Aufrufe, nicht die Verbindungsaufnahme oder das Lesen des ResultSets. SQL-Text und Parameter werden nicht aufgezeichnet. Der Adapter öffnet selbst keine Verbindung. Hersteller-APIs oder `unwrap` können an der Umhüllung vorbeigehen.

## JMS

```java
ConnectionFactory monitored = JerryMonitor.connectionFactory(servletContext, existingFactory);
// monitored in sendenden Clients und Listener-Containern verwenden
```

Der Adapter misst Sendungen, synchrone Empfangsaufrufe und Listener-Ausführungen der umschlossenen **lokalen** Clients. `receive(timeout)` enthält die Wartezeit. Nachrichten und Inhalte werden nicht gespeichert. Es werden keine ActiveMQ-Broker-Metriken oder Queue-Tiefen abgefragt.

## Spring RestTemplate

```java
RestTemplate client = new RestTemplate();
client.getInterceptors().add(new JerryHttpInterceptor(servletContext));
```

Der Interceptor misst bis zum Response-Status, nicht bis zum vollständigen Lesen des Response-Bodys. Andere HTTP-Clients können explizit mit einem Scope umschlossen werden:

```java
JerryMonitor.Scope scope = JerryMonitor.begin(servletContext, "HTTP_OUTBOUND", "GET");
try {
    // HTTP-Aufruf ausführen und den tatsächlichen Status übergeben
    scope.finish(statusCode);
} catch (Exception error) {
    scope.failed();
    throw error;
}
```

Erfasst werden freigegebene Methoden, Status und Laufzeit, keine URLs, Header oder Bodies. Ein Wechsel der Betriebsart während eines Aufrufs kann dessen Messung verwerfen.

## Aufwand und Grenzen

Im Basisbetrieb entsteht durch eingebaute Adapter ein kleiner lokaler Prüfaufruf. Erweitert zählt und aggregiert instrumentierte Operationen; Diagnose erfasst zusätzlich begrenzte Einzelereignisse und bevorzugt Fehler. Es gibt feste Gruppen-/Puffergrenzen, keine unbegrenzte Aufzeichnung. Das ist keine feste Performance-Zusage: Aufwand und Treiberverhalten mit repräsentativem Durchsatz messen. Konkrete Beispiele und Varianten stehen auch in der [Instrumentierungsreferenz](https://github.com/Mucumba77/Jerry/blob/main/docs/instrumentation.md).

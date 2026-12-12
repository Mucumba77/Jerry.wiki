# Optionales HTTP-, JMS- und SQL-Monitoring

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-HTTP-JMS-and-SQL-Instrumentation)

Eingehende Servlet-Requests und erkannte Quartz-Ausführungen können in **Erweitert** ohne zusätzlichen Client-Adapter erfasst werden. Ausgehende HTTP-Aufrufe, lokale JMS-Clients und JDBC-Aufrufe müssen dagegen bewusst **in der überwachten Anwendung** angebunden werden. Jerry ersetzt nicht automatisch deren Clients oder Datenquellen.

## Passenden Adapter wählen

Die [Releases](https://github.com/Mucumba77/Jerry/releases) enthalten passende JARs; die Anwendungsansicht bietet ebenfalls einen Download. Die Anwendung stellt Servlet-, JMS- und gegebenenfalls Spring-APIs selbst bereit. Pro Anwendung nur die passende Variante verwenden:

| Adapter 2.4.0 | Servlet | JMS |
| --- | --- | --- |
| [`jerry-instrumentation-2.4.0-javax.jar`](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-instrumentation-2.4.0-javax.jar) | `javax.servlet` | `javax.jms` |
| [`jerry-instrumentation-2.4.0-jakarta.jar`](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-instrumentation-2.4.0-jakarta.jar) | `jakarta.servlet` | `jakarta.jms` |
| [`jerry-instrumentation-2.4.0-jakarta-servlet-javax-jms.jar`](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-instrumentation-2.4.0-jakarta-servlet-javax-jms.jar) | `jakarta.servlet` | `javax.jms` |

Die ersten beiden Varianten passen typischerweise zu Tomcat 8.5/9 beziehungsweise 10/11. Die dritte unterstützt Jakarta-Servlets mit älterem `javax.jms`-Client. Adapter und Jerry müssen dieselbe Hauptversion haben. Die genaue Provider-/Spring-Kompatibilität im Zielsystem prüfen, insbesondere bei proprietären Casts und `unwrap`.

Alle Beispiele verwenden Klassen aus `de.mucumba.jerry.instrumentation` und den `ServletContext` **der überwachten Anwendung**. Nach Integration die Anwendung deployen und in Jerry **Erweitert** für diesen Context aktivieren. Der Verbindungsstatus erscheint dort nach kurzer Zeit. In Basis erzeugt der Adapter keine zusätzlichen Operationsmessungen; Diagnose ergänzt zeitlich begrenzte Einzelereignisse.

## JDBC

Die tatsächlich verwendete `DataSource` vor Übergabe an Hibernate, Spring JDBC oder anderen Anwendungscode umschließen:

```java
DataSource monitored = JerryMonitor.dataSource(servletContext, existingDataSource);
// monitored an JdbcTemplate oder EntityManagerFactory übergeben
```

Der Adapter 2.4 erfasst drei Zeiten getrennt.

- `SQL_WAIT` misst die Zeit für `getConnection()` einschließlich eines möglichen Verbindungsaufbaus.
- `SQL_HOLD` misst, wie lange die Anwendung die Verbindung bis zum Schließen hält.
- `SQL` misst JDBC-Aufrufe wie `executeQuery()`. Das spätere Lesen des ResultSets gehört nicht zur Ausführungszeit.

Die Haltedauer kann mehrere Anweisungen enthalten. Addiere diese Zeiten deshalb nicht zu einer Gesamtlaufzeit. Der Adapter erfasst keine SQL-Texte oder Parameter. Über `unwrap` kann Code am Adapter vorbeilaufen.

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

## Aufrufe über Thread-Grenzen zuordnen

Erfasse während der Diagnose den Kontext im aufrufenden Thread, bevor du die Aufgabe abgibst.

```java
executor.execute(JerryMonitor.wrap(servletContext, task));
```

Öffne [Störungszeitachse und Diagnose](https://github.com/Mucumba77/Jerry/wiki/Stoerungszeitachse-und-Diagnose) und wähle unter **Aufrufkette** eine Zeile, um nach Trace-ID zu filtern. Die Zuordnung gilt innerhalb einer Anwendung. Jerry setzt keine Trace-Header und verfolgt Nachrichten nicht durch den Broker.

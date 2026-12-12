# Betrieb, Sicherung und Fehlerbehebung

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting)

## Zwei Tomcat-Installationen vergleichen

Beide Instanzen benötigen Jerry ab 2.4 und Administratorzugriff.

1. Öffne auf der bisherigen Instanz **System & Diagnose → Upgrade-Vergleich**, prüfe die Vorschau und lade das Inventar herunter.
2. Öffne auf der Zielinstanz dieselbe Ansicht und wähle die Datei. Der Browser vergleicht sie lokal.
3. Prüfe Abweichungen bei Java, Tomcat, Servlet-API, Connectoren, JNDI-Namen, Poolgrenzen und Monitoring-Anbindung. Prüfe danach, ob die Anwendungen starten und unter Last wie erwartet reagieren.

Das Beispiel vergleicht die laufende Tomcat-8.5-Instanz mit einer Beispieldatei für Tomcat 11. Die Unterschiede betreffen Java, die Servlet-API und Tomcat.

![Lokaler Vergleich mit einer Tomcat-11-Beispieldatei](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/upgrade-comparison.png)

Bei einem Versionswechsel innerhalb einer Instanz hilft die [Störungszeitachse und Diagnose](https://github.com/Mucumba77/Jerry/wiki/Stoerungszeitachse-und-Diagnose) mit einem Vergleich der Messwerte vor und nach dem Deployment.

## Betrieb und Sicherung

- Vor einem Upgrade offene SQL-Arbeit abschließen. Nicht bestätigte Transaktionen und aktive Diagnosefenster werden nicht auf einen anderen Prozess übertragen.
- Die externe `jerry.properties`, gegebenenfalls den Jerry-Context-Deskriptor und das konfigurierte `data.dir` nach den eigenen Sicherungs- und Geheimnisschutzregeln sichern. Dort können persönliche Skripte und SQL-Historie im Klartext liegen. Temporäre SQL-Ergebnisdateien sind kein dauerhafter Archivbestand.
- Speicherplatz für das Datenverzeichnis und die konfigurierten Historien-/SQL-Grenzen überwachen. Freigegebene Logs müssen für den Tomcat-Dienst lesbar sein.
- Diagnose möglichst kurz aktivieren und den Overhead mit realistischer Last messen. Laufende Zusatzinstrumentierung, Hibernate-Statistik und aktive Verwaltungseingriffe haben vom Zielsystem abhängigen Aufwand.
- Für neue Installationen einen unterstützten Tomcat wählen; die Legacy-WARs sind für vorgegebene Bestandsumgebungen vorhanden.

## Häufige Probleme

### Anmeldung schlägt fehl oder Seite öffnet nach Login nicht

Jerry hat kein mitgeliefertes Passwort. Benutzer, Passwort und mindestens eine `jerry-*`-Rolle im **aktiven Tomcat-Realm** prüfen; ein Benutzer in einer nicht verwendeten `tomcat-users.xml` genügt nicht. Bei `https.required=true` Reverse-Proxy-/Connector-Konfiguration und Tomcats Sicht auf HTTPS prüfen. Die Testinstanz hat ausschließlich lokale Testkonten, die nicht für Produktion gedacht sind.

### Deployment oder Start schlägt fehl

WAR für die exakte Tomcat-Familie und die zugehörige Mindest-Java-Version prüfen; insbesondere `javax` und `jakarta` nicht verwechseln. Tomcat-Startlogs, `privileged="true"` im wirksamen Context und Schreibrechte auf `data.dir` prüfen. Ein externer Context-Deskriptor kann die Einstellung aus der WAR übersteuern. Siehe [[Installation]].

### Datenquelle oder Poolwerte fehlen

Prüfen, ob die Ressource im gewählten Host/Context tatsächlich existiert, der JDBC-Treiber mit der Laufzeit kompatibel und für Tomcat sichtbar ist und die Verbindung hergestellt werden kann. Poolwerte hängen vom Poolanbieter und seinen verfügbaren Managementattributen ab. Ein nicht verfügbarer Wert ist nicht null. Poolhistorie beginnt erst nach Erkennung des Pools und kann frühere Messwerte nicht nachträglich rekonstruieren.

### SQL-Zugriff verweigert oder Tabellen fehlen

Jerry-Rolle und Datenbankrechte getrennt prüfen. `jerry-sql-read` funktioniert nur mit explizit konfigurierten, durch die Datenbank tatsächlich lesenden Konten. Verbindungsschema und Auswahl im Schema-Browser prüfen; die Browserauswahl setzt das JDBC-Schema nicht automatisch um. Treiber-Metadaten und Zugriffsrechte beeinflussen Tabellen und Vervollständigung. Nach DDL den Schema-Browser aktualisieren. Bei Fehlern im Skript den Transaktionszustand prüfen und gegebenenfalls Rollback ausführen.

### Keine Hibernate-, Spring-, Quartz- oder JMS-Werte

Für den Context **Erweitert** einschalten, Collector-Lauf abwarten und prüfen, ob die Komponenten in unterstützten Spring-Kontexten bereits initialisiert sind. Hibernate-Statistik muss in der Anwendung selbst aktiviert sein. Quartz-Historie startet erst mit Jerrys Listener. JMS zeigt lokale Clients, keine Broker-Queue-Tiefe. Einzelne HTTP-/JMS-/JDBC-Laufzeiten benötigen die Integration gemäß [[HTTP-JMS-und-SQL-Instrumentierung]].

### JMX-Bean fehlt

Administratorrolle prüfen. Die Bean muss im Platform-MBeanServer derselben JVM registriert und dem Context zugeordnet sein. Bei gemeinsamen Classloadern ein präzises ObjectName-Muster einrichten; getrennte MBeanServer und andere JVMs werden nicht durchsucht. Sensible Attributnamen und komplexe Werte werden begrenzt beziehungsweise ausgelassen. Siehe [[Anwendungen-und-Frameworks]].

### Logs oder Diagrammdaten fehlen

`logs.roots`, Dateirechte, Dateirotation sowie die Such- und Archivlimits prüfen. Live-Tail gilt nicht für `.gz`. Für Historie existieren nur Werte seit Beginn der Erfassung und innerhalb der Aufbewahrungs- und Speichergrenzen; erkennbare Lücken oder Zähler-Resets werden nicht erfunden. Nach Neustart beginnen manche Zähler neu.

## Diagnose vor einer Fehlermeldung

Tomcat-Version, Java-Version, Jerry-Version/WAR, verwendeten JDBC-/Pool-/Frameworkanbieter, erwartetes und tatsächliches Verhalten sowie reproduzierbare Schritte notieren. Logs und Screenshots vor Weitergabe auf Zugangsdaten, SQL-Inhalte, URLs und andere vertrauliche Daten prüfen. Probleme können im [Issue-Tracker](https://github.com/Mucumba77/Jerry/issues) gemeldet werden.

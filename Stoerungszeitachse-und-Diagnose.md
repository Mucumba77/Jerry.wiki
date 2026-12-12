# Störungszeitachse und Diagnose

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Incident-Timeline-and-Diagnostics)

Nach einem Deployment steigt die Antwortzeit. Öffne als Operator oder Administrator die **Störungszeitachse** und wähle die betroffene Anwendung. Für die Zeitachse genügt die Basiserfassung. Für einzelne Aufrufe brauchst du eine Diagnosestichprobe.

## Eine Warnung untersuchen

Öffne im Dashboard die **Störungszeitachse** über den Link an einer Warnung. Prüfe zuerst Host, Anwendung und Version. Die Zeitachse ist für Operatoren und Administratoren sichtbar.

1. Wähle eine Uhrzeit, einen Messpunkt oder ein Ereignis aus. Jerry zeigt die 15 Minuten davor und die fünf Minuten danach. Der Bezugspunkt bleibt fest. Solange das Fenster noch läuft, ergänzt Jerry alle 30 Sekunden weitere Messwerte.
2. Vergleiche die Request-Rate mit Fehlern und Antwortzeiten. GC und Connectoren beziehen sich auf die gesamte Instanz. Pools können mehrere Anwendungen bedienen. Jerry verwendet die aktuellen JNDI-Zuordnungen. Eine zeitliche Übereinstimmung allein belegt keine Ursache.
3. Öffne den Pool über seinen Namen oder springe in den **Log-Explorer**. Der Link am einzelnen Messpunkt setzt einen Suchbereich von jeweils einer Minute davor und danach. Wähle die passenden Dateien und starte die Suche. Dafür muss Jerry die Zeitstempel im Log erkennen.
4. Öffne die JSON-Vorschau. Der lokale Bericht enthält Anwendungsnamen, Messwerte, Ereignistypen und reduzierte Thread-Informationen. Er lässt Rohlogs, vollständige Stacks, Klassennamen, SQL-Texte, Header, Nachrichteninhalte und JDBC-URLs weg. Prüfe vor einer Weitergabe die enthaltenen Betriebsdaten.

![Störungszeitachse mit Request-Rate, Antwortzeit, GC und Links zu Pool und Logs](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/incident-timeline.png)

## Deployments vergleichen

Jerry prüft nach dem Aufruf des Tomcat-Deployers zusätzlich den Status des Contexts. Bis zu drei weitere Sekunden wartet Jerry auf die Bestätigung. Bei unbestätigtem Start den Anwendungsstatus kontrollieren. Nach einem Fehler können die WAR und ein gestoppter Context für die Untersuchung liegen bleiben.

Wähle die Versionsmarke im Abschnitt **Ereignisse**. Der Vergleich nutzt bis zu fünf Minuten je Seite. Bei parallelen Versionen unter demselben Host und Pfad kannst du die vorherige Version auswählen, sofern Messwerte vorliegen. Für einen belastbaren Vergleich verlangt Jerry pro Seite mindestens eine Minute zusammenhängender Messungen und 30 Requests. Die kleinere Request-Rate muss mindestens 80 Prozent der größeren erreichen. Der p95-Wert ist die Obergrenze des Histogramm-Intervalls. Die JDBC-Wartezeit setzt den optionalen Adapter voraus.

## Betriebsarten und automatische Diagnose

| Modus | Umfang |
| --- | --- |
| Basis | Standard. Lokale JVM-, Anwendungs-, Connector- und Poolwerte sowie Warnungen und Ereignismarken. |
| Erweitert | Freigabe je Anwendung. Initialisierte Framework-Komponenten, Quartz-Historie und aggregierte Adapterwerte. |
| Diagnose | Zeitlich begrenzte Stichproben mit lokaler Aufrufzuordnung. Anschließend gilt wieder der vorherige Modus. |

Die automatische Diagnose ist standardmäßig aus. Aktiviere sie als Administrator unter **Anwendungen → Anwendung → Monitoring** im Modus **Erweitert**. Berücksichtige dabei, dass Heap- und HTTP-Warnungen für die ganze Instanz gelten. Eine Poolwarnung muss zur Anwendung passen. Die Verzögerung der Warnregel unter **System & Diagnose** entscheidet, wann eine Warnung aktiv wird.

Eine automatische Diagnose läuft standardmäßig 60 Sekunden. `monitor.auto.seconds` erlaubt 10 bis 300 Sekunden. Die allgemeine Diagnosedauer und das Limit gleichzeitig untersuchter Anwendungen gelten weiterhin. Eine neue automatische Auslösung setzt eine zwischenzeitliche Entwarnung und eine Pause von 15 Minuten voraus. Die Pause gilt innerhalb des laufenden Jerry-Prozesses. Eine laufende Diagnose kannst du im Monitoring stoppen. Ein Wechsel zu Basis entfernt die Freigabe.

Bei 0, 2 und 5 Sekunden versucht Jerry, jeweils bis zu 16 gerade erfasste Threads mit Zustand, oberster Methode und Sperreninhaber zu lesen. Ohne laufende Aufrufe kann eine Stichprobe leer bleiben. Das lokale Journal `incidents.json` speichert bis zu 256 Marken einschließlich der Thread-Stichproben. Beim Schreiben entfernt Jerry Einträge über 30 Tage. Schütze das Datenverzeichnis vor unbefugtem Zugriff. Neustarts beenden aktive Diagnosen. Die Freigabe und die Einstellung Erweitert bleiben gespeichert.

Unter **Aufrufkette** filtert ein Klick auf eine Zeile nach Trace-ID. Zuordnungen gelten lokal in derselben Anwendung. Für ausgehendes HTTP, JDBC, JMS und die explizite Weitergabe an asynchrone Aufgaben verwende den passenden [Adapter 2.4](https://github.com/Mucumba77/Jerry/wiki/HTTP-JMS-und-SQL-Instrumentierung). Bei ActiveMQ werden die Clients beobachtet. Sampling, Speichergrenzen und auslaufende Diagnosen können Lücken verursachen.

### Eine Aufrufkette lesen

Wähle in der Aufrufkette eine Zeile aus, um die zugehörige Trace-ID zu filtern. Die Testanwendung fängt absichtlich ausgelöste Fehler beim SQL-Aufruf, beim Senden einer JMS-Nachricht und beim ausgehenden HTTP-Aufruf ab. Deshalb endet der eingehende Request mit Status 200, obwohl einzelne Aufrufe Status 500 zeigen.

![Gefilterte Aufrufkette mit SQL, JMS und ausgehenden HTTP-Aufrufen](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/call-chain.png)

## Was bedeuten die Werte?

| Beobachtung | Nächster Schritt |
| --- | --- |
| Die JDBC-Wartezeit steigt, die Ausführungszeit bleibt stabil. | Prüfe belegte Verbindungen und die Haltedauer. Prüfe bei einem gemeinsamen Pool auch die anderen Anwendungen. |
| Der Vergleich fehlt. | Prüfe die Messdauer, die Zahl der Requests, die Last auf beiden Seiten und mögliche Neustarts. |
| Ein Aufruf fehlt in der Kette. | Prüfe Modus, Adapter und die Übergabe an asynchrone Aufgaben. Die Stichprobe kann unvollständig sein. |
| Der Log-Explorer enthält noch keine Treffer. | Prüfe Zeitzone und Zeitstempelformat, wähle die Dateien und starte die Suche. |

[Log-Explorer](https://github.com/Mucumba77/Jerry/wiki/Logs-und-Diagnose) · [Datenquellen und SQL](https://github.com/Mucumba77/Jerry/wiki/Datenquellen-und-SQL)

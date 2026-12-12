# Oberfläche und Monitoring

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Interface-and-Monitoring)

## Navigation und Einstellungen

Die Seitenleiste führt zu Dashboard, Anwendungen, Störungszeitachse, Speicher & GC, Requestprozessoren, Connectoren, Threads, Cluster, SQL, Datenquellen, Log-Explorer, Zertifikaten und System & Diagnose. Tabellen bieten je nach Ansicht Filter, Sortierung und Spaltenoptionen. Über die Kopfzeile lassen sich Sprache und helles/dunkles Design wählen. Die Sprachwahl wird lokal im Browser gespeichert; Übersetzungen sind maschinell unterstützt, und einzelne dynamische Meldungen können in ihrer Originalsprache bleiben.

![Dashboard](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/dashboard.png)

## Dashboard und Historie

Das Dashboard zeigt den Zustand der Instanz, lokale Warnungen, JVM-Heap, Request-Durchsatz, beschäftigte Connector-Worker und Prozess-CPU. Ein Klick auf eine Anwendung öffnet ihre Details, sofern die Rolle diese Ansicht erlaubt.

Oben auf der Seite wählst du den Zeitraum für alle Grafiken. Verfügbar sind 15 Minuten, 1, 6, 12 und 24 Stunden sowie 7 und 30 Tage. Der Browser speichert deine Auswahl. Bänder zeigen gespeicherte Minima und Maxima. Raten sind nach Messdauer gewichtet. Fehlende Werte erscheinen als `—`. CSV enthält die angezeigten Messpunkte mit UTC-Zeit und, soweit vorhanden, der Auflösung.

Mit Pfeiltasten sowie Home/End lassen sich Diagrammpunkte per Tastatur auswählen. Das Standardmessintervall beträgt zehn Sekunden; Details zu Aufbewahrung und Limits stehen in [[Konfiguration]].

## Speicher & GC

Die Ansicht zeigt Heap und Non-Heap, JVM-Speicherpools, verfügbare Puffer und Garbage-Collector-Zähler sowie Verlauf und Peaks, soweit die JVM diese Werte bereitstellt. GC-Zeit und -Anzahl sind kumulative JVM-Zähler; sie beginnen nicht rückwirkend mit dem ausgewählten Darstellungszeitraum.

## Requestprozessoren und Connectoren

Requestprozessoren zeigen eine Momentaufnahme laufender Tomcat-Requests, etwa Phase, Thread, Methode, Laufzeit, URI und verfügbare Byte-/Clientwerte. Je nach Anwendung können diese Angaben vertraulich sein.

![Connector-Ansicht](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/connectors.png)

Die Connector-Ansicht vergleicht abgeschlossene Requests, Fehler, Laufzeiten und Upload-/Downloadraten. Nach Auswahl eines Connectors erscheinen Verlauf und Transfervolumen. Gesamtwerte sind kumulative Tomcat-Zähler seit Connector-Start beziehungsweise Reset; Zeitraumwerte entstehen aus Differenzen der **verfügbaren** Historie. Erkannte Neustarts und Zähler-Resets werden nicht als negativer Verkehr interpretiert. Kurze Spitzen zwischen Abtastungen können fehlen, und Ethernet-/TCP-/TLS-Overhead ist nicht enthalten.

Connector-Threadpools zeigen belegte Threads und Verbindungen. Ein gemeinsam genutzter Executor wird getrennt ausgewiesen; Worker können auch andere Aufgaben des Executors ausführen. Nicht unterstützte Metriken werden als nicht verfügbar angezeigt.

## Lokale Schwellenwertwarnungen

Unter **System & Diagnose** können Administratoren Regeln für JVM-Heap, bereits beobachtete Connection Pools und HTTP-Fehlerraten aktivieren. Einstellbar sind Schwellen, Auslöse-/Rückstellverzögerung, Hysterese und eine Mindestzahl von Requests für die Fehlerrate. Die Auswertung bezieht sich auf das letzte Messintervall. Fehlende Werte oder zu wenige Requests löschen bestehende Warnungen nicht einfach; die Oberfläche kennzeichnet fehlende Messwerte. Regeländerungen und Neustart beginnen die Bewertung neu; die Einstellungen bleiben gespeichert.

Warnungen sind lokal in Jerry sichtbar. Jerry verschickt dafür keine E-Mails oder externen Benachrichtigungen. Poolhistorie beginnt erst, nachdem Jerry den jeweiligen Pool entdeckt hat. Die Hintergrundsammlung leiht keine Datenbankverbindungen aus.

## Pro Anwendung: drei Betriebsarten

Über die [Störungszeitachse und Diagnose](https://github.com/Mucumba77/Jerry/wiki/Stoerungszeitachse-und-Diagnose) kannst du eine Warnung untersuchen. Als Administrator kannst du im Modus **Erweitert** die automatische Diagnose pro Anwendung freigeben. Die Freigabe ist standardmäßig aus.

Unter **Anwendungen → Anwendung → Monitoring** kann ein Administrator auswählen:

1. **Basis:** Standard mit gemeinsamen JVM-, Request-, Connector- und verfügbaren Poolwerten; keine zusätzliche anwendungsspezifische Detailerfassung.
2. **Erweitert:** pro Anwendung freischaltbare, aggregierte Servlet-/Quartz-Laufzeiten und erkannte Framework-Komponenten; diese dauerhafte Einstellung bleibt nach Neustart erhalten.
3. **Diagnose:** zusätzliche Einzelereignisse für eine begrenzte Zeit. Nach Ablauf oder Abbruch gilt wieder die zuvor gewählte Basis-/Erweitert-Einstellung; eine Diagnose wird nach Neustart nicht fortgesetzt.

![Monitoring-Betriebsarten](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/application-monitoring.png)

P95/P99 sind Histogramm-**Obergrenzen** seit Beginn des jeweiligen Messfensters, keine exakten Perzentile für den global ausgewählten Diagrammzeitraum. Puffer und Collector-Budgets sind begrenzt; Details können bei Überlast verworfen werden. Zusätzlicher Aufwand hängt vom Durchsatz und den Komponenten ab und sollte unter repräsentativer Last gemessen werden. Weitere Details: [[Anwendungen-und-Frameworks]] und [[HTTP-JMS-und-SQL-Instrumentierung]].

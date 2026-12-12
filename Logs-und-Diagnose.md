# Logs und Diagnosewerkzeuge

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Logs-and-Diagnostics)

## Log-Explorer

Aus der [Störungszeitachse und Diagnose](https://github.com/Mucumba77/Jerry/wiki/Stoerungszeitachse-und-Diagnose) kannst du das gesamte Zeitfenster oder eine Minute vor und nach einem Messpunkt übernehmen. Wähle anschließend die Logdateien und starte die Suche. Prüfe bei fehlenden Treffern das Zeitstempelformat und die Zeitzone.

Der Log-Explorer zeigt aktuelle und ältere Dateien aus den für Jerry freigegebenen Log-Wurzeln. Dateien auswählen, im geöffneten Log blättern oder mehrere markierte Dateien gemeinsam durchsuchen. Unterstützt werden auch rotierte und `.gz`-Dateien; Live-Tail gilt für aktuelle unkomprimierte Dateien. Mehrzeilige Stacktraces können als zusammengehörige Einträge betrachtet werden.

![Log-Explorer mit Warnung und erfolgreichem Verbindungsaufbau in orders.log](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/logs.png)

Suche, Dateigröße, Cache, Ergebnisumfang und Dauer sind begrenzt. Bei großen Archiven kann ein Hinweis auf abgeschnittene oder begrenzte Ergebnisse erscheinen. Nur Pfade innerhalb der konfigurierten Wurzeln werden zugelassen; Pfad- und Symlink-Ausbrüche sind gesperrt. ISO- und JULI-Zeitstempel werden erkannt, zusätzliche Formate können in [[Konfiguration]] definiert werden. Log-Inhalte können sensible Daten enthalten und unterliegen den Zugriffsrechten und Datenschutzvorgaben der Umgebung.

## Logger-Level

Administratoren können unterstützte Logger-Level zur Laufzeit untersuchen und ändern. Jerry unterstützt JUL und versucht vorhandene Logback-/Log4j-Implementierungen der Anwendung anzusprechen; die tatsächliche Verfügbarkeit hängt von Klassen, Classloader und Anbieter ab. Laufzeitänderungen können die Logmenge erhöhen und die bestehende Anwendungskonfiguration beeinflussen.

## Threads und Deadlocks

Die Thread-Ansicht zeigt JVM-Threadzustände, verfügbare CPU-Zähler, Locks und Deadlocks. Einen Stacktrace gezielt öffnen, wenn Details erforderlich sind. Thread-Interrupt und insbesondere ein erzwungenes Beenden können Anwendungstransaktionen oder interne Zustände beeinflussen. Das erzwungene Beenden ist standardmäßig deaktiviert und zusätzlich administrativ geschützt.

## Cluster

Die Clusteransicht zeigt verfügbare Mitgliedschafts-, Manager- und Replikationszähler. Werte und Raten sind abhängig von der tatsächlichen Cluster-/Managerimplementierung. Nicht unterstützte Werte bleiben leer beziehungsweise als nicht verfügbar markiert; Jerry erzeugt keinen künstlichen Clusterverkehr.

## Zertifikate und Truststores

Administratoren können verfügbare Connector-Key-/Truststores und den Systemtruststore hinsichtlich Zertifikaten, Gültigkeit und Fingerprints untersuchen. Jerry benötigt dafür Leserechte und gegebenenfalls die vom Container konfigurierte Store-Konfiguration. Nicht jeder Connector oder Store-Typ liefert alle Werte.

## System & Diagnose

Diese Ansicht bündelt unter anderem System-/JVM-Informationen, lokale Schwellenwertregeln und den administrativen **Quick Check**. Der Quick Check prüft verfügbare Adapter und Plattformdaten, Datenverzeichnis, gestoppte Anwendungen, Deadlocks und ausgewählte Monitoring-/SQL-Ressourcen; er ersetzt keine vollständige fachliche oder produktive Lastprüfung. Ein Wrapper-Neustart setzt einen vorhandenen unterstützten Wrapper und eine ausdrückliche Konfiguration voraus und ist standardmäßig ausgeschaltet.

Weitere Vorgehensweisen bei fehlenden Werten stehen in [[Betrieb-und-Fehlerbehebung]].

Der [Upgrade-Vergleich](https://github.com/Mucumba77/Jerry/wiki/Betrieb-und-Fehlerbehebung) unter **System & Diagnose** vergleicht das Inventar zweier Tomcat-Instanzen.

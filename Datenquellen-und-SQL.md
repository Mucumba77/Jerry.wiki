# Datenquellen und SQL-Arbeitsplatz

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Data-Sources-and-SQL)

## Datenquellen und Connection Pools

Die Datenquellenansicht listet erkannte lokale/globale Tomcat-JNDI-Ressourcen sowie explizit konfigurierte direkte JDBC-Verbindungen. Je nach Anbieter zeigt Jerry **belegte, freie und maximale Connections**, Auslastung und eine Poolhistorie. Nicht unterstützte Werte sind als nicht verfügbar markiert; ResourceLinks können denselben Pool mehrfach referenzieren. Die Hintergrundsammlung überwacht bereits beobachtete Pools und leiht dafür keine Verbindung aus.

Verbindungstest und unterstützter Pool-Reset hängen von Berechtigung und Anbieter ab. Ein Reset kann laufende Anwendungen beeinflussen. Über **SQL öffnen** lässt sich eine Quelle im Arbeitsplatz auswählen. Der benötigte JDBC-Treiber muss zur Laufzeit passen und für Tomcat sichtbar sein. Eine direkte Quelle wird in [[Konfiguration]] beschrieben.

![Gemeinsamer Pool mit vier belegten und einer freien Verbindung bei einem Maximum von zwölf](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/datasources.png)

Gruppiere gemeinsame Pools, wenn mehrere JNDI-Namen auf dieselbe Ressource verweisen. So kannst du die Poolauslastung von der Zahl ihrer Deklarationen unterscheiden. Die Zeitreihe enthält nur tatsächlich erfasste Messwerte.

## Verbindung öffnen

1. **SQL-Arbeitsplatz** öffnen, eine verfügbare Datenquelle wählen und **Verbinden** anklicken. Alternativ in der Datenquellenansicht **SQL öffnen** wählen.
2. Jeder Tab erhält eine **eigene serverseitige JDBC-Verbindung**. Autocommit ist beim Öffnen ausgeschaltet. Die erlaubten Aktionen richten sich nach Jerry-Rolle und den echten Rechten des Datenbankkontos.
3. Das vom Treiber gemeldete Verbindungsschema beziehungsweise bei MySQL/MariaDB der Katalog wird nach Möglichkeit vorausgewählt. Kann kein eindeutiges Schema ermittelt werden, ein Schema im Browser wählen. Die Browserauswahl allein ändert das Verbindungsschema nicht; eine ausdrückliche Aktion setzt es, sofern der Treiber das unterstützt.

![SQL-Arbeitsplatz mit Testdaten](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/sql-workspace.png)

## Schreiben, ausführen und vervollständigen

Mit **Strg+Enter** prüft Jerry auf dem Server, welche einzelne Anweisung am Cursor steht, und führt sie aus. Bei mehrdeutigen Grenzen markiere genau eine Anweisung. **Strg+Umschalt+Enter** startet das vollständige Skript. Trenne Befehle mit Semikola. Bei mehreren Anweisungen zeigt Jerry vorab die Anzahl. Auch ein einzelner prozeduraler Block kann mehrere Operationen enthalten.

Seit 2.1.0 schlägt der Editor beim Tippen oder mit **Strg+Leertaste** Tabellen des ausgewählten Schemas, Spalten nach `TABELLE.` beziehungsweise gängigen Aliasen wie `t.` sowie eine Auswahl allgemeiner und dialektspezifischer Funktionen vor. Spaltenmetadaten werden erst für die benötigte Tabelle geladen und je Verbindung und Schema zwischengespeichert. Nach Schemaänderungen oder neuen Tabellen den Aktualisieren-Knopf im Schema-Browser verwenden. Die Vorschläge hängen vom JDBC-Treiber, dem ausgewählten Schema und den Datenbankrechten ab; sie sind kein vollständiger Katalog aller herstellerspezifischen Funktionen.

Beispiel:

```sql
SELECT t.
FROM TEST_CUSTOMERS t;
```

Den Cursor hinter den Punkt setzen: Jerry kann die Spalten der Tabelle anbieten. Für Namen mit besonderen Zeichen und zitierte Bezeichner verwendet der Editor die vom Treiber gemeldeten Regeln, soweit verfügbar.

## Transaktionen und Fehler

- **Commit** bestätigt Änderungen, **Rollback** verwirft die aktuelle Transaktion; sofern unterstützt sind Savepoints und Isolation einstellbar.
- Ein Skript verwendet denselben Tab und dieselbe Verbindung. Beim ersten Fehler stoppt die Ausführung; vor weiteren Befehlen Rollback oder einen geeigneten Savepoint verwenden.
- Auch ein SELECT kann als offene Transaktion erscheinen. Die Sitzung wird beim Schließen, Abmelden oder Timeout zurückgerollt und freigegeben. Serverneustarts erhalten keine offenen Transaktionen.
- DDL, Prozeduren und Funktionen können je nach Datenbank implizit committen. Autocommit aus bedeutet nicht, dass jede DDL-Änderung rückgängig gemacht werden kann. Siehe [JDBC Connection](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html).
- Nach einem Netzwerkfehler zuerst den Auftragsstatus prüfen, bevor ein Befehl erneut gestartet wird; das tatsächliche Ergebnis kann sonst unklar sein.

Jerry unterstützt dialektabhängige Skriptgrenzen, unter anderem PostgreSQL-Dollar-Quoting, Oracle-PL/SQL mit `/` auf eigener Zeile, SQL-Server-Batches mit `GO` und MySQL/MariaDB-`DELIMITER`. SQL*Plus-/psql-Metabefehle, `GO n` und XA-Transaktionskoordination gehören nicht zum Editor. Das Verhalten mit dem konkreten Treiber prüfen.

## Ergebnisse und CSV

Ergebnisse werden begrenzt und seitenweise bereitgestellt. CSV exportiert die gespeicherten Ergebniszeilen, **ohne das SELECT erneut auszuführen**. Zur Auswahl stehen unter anderem Trennzeichen, Encoding, BOM, Kopfzeilen, NULL-Darstellung und optionaler Schutz vor Tabellenkalkulationsformeln. Große Werte oder Ergebnisse können durch konfigurierbare Grenzen gekürzt werden; Hinweise in der Oberfläche beachten.

Ein neuer Auftrag im selben Tab ersetzt frühere Ergebnissätze. SQL-Historie und gespeicherte Skripte können Klartext enthalten und sind entsprechend zu schützen. Standardwerte und Limits: [[Konfiguration]].

## Produktion und abgelaufene Tabs

Bei `environment.production=true` fragt Jerry vor dem Öffnen einer schreibfähigen Verbindung und vor der Ausführung darauf nach. Die Datenbankrechte gelten weiterhin.

Wartende und laufende Aufträge, Metadatenabrufe und Exporte zählen als Aktivität. Abfrage- und Transaktionslimits gelten unabhängig davon. Läuft ein Tab ab, kannst du den Entwurf erneut verbinden. Die alte Transaktion ist beendet. Prüfe den Datenbankstand vor der nächsten Ausführung. Jerry wiederholt kein SQL automatisch.

`sql.history.enabled=false` deaktiviert den persönlichen Verlauf. `sql.history.days` begrenzt die Aufbewahrung beim Laden und Speichern, standardmäßig auf 30 Tage. Der Verlauf enthält auch Literale. Dateien inaktiver Konten bleiben bis zum nächsten Zugriff erhalten. Gespeicherte Skripte sind davon unabhängig.

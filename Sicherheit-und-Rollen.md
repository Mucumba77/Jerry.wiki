# Sicherheit, Anmeldung und Rollen

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Security-and-Roles)

Jerry verwendet den von Tomcat konfigurierten Realm und FORM-Authentifizierung. Ein vorhandener LDAP-, Datenbank- oder anderer Realm kann verwendet werden, sofern er die Jerry-Rollen liefert. Jerry legt keine eigenen Benutzer an.

## Rollen

| Rolle | Umfang |
| --- | --- |
| `jerry-viewer` | Übersicht und lesendes Monitoring, soweit die jeweilige Ansicht dafür freigegeben ist. |
| `jerry-operator` | Zusätzlich Anwendungsdetails und Operator-Aktionen wie Start, Stop, Reload und Session-/JSP-Funktionen. |
| `jerry-sql` | SQL-Arbeitsplatz mit den tatsächlichen Rechten der ausgewählten Datenbankverbindung. |
| `jerry-sql-read` | SQL nur über explizit als datenbankseitig lesend durchgesetzt konfigurierte Verbindungen. |
| `jerry-admin` | Vollständige Jerry-Berechtigungen einschließlich administrativer Konfiguration und Deployment. |

Rollen können kombiniert werden. Die Oberfläche blendet Aktionen abhängig von Rechten aus; entscheidend sind zusätzlich die serverseitigen Prüfungen. `jerry-sql-read` ist keine Sicherheitsgrenze durch das JDBC-Flag `setReadOnly`: Das verwendete Datenbankkonto muss tatsächlich durch die Datenbank auf Lesen beschränkt sein, und die direkte Datenquelle muss ausdrücklich `readOnlyEnforced=true` setzen. JNDI-Anwendungsverbindungen gelten nicht automatisch als sicher lesend.

## Beispiel: lokaler Test-Realm

Für einen einfachen lokalen Tomcat-Test die Rollen in die vorhandene `conf/tomcat-users.xml` integrieren und einen eigenen Benutzer mit einem eigenen starken Passwort anlegen. [Beispielkonfiguration](https://github.com/Mucumba77/Jerry/blob/main/docs/tomcat-users.example.xml). Für produktive Systeme die bestehende Realm- und Identitätsverwaltung verwenden und Zugriffe auf den notwendigen Personenkreis beschränken.

```xml
<role rolename="jerry-admin"/>
<user username="ADMIN_ANPASSEN" password="EIGENES_PASSWORT_VERWENDEN" roles="jerry-admin"/>
```

Das Beispiel ist kein mitgeliefertes Konto. Den Realm nach eigenen Tomcat-Vorgaben konfigurieren und neu laden beziehungsweise den Server neu starten.

## Schutz des Zugangs

- Jerry ist ein Administrationswerkzeug: Zugang über ein geschütztes Netz und HTTPS bereitstellen, nicht ungeschützt ins Internet stellen.
- `https.required=true` ist optional; bei Reverse Proxies muss Tomcat die ursprüngliche HTTPS-Verbindung richtig erkennen.
- Rollen minimal vergeben. Deployment, Loggeränderungen, Thread-Aktionen, SQL und JMX können sensible Daten oder laufende Systeme betreffen.
- Das Datenverzeichnis und die Konfiguration mit den Betriebssystemrechten des Tomcat-Dienstes schützen. Persönliche SQL-Historie und gespeicherte Skripte können SQL-Klartext enthalten.
- Die serverseitigen Zustandsänderungen verwenden CSRF-Prüfungen; SQL-Sitzungen sind an die HTTP-Sitzung gebunden. Abmelden und Timeout beenden die zugehörigen SQL-Ressourcen.

## Audit und Daten

Jerry protokolliert administrative Aktionen mit Benutzer, Aktion, Ziel und Ergebnis. SQL wird im Audit über einen Fingerabdruck statt als Klartext referenziert; persönliche SQL-Historie und bewusst gespeicherte Skripte enthalten dagegen den eingegebenen Text. Das optionale Anwendungsmonitoring speichert keine SQL-Texte, SQL-Parameter, HTTP-URLs/-Header/-Bodies oder JMS-Nachrichteninhalte. Andere Funktionen wie Log-Explorer und Requestprozessoren können dagegen betrieblich sensible Inhalte anzeigen.

## Siehe auch

[[Installation]] · [[Datenquellen-und-SQL]] · [[Betrieb-und-Fehlerbehebung]] · [Security Policy](https://github.com/Mucumba77/Jerry/blob/main/SECURITY.md)

## Rechte und Diagnosedaten

Operatoren und Administratoren können die Störungszeitachse öffnen. Administratoren steuern die automatische Diagnose pro Anwendung und den Upgrade-Vergleich. Prüfe vor dem Teilen eines Berichts die enthaltenen Anwendungsnamen, Zeitpunkte und Betriebsdaten. Das lokale Journal `incidents.json` enthält auch Thread-Stichproben. Beschränke den Zugriff auf das Datenverzeichnis.

Die Bestätigungen mit `environment.production=true` ergänzen die Rechteprüfung. Die Datenbank entscheidet, welche Anweisungen das Konto ausführen darf.

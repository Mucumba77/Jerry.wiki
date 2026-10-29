# Installation und Upgrade

**Deutsch** · [English](https://github.com/Mucumba77/Jerry/wiki/EN-Installation)

## Passende Distribution auswählen

Die [Releases](https://github.com/Mucumba77/Jerry/releases) enthalten pro Plattform eine WAR und eine SHA-256-Datei. Für Version 2.1.2:

| Datei | Tomcat | Mindest-Java | Servlet-API |
| --- | --- | --- | --- |
| `jerry-2.1.2-tomcat85.war` | 8.5 | 8 | `javax` |
| `jerry-2.1.2-tomcat9.war` | 9.0 | 8 | `javax` |
| `jerry-2.1.2-tomcat100.war` | 10.0 | 8 | `jakarta` |
| `jerry-2.1.2-tomcat101.war` | 10.1 | 11 | `jakarta` |
| `jerry-2.1.2-tomcat11.war` | 11.0 | 17 | `jakarta` |

Tomcat 8.5 und 10.0 sind nicht mehr unterstützt. Für neue Installationen nach Möglichkeit eine unterstützte Tomcat-Version wählen. Die tatsächlichen Kombinationen und Einschränkungen sind in der [Tomcat-Versionsübersicht](https://tomcat.apache.org/whichversion) beschrieben. Jerry 2.1.2 wurde funktional mit Tomcat 8.5.100, 9.0.123, 10.0.27, 10.1.61 und 11.0.27 in Testumgebungen geprüft; dies ist keine Zusicherung für alle Patchstände und Drittanbieter.

## WAR bereitstellen

1. WAR passend zu Tomcat und Java herunterladen und ihre Prüfsumme mit der zugehörigen `.sha256`-Datei vergleichen.
2. Die Datei als `$CATALINA_BASE/webapps/jerry.war` ablegen. Ein anderer Dateiname ergibt normalerweise einen anderen Context-Pfad.
3. Im vorhandenen Tomcat-Realm mindestens einen Benutzer mit einer Jerry-Rolle einrichten; für die vollständige Administration `jerry-admin`. Siehe [[Sicherheit-und-Rollen]].
4. Tomcat starten beziehungsweise das Deployment abwarten und `https://SERVER:PORT/jerry/` über einen geschützten administrativen Zugang öffnen.
5. Mit den **eigenen Realm-Zugangsdaten** anmelden. Jerry installiert weder Konto noch Passwort.

![Jerry-Anmeldeseite](https://raw.githubusercontent.com/Mucumba77/Jerry/main/docs/screenshots/login.jpg)

Die WAR enthält einen Context mit `privileged="true"`, den Jerry für die Tomcat-Integration benötigt. Überschreibt eine externe Context-Datei diese Einstellung oder wird die Context-Konfiguration extern verwaltet, kann [docs/jerry.xml](https://github.com/Mucumba77/Jerry/blob/main/docs/jerry.xml) als `$CATALINA_BASE/conf/Catalina/localhost/jerry.xml` dienen. Tomcat beschreibt die Bedeutung von [`privileged`](https://tomcat.apache.org/tomcat-11.0-doc/config/context.html). Der Tomcat-Prozess muss das Datenverzeichnis schreiben und freigegebene Log-Verzeichnisse lesen dürfen.

## Konfiguration und HTTPS

Optional [jerry.properties.example](https://github.com/Mucumba77/Jerry/blob/main/docs/jerry.properties.example) nach `$CATALINA_BASE/conf/jerry.properties` kopieren und anpassen. Ohne Datei verwendet Jerry seine Standardwerte. `data.dir` liegt standardmäßig unter `$CATALINA_BASE/data/jerry`.

Für externen Zugriff HTTPS und die vorhandene Netzwerk- und Authentifizierungsinfrastruktur verwenden. Bei TLS-Terminierung durch einen Reverse Proxy muss Tomcat die ursprüngliche sichere Verbindung korrekt erkennen; dafür die vorhandene Connector-/RemoteIpValve-Konfiguration prüfen. `https.required=true` erst setzen, wenn Tomcat HTTPS-Anfragen korrekt als sicher erkennt. Mehr dazu in [[Konfiguration]] und [[Sicherheit-und-Rollen]].

## Upgrade

Vor dem Austausch offene SQL-Transaktionen abschließen und Konfiguration sowie `data.dir` sichern. Danach die richtige WAR ersetzen und Jerry beziehungsweise Tomcat gemäß dem eigenen Deployment-Verfahren neu starten. Aktive SQL-Sitzungen und Diagnosefenster werden nicht auf den neuen Prozess übertragen. Für die optionale Instrumentierung den Adapter der richtigen Servlet-/JMS-Welt und derselben Jerry-Hauptversion verwenden; 1.x-Adapter sind nicht mit Jerry 2.x kompatibel.

## Wenn der Start fehlschlägt

Tomcat-Logs auf Deployment-, Classloader- und Berechtigungsfehler prüfen, Java-/Tomcat-Version mit der WAR abgleichen und den Context prüfen. Für Anmeldeprobleme Realm und Rollen kontrollieren. Eine konkrete Checkliste steht unter [[Betrieb-und-Fehlerbehebung]].

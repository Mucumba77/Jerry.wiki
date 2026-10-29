# Installation and upgrades

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Installation)

## Choose a distribution

The [releases](https://github.com/Mucumba77/Jerry/releases) provide a WAR and SHA-256 file for each target. For version 2.1.2:

| File | Tomcat | Minimum Java | Servlet API |
| --- | --- | --- | --- |
| `jerry-2.1.2-tomcat85.war` | 8.5 | 8 | `javax` |
| `jerry-2.1.2-tomcat9.war` | 9.0 | 8 | `javax` |
| `jerry-2.1.2-tomcat100.war` | 10.0 | 8 | `jakarta` |
| `jerry-2.1.2-tomcat101.war` | 10.1 | 11 | `jakarta` |
| `jerry-2.1.2-tomcat11.war` | 11.0 | 17 | `jakarta` |

Tomcat 8.5 and 10.0 are no longer supported. For new installations, choose a supported Tomcat version where possible; see the [Tomcat version overview](https://tomcat.apache.org/whichversion). Jerry 2.1.2 was functionally tested with Tomcat 8.5.100, 9.0.123, 10.0.27, 10.1.61 and 11.0.27 in test environments. This does not guarantee compatibility with every patch level or third-party provider.

## Deploy the WAR

1. Download the WAR matching your Tomcat and Java versions and compare its checksum with the accompanying `.sha256` file.
2. Place it at `$CATALINA_BASE/webapps/jerry.war`. A different filename normally produces a different context path.
3. In the active Tomcat Realm, configure at least one user with a Jerry role; use `jerry-admin` for full administration. See [Security and roles](https://github.com/Mucumba77/Jerry/wiki/EN-Security-and-Roles).
4. Start Tomcat or wait for deployment, then open `https://SERVER:PORT/jerry/` through a protected administrative access path.
5. Sign in using **your own Realm credentials**. Jerry installs neither an account nor a password.

![Jerry sign-in page](https://raw.githubusercontent.com/Mucumba77/Jerry/main/docs/screenshots/login.jpg)

The WAR includes a Context with `privileged="true"`, which Jerry needs for Tomcat integration. If an external Context descriptor overrides this setting or Context configuration is managed externally, [docs/jerry.xml](https://github.com/Mucumba77/Jerry/blob/main/docs/jerry.xml) can be used as `$CATALINA_BASE/conf/Catalina/localhost/jerry.xml`. Tomcat documents the [`privileged` attribute](https://tomcat.apache.org/tomcat-11.0-doc/config/context.html). The Tomcat process must be able to write the data directory and read the allowed log directories.

## Configuration and HTTPS

Optionally copy [jerry.properties.example](https://github.com/Mucumba77/Jerry/blob/main/docs/jerry.properties.example) to `$CATALINA_BASE/conf/jerry.properties` and adjust it. Without the file, Jerry uses its defaults. `data.dir` defaults to `$CATALINA_BASE/data/jerry`.

For remote access, use HTTPS and your existing network and authentication infrastructure. If TLS terminates at a reverse proxy, Tomcat must correctly recognize the original secure connection; check the Connector or RemoteIpValve configuration. Set `https.required=true` only after Tomcat recognizes HTTPS requests as secure. See [Configuration](https://github.com/Mucumba77/Jerry/wiki/EN-Configuration) and [Security and roles](https://github.com/Mucumba77/Jerry/wiki/EN-Security-and-Roles).

## Upgrade

Before replacing the WAR, finish open SQL transactions and back up configuration and `data.dir`. Replace the appropriate WAR and restart Jerry or Tomcat according to your deployment procedure. Active SQL sessions and diagnostic windows are not transferred to the new process. For optional instrumentation, use the adapter matching the Servlet and JMS APIs and the same Jerry major version; 1.x adapters are incompatible with Jerry 2.x.

## If startup fails

Check Tomcat logs for deployment, classloader and permission errors. Compare the WAR with the Java and Tomcat versions and inspect the effective Context. For sign-in problems, check the active Realm and roles. See [Operations and troubleshooting](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting).

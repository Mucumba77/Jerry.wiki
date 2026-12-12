# Installation and upgrades

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Installation)

## Choose a distribution

Download the matching WAR from [Jerry 2.4.0](https://github.com/Mucumba77/Jerry/releases/tag/v2.4.0) and verify its SHA-256 checksum before deployment.

| File | Tomcat | Minimum Java | Servlet API |
| --- | --- | --- | --- |
| [`jerry-2.4.0-tomcat85.war`](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat85.war) · [SHA-256](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat85.war.sha256) | 8.5 | 8 | `javax` |
| [`jerry-2.4.0-tomcat9.war`](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat9.war) · [SHA-256](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat9.war.sha256) | 9.0 | 8 | `javax` |
| [`jerry-2.4.0-tomcat100.war`](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat100.war) · [SHA-256](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat100.war.sha256) | 10.0 | 8 | `jakarta` |
| [`jerry-2.4.0-tomcat101.war`](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat101.war) · [SHA-256](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat101.war.sha256) | 10.1 | 11 | `jakarta` |
| [`jerry-2.4.0-tomcat11.war`](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat11.war) · [SHA-256](https://github.com/Mucumba77/Jerry/releases/download/v2.4.0/jerry-2.4.0-tomcat11.war.sha256) | 11.0 | 17 | `jakarta` |

The native Tomcat 11 WAR targets Java 17 and Servlet 6.1. Tomcat 10.0 and 10.1 have separate builds.

Tomcat 8.5 and 10.0 are no longer supported. For new installations, choose a supported Tomcat version where possible; see the [Tomcat version overview](https://tomcat.apache.org/whichversion). Jerry 2.4.0 was functionally tested with Tomcat 8.5.100, 9.0.123, 10.0.27, 10.1.61 and 11.0.27 in test environments. This does not guarantee compatibility with every patch level or third-party provider.

## Verify the download

Save the WAR and its matching `.sha256` file in one directory. The example uses Tomcat 11. Substitute the corresponding filename for other platforms.

**Linux**

```sh
sha256sum -c jerry-2.4.0-tomcat11.war.sha256
```

**PowerShell**

```powershell
$war = 'jerry-2.4.0-tomcat11.war'
$expected = (Get-Content "$war.sha256" -Raw).Trim().Split(' ')[0]
(Get-FileHash $war -Algorithm SHA256).Hash -eq $expected
```

Continue only if the result is `OK` or `True`.

## Deploy the WAR

1. Download the WAR matching your Tomcat and Java versions and compare its checksum with the accompanying `.sha256` file.
2. Place it at `$CATALINA_BASE/webapps/jerry.war`. A different filename normally produces a different context path.
3. In the active Tomcat Realm, configure at least one user with a Jerry role; use `jerry-admin` for full administration. See [Security and roles](https://github.com/Mucumba77/Jerry/wiki/EN-Security-and-Roles).
4. Start Tomcat or wait for deployment, then open `https://SERVER:PORT/jerry/` through a protected administrative access path.
5. Sign in using **your own Realm credentials**. Jerry installs neither an account nor a password.

![Jerry sign-in page](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/login.jpg)

The WAR includes a Context with `privileged="true"`, which Jerry needs for Tomcat integration. If an external Context descriptor overrides this setting or Context configuration is managed externally, [docs/jerry.xml](https://github.com/Mucumba77/Jerry/blob/main/docs/jerry.xml) can be used as `$CATALINA_BASE/conf/Catalina/localhost/jerry.xml`. Tomcat documents the [`privileged` attribute](https://tomcat.apache.org/tomcat-11.0-doc/config/context.html). The Tomcat process must be able to write the data directory and read the allowed log directories.

## Configuration and HTTPS

Optionally copy [jerry.properties.example](https://github.com/Mucumba77/Jerry/blob/main/docs/jerry.properties.example) to `$CATALINA_BASE/conf/jerry.properties` and adjust it. Without the file, Jerry uses its defaults. `data.dir` defaults to `$CATALINA_BASE/data/jerry`.

For remote access, use HTTPS and your existing network and authentication infrastructure. If TLS terminates at a reverse proxy, Tomcat must correctly recognize the original secure connection; check the Connector or RemoteIpValve configuration. Set `https.required=true` only after Tomcat recognizes HTTPS requests as secure. See [Configuration](https://github.com/Mucumba77/Jerry/wiki/EN-Configuration) and [Security and roles](https://github.com/Mucumba77/Jerry/wiki/EN-Security-and-Roles).

## Upgrade

If both instances run Jerry 2.4 or later, save the [Tomcat inventory](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting) before changing platforms. To measure JDBC wait and hold times, update the adapter in the monitored application to 2.4.

Before replacing the WAR, finish open SQL transactions and back up configuration and `data.dir`. Replace the appropriate WAR and restart Jerry or Tomcat according to your deployment procedure. Active SQL sessions and diagnostic windows are not transferred to the new process. For optional instrumentation, use the adapter matching the Servlet and JMS APIs and the same Jerry major version; 1.x adapters are incompatible with Jerry 2.x.

## If startup fails

Check Tomcat logs for deployment, classloader and permission errors. Compare the WAR with the Java and Tomcat versions and inspect the effective Context. For sign-in problems, check the active Realm and roles. See [Operations and troubleshooting](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting).

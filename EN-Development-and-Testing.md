# Development, builds and tests

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Entwicklung-und-Tests)

## Modules

| Module | Purpose |
| --- | --- |
| `jerry-core` | SQL, logs, history, monitoring profiles, alerts, audit and configuration. |
| `jerry-tomcat85` | Tomcat/Catalina integration; the historical module name also applies to other builds. |
| `jerry-tomcat11` | Native Jakarta build targeting Servlet 6.1 with Java 17. |
| `jerry-web` | Servlet endpoints, authentication/CSRF boundaries and lifecycle. |
| `jerry-instrumentation` | Optional adapter for instrumented applications. |
| `frontend` | React/TypeScript, CodeMirror, tables and charts. |

Jerry is developed independently; PSI Probe was a functional reference. A local reference checkout is neither a build input nor part of the release.

## Build

The source build needs JDK 8, JDK 17, Maven 3.9 and Node.js 22 or newer. Node.js is not required in a running Tomcat. Windows:

```powershell
$env:JAVA_HOME = 'C:/path/to/jdk8'
$env:JAVA17_HOME = 'C:/path/to/jdk17'
./build.ps1
```

Linux/macOS:

```sh
export JAVA_HOME=/path/to/jdk8
export JAVA17_HOME=/path/to/jdk17
sh build.sh
```

The build uses Java 8 and `javax` for Tomcat 8.5 and 9. The Apache migration tool converts the WAR for Tomcat 10. The `tomcat11` Maven profile compiles a native WAR with JDK 17. Find versioned WARs, checksums and three adapter JARs in `dist/`. The Windows build also creates a ZIP with source and documentation.

## Verification

The Maven reactor runs Java tests. Frontend and completion checks can also be run from the project directory:

```sh
node --test scripts/testenv/*.test.mjs
```

The isolated Windows Tomcat 8.5 test environment and its prerequisites are described in [TESTUMGEBUNG.md](https://github.com/Mucumba77/Jerry/blob/main/docs/TESTUMGEBUNG.md). `scripts/testenv/platforms.ps1` checks five Tomcat families with local fixtures; `verify-modern-adapter.ps1` checks Spring 6 and Jakarta JMS. `verify-sql-completion.cjs` checks the SQL editor in a browser and additionally needs Playwright and Chromium. Tests use synthetic data; they are not production load benchmarks or acceptance tests for every database, logger and cluster combination.

For releases, GitHub Actions builds the distributions and tests the five WARs on their respective Tomcat platforms. `verify-240.cjs` checks the timeline, local inventory comparison, SQL and narrow layouts in Chromium. The release job verifies the checksums of the tested WARs before publishing.

## Contributions and translations

Keep shared Java code compatible with Java 8, document public APIs with English Javadoc and explain significant lifecycle and concurrency decisions. UI strings are in local catalogs under `frontend/src/locales`; missing translations can fall back to German. Machine-assisted text should be reviewed by a human. Do not send SQL, user data, identifiers or credentials to translation services.

See [CONTRIBUTING.md](https://github.com/Mucumba77/Jerry/blob/main/CONTRIBUTING.md), [Architecture](https://github.com/Mucumba77/Jerry/blob/main/docs/ARCHITECTURE.md) and [Notices](https://github.com/Mucumba77/Jerry/blob/main/NOTICE.md). Do not commit credentials, production logs, databases or local `.tools` artifacts.

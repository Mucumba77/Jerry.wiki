# Security, authentication and roles

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Sicherheit-und-Rollen)

Jerry uses Tomcat's configured Realm and FORM authentication. An existing LDAP, database or other Realm can be used if it supplies the Jerry roles. Jerry does not create users of its own.

## Roles

| Role | Scope |
| --- | --- |
| `jerry-viewer` | Overview and read-only monitoring where the relevant view is available to that role. |
| `jerry-operator` | Also application details and operator actions such as start, stop, reload, session and JSP operations. |
| `jerry-sql` | SQL workspace with the actual privileges of the selected database connection. |
| `jerry-sql-read` | SQL only through explicitly configured connections enforced as read-only by the database. |
| `jerry-admin` | Full Jerry access, including administrative configuration and deployment. |

Roles can be combined. The interface hides actions based on permissions, and the server enforces its own checks. The JDBC `setReadOnly` flag alone is **not** a security boundary for `jerry-sql-read`: the database account must actually be restricted to reads by the database, and the direct data source must explicitly set `readOnlyEnforced=true`. Application JNDI connections are not automatically considered safely read-only.

## Example: local test Realm

For a simple local Tomcat test, merge the roles into the existing `conf/tomcat-users.xml` and create your own user with a strong password. See the [example configuration](https://github.com/Mucumba77/Jerry/blob/main/docs/tomcat-users.example.xml). For production, use the existing Realm and identity-management infrastructure and restrict access to the people who need it.

```xml
<role rolename="jerry-admin"/>
<user username="YOUR_ADMIN_USERNAME" password="REPLACE_WITH_YOUR_OWN_PASSWORD" roles="jerry-admin"/>
```

This is not a preinstalled account. Configure and reload the Realm or restart the server according to your Tomcat setup.

## Protect access

- Jerry is an administrative tool: use a protected network and HTTPS, and do not expose it directly to untrusted networks.
- `https.required=true` is optional; behind a reverse proxy, Tomcat must correctly recognize the original HTTPS connection.
- Grant the minimum necessary roles. Deployment, logger changes, thread actions, SQL and JMX can affect live systems or expose sensitive data.
- Protect the data directory and configuration with operating-system permissions for the Tomcat service. Personal SQL history and saved scripts can contain SQL text.
- Server-side state changes use CSRF checks; SQL sessions belong to an HTTP session. Logout and timeout close the associated SQL resources.

## Audit and data

Jerry records administrative actions with user, action, target and result. SQL is referenced in audit records by a fingerprint rather than plaintext; personal SQL history and deliberately saved scripts do contain the entered SQL. Optional application monitoring does not record SQL text, SQL parameters, HTTP URLs/headers/bodies or JMS message contents. Other features, including Log Explorer and request processors, can nevertheless display operationally sensitive information.

See also [Installation](https://github.com/Mucumba77/Jerry/wiki/EN-Installation), [Data sources and SQL](https://github.com/Mucumba77/Jerry/wiki/EN-Data-Sources-and-SQL), [Operations and troubleshooting](https://github.com/Mucumba77/Jerry/wiki/EN-Operations-and-Troubleshooting) and the [security policy](https://github.com/Mucumba77/Jerry/blob/main/SECURITY.md).

## Access and diagnostic data

Operators and administrators can open the incident timeline. Administrators control automatic diagnostics per application and access the upgrade comparison. Review application names, timestamps and operational data before sharing a report. The local `incidents.json` journal includes thread samples. Restrict access to the data directory.

The prompts enabled by `environment.production=true` complement permission checks. Database grants determine which statements the account can run.

# Data sources and SQL workspace

**English** · [Deutsch](https://github.com/Mucumba77/Jerry/wiki/Datenquellen-und-SQL)

## Data sources and connection pools

The data source view lists detected local/global Tomcat JNDI resources and explicitly configured direct JDBC connections. Depending on the provider, Jerry displays **busy, idle and maximum connections**, utilization and pool history. Unsupported values are marked unavailable; ResourceLinks can reference the same pool more than once. Background sampling monitors pools already observed without borrowing a connection.

Connection testing and supported pool resets depend on permissions and the provider. A reset can affect running applications. **Open SQL** selects a source in the workspace. A compatible JDBC driver must be visible to Tomcat. See [Configuration](https://github.com/Mucumba77/Jerry/wiki/EN-Configuration) for a direct source.

![Shared pool with four busy connections, one idle connection and a capacity of twelve](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/datasources.jpg)

Group shared pools when several JNDI names refer to the same resource. This separates utilization from the number of declarations. Only collected samples appear in the history.

## Open a connection

1. Open **SQL workspace**, select an available source and click **Connect**, or select **Open SQL** in the data source view.
2. Each tab receives its **own server-side JDBC connection**. Autocommit is off when it opens. Actions depend on the Jerry role and the database account's real permissions.
3. Jerry preselects the connection schema reported by the driver, or the catalog for MySQL/MariaDB, when possible. Otherwise select a schema in the browser. Browser selection alone does not change the connection's schema; an explicit action sets it if the driver supports it.

![SQL workspace with test data](https://raw.githubusercontent.com/Mucumba77/Jerry/3657d34eaef6bf44138dcb90130c7237740757d5/docs/screenshots/sql-workspace.jpg)

## Write, execute and complete

With **Ctrl+Enter**, Jerry uses its server parser to identify and execute the single statement at the cursor. Select one statement explicitly if its boundaries are unclear. **Ctrl+Shift+Enter** runs the entire script. Separate statements with semicolons. Jerry confirms the count before running multiple statements. A procedural block can contain several operations.

Since 2.1.0, completion suggests tables in the selected schema, columns after `TABLE.` or common aliases such as `t.`, and selected common and dialect-specific functions. Trigger it while typing or with **Ctrl+Space**. Column metadata is loaded on demand and cached per connection and schema. After schema changes or table creation, refresh the schema browser. Suggestions depend on the JDBC driver, schema and database permissions; they are not a complete catalog of every vendor function.

```sql
SELECT t.
FROM TEST_CUSTOMERS t;
```

Place the cursor after the dot to request table columns. For names with special characters and quoted identifiers, Jerry uses driver-reported rules where available.

## Transactions and errors

- **Commit** confirms changes; **Rollback** discards the current transaction. Savepoints and isolation settings are available when supported.
- Statements in a script use the same tab and connection. Execution stops at the first error; use rollback or an appropriate savepoint before further commands.
- A SELECT may leave a transaction open. On close, logout or timeout, Jerry rolls back and releases the session. Open transactions do not survive server restart.
- Depending on the database, DDL, procedures and functions can commit implicitly. Autocommit off does not guarantee DDL can be rolled back. See [JDBC Connection](https://docs.oracle.com/javase/8/docs/api/java/sql/Connection.html).
- After a network error, check job status before retrying; the database outcome may be unknown.

Jerry supports dialect-dependent script boundaries, including PostgreSQL dollar quoting, Oracle PL/SQL with `/` on a separate line, SQL Server `GO` batches and MySQL/MariaDB `DELIMITER`. SQL*Plus/psql meta commands, `GO n` and XA transaction coordination are not supported. Check behavior with the actual driver.

## Results and CSV

Results are bounded and paginated. CSV exports stored result rows **without re-executing the SELECT**. Options include separator, encoding, BOM, header, NULL representation and optional spreadsheet-formula protection. Configurable limits may truncate large values or results; read the interface notices.

A new job in the same tab replaces earlier results. Personal SQL history and saved scripts may contain plaintext and must be protected. See [Configuration](https://github.com/Mucumba77/Jerry/wiki/EN-Configuration) for defaults and limits.

## Production and expired tabs

With `environment.production=true`, Jerry asks for confirmation before opening a writable connection and before executing SQL on it. Database permissions still apply.

Queued and running jobs, metadata queries and exports count as activity. Statement and transaction timeouts still apply. Reconnect an expired tab to keep the draft. The previous transaction has ended. Check the database state before continuing. Jerry never replays SQL automatically.

Set `sql.history.enabled=false` to disable personal history. `sql.history.days` limits retention on load and save, with a default of 30 days. History includes literals. Inactive accounts retain their files until their next access. Saved scripts are separate.

---
order: 7
hide_menu: false
metas:
  description: "Use Brainpod's browser database console to inspect PostgreSQL, MariaDB, SQL Server, and Valkey data, run queries or commands, and edit supported SQL tables."
  keywords: ["Brainpod database console", "PostgreSQL browser", "MariaDB browser", "SQL Server browser", "Valkey browser", "SQL editor", "database explorer"]
---
# Browser database console

The browser database console lets you work with a deployed PostgresDB, MariaDB, SQL Server, or Valkey resource from the Brainpod dashboard. The connection stays inside the workload cluster; database passwords and raw database traffic are not sent through the Brainpod control plane.

## Open a database console

1. Open a deployed database resource.
2. Select **Query database**.
3. Wait for the connection status to become ready.
4. Use the explorer or enter a query or command.
5. Review the result before running any write operation.

The console connects as the database's application user. It is not read-only: queries, commands, and editor actions can change or delete data when that user has permission.

## Explore SQL databases

PostgreSQL, MariaDB, and SQL Server provide an object explorer and SQL editor.

- Select a table to load data and inspect its structure.
- Browse views, functions, and procedures supported by the selected engine.
- Run multiple SQL statements and switch between their results.
- Choose a row limit from 50 to 1,000.
- Review engine errors and supported notices in the result panel.

Brainpod applies request-wide row, result, notice, and response-size limits. A limit message means the database may have produced more data than the console returned.

SQL Server does not display `PRINT` messages or row counts for statements without result rows. A batch reports only its first SQL Server error after available results.

## Edit SQL tables and rows

The explorer can prepare table and row changes for PostgreSQL, MariaDB, and SQL Server.

- Use **New table** to design a table.
- Open **Structure** to rename or drop a table, add a column, or rename or drop a column.
- Open **Data** to add, edit, delete, or restore rows when the table has a supported primary key.
- Double-click a cell, or use Enter or F2, to edit it.
- Review the generated SQL before saving. Use **Open in query tab** when you need to adapt it.

Row editing is unavailable for views, results from edited SQL, tables without a primary key, and tables with an unsupported binary key. Changes run with the application user's permissions. Brainpod submits the staged row changes atomically, but schema changes and custom queries have the normal transaction behavior of the selected database.

## Browse Valkey

The Valkey workspace has **Browser** and **Console** tabs.

- Search keys with a pattern and load additional results in batches.
- Inspect strings, hashes, lists, sets, sorted sets, and streams.
- Review key type, time to live, and memory use.
- Run Valkey commands with command-history navigation.

The browser works with logical database 0. Commands that change authentication, connection state, replication, subscriptions, server configuration, or the selected database are blocked. Large key lists, values, replies, and console transcripts are limited to keep the browser responsive.

## Connection behavior

The console opens a session with the page and closes it when you leave. Brainpod renews active sessions and reconnects after short interruptions. After repeated failures, select **Reconnect**. An idle session waits for new browser activity before reconnecting.

A background keepalive releases the database connection when a sleeping browser or lost network leaves the WebSocket unresponsive.

Use a [database tunnel](database-tunnels.md) for local tools such as `psql`, DBeaver, SQL Server Management Studio, and `valkey-cli`.

## Next steps

- [PostgresDB](resources/postgres.md): Configure PostgreSQL and exported variables
- [MariaDB](resources/mariadb.md): Configure MariaDB and exported variables
- [SQL Server](resources/mssql.md): Configure Microsoft SQL Server Express
- [Valkey](resources/valkey.md): Configure Valkey
- [Database backups](database-backups.md): Protect PostgreSQL and MariaDB data
- [Database tunnels](database-tunnels.md): Connect a local database client

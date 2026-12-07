---
order: 6
hide_menu: false
metas:
  description: "Managed MariaDB databases on Brainpod. Provision a MariaDB resource and connect your apps to a fully managed MariaDB instance."
  keywords: ["Brainpod MariaDB", "managed database", "cloud MariaDB", "MySQL compatible", "managed SQL"]
---
# MariaDB

A MariaDB resource provisions a managed MariaDB database inside your pod. MariaDB is MySQL-compatible, so any app or framework that supports MySQL can connect to it. Brainpod handles deployment, configuration, TLS, and health monitoring.

## How MariaDB Works

When you create a MariaDB resource, Brainpod runs a MariaDB instance inside your pod and exposes it at a private hostname such as `db.default.pod.internal`. The hostname resolves only inside the owning pod; it is not a public endpoint.

Your data is stored on a Disk resource that you attach at creation time. This means the data survives restarts, redeployments, and revision changes. The Disk is managed separately and persists even if you delete the MariaDB resource.

By default, Brainpod creates a database named `brainpod` with a user named `brainpod`. The password is generated automatically and managed securely.

## Configuring a MariaDB

MariaDB has four fields:

- **Name**: A unique identifier within your pod. Use descriptive names like `db` or `mysql`.
- **Instance**: The compute size for your database: `.5x`, `1x`, `2x`, `4x`, or `8x`.
- **Version**: The MariaDB version. Currently, version 11 is supported.
- **Disk**: The Disk resource that stores your data. You must create a Disk first and reference it here. This field cannot be changed after creation.

The instance size can be changed later if you need to scale up. The version and disk reference are immutable.

## Connecting to MariaDB

Apps connect to MariaDB using environment variables. When you reference a MariaDB resource in an app's environment, Brainpod automatically makes the following variables available:

| Variable | Description |
|---|---|
| `${name.host}` | Pod-scoped hostname (`<name>.default.pod.internal`) |
| `${name.port}` | Port (`3306`) |
| `${name.user}` | Database user (`brainpod`) |
| `${name.database}` | Database name (`brainpod`) |
| `${name.password}` | Generated password (injected securely) |
| `${name.uri}` | Full connection string |

Replace `name` with the name of your MariaDB resource. The connection string uses the `mysql://` scheme:

```
mysql://brainpod:<password>@<name>.default.pod.internal:3306/brainpod
```

In your app's environment variable configuration, you would set it up like this:

- **Name**: `DATABASE_URL`
- **Value**: `${db.uri}` (where `db` is your MariaDB resource name)

Resource details show the hostname as **Internal DNS**. Prefer `${db.host}` or `${db.uri}` over hardcoding it. See [Private networking](apps.md#private-networking) for DNS scope and redeployment requirements; use a database tunnel for access from your computer.

## Work in the browser console

Open the deployed MariaDB resource and choose **Query database** to browse databases, tables, views, functions, and procedures or run SQL. The **Data** and **Structure** views support reviewed table and row changes when the application user has permission. See [Browser database console](../database-console.md) for editing limits and connection behavior.

## Back up and restore

Use the resource's **Backups** tab to select or create Pod-scoped Bucket storage, deploy that storage choice, run an on-demand backup, and review restore history. See [Database backups](../database-backups.md) for the complete workflow and restore warnings.

## Use the CLI

Inspect the schema and exported variables before creating the resource:

```sh
brainpod describe resource mariadb --json
brainpod --pod my-pod resource variables mariadb db
```

Open a temporary tunnel for the MariaDB client, DBeaver, or another local database tool:

```sh
brainpod --pod my-pod tunnel db 127.0.0.1:13306
```

Keep the command running and use the client command or connection string it prints. The API key requires `database:connect`; name resolution and credential retrieval also require `resources:read`. See [Database tunnels](../database-tunnels.md) for session and security behavior.

## Next Steps

- [Apps](apps.md): Connect your app to a MariaDB
- [Disks](disks.md): Create a disk for your database to use
- [PostgresDB](postgres.md): PostgreSQL alternative
- [Database backups](../database-backups.md): Configure storage, back up, and restore
- [Database tunnels](../database-tunnels.md): Connect a local MariaDB client
- [Resources](../resources.md): Overview of Brainpod resources

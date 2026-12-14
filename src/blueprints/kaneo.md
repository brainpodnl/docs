---
order: 9
hide_menu: false
metas:
  description: "Deploy Kaneo project management with managed PostgreSQL, persistent storage, a generated authentication secret, and an Edge Route."
  keywords: ["Kaneo Brainpod", "project management", "Kanban", "issue tracking", "GitHub integration"]
---
# Kaneo

The Kaneo blueprint deploys a self-hosted project management workspace for boards, issue tracking, timelines, and GitHub-connected development work.

## Prerequisites

The target Pod needs the `edge_routes` feature. The installation form asks only for a deployment name; Brainpod generates the application's authentication secret.

## Resources

- One 5 GB Disk for PostgreSQL data
- One managed PostgreSQL 16 database
- One App running Kaneo `2.50.0` on port `5173`
- One Brainpod Edge Route with automatic HTTPS
- One generated Secret referenced by the App as `AUTH_SECRET`

Brainpod configures the database connection and public client URL from resource variables. The App uses the managed database over an encrypted connection.

## Deploy

1. Open **Blueprints** in the target Pod.
2. Select **Kaneo**.
3. Enter a deployment name.
4. Review the generated resources and deploy the draft.
5. Wait for the resources to become healthy.
6. Open the generated Route and create the initial account and workspace.

## Enable attachments

The blueprint does not create object storage. To use screenshots and attachments, add a private S3-compatible Bucket and configure Kaneo separately with a direct endpoint that both browsers and the App can reach. Allow uploads from the Kaneo Route origin in the Bucket's CORS settings.

## Next steps

- [PostgresDB](../resources/postgres.md): Review the managed database
- [Buckets](../resources/buckets.md): Add S3-compatible storage for attachments
- [Custom domains](../custom_domains.md): Attach a domain to the Edge Route
- [Blueprints](../blueprints.md): Browse other available blueprints

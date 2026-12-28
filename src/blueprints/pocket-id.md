---
order: 10
hide_menu: false
metas:
  description: "Deploy Pocket ID with passkey-based OpenID Connect, managed PostgreSQL, a generated encryption secret, and a protected Edge Route."
  keywords: ["Pocket ID Brainpod", "OpenID Connect", "OIDC", "passkeys", "identity provider"]
---
# Pocket ID

The Pocket ID blueprint deploys a self-hosted OpenID Connect provider for passkey sign-in. It stores application data and uploads in managed PostgreSQL. The App's local cache is disposable.

## Prerequisites

The target Pod needs the `edge_routes` feature. Choose an installation name of at most 40 characters. Brainpod generates the encryption Secret used for Pocket ID's encrypted data and signing keys.

## Resources

- One 5 GB Disk for PostgreSQL data
- One managed PostgreSQL 16 database
- One App running Pocket ID `3.1.0` on port `1411`
- One Brainpod Edge Route protected by Brainpod login
- One generated encryption Secret referenced by the App

The blueprint configures the database connection and public application URL from resource variables. The template sets `APP_URL` to the generated Route's HTTPS URL. Use that URL for setup and sign-in. Adding a custom domain to the Route alone does not change the URL configured in Pocket ID.

## Deploy and create the first administrator

1. Open **Blueprints** in the target Pod.
2. Select **Pocket ID**.
3. Enter an installation name of at most 40 characters.
4. Review the generated resources and deploy the draft.
5. Open `/signup/setup` on the generated HTTPS Route and sign in to Brainpod as a Pod member.
6. Create the first Pocket ID administrator and enroll that administrator's passkey.

Keep Brainpod login enabled until the first administrator and passkey are ready. The Route protects external requests; workloads in the same Pod can reach Pocket ID directly. Install in a Pod whose workloads you trust during setup and recovery.

If OIDC clients or users outside the Pod need access, change the Route rule's **Access** to **Public** and redeploy. Keep the same HTTPS hostname for the issuer and passkeys. Verify administrator sign-in and OIDC discovery after the change.

## Back up and restore Pocket ID

Back up the managed PostgreSQL database to retain Pocket ID data and uploads. Preserve the original generated encryption Secret: a restored database needs the same key to read encrypted data and signing keys.

Before replacing or restoring the database, set the Route rule's **Access** to **Require Brainpod login**, deploy, and confirm the Route asks you to sign in. Keep it protected until a recovered administrator can sign in with an enrolled passkey. If the restored database is empty, repeat the first-administrator setup before making the Route public.

## Next steps

- [Routes](../resources/routes.md): Manage Brainpod login and the public hostname
- [PostgresDB](../resources/postgres.md): Back up and operate the managed database
- [Blueprints](../blueprints.md): Browse other available blueprints

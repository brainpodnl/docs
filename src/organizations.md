---
order: 3
hide_menu: false
metas:
  description: "Organize Brainpod Pods in Tenants, invite organization members, assign scoped Pod roles, and convert a personal Tenant."
  keywords: ["Brainpod Tenant", "organization", "Pod roles", "members", "invites", "access control"]
---
# Tenants and Pod access

A Tenant is a Brainpod organization. It groups Pods, members, and billing while each Pod keeps its own resources, revisions, registry namespace, and access roles.

A direct sign-up normally starts with a personal Tenant. A user who signs up through a pending Tenant invitation may join that organization without receiving a separate personal Tenant. You can create additional Tenants for a company, team, or client.

## Work with Tenants

The Tenant switcher lists organizations where you are a member and organizations where you collaborate on at least one Pod. It remembers the last Tenant you selected.

A Tenant page shows the Pods you can access in that organization. Tenant membership alone does not provide access to every Pod: owners and admins have admin access to all Pods, while members need an explicit role on each Pod they use.

A Pod-only collaborator can open the Tenant's Pods page and see only the Pods shared with them. They cannot create another Pod or open the Tenant's **Members**, **Billing**, or **Settings** pages. Joining a Pod does not make the collaborator a Tenant member.

## Tenant roles

| Role | Access |
|---|---|
| **Owner** | Everything an admin can do, plus manage owners, rename the Tenant, and delete it |
| **Admin** | Invite and remove members, change roles, manage collaborators across the Tenant's Pods, select billing, and administer every Pod |
| **Member** | View Tenant members and create Pods when the Tenant has an active billing account |

A Tenant always has at least one owner. Only an owner can invite another owner or change an owner's role.

## Invite Tenant members

1. Open the Tenant.
2. Open **Members**.
3. Select **Invite member**.
4. Enter the person's Brainpod email address and choose a Tenant role.
5. Send the invite.
6. Share the generated invite link when needed.

The invitee also sees the invitation in their notification inbox. They must sign in with the invited email address and accept before the role becomes active.

Removing a Tenant member also removes their explicit roles on Pods in that Tenant. Tenant admins can review collaborators who have Pod access without Tenant membership and remove a collaborator from all Pods in one action.

## Pod roles

Pod roles control what a person can do inside one Pod.

| Role | Access |
|---|---|
| **Read** | View resources, revisions, events, Agent Runs, and storage |
| **Developer** | Read access plus change resources, deploy and roll back, build images, run agents, connect to databases, write storage, and use protected Route login |
| **Maintainer** | Developer access plus change Pod settings, repository links, and deploy keys |
| **Admin** | Maintainer access plus manage Pod members and delete the Pod |

Every role can view the Pod's members and pending invitations. Tenant owners and admins receive the effective **Admin** role automatically. If they also have an explicit Pod role, the more permissive role applies.

A user API key can act only where both its policy and the key owner's current Pod role allow the action.

## Invite a Pod collaborator

Open the Pod's member settings and invite the person's Brainpod email address with a Pod role. Accepting grants access only to that Pod. The person does not join the Tenant and cannot create other Pods in it or view its members.

Use a Pod role for agencies, contractors, and other collaborators who need one workload without organization-wide access.

## Convert a personal Tenant

Convert your personal Tenant when it should become a regular organization:

1. Open the personal Tenant's **Settings** page.
2. Select **Convert to organization**.
3. Enter the organization name and confirm.

The Tenant keeps its Pods, members, billing account, and slug. After conversion it behaves like another organization: it can be left or deleted subject to the normal owner and billing restrictions. Brainpod does not automatically create a replacement personal Tenant.

## Move a Pod to another Tenant

You can move a Pod when you are an owner or admin of both its current Tenant and the destination Tenant:

1. Open the Pod's **Settings** page.
2. Under **Tenant**, select **Move Pod**.
3. Choose the destination Tenant.
4. Review the access and billing consequences, then select **Move Pod**.

The Pod keeps its URL, revisions, deployed resources, and direct Pod memberships. It does not redeploy. Tenant-derived admin access from the source ends, while the destination Tenant's owners and admins gain admin access.

Future usage is charged to the destination Tenant's billing account. Earlier usage remains with the account that paid for it. The destination needs an active billing account with enough limits or credits to run the Pod; otherwise Brainpod refuses the move without changing ownership or billing.

## Next steps

- [Billing accounts](billing-accounts.md): Choose who pays for a Tenant and its Pods
- [Brainpod concepts](brainpod.md): Understand Pods, resources, and revisions
- [API keys](api-keys.md): Limit automated access with policies

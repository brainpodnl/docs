---
order: 3
hide_menu: false
metas:
  description: "Organize Brainpod Pods in Tenants, invite organization members, and assign scoped Pod roles to collaborators."
  keywords: ["Brainpod Tenant", "organization", "Pod roles", "members", "invites", "access control"]
---
# Tenants and Pod access

A Tenant is a Brainpod organization. It groups Pods, members, and billing while each Pod keeps its own resources, revisions, registry namespace, and access roles.

Every account starts with a personal Tenant. You can also create additional Tenants for a company, team, or client.

## Work with Tenants

Use the Tenant switcher in the console to open your personal Tenant or another Tenant you belong to. A Tenant page shows the Pods you can access in that organization.

Tenant membership alone does not provide access to every Pod. Owners and admins have admin access to all Pods in the Tenant. Members need an explicit role on each Pod they use.

A Pod shared with you outside one of your Tenants appears under shared Pods. Joining a Pod does not make you a member of its Tenant.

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

## Next steps

- [Billing accounts](billing-accounts.md): Choose who pays for a Tenant and its Pods
- [Brainpod concepts](brainpod.md): Understand Pods, resources, and revisions
- [API keys](api-keys.md): Limit automated access with policies

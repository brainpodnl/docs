---
order: 4
hide_menu: false
metas:
  description: "Manage Brainpod billing accounts, payment details, account members, and the billing account assigned to each Tenant."
  keywords: ["Brainpod billing account", "Tenant billing", "payment method", "invoices", "billing roles"]
---
# Billing accounts

A billing account holds billing details, a payment method, invoices, limits, and platform features. A Tenant uses one billing account for its platform fee and all usage from its Pods.

A billing account is independent of a Tenant. One account can pay for multiple Tenants, and its members do not automatically receive access to those Tenants or Pods.

## Personal billing account

For a direct sign-up, Brainpod creates a personal billing account and assigns it to the personal Tenant. Additional billing accounts can be shared with finance or operations teams without granting them access to application resources.

A personal Tenant converted to an organization keeps its billing account. Brainpod does not create another personal account after conversion.

## Billing account roles

| Role | Access |
|---|---|
| **Owner** | Everything a manager can do, plus manage owners and delete the account when it is no longer in use |
| **Manager** | Rename the account, edit billing details and payment method, view invoices, manage members, and remove the account from a Tenant |
| **Member** | Assign the account to a Tenant where they are a Tenant owner or admin |

A billing account always has at least one owner. Only owners can invite owners or change an owner's role.

## Assign billing to a Tenant

You can assign a billing account when both conditions are true:

- you are an owner or admin of the Tenant;
- you have any role on the billing account.

Open the Tenant's **Billing** page and choose an eligible account. The selected account pays the Tenant's platform fee and usage for all its Pods from that point forward. Earlier usage remains with the account that was assigned when the usage occurred.

The same page shows the paying account's setup, usage, credits, Tenants, invoices, and members according to your account role. Owners and managers can manage the account inline. Members see account details without management controls. A Tenant administrator without a role on the paying account sees which account pays but cannot open its private billing details.

A Tenant without a billing account cannot create Pods. Its existing Pods are paused until an eligible account is assigned.

## Share a billing account

1. Open **Billing** and select the billing account.
2. Open the account's member management.
3. Invite the person's Brainpod email address.
4. Choose **Owner**, **Manager**, or **Member**.
5. Ask the invitee to accept from their notification inbox or through the generated link.

Billing account membership grants billing access only. Give the person a Tenant or Pod role separately when they also need workload access.

## Account status and suspension

The billing account's status determines its limits and available platform features. A new account remains unverified until its payment method has been verified.

A suspended billing account cannot be assigned to another Tenant. Pods in every Tenant it currently pays for are paused until Brainpod lifts the suspension.

## Before removing an account

A billing account cannot be deleted while a Tenant uses it, while usage has not yet been invoiced, or while an invoice remains unsettled. Assign another eligible account to every Tenant before deleting it.

## Next steps

- [Tenants and Pod access](organizations.md): Manage organization and workload access
- [Onboarding](onboarding.md): Set up the first payment method and Pod
- [Brainpod concepts](brainpod.md): Understand Pods and revisions

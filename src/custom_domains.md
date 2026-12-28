---
order: 4
hide_menu: false
metas:
  description: "Connect custom domains to Brainpod Routes with an external CNAME or Brainpod-hosted DNS, including root domains and automatic TLS."
  keywords: ["Brainpod custom domains", "Brainpod DNS", "DNS configuration", "TLS certificate", "HTTPS", "CNAME", "apex domain"]
---
# Custom domains

Every Brainpod Route receives a unique hostname under `*.route.brainpod.io` or `*.edge.brainpod.io`, depending on its delivery mode. Add a custom domain when you want to serve the same Route through a domain you own.

Brainpod provisions and renews TLS certificates for both generated hostnames and custom domains. The Domains page shows each domain's DNS, certificate, and deployed-Route state.

## Add a domain

1. Open **Domains** in the pod.
2. Select **Add domain**.
3. Enter the domain and select the Route that should serve it.
4. For standard delivery, choose **External DNS** or **Brainpod DNS**. For an Edge Route, use the DNS records shown under **Connect to Brainpod Edge**.
5. Review the connection details and add the change to the draft.
6. Complete the DNS instructions shown on the Domains page.
7. Deploy the draft.

For a standard Route, DNS and certificate preparation can finish before deployment. For an Edge Route, DNS verification and certificate issuance start after deployment. Traffic starts after the DNS and TLS states are ready and a deployed Route contains the domain.

## Connect with external DNS

External DNS keeps the zone at your current provider. Add the CNAME target shown on the Domains page:

```text
www.example.com.  CNAME  <generated-route-hostname>.
```

Use the exact target shown on the Domains page: `*.route.brainpod.io` for standard delivery or `*.edge.brainpod.io` for Brainpod Edge. Enter only the hostname, without `https://` or a path. Remove conflicting A, AAAA, CNAME, forwarding, or redirect records at that exact name. Keep unrelated records, especially mail and verification records.

Some providers proxy CNAME traffic by default. For Edge Routes, leave DNS proxying off. At a subdomain that is not itself a DNS zone apex, use a direct CNAME rather than a flattened record. No TXT record is needed.

### Connect an Edge Route at the zone apex

At a zone apex such as `example.com`, use your provider's flattened CNAME, ALIAS, or ANAME record and point it at the assigned `*.edge.brainpod.io` hostname. Also add the Route-specific TXT record shown on the Domains page:

```text
_brainpod.example.com.  TXT  "<generated-edge-route-hostname>"
```

Use the assigned hostname as the TXT value without a trailing dot. Brainpod verifies both records: the custom domain must resolve to at least one IPv4 or IPv6 address, and every returned address must also belong to the assigned Edge hostname. Keep both records in place so Brainpod can reverify the domain after DNS changes.

Brainpod DNS does not support flattened CNAME, ALIAS, or ANAME records. If Brainpod hosts the zone, connect a subdomain with a DNS-only CNAME or move DNS to a provider that supports flattening. A DNS-only CNAME can also be added manually to a Brainpod-hosted zone for an Edge subdomain.

## Connect with Brainpod DNS

Brainpod DNS hosts the complete zone and can connect both root domains and subdomains to standard Routes. The add-domain flow scans common existing records, lets you review them, and shows the pod-specific nameservers to configure.

Because Brainpod becomes authoritative for the zone, include every record that must keep working after the delegation changes. Disable DNSSEC and let the DS record expire before switching nameservers.

See [DNS zones](resources/dns-zones.md) for the complete migration, record-management, DNSSEC, and removal workflow.

## Move a domain to another Route

A custom domain can move between Routes in one deployment:

1. Remove the domain from its current Route in the draft.
2. Add the same domain to the target Route in that draft.
3. Review both Route changes.
4. Deploy the draft once.

Brainpod transfers the domain when the new revision becomes active. You do not need to wait for the old Route to finish cleanup before assigning the domain to the target Route. The DNS record keeps pointing at the target shown on the Domains page; update it when the target changes between standard and Edge delivery.

A domain may appear on only one Route in a revision. If the deployment reports a duplicate claim, remove it from the other Route in the same draft and deploy again.

Brainpod platform domains cannot be claimed by a new Route. An existing platform domain can move only when it is already attached to a deployed Route in the same Pod and the draft removes it from that source Route. Cross-Pod moves and drafts that keep the domain on both Routes remain blocked.

## Multiple domains

A Route can contain multiple custom domains. Add and connect each domain from the Domains page. All domains use the same Route rules, including any per-rule Brainpod login requirement.

Each domain receives its own status and TLS certificate. A domain may use external DNS while another domain on the same Route uses Brainpod DNS.

## Troubleshooting

- **Waiting for DNS**: confirm the exact CNAME target or both Brainpod nameservers at the authoritative provider.
- **DNSSEC warning**: remove the parent DS record and wait for its TTL before switching to Brainpod DNS.
- **Missing mail or service records**: add the records to the DnsZone and deploy before changing nameservers.
- **Waiting for HTTPS**: confirm that the draft containing the domain is deployed. Edge certificate issuance starts only after deployment.
- **HTTPS ready, traffic waiting**: deploy the draft that contains the domain and Route.
- **External DNS at the root fails**: for an Edge Route, confirm the flattened CNAME, ALIAS, or ANAME target and the `_brainpod` TXT value shown on the Domains page. If Brainpod hosts the zone, use a subdomain for the Edge Route or move DNS to a provider that supports flattening.

## Next steps

- [DNS zones](resources/dns-zones.md): Host and manage authoritative DNS
- [Routes](resources/routes.md): Configure routing rules and access
- [Brainpod resources](resources.md): Review revisions and deployment

# tenant-netpol

Custom Cilium network policies between a Cozystack tenant and its sub-tenants.

A tenant admin declares `allow` / `deny` rules; the chart renders additive `CiliumNetworkPolicy` objects in the tenant's namespace. Every rule is hard-constrained to the tenant's own subtree (itself, its descendants, or its ancestors) using the labels the platform already sets. A rule that names anything outside the subtree (a sibling tenant, or a platform namespace like `kube-system` / `cozy-*`) fails the render, so a `deny` can never cut platform traffic.

Delivery is via a HelmRelease reconciled by Flux (privileged), so the tenant needs no RBAC on Cilium and never touches the platform-generated `tenant-*-egress` / `-ingress` policies.

## Values

| Key | Description |
| --- | --- |
| `tenantName` | Tenant namespace this set belongs to. Defaults to the release namespace. |
| `rules[].name` | Unique rule name. |
| `rules[].action` | `allow` or `deny`. |
| `rules[].direction` | `ingress` or `egress`. |
| `rules[].peer.scope` | `self`, `descendant`, or `ancestor`. |
| `rules[].peer.tenant` | Specific namespace within scope. Empty with `descendant` = any descendant; required for `ancestor`. |
| `rules[].ports[]` | Optional `{ port, protocol }` list. Empty = all ports. |

Example:

```yaml
tenantName: tenant-fintech360-crmdev
rules:
  - name: allow-to-parent-pg
    action: allow
    direction: egress
    peer: { scope: ancestor, tenant: tenant-fintech360 }
    ports: [{ port: "5432", protocol: TCP }]
  - name: deny-sibling-marketing
    action: deny
    direction: ingress
    peer: { scope: descendant, tenant: tenant-fintech360-crmdev-sub }
```

## Dev loop (cozypkg)

```bash
cozypkg show  tn -C . -n tenant-fintech360-crmdev -f my-values.yaml --plain
cozypkg apply tn -C . -n tenant-fintech360-crmdev -f my-values.yaml
cozypkg diff  tn -C . -n tenant-fintech360-crmdev -f my-values.yaml
```

## Tests

```bash
helm unittest .
```

## Marketplace

Register the chart as an `ApplicationDefinition` (see `app-definition.yaml`) so it appears in the dashboard under Networking. The `release.chartRef` must point at however the marketplace sources this chart (GitRepository + HelmChart, or OCI).

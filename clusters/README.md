# Cluster Registration

Argo CD treats each managed cluster as a `Secret` of type
`argocd.argoproj.io/cluster` in the `argocd` namespace. The ApplicationSets in
this repo select clusters by the **labels** on these secrets:

| Label        | Purpose                                                        |
| ------------ | -------------------------------------------------------------- |
| `addons`     | `enabled` → the addons ApplicationSet targets this cluster     |
| `workloads`  | `enabled` → the workloads ApplicationSet targets this cluster  |
| `env`        | `dev` \| `stg` \| `prod` → selects the workload Kustomize overlay |
| `region`     | informational (e.g. `eu-west-1`)                               |

## Registering a cluster

> The bearer token / CA below is a **placeholder**. Never commit real cluster
> credentials. In practice the secret is created out-of-band via
> `argocd cluster add <context>`, or its sensitive fields are injected by
> External Secrets / SealedSecrets. The committed files here exist purely to
> document the expected labels and connection shape.

```bash
# Preferred: let the Argo CD CLI create the secret from your kubeconfig context.
argocd cluster add prod-eu --label env=prod --label addons=enabled --label workloads=enabled
```

Once registered and labelled, the ApplicationSets automatically fan the full
addon stack and workloads onto the new cluster — no further changes to this repo.

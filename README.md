# argo-sample-gitops

GitOps repo for the Argo demo on AKS (`aks-argo-test`). Bootstrap with:

```bash
kubectl apply -f argocd/root.yaml
```

| Path | Managed by | Contents |
|---|---|---|
| `argocd/apps` | `sample-root` (app-of-apps) | `sample-app`, `sample-pipeline` Applications |
| `apps/sample-app` | `sample-app` | Rollout (canary via AGC Gateway API), Services, Gateway, HTTPRoute |
| `platform` | `sample-pipeline` | GitHub EventSource + webhook route, Sensor, WorkflowTemplate, scripts, RBAC |

Flow: push to [argo-sample-app](https://github.com/hellices/argo-sample-app) `main` → GitHub webhook →
Argo Events → Argo Workflows (`az acr build` with Workload Identity, then a GitHub App token bumps
`apps/sample-app/rollout.yaml`) → Argo CD sync → Argo Rollouts canary 20% → 50% → 100%.

Secrets are not stored here. Create them out-of-band:

- `argo-events/github-webhook-secret` (key `secret`)
- `argo-workflows/github-app` (keys `app-id`, `installation-id`, `private-key`)

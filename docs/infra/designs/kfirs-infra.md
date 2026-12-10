# Moving to kfirs/infra on cobranch.app

**Decision**: KFIRS's general infrastructure moves from GitHub to repository `kfirs/infra` on cobranch.app, a slice at a time. The first slice is root `github`: Cobranch's delivery plans and applies it from `main` of `kfirs/infra`, with its state where it is, and `arikkfir-org/infra`'s pipelines stop planning and applying it in the same step. This page covers what `infra` provisions for the move; the roots that haven't moved stay as [plan and apply](terraform-plan-apply.md) describes.

## Why

- The repositories' home is moving to Cobranch, and its delivery runs Terraform roots: a plan with changes is drift, and drift applies.
- One root at a time keeps each step small: a root has one applier at any moment, and the rest keep today's pipelines.
- `github` goes first because it reaches only GitHub and the state bucket: no private address and no allow-listed egress.

## Design

```mermaid
flowchart LR
  M["kfirs/infra, main<br/>on cobranch.app"] -->|"delivery: plan, apply"| P["Terraform pod<br/>root github"]
  P -->|"ID token of the delivery"| STS["pool cobranch-kfirs<br/>provider cobranch"]
  STS -->|"objects under github/"| B[("arikkfir-devops<br/>state and lock")]
  P -->|"reads the token"| S[("Secret Manager<br/>infra-apply-github-pat")]
  P -->|"that token"| GH["GitHub organization"]
  O["arikkfir-org/infra pipelines"] -. "gcp, keycloak, namecheap, until their slices" .-> B
```

| Piece | Value |
| --- | --- |
| Who Google trusts | One subject of organization `kfirs`'s issuer: a delivery of `kfirs/infra` to environment `production`, from `main` ([pool `cobranch-kfirs`](../terraform/gcp.md#pool-cobranch-kfirs)) |
| What it may do | Read and write objects under `github/` in bucket `arikkfir-devops`, root `github`'s state and its lock; list the bucket's object names, which Terraform's backend needs and Cloud Storage can't hold to a prefix; and read secret `infra-apply-github-pat`. Nothing else in Google Cloud |
| How the pod presents it | An `external_account` credential file in the root, whose executable source asks Cobranch for the delivery's ID token; Terraform's backend exchanges it by itself |
| Workspace | `default`, which Cobranch selects for an environment on `main`, so the state's path doesn't change |
| GitHub's token | Secret `infra-apply-github-pat`, where it is: the root reads it from Secret Manager as an ephemeral value, so it is in one place and never in the state |

## Decisions

| Decision | Why | Rejected |
| --- | --- | --- |
| The provider admits one exact subject | A job's run, a branch and another repository of the organization share the issuer; none of them may touch the state | A condition on the repository alone, which would admit its jobs' runs from any branch |
| Reading and writing stop at the `github/` prefix; listing covers the bucket | The other roots' states hold more than this identity needs, and their slices add their own grants. Listing is granted on a bucket as a whole, and shows names only | Reading the whole bucket; a state bucket of `kfirs/infra`'s own, which would move the state in the same step as the root |
| The token is read from Secret Manager by the root | It stays in one place, which the owner already renews | A copy as a secret on cobranch.app |
| The state stays in `arikkfir-devops` | Moving a root and its state at once doubles what can go wrong | A new bucket for `kfirs/infra` |

## Security and failure modes

- Whoever can change `main` of `kfirs/infra` can change the GitHub organization through this root, as whoever merges to `arikkfir-org/infra` can today. `main`'s required reviews there are the gate.
- A delivery's plan with changes is applied, and drift found on its schedule is too. A failed apply leaves the environment in error until a person syncs it.
- With cobranch.app down, nothing plans or applies the root; the owner can still apply it by hand from a clone.

## Rollout

1. This pool and grant, applied by `infra`'s own pipeline. They grant nothing until `kfirs/infra` delivers.
2. `terraform/github` and its page move to `kfirs/infra` with their history, and leave this repository's pipelines in the same step, so the root never has two appliers.
3. The first delivery's plan is expected to hold no changes.

## Open questions

1. The other roots' slices: `gcp`, `keycloak`, `namecheap`, then the platform's manifests.

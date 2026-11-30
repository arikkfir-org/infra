# cobranch.app in GCP

**Decision**: `cobranch.app`, Cobranch's hosted service, runs on the hub's cluster from Cobranch's `main`, open to anyone who signs up. This root gives it what a public installation needs from Google Cloud: the apex and `git.cobranch.app` on the public gateway's address, cert-manager's grant on zone `cobranch-app` for their certificate, and the container for its Google sign-in client's secret. It needs no bucket: the owner decided that Cobranch keeps Git data in its own PostgreSQL by default, and that no installation of ours is to use a bucket (2026-11-01). Cobranch's `main` still requires a bucket until [ENG-237](https://linear.app/arikkfir/issue/ENG-237) makes PostgreSQL the default, so `delivery` deploys `cobranch.app` only once it has. The Google client itself is the owner's to make by hand, in project `arikkfir`, since Google Cloud has no API for it ([below](#manual-steps)). What runs in the cluster, its routes and its sign-in values are `delivery`'s. Linear: [ENG-232](https://linear.app/arikkfir/issue/ENG-232).

## Design

```mermaid
flowchart LR
  subgraph dns["Cloud DNS zone cobranch-app"]
    A1["cobranch.app A"]
    A2["git.cobranch.app A"]
    CH["_acme-challenge TXT<br/>(cert-manager's, while it solves)"]
  end
  A1 --> IP["address ingress-public"]
  A2 --> IP
  IP --> T["Traefik, public entry point<br/>(delivery)"]
  CM["cert-manager/cert-manager"] -- "roles/dns.admin on the zone" --> CH
  subgraph ns["namespace cobranch-app (delivery)"]
    ES["ExternalSecret cobranch-google"]
    PG[("PostgreSQL<br/>accounts and Git data")]
  end
  OWNER["the owner, by hand"] -- "gcloud secrets versions add" --> SM[("secret<br/>cobranch-app-google-client-secret")]
  SM -- "external-secrets, secretAccessor" --> ES
  OWNER -- "OAuth client in project arikkfir" --> GO["Google sign-in"]
```

| Resource | File | Name |
| --- | --- | --- |
| Records | `dns.tf`, `google_dns_record_set.cobranch_app` | `cobranch.app` and `git.cobranch.app`, A, 300 seconds, the address `ingress-public` |
| Zone grant | `iam.tf`, `google_dns_managed_zone_iam_member.cert_manager` | `roles/dns.admin` on zone `cobranch-app` to `cert-manager/cert-manager` |
| Secret | `secrets.tf` | `cobranch-app-google-client-secret`, and the hourly crawl's keys `cobranch-app-crawl-cobranch-api-key` and `cobranch-app-crawl-kfirs-api-key`, which External Secrets reads, as it reads every non-pipeline secret |
| Project grant | `iam.tf` | `roles/monitoring.metricWriter` to `cobranch-app/cobranch-crawl`, the hourly crawl, which writes each run's findings' count |

The facts themselves, every name and grant, are in [root gcp](../terraform/gcp.md): its [Secret Manager](../terraform/gcp.md#secret-manager), [IAM](../terraform/gcp.md#iam) and [DNS](../terraform/gcp.md#dns).

## Monitoring

Cobranch's metrics reach Cloud Monitoring through Managed Service for Prometheus, which the cluster runs ([GKE](../terraform/gcp.md)); `delivery` has it scrape `cobranch.app`'s servers and charts them in Grafana ([hosting cobranch.app](../../delivery/designs/cobranch-app.md)). This root adds the alerts on the ones that matter, as Cloud Monitoring alert policies whose PromQL reads those series and which email the owner: they keep working while Grafana or the cluster's own components are down, and need no mail server or webhook ([ENG-235](https://linear.app/arikkfir/issue/ENG-235)).

```mermaid
flowchart LR
  S["cobranch.app's servers<br/>(delivery)"] -- "scraped by<br/>Managed Service for Prometheus" --> CM[("Cloud Monitoring<br/>project arikkfir")]
  P["alert policies<br/>PromQL, each minute"] -- "read" --> CM
  P -- "open and close incidents" --> E["email channel<br/>the owner"]
  G["Grafana dashboard Cobranch<br/>(delivery)"] -- "read" --> CM
```

| Alert | Fires when | Over at least | For |
| --- | --- | --- | --- |
| Console pages slow | The 95th percentile of a page's views, moves inside the Console, is over 3 seconds | 10 views of that page | 15 minutes |
| Server errors | Over 5% of a server's answers are 5xx | 20 answers of that server | 10 minutes |
| APIs slow | The 95th percentile of the REST or GraphQL server's answers is over 2 seconds | 20 answers of that server | 15 minutes |
| Throwaway repositories slow | The 95th percentile of the Git server's throwaway repositories takes over 2 seconds to build | 10 builds | 15 minutes |
| Pack cache missing | Under half the packs throwaway repositories link are in the cache | 20 lookups | 30 minutes |
| Mirror failing | A repository's mirror fails its syncs, so its remote falls behind | | 15 minutes |
| Mirror protection broken | A mirror's remote is no longer kept read-only, or its host refuses the protection | | at once |
| Visitors limited | The REST server refuses visitors over 30 requests a minute with 429; GraphQL's refusals, `RATE_LIMITED` in a 200, don't count ([public access](../../delivery/designs/cobranch-app.md#public-access)) | | 10 minutes |
| Requests surge | The REST and GraphQL servers together answer over 3000 requests a minute, twice their busiest 15 minutes of the week before public access | | 15 minutes |
| Metrics gone | No server of `cobranch.app` has been scraped | | 15 minutes |

A ratio or percentile fires only over enough samples in its window: `cobranch.app` is quiet, and without that floor one slow view or one failed request would email the owner. Visitors' reads carry no mark of their own in the metrics: the 429s are theirs alone, since members are never limited, and their errors count in Server errors with everyone's; GraphQL refuses an operation past a visitor's allowance with a 200 whose error says `RATE_LIMITED`, so only the REST server's 429s show. Each alert's email says what it measured and where to look next. The channel and the policies are listed in [root gcp](../terraform/gcp.md#monitoring).

Alert policies and notification channels are new to this root, so the pipelines need roles for them first ([IAM](../terraform/gcp.md#iam)): `roles/monitoring.alertPolicyViewer` and `roles/monitoring.notificationChannelViewer` for `ci-infra-plan`, which reads them on every plan and nothing else of Cloud Monitoring, and `roles/monitoring.alertPolicyEditor` and `roles/monitoring.notificationChannelEditor` for `ci-infra-apply`. Those grants change the pipelines' own roles, so the owner applies them by hand, in a pull request of their own, before the one that adds the policies.

## Manual steps

Google Cloud makes the OAuth clients that Google sign-in uses only in its console, so the owner makes `cobranch.app`'s by hand, once, in project `arikkfir`, beside the hub's own Google client. People signing in see that project's consent screen.

1. In project `arikkfir`, open Google Auth Platform. Under **Branding**, add `cobranch.app` to the authorized domains.
2. Under **Audience**, check that the user type is External and the publishing status is In production: an app in Testing admits only its listed test users. Its only scopes, `openid`, `email` and `profile`, need no review by Google.
3. Under **Clients**, create a Web application client named `cobranch.app` with authorized redirect URI `https://cobranch.app/auth/callback`.
4. Add the client's secret: `gcloud secrets versions add cobranch-app-google-client-secret --project arikkfir --data-file=-`, then paste it and press Ctrl-D. The client ID is not secret: it goes into `delivery`'s values for `cobranch.app`.

The hourly crawl lists what it asks visitors for with a read-only API key of each organization it covers, which only `cobranch.app` itself can make. Once this repository has created their containers:

1. In `cobranch.app`, in each of the organizations `cobranch` and `kfirs`: Settings, Roles, a custom role with only See the organization, Read the organization, Read code, Read issues and Read artifacts (`org.view`, `org.read`, `repo.read`, `issues.read`, `artifacts.read`); then Settings, API keys, a key with that role and Expiry "Never expires", since it only reads and nobody renews it on a schedule. Copy its secret.
2. Add each: `gcloud secrets versions add cobranch-app-crawl-cobranch-api-key --project arikkfir --data-file=-` and `gcloud secrets versions add cobranch-app-crawl-kfirs-api-key --project arikkfir --data-file=-`, pasting the secret and pressing Ctrl-D.

To rotate a key, make it a new secret, add that as a new version, and revoke the old secret once the next run has passed. A key that stops reading fails the crawl's run, rather than leaving it to ask nothing.

If Google asks to verify a domain, its TXT record goes into that domain's zone through this repository: `cobranch-app` for `cobranch.app`, `cobranch-dev` for `cobranch.dev`.

## Decisions

| Decision | Why | Rejected |
| --- | --- | --- |
| Both names on the public gateway | Anyone signs up and signs in to `cobranch.app`, and Git clients can't pass the hub's sign-in, whose cookie covers `kfirs.com` only anyway | The protected gateway |
| `git.cobranch.app`, a name of its own | The Console owns every path of the apex; Git's paths (`/<organization>/<repository>.git`) can't be told apart from the Console's by prefix | Git under a path of the apex, such as `/git` |
| No bucket | Cobranch's default, from [ENG-237](https://linear.app/arikkfir/issue/ENG-237) on, keeps Git data in its PostgreSQL; a bucket stays a supported option of the product, which no installation of ours is to use (owner, 2026-11-01) | Bucket `arikkfir-cobranch-app`, which this root made first and removed before anything used it |
| No backups yet | The owner's call at launch (2026-11-01): the database's volume is its only copy | A nightly `pg_dump` to a bucket the dump could only add to; Backup for GKE |
| The Google client in project `arikkfir`, made by hand | Google offers no API for OAuth clients; the owner chose the hub's project over one of Cobranch's own (2026-11-01) | A project of its own, whose consent screen would name Cobranch |

## Security and failure modes

- **The client's secret** never enters Git or Terraform's state: the owner adds it to the container, and only External Secrets reads it. A leaked secret lets someone run a sign-in as `cobranch.app` only to its registered redirect URI; the owner rotates it in the Cloud console and adds a new version.
- **Losing the database's volume** loses every user's data, Git repositories included: nothing backs it up yet.
- **The crawl's keys** read, and change nothing, and never expire: a leaked key reads what its role reads in its organization, until the owner deletes it in that organization's Settings. Only External Secrets reads their containers.

## Rollout

1. [infra#105](https://github.com/arikkfir-org/infra/pull/105), applied by pipeline `apply` on merge: the records, the grant, the secret's container, and two buckets.
2. This repository's next pull request removes both buckets and their grants, before anything used them: Git data lives in the database, and the owner chose no backups yet.
3. Cobranch: PostgreSQL becomes the default for Git data, and the chart's `blob.url` optional ([ENG-237](https://linear.app/arikkfir/issue/ENG-237)). Until then `cobranch.app` can't start without a bucket.
4. The owner makes the Google client and adds its secret ([above](#manual-steps)).
5. `delivery`: `cobranch.app`'s environment, once ENG-237 is on Cobranch's `main`.
6. `delivery` takes the demo down, its data with it ([delivery#112](https://github.com/arikkfir-org/delivery/pull/112)); then this repository removes what only the demo used ([infra#107](https://github.com/arikkfir-org/infra/pull/107), [below](#the-demos-removal)).
7. This repository deletes bucket `arikkfir-cobranch`, emptied, and secret `keycloak-cobranch-client-secret`, once the previous step is applied ([infra#109](https://github.com/arikkfir-org/infra/pull/109)). That closes [ENG-232](https://linear.app/arikkfir/issue/ENG-232).
8. Monitoring ([ENG-235](https://linear.app/arikkfir/issue/ENG-235)): the pipelines' Cloud Monitoring roles ([infra#108](https://github.com/arikkfir-org/infra/pull/108)), which the owner applies by hand with `make terraform gcp` before merging them; then the email channel and the alert policies, applied by pipeline `apply` on merge, once `delivery` scrapes `cobranch.app` ([delivery#113](https://github.com/arikkfir-org/delivery/pull/113)).
9. Public access's hourly crawl ([ENG-345](https://linear.app/arikkfir/issue/ENG-345)): the keys' containers and the crawl's grant to write its findings' count ([infra#122](https://github.com/arikkfir-org/infra/pull/122)), applied by pipeline `apply` on merge; then the owner adds the keys ([above](#manual-steps)); then `delivery`'s CronJob `cobranch-app/cobranch-crawl`, which reads them and writes the count; then, once the count is in Cloud Monitoring, this repository's alert on it.

## The demo's removal

`cobranch.app` replaced Cobranch's demo at `cobranch.dev.kfirs.com` ([hosting Cobranch's demo](../../delivery/designs/cobranch.md)), and the owner took the demo down, its data with it, once `cobranch.app` answered and their first push to it worked (2026-11-02). What only the demo used goes in two changes, after `delivery`'s, so that no route is left pointing at a missing host:

```mermaid
flowchart LR
  D["delivery#112:<br/>Application and namespace cobranch gone"] --> S1["step 1 (this root):<br/>records cobranch.dev, git.cobranch.dev;<br/>client cobranch and its secret's version;<br/>cobranch-server's grant;<br/>bucket arikkfir-cobranch force_destroy"]
  S1 --> S2["step 2:<br/>bucket arikkfir-cobranch, emptied;<br/>secret keycloak-cobranch-client-secret"]
```

| Removed | Root | Step |
| --- | --- | --- |
| Records `cobranch.dev` and `git.cobranch.dev` under `kfirs.com`; the previews keep `*.cobranch.dev` and `*.git.cobranch.dev` | `gcp` | 1 |
| Keycloak client `cobranch` and the version of its secret it wrote | `keycloak` | 1 |
| `cobranch/cobranch-server`'s `roles/storage.objectUser` on the bucket | `gcp` | 1 |
| Bucket `arikkfir-cobranch`, which still holds the demo's Git packs | `gcp` | 2 |
| Secret `keycloak-cobranch-client-secret`, with External Secrets' grant on it | `gcp` | 2 |

| Decision | Why | Rejected |
| --- | --- | --- |
| Two steps for the bucket | Terraform deletes a bucket with objects only when `force_destroy` is already true in its state, so the flag is applied first | One change, which fails at the bucket and leaves the apply half done; emptying it by hand |
| The secret after the client | Pipeline `apply` runs `keycloak` after `gcp`, so deleting the secret in the same change would leave `keycloak` destroying a version of a secret already gone | Deleting both at once |

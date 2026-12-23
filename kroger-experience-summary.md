# Kroger — Work Summary

**Ethan Skowronski** · Software Engineering Co-op · August 2025 – December 2026

A personal record of what I worked on at Kroger, written so I can refer back to it later.
It describes problems, approaches and outcomes in general engineering terms. It deliberately
names teams and internal platforms, but contains no credentials, identifiers, hostnames,
resource names, ticket numbers or internal links. See "Scope and omissions" at the end.

---

## Timeline

| Period | Role / team | Focus |
| --- | --- | --- |
| Aug – Dec 2025 | Software Developer Co-op, StoreF1 order services | Backend services, RKE2 migration, observability, API gateway |
| May – Aug 2026 | Software Engineer Co-op, Loki (order promising) | First data pipeline on an existing Databricks workspace |
| Sept – Dec 2026 | Software Engineer Co-op, Loki + Decepticons (scheduling and capicity) | Built Decepticons' Databricks workspaces from scratch and its pipeline; documentation and handover for both teams |

---

## Co-op 1 — Backend and platform engineering (Aug – Dec 2025)

Worked on the StoreF1 team of order-fulfillment microservices — the Instacart integration (ICA and
the ICC callback), Courier, Barcode, MODFS and refunds. Java / Spring Boot, containerized,
deployed to Kubernetes through Harness.

### Kubernetes migration
- Configured and deployed the Barcode API and its backing service to a new production Kubernetes
  cluster as part of the platform-wide RKE2 migration.
- Built the deployment pipeline configuration for the new production environment and worked
  through secret management for the migrated services.
- Audited 30+ unused secrets across source control, the cluster manager and the artifact
  repository, removing credentials that no longer had an owner.

### Container hardening
- Reviewed and cleaned up Dockerfiles across ICA, FA, RA OEM EPP and Courier/Barcode. The
  driver was a JVM flag that
  suppressed stack traces after repeated exceptions — a small performance win that cost us
  debuggability, so we turned it off.
- Re-evaluated every JVM command-line option in those images, moved tuning options into
  environment-level overrides instead of baking them into the image, and switched images from a
  full JDK to a JRE base to reduce image size and attack surface.

### Observability
- Built production dashboards in an APM platform using its query language, giving the team an
  at-a-glance view of traffic, latency and error trends across MODFS, Instacart, Courier,
  Barcode and refund traffic.
- The goal was outage triage: during an incident, see immediately whether traffic is flowing
  through each service's main operations. Modelled on a sibling team's dashboard so it would
  feel familiar.
- Estimated ~30% reduction in issue triage time.

### APIs and integration
- Created an OAuth2 client registration for Courier Core to call Location Services, following
  the existing pattern of encrypting credentials at rest in config.
- Removed the retired ICMPv1 route for the Instacart callback (ICC) from the API gateway and
  updated the corresponding public API documentation.
- Built a Postman collection against a WireMock admin journal so the team could inspect the
  exact payloads ICA was sending to Instacart during testing, replacing a different
  ad-hoc approach each time the question came up.

**Technologies:** Java, Spring Boot, Docker, Kubernetes, Helm, CD pipelines, GitHub Actions,
OAuth2, WireMock, Postman, APM tooling and its query language.

---

## Co-op 2, part 1 — Loki: first data pipeline (May – Aug 2026)

Joined Loki (order promising), which already had a Databricks workspace provisioned and run by
the DMP/DaaS platform team. The task was to build their order-promising analytics pipeline.
This was my introduction to Databricks: I was using a workspace, not building one.

### What I built
- **Bronze ingestion.** Started with batch ingestion of promise and quote events into bronze
  tables, then reworked it into a single raw landing table fed by streaming ingestion from
  DESP, Kroger's event streaming platform (Kafka-protocol Event Hubs plus an Avro schema
  registry). Order of magnitude: millions of events per day.
- **Watermark-based incremental loading.** Half-open time windows (inclusive start, exclusive
  end) so that reruns are idempotent, backfills are safe, and no records fall between windows.
  Parameterized so the same job can do an incremental run, an ad-hoc backfill for a specific
  range, or a full bootstrap.
- **Silver layer.** Fanned the single landing table out into conformed silver tables (quotes,
  promises, options, similar events), exploding nested event structures into queryable columns.
- **Retention.** A scheduled cleanup job covering landing and silver, consolidated from
  several per-table jobs into one.
- **Analytics enablement.** Notebooks reproducing the queries the team was running manually
  through an API client, as the groundwork for natural-language querying over the tables.
- **Infrastructure as code.** Everything defined in a Databricks Asset Bundle: jobs, schedules,
  clusters and permissions, deployed per environment rather than clicked together in the UI.

### Performance investigation
Queries that took ~5 seconds in the warehouse returned in ~50 ms through the service API.
I profiled it and found a 25 MB table stored as a single data file — the cost was the cold
read from blob storage, not the query. No amount of rewriting the SQL would change that, so
the conclusion was that the fix had to be a different storage layer. That ruled out a class of
optimization work before anyone spent time on it, and pointed at an OLTP-backed option for
low-latency lookups.

I also applied liquid clustering instead of the partitioning the ticket originally asked for,
since the tables were small enough that static partitions would have hurt.

### Later work on Loki (Nov – Dec 2026)
- Moved bundle deployments from per-user workspace paths to a shared team path, so that
  whoever deploys updates the same jobs rather than creating duplicates. Learned the access
  tradeoff: a world-writable shared folder needs an explicit permission declaration.
- Transferred job ownership before leaving, and planned the move from person-owned jobs to a
  service-principal identity.

---

## Co-op 2, part 2 — Decepticons: building Databricks workspaces from scratch (Sept – Dec 2026)

Decepticons (Schedule & Capacity) had no workspace at all. I owned the build end to end, across four
infrastructure repositories, for both a stage and a production environment. This is the work
I'd point to first.

### Planning
- Broke the onboarding into ~25 tickets covering access, networking, storage, governance,
  compute, local tooling, ingestion, quality and analytics.
- Inventoried what already existed: a storage account and a private endpoint, and nothing else
  — no workspace, no access connector, no role assignments, no catalog wiring.
- The plan then changed three times: borrow another team's workspace → hand-build one without
  DIEM → build our own using the DIEM Terraform module. The third
  plan was correct, and the second only happened because I accepted "that's about two months
  away" without asking which specific piece was unavailable. It was a convenience CLI command;
  the Terraform module was usable that day.

### Infrastructure (Terraform)
- Provisioned stage and production Azure Databricks workspaces using the DIEM Terraform module
  (DIEM being Kroger's internal Databricks framework and environment module, maintained by a
  central data engineering team),
  including VNet-injected networking, ADLS Gen2 storage, clusters and a serverless SQL warehouse.
- Everything ran through CI, because people only hold read access on the resource groups —
  the pipeline identity is the only one that can apply.
- **Bootstrap problem:** the Databricks Terraform provider is configured with the workspace URL,
  which doesn't exist until the workspace does, so a first apply can't resolve its own provider.
  Solved with a one-time workflow that applies only the workspace with a targeted apply, then
  hands over to the normal pipeline. A code review caught that it would silently target the
  wrong branch, so it takes the source ref explicitly and fails loudly if the config isn't there.
- **CI authentication:** the runners had no Azure CLI, and installing it hit a TLS-interception
  failure behind the corporate proxy. Rather than patch the CLI's trust store, I dropped it —
  the Databricks provider supports Azure OIDC natively and uses the system trust store.
- **An irreversible change:** renaming the workspace turned out to be a force-new field, so the
  apply destroyed and recreated it with a new ID, leaving a dozen resources in state pointing at
  a workspace that no longer existed. Cleaned up with targeted state removals. Nothing had been
  built inside yet, so nothing was lost — but it's why I now check force-new before renaming.

### Identity, access and governance
- Created federated service principals (OIDC, no stored secrets for CI) for deployment, and
  split out a second principal whose only job is reading from the event platform. The original
  single principal deployed code, wrote to storage *and* held data-source credentials, and it had
  a pull-request credential — meaning anyone who could open a PR could act as it.
- Unity Catalog: metastore assignment, external locations and storage credentials, schemas, and
  grants to synced identity groups.
- Key Vault-backed secret scopes so that jobs resolve secrets at runtime and rotation flows
  through automatically, with no credentials in code or in job definitions.
- Learned the identity model the hard way — most of my errors were the wrong identity rather
  than a missing permission:
  - The catalog's access connector is a different identity from the service principal; each
    needs its own storage grant.
  - Workspace admin is not account admin.
  - Cloud control-plane roles grant no access to the data itself.
  - Role assignments need an object ID; an application ID produces an assignment that silently
    resolves to nothing.
  - A single-user cluster must name the same identity the job runs as.

### Networking and storage
- Creating a table failed with an authorization error that was actually a firewall. The
  schemas' storage had public network access disabled, so no compute could reach it.
- Fix: public access on, firewall default deny, and an allow-list of 19 subnets — existing
  consumers, the workspace's own subnets for classic compute, and the platform's serverless
  worker subnets. The firewall rule set is replaced wholesale on each apply, so omitting an
  existing entry silently revokes it.
- Network Engineering's answer to the subnet request was to build an isolated VNet with no route
  back to the corporate network, which the Terraform module already does by default. The
  detailed subnet request I'd prepared became unnecessary.

### Streaming ingestion
Connected the workspace to DESP (Kafka-protocol Event Hubs with an Avro schema registry) through
the DIEM framework library.

- **A dependency that wouldn't install.** I tried three fixes — the wrong package name, a
  version pin copied from a working team, and a theory about blocked internet egress — before
  running one diagnostic notebook on the *same cluster type that was failing*. Every network
  path was fine; the artifact repository returned 401. The credential had expired a year after
  it was issued. Lesson: test in the environment that's failing, and stop applying fixes you
  can't confirm.
- **Docs described a newer version than the one installed.** A config key had been renamed
  between releases, so the documented example raised a key error. Downloading the actual
  package and reading its source gave the real set of required keys and ended a one-error-per-run
  loop.
- **A green run with zero rows.** New streams default to reading from the end of the topic,
  so the first run on a fresh checkpoint legitimately reads nothing. Inspecting the stream's
  stored offsets showed what had happened.
- **Data that looked like garbage** was the raw Avro bytes, which are retained by design; the
  decoded event lives in a separate struct column.
- **Null rows across the board.** Several event types share one topic, and the framework decodes
  everything against one schema, so non-matching messages decode to all-null structs. I read the
  schema ID out of the message header bytes to identify what was actually on the topic — which
  showed that two of the five event types we'd planned for didn't exist. Bronze went from five
  tables to three, and foreign messages are now filtered at ingestion by schema ID rather than by
  checking for nulls (a null check would also drop a genuinely malformed message of our own type).
- Added job-level parameters for start and end timestamps to support bounded backfills, having
  learned that checkpoints take precedence over start options — changing where a stream starts
  does nothing unless the checkpoint is cleared.

### Retention job — and the incident
Built a weekly retention job: keep a week in stage, a month in production, then vacuum.

The first rule deleted everything older than "now minus seven days". The dev table hadn't been
fed since the previous week, so a dry run reported it would delete 100% of rows. I ran it anyway
and it deleted all 2.6 million. Time travel meant it was recoverable, and this was dev — but the
rule was wrong, not just unlucky. **On a table that has stopped being fed, a time-based retention
rule is a countdown to empty.**

Rewritten so the cutoff anchors on each table's newest row rather than the current time, which
means the newest data always survives and a table with less than a window's worth of data loses
nothing. Destructive options are job parameters rather than config values, so a deployment can't
turn them on, and the job ignores them entirely on scheduled runs — they only apply when a person
triggers a run deliberately. A separate manual notebook requires typing a confirmation string
for anything outside dev.

### Production rollout
Planned production from what stage had taught me, as twelve tickets each naming its repository,
and executed them in about a week. Stage's infrastructure had taken roughly a month. The
difference was entirely that the unknowns were now known — including starting on the platform's
own storage accounts, which avoided the firewall problem completely.

### Silver layer and analytics
- Three silver tables, one per bronze table, flattening nested event structures. Rows merge on
  stream partition and offset, so a retried run can't duplicate them.
- Column-level documentation generated from the event platform's published field definitions.
- Drafted a Genie agent system prompt over the three tables, grounded in
  what the actual data looked like rather than what the schema implied.

### Documentation and handover
- Wrote Decepticons' Databricks handbook in Confluence: architecture and environments, local setup,
  authentication, compute, ingestion, bundles and jobs, troubleshooting, and a state-and-open-items
  handoff page. Written for someone who had never used Databricks.
- Produced the equivalent handbook for Loki, plus a plan for migrating Loki off the DMP-managed
  workspace and onto DIEM.
- Wrote up the learning process itself — which documentation applied, which didn't, and why —
  because working that out was the most time-consuming part and the least written down.
- Handover detail worth remembering: one configuration value that looked like an owner's email
  address was also used to build the stream's checkpoint path. Changing it during handover would
  have silently restarted every stream from cold and duplicated a week of data. Split it into two
  values and documented why the old name is still there.

---

## Technologies

**Data & analytics:** Azure Databricks, Unity Catalog, Delta Lake, Apache Spark (incl. Structured
Streaming), Databricks Asset Bundles, SQL warehouses, Kafka / Event Hubs, Avro and schema
registries, medallion architecture, liquid clustering, time travel and vacuum

**Infrastructure:** Terraform, Azure (ADLS Gen2, Key Vault, Entra ID, VNets, RBAC), Kubernetes,
Docker, Helm, GitHub Actions, OIDC federation, OAuth2 / M2M auth, secret scopes and rotation

**Languages & frameworks:** Python, SQL, Java, Spring Boot, C#, .NET, PySpark

**Tooling:** Git, Jira, Confluence, Postman, WireMock, APM and log query languages, JFrog
Artifactory, AI coding assistants used as a research and diagnostic tool across large unfamiliar
codebases

---

## What I'd carry forward

1. **Ask what specifically is blocked.** I re-planned a project twice around "not available
   yet" that turned out to apply to one convenience command.
2. **Diagnose in the failing environment.** Three guesses cost more than the one diagnostic run
   that settled it.
3. **Read the installed code, not the documentation,** when they disagree. Config keys and APIs
   move between versions; the artifact on disk is the truth.
4. **Silent failures cost the most.** Grants to groups that don't exist, a stream reading from
   the wrong end of a topic, permissive decoding that produces nulls, a missing catalog
   assignment — all of them report success. Verify the effect, not the exit code.
5. **Know which identity is acting.** Deploy identity, run-as identity, storage connector,
   person. Most "permission" errors were the wrong one of these, or a firewall.
6. **Check what's irreversible before applying.** Renaming a force-new field rebuilds the
   resource.
7. **A rule that behaves correctly on live data can be destructive on stale data.** Anchor
   retention logic to the data, not the clock.
8. **Write it down while it's fresh.** The dead ends are the expensive knowledge and the first
   thing to be forgotten once something works.

---

## Scope and omissions

Written in December 2026 from my own commit history, tickets and working notes.

Deliberately excluded: credentials and tokens of any kind; subscription, tenant, workspace,
object and application identifiers; hostnames and internal URLs; resource, catalog, service
principal, group and vault names; ticket keys, repository names and internal documentation
links. Volume figures are rounded.

Team and platform codenames (Loki, Decepticons, DESP, DIEM, StoreF1 and the service names) are kept
on purpose, as memory anchors. They identify *what* I worked on, not how anything is configured
or how to reach it. Strip them if this is ever shared outside a conversation where that context
already exists.

Anything here that is specific to Kroger's environment is described at a level that is public
knowledge about the underlying products (Azure, Databricks, Terraform, Kubernetes). If I ever
reuse this in writing or an interview, the same rule applies: the problem and the approach
travel; the configuration does not.

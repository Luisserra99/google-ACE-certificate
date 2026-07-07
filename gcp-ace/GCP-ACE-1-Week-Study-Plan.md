# Orchestrator Briefing: Mission Overview

Welcome to your intensive 1-week preparation program for the **Google Cloud Associate Cloud Engineer (ACE)** certification. This document was assembled by a master orchestrator coordinating five specialized Sub-Agents, one per official exam domain. Each Sub-Agent produced an exhaustive deep-dive module: core concepts and architecture, hands-on `gcloud`/`gsutil`/`bq`/`kubectl` command drills, common exam pitfalls, and official documentation references.

## The Exam at a Glance

| Attribute | Detail |
|---|---|
| Exam name | Associate Cloud Engineer (ACE) |
| Length | 2 hours |
| Questions | 50-60 multiple choice and multiple select |
| Cost | USD 125 (plus tax where applicable) |
| Delivery | Online-proctored or onsite at a test center (Kryterion Webassessor) |
| Prerequisites | None (Google recommends 6+ months hands-on GCP experience) |
| Validity | 3 years |
| Passing score | Not published; commonly estimated around 70% |
| Registration | webassessor.com/googlecloud |

The ACE exam tests whether you can **deploy applications, monitor operations, and manage enterprise solutions** on Google Cloud using both the Cloud Console and the command line. It is a *practitioner* exam: expect questions of the form "Which command...", "What is the most cost-effective...", "Following Google-recommended best practices, how should you...".

## Official Exam Domains and Weights

| # | Domain | Approx. Weight | Sub-Agent |
|---|---|---|---|
| 1 | Setting up a cloud solution environment | ~17.5% | Setup & Configuration Specialist |
| 2 | Planning and configuring a cloud solution | ~17.5% | Planning & Architecture Specialist |
| 3 | Deploying and implementing a cloud solution | ~25% | Deployment & Implementation Specialist |
| 4 | Ensuring successful operation of a cloud solution | ~20% | Operations & Monitoring Specialist |
| 5 | Configuring access and security | ~20% | IAM & Security Specialist |

Domain 3 (Deployment) carries the most weight and is the most command-heavy; Domains 4 and 5 together are 40% of the exam. Plan your energy accordingly.

## How This Week Works

Three rules drive this plan:

1. **Hands-on beats reading.** Every day includes lab time. Create a free-tier project (new accounts get $300 in credits for 90 days) and type every command in this document at least once. The exam repeatedly tests exact command syntax and console navigation paths.
2. **Question volume builds pattern recognition.** ACE questions recycle a finite set of decision patterns (storage class selection, load balancer selection, IAM role selection, compute service selection). Daily practice questions train you to spot them in seconds.
3. **Spaced review.** Each day starts with a 30-minute review of the previous day's pitfalls list. Day 7 is a full-length timed mock plus targeted remediation.

Assume **6-8 focused hours per day**. If you have less time, protect the lab blocks and the Day 7 mock above all else.

## The 1-Week Schedule

| Day | Focus | Morning (3-4h) | Afternoon (2-3h) | Evening (1h) |
|---|---|---|---|---|
| 1 | Domain 1: Setup & Configuration | Resource hierarchy, projects, billing accounts, budgets, quotas, enabling APIs | Lab: install Cloud SDK, `gcloud init`, configurations, Cloud Shell tour, create project + link billing + budget alert | 20 practice questions (Domain 1) |
| 2 | Domain 2: Planning & Architecture | Compute service chooser, machine families, Spot VMs, storage classes, database chooser | Lab: Pricing Calculator estimates; compare GCE vs Cloud Run vs GKE for a sample app; VPC/subnet planning exercise | 20 practice questions (Domain 2) |
| 3 | Domain 3a: Compute Deployment | GCE instances, instance templates, MIGs, autoscaling, autohealing; GKE Autopilot vs Standard | Lab: deploy a MIG behind a global HTTP(S) load balancer; create a GKE cluster, deploy + expose + scale an app with kubectl | 20 practice questions (Domain 3) |
| 4 | Domain 3b: Serverless, Data & Networking Deployment | Cloud Run, Cloud Run functions, Cloud SQL, BigQuery, Pub/Sub, Cloud Storage; VPC, firewall rules, load balancer anatomy | Lab: `gcloud run deploy` with traffic splitting; `bq` and Pub/Sub drills; build a custom VPC with firewall rules and Cloud NAT | 20 practice questions (Domain 3) |
| 5 | Domain 4: Operations & Monitoring | VM lifecycle, snapshots, disk ops, GKE ops, lifecycle policies, Storage Transfer; Cloud Monitoring, Logging, sinks, audit logs | Lab: install Ops Agent, build a dashboard, create an alert + uptime check; create a log sink to BigQuery; lifecycle policy on a bucket | 20 practice questions (Domain 4) |
| 6 | Domain 5: IAM & Security | IAM roles model, service accounts, scopes vs roles, impersonation, Workload Identity, audit logs, KMS/Secret Manager basics | Lab: custom role, service account with least privilege, `gcloud projects add-iam-policy-binding` drills, Policy Troubleshooter | 20 practice questions (Domain 5) |
| 7 | Full Rehearsal | Official sample questions + full 50-question timed mock (2h) | Review every wrong answer back to the relevant module section; re-read all five "Common Exam Pitfalls" lists | Light review of command cheat sheet; rest |

## Study Assets to Register (Day 0 / Day 1)

- **Official exam guide**: cloud.google.com/learn/certification/cloud-engineer (click "Exam guide" for the detailed outline; keyword: "Associate Cloud Engineer exam guide")
- **Official sample questions**: linked from the same certification page (Google Forms quiz; ~20 questions)
- **Google Cloud Skills Boost**: "Cloud Engineer Learning Path" (cloudskillsboost.google) — use the hands-on labs if you do not want to burn personal credits
- **Free tier / $300 credits**: cloud.google.com/free
- **Documentation home**: cloud.google.com/docs — the exam rewards people who know where things live in the docs

The five Sub-Agent modules follow. Work through them in day order, and treat every command block as a lab exercise, not just reading material.
# Sub-Agent 1 — Setup & Configuration Specialist (Domain 1, ~17.5%)

**Mission**: Master everything about setting up a cloud environment: projects and the resource hierarchy, billing, quotas, enabling APIs, and the Cloud SDK/CLI. This is Day 1 material and it underpins every other domain.

## 1.1 Core Concepts & Architecture

### The Resource Hierarchy

Google Cloud resources are organized in a strict tree:

```
Organization (example.com)
└── Folders (e.g., "Engineering", "Finance"; can be nested)
    └── Projects (the base unit of usage, billing, APIs, IAM)
        └── Resources (VMs, buckets, datasets, clusters, ...)
```

- **Organization**: the root node, tied to a Cloud Identity or Google Workspace domain. Personal Gmail accounts have **no organization** — projects float on their own.
- **Folders**: optional grouping (departments, teams, environments). Require an organization. Can be nested up to 10 levels.
- **Project**: the fundamental container. Every resource belongs to exactly one project. APIs are enabled per project; billing is linked per project; IAM policies attach at every level and **inherit downward**.

Every project has **three identifiers** — a classic exam item:

| Identifier | Example | Mutable? | Unique? | Set by |
|---|---|---|---|---|
| Project name | `My Web App` | Yes, anytime | No | You |
| Project ID | `my-web-app-2941` | **Never** (immutable after creation) | Globally unique, can never be reused even after deletion | You (at creation only) |
| Project number | `837261504927` | Never | Globally unique | Google |

Commands and APIs almost always use the **project ID**. When a project is deleted it enters a ~30-day pending-deletion state during which it can be restored (`gcloud projects undelete`), but the ID remains reserved forever.

### Billing Accounts

- A **billing account** pays for one or more projects; a project is linked to at most one billing account. Unlinked projects can only use free services.
- Two types: **self-serve** (credit card, online) and **invoiced** (offline, for larger customers, requires approval).
- A billing account belongs to the organization level and can pay for projects in *different* organizations.
- **Cloud Billing IAM roles** (memorize these — heavily tested):

| Role | What it allows |
|---|---|
| Billing Account Creator | Create new self-serve billing accounts (org level) |
| Billing Account Administrator | Full management of a billing account: link/unlink projects, set budgets, manage users, view spend |
| Billing Account User | **Link projects to the billing account** — nothing else. Typically paired with Project Creator |
| Billing Account Viewer | View spend/cost information only (great for finance auditors) |
| Project Billing Manager | Link/unlink *a project* to a billing account without seeing costs (project-level counterpart) |

Classic exam scenario: "A developer must create new projects that are billed to the company account, with least privilege." Answer: grant **Project Creator** (on the org/folder) plus **Billing Account User** (on the billing account).

### Budgets, Alerts, and Cost Visibility

- **Budgets** are set per billing account, and can be scoped to specific projects, services, or labels. Default alert thresholds: **50%, 90%, 100%** of the budget (customizable; can also alert on *forecasted* spend).
- Alerts email **Billing Account Administrators and Users** by default; you can add Cloud Monitoring notification channels and a **Pub/Sub topic** for programmatic responses.
- **A budget never stops spending by itself.** To hard-cap spend you must wire the Pub/Sub notification to something (e.g., a Cloud Run function that disables billing on the project). Exam trap: "set a budget so spending stops at $500" is wrong by itself.
- **Billing export to BigQuery**: enabled per billing account (Billing console → Billing export). Exports detailed usage, cost, and pricing data continuously. It is **not retroactive** — data flows only from the moment you enable it. This is Google's recommended way to analyze costs (query with SQL, visualize with Looker Studio). There is no CSV/file export of the detailed feed anymore; the exam expects "export to BigQuery".
- **Cost breakdown / Reports** pages in the console give quick visual analysis without BigQuery.

### Quotas

- Two kinds: **rate quotas** (e.g., API requests per 100 seconds — reset over time) and **allocation quotas** (e.g., number of VMs, CPUs per region — persist until you release the resource).
- View and request increases in **IAM & Admin → Quotas** (or "Quotas & System Limits"). Increases require the `serviceusage.quotas.update` permission (roles: Owner, Editor, or Quota Administrator) and can take 24-48h for approval — you cannot "just raise" quotas instantly.
- Common exam scenario: a MIG fails to scale or a deployment fails with a quota error → check the Quotas page, request an increase for that specific resource in that specific region.

### Enabling APIs

Every service's API must be enabled **per project** before use (some like Compute Engine are enabled when first used via console). Fresh projects have very few APIs enabled.

### Cloud SDK, gcloud CLI, and Cloud Shell

- The **Google Cloud CLI** (`gcloud`) plus `gsutil` (Cloud Storage), `bq` (BigQuery), and `kubectl` (installed as a component) form your toolbox. Newer syntax: `gcloud storage` replaces most `gsutil` use — know both.
- **gcloud command anatomy**: `gcloud [GROUP] [SUBGROUP] [ACTION] [POSITIONAL] [--flags]`, e.g. `gcloud compute instances create my-vm --zone=us-central1-a`. Beta/alpha surfaces: `gcloud beta ...`.
- **Configurations** hold sets of properties (account, project, default region/zone). You can maintain several (e.g., work vs personal) and switch instantly — tested often.
- **Cloud Shell**: a free, ephemeral Debian VM in the browser with the SDK pre-installed and **5 GB of persistent storage mounted at `$HOME`**. The VM is recycled after inactivity but `$HOME` persists. Great answer for "needs to run gcloud without installing anything".
- Useful global flags: `--project`, `--format=(json|yaml|table|value)`, `--filter=`, `--quiet`.

## 1.2 Hands-on Examples

### Lab A: Projects and billing from the CLI

```bash
# Authenticate and initialize (first time on a machine)
gcloud init                          # interactive: account, project, default zone
gcloud auth login                    # browser-based login only
gcloud auth list                     # show active/available accounts

# Create a project and set it as default
gcloud projects create ace-prep-2026 --name="ACE Prep"
gcloud config set project ace-prep-2026
gcloud projects list
gcloud projects describe ace-prep-2026

# Link billing (needs Billing Account User on the billing account)
gcloud billing accounts list
gcloud billing projects link ace-prep-2026 \
    --billing-account=0X0X0X-0X0X0X-0X0X0X

# Delete / restore within the grace window
gcloud projects delete ace-prep-2026
gcloud projects undelete ace-prep-2026
```

### Lab B: Managing gcloud configurations

```bash
gcloud config list                              # current settings
gcloud config set compute/zone us-central1-a    # default zone
gcloud config set compute/region us-central1    # default region

# Multiple named configurations
gcloud config configurations create work
gcloud config configurations activate work
gcloud config configurations list
gcloud config configurations activate default

# Run ONE command against another configuration without switching
gcloud compute instances list --configuration=work
```

### Lab C: Enabling APIs

```bash
gcloud services list --enabled                  # what's on in this project
gcloud services list --available | head -30    # everything you could enable
gcloud services enable compute.googleapis.com container.googleapis.com
gcloud services disable dataflow.googleapis.com
```

Console path: **APIs & Services → Library → search → Enable**.

### Lab D: Budget with alerts (console)

Console path: **Billing → Budgets & alerts → Create budget** → choose scope (all projects or specific), set amount (specified or last month's spend), keep/edit thresholds (50/90/100%), optionally check "Connect a Pub/Sub topic to this budget" for programmatic notifications.

CLI equivalent (billing budgets API):

```bash
gcloud billing budgets create \
    --billing-account=0X0X0X-0X0X0X-0X0X0X \
    --display-name="Monthly cap watch" \
    --budget-amount=500USD \
    --threshold-rule=percent=0.5 \
    --threshold-rule=percent=0.9 \
    --threshold-rule=percent=1.0
```

### Lab E: SDK components

```bash
gcloud components list
gcloud components install kubectl
gcloud components update            # update the whole SDK
# On Debian/Ubuntu installs via apt, use apt-get to update instead —
# a known gotcha if `gcloud components update` errors.
```

## 1.3 Common Exam Pitfalls

1. **Project ID vs name vs number.** The ID is immutable and globally unique; the name is a mutable label. If a question says "rename the project", you can change the *name* but never the *ID*.
2. **Budgets don't stop spending.** Alerts inform; they never cap. Programmatic disabling of billing via Pub/Sub + function is the only "hard cap" pattern.
3. **Billing Account User is the linking role.** Granting someone Billing Account Administrator "so they can link their project" violates least privilege — expect distractor options like this.
4. **Billing export is BigQuery-only and not retroactive.** "Analyze historical spend with SQL" → should have enabled export earlier; enable it now and analyze from now on.
5. **Personal accounts have no Organization node.** Questions about folders and org policies presume Cloud Identity/Workspace.
6. **Quota increases are requests, not settings.** They go through approval; plan ahead. Also, quotas are commonly *regional* — "out of CPUs in us-central1" can be fixed by another region or an increase request.
7. **`gcloud init` vs `gcloud auth login`**: `init` runs the full setup workflow (account + project + defaults); `auth login` only authenticates. `gcloud auth application-default login` sets **Application Default Credentials** for code/SDKs — different from CLI credentials (a favorite trick).
8. **Cloud Shell persistence**: only `$HOME` (5 GB) persists; installed system packages vanish when the session VM is recycled.
9. **APIs are per project.** "The code worked in project A but fails with 403 API not enabled in project B" → enable the API in B.
10. **Undelete window.** Deleted projects are recoverable for ~30 days; the project ID is *never* reusable.

## 1.4 Official References

| Topic | Documentation path / search keywords |
|---|---|
| Resource hierarchy | cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy — "GCP resource hierarchy" |
| Creating/managing projects | cloud.google.com/resource-manager/docs/creating-managing-projects |
| Billing account & roles | cloud.google.com/billing/docs/how-to/billing-access — "Cloud Billing IAM roles overview" |
| Budgets & alerts | cloud.google.com/billing/docs/how-to/budgets — "set budget alerts GCP" |
| Billing export to BigQuery | cloud.google.com/billing/docs/how-to/export-data-bigquery |
| Quotas | cloud.google.com/docs/quotas — "working with quotas Google Cloud" |
| Enabling APIs | cloud.google.com/service-usage/docs/enable-disable |
| gcloud CLI overview & cheat sheet | cloud.google.com/sdk/gcloud — "gcloud cheat sheet" (cloud.google.com/sdk/docs/cheatsheet) |
| gcloud configurations | cloud.google.com/sdk/docs/configurations |
| Cloud Shell | cloud.google.com/shell/docs — "Cloud Shell persistent disk" |
# Sub-Agent 2 — Planning & Architecture Specialist (Domain 2, ~17.5%)

**Mission**: Master the *chooser* questions — given requirements (cost, latency, scale, managed-ness), pick the right compute platform, storage product, database, and network design. This domain is almost entirely decision trees; the tables below are your weapons.

## 2.1 Core Concepts & Architecture

### The Compute Spectrum (IaaS → Serverless)

| Service | Model | You manage | Best for | Scale to zero? |
|---|---|---|---|---|
| Compute Engine (GCE) | IaaS VMs | OS, patches, scaling (via MIGs) | Lift & shift, custom OS/kernels, licenses (BYOL), GPUs, stateful legacy apps | No |
| GKE Standard | Managed Kubernetes | Node pools, cluster config | Microservices at scale, portability, teams already on K8s | No (cluster autoscaler can go low, control plane remains) |
| GKE Autopilot | Fully managed Kubernetes | Only workloads (pods) | K8s benefits without node management; pay per pod resources | Nodes: yes effectively |
| App Engine Standard | PaaS | Only code | Web apps in supported runtimes, rapid scaling from zero, per-instance-hour billing | Yes |
| App Engine Flexible | PaaS on Docker/GCE | Code + container | Custom runtimes needing PaaS ergonomics; no scale-to-zero, slower deploys | No |
| Cloud Run | Serverless containers | Only the container image | Stateless HTTP/event containers, any language/binary, per-request billing | **Yes** |
| Cloud Run functions (Cloud Functions) | Serverless functions (FaaS) | Only function code | Small event-driven glue: react to Pub/Sub, GCS events, HTTP | **Yes** |

**Exam heuristics**:
- "Containerized, stateless, HTTP, minimal ops, pay only when used" → **Cloud Run**.
- "Runs a container but needs Kubernetes API / DaemonSets / custom controllers" → **GKE**.
- "No infrastructure management at all and it's Kubernetes" → **GKE Autopilot**.
- "React to a file uploaded to a bucket / message on a topic with a snippet of code" → **Cloud Run functions** (2nd gen functions run on Cloud Run + Eventarc).
- "Windows licenses, kernel modules, existing VM images, GPUs for training" → **Compute Engine**.

### Compute Engine Planning Details

- **Machine families**: E2 (cost-optimized general purpose), N-series (balanced: N2, N2D, N4), C-series (compute-optimized: C2, C3, C4), M-series (memory-optimized, up to multiple TB RAM), A-series (accelerator/GPU). **Custom machine types** (choose exact vCPU/RAM) exist on selected families (e.g., N2, E2) — the answer for "machine sizes don't fit the workload; avoid overprovisioning".
- **Spot VMs** (successor of Preemptible VMs): 60-91% discount; can be reclaimed at any time with a 30-second warning; **no SLA**; preemptible had a 24-hour max runtime, Spot has no max. Perfect for **fault-tolerant batch** work; never for stateful single-instance production.
- **Sustained use discounts (SUDs)**: automatic discounts for running eligible machine types a large share of the month (no commitment). **Committed use discounts (CUDs)**: 1-year or 3-year commitments, up to ~57-70% off, for **steady, predictable** workloads.
- **Sole-tenant nodes**: dedicated physical servers (compliance / BYOL per-core licensing).
- **Shielded VMs**: verified boot integrity. **Confidential VMs**: encryption of data in use.

### Storage Products

| Product | Type | Access | Notes |
|---|---|---|---|
| Persistent Disk (PD) | Block | Attach to VMs (zonal or **regional** = sync-replicated across 2 zones) | Types: pd-standard (HDD), pd-balanced, pd-ssd, pd-extreme; resize up online, never shrink |
| Hyperdisk | Block | Newer generation VMs | Tunable IOPS/throughput independently of size |
| Local SSD | Block (ephemeral) | Physically attached | Highest IOPS; **data lost on stop/terminate**; not for durable data |
| Filestore | File (NFSv3) | Many VMs/GKE pods simultaneously | The answer for "shared POSIX file system" |
| Cloud Storage (GCS) | Object | HTTP(S)/API, `gsutil`/`gcloud storage` | 11 nines durability; global namespace; not a file system |

### Cloud Storage Classes (guaranteed exam questions)

All classes share the **same millisecond latency and durability** — they differ only in storage price, retrieval fees, and minimum storage duration:

| Class | Min. duration | Intended access | Storage price | Retrieval fee |
|---|---|---|---|---|
| Standard | none | Hot / frequently accessed | Highest | None |
| Nearline | 30 days | ~Once per month | Lower | Small |
| Coldline | 90 days | ~Once per quarter | Lower still | Higher |
| Archive | 365 days | Less than once a year (backup/DR/compliance) | Lowest | Highest |

- Deleting/overwriting an object before its minimum duration still bills the remainder ("early deletion charge").
- **Autoclass** automatically transitions objects between classes based on access patterns — the answer for "unknown/unpredictable access patterns, minimize management".
- **Location types**: regional (lowest price, colocate with compute), dual-region (HA pair, still low latency), multi-region (serve widely-distributed users; highest availability for reads).

### Database Chooser (memorize this table)

| Requirement in question | Product | Why |
|---|---|---|
| Relational, regional, MySQL/PostgreSQL/SQL Server compatible, up to ~64 TB | **Cloud SQL** | Managed instances, HA option, read replicas |
| Relational, **global**, horizontal scale, 99.999% SLA, strong consistency worldwide | **Spanner** | The only globally-consistent relational option (expensive — overkill for small regional apps) |
| PostgreSQL-compatible, demanding enterprise workloads, HTAP | **AlloyDB** | Newer high-performance Postgres option |
| NoSQL documents, mobile/web apps, offline sync, serverless autoscaling | **Firestore** | Native mode for new apps; Datastore mode for server backends |
| NoSQL wide-column, **huge throughput / low ms latency**, time series, IoT, personalization, HBase API | **Bigtable** | Cluster-based (not serverless); no SQL joins; petabyte scale |
| **Analytics / data warehouse**, SQL over petabytes, pay-per-query, serverless | **BigQuery** | OLAP, not OLTP; loads/streams data, federated queries |
| Sub-millisecond **cache**, session store, leaderboards | **Memorystore** (Redis/Memcached) | Managed in-memory |

### Data Pipeline & Analytics Products (know at "what is it for" level)

- **Pub/Sub**: global, serverless, at-least-once asynchronous messaging; decouples producers/consumers; the ingestion buffer for streaming.
- **Dataflow**: serverless Apache **Beam** pipelines; the recommended choice for **new** stream *and* batch ETL.
- **Dataproc**: managed **Hadoop/Spark**; the answer when the question says "existing Spark/Hadoop jobs" or "migrate on-prem Hadoop with minimal changes" (can use Spot VMs for cheap batch).
- **Cloud Composer**: managed Apache Airflow, workflow orchestration across services.
- **Looker Studio / Looker**: dashboards & BI on top of BigQuery.

### Network Planning

- A **VPC is a global resource**; **subnets are regional** (span all zones in the region). This inverts AWS's model and is a favorite exam fact.
- **Auto mode VPC**: one subnet per region automatically (from 10.128.0.0/9), expands to new regions. **Custom mode**: you create every subnet — required by enterprise best practice. Auto → custom conversion is one-way.
- Subnet **primary ranges can be expanded** without downtime (`gcloud compute networks subnets expand-ip-range`) but never shrunk. Secondary ranges serve **alias IPs** (GKE pods/services).
- **Shared VPC**: host project owns the network; service projects attach workloads to it — central network admin, decentralized billing/dev. Requires an organization.
- **VPC Peering**: private RFC1918 connectivity between two VPCs (same or different org); **non-transitive**; CIDR ranges must not overlap.
- **Hybrid connectivity ladder**: Cloud VPN (IPsec over internet; **HA VPN gives 99.99%** SLA with two tunnels; Classic VPN 99.9%) → Partner Interconnect (50 Mbps-50 Gbps via provider) → Dedicated Interconnect (10/100 Gbps physical links, highest bandwidth/lowest latency; needs colocation presence). "Encrypted over public internet quickly/cheaply" → VPN. "SLA'd private bandwidth 20 Gbps+" → Dedicated Interconnect.
- **Cloud NAT**: outbound-only internet access for instances without external IPs (paired with a Cloud Router). **Private Google Access**: lets internal-only instances reach Google APIs (e.g., GCS) — enabled per subnet.

### Load Balancer Chooser

| Need | Load balancer |
|---|---|
| HTTP(S), global anycast IP, CDN integration, URL-based routing, cross-region failover | **Global external Application Load Balancer** |
| HTTP(S) but only one region / regulatory data residency | Regional external Application LB |
| HTTP(S) between internal services | Internal Application LB |
| Non-HTTP TCP with SSL offload at the edge, global | External proxy Network LB (SSL/TCP proxy) |
| UDP, or TCP passthrough preserving client IP, regional | External **passthrough** Network LB |
| Internal TCP/UDP (e.g., internal databases tier) | Internal passthrough Network LB |

Heuristic: **HTTP(S) → Application LB; everything else → Network LB**; then choose global vs regional, external vs internal. Only proxy/App LBs terminate TLS; passthrough preserves source IP.

## 2.2 Hands-on Examples

### Lab A: Pricing Calculator scenario

Console-independent tool: **cloud.google.com/products/calculator**. Exercise: price (a) 3× e2-standard-4 VMs running 24/7 in us-central1 with 100 GB pd-balanced each, (b) the same with 3-year CUD, (c) the same workload as Spot. Note the deltas — the exam tests *which option is cheapest for a stated pattern*, not exact dollar figures.

### Lab B: Estimating and inspecting machine types

```bash
gcloud compute machine-types list --filter="zone:us-central1-a" | head
gcloud compute machine-types describe e2-standard-4 --zone=us-central1-a
# Custom machine type syntax used at instance creation:
gcloud compute instances create custom-vm --zone=us-central1-a \
    --custom-cpu=6 --custom-memory=20GB --custom-vm-type=n2
```

### Lab C: Storage class planning drill

```bash
# Bucket with a default class; per-object classes can differ
gcloud storage buckets create gs://ace-prep-archive-bkt \
    --location=us-central1 --default-storage-class=NEARLINE
gcloud storage buckets describe gs://ace-prep-archive-bkt
# Change an object's class explicitly
gcloud storage objects update gs://ace-prep-archive-bkt/report.pdf \
    --storage-class=COLDLINE
# Enable Autoclass at creation (bucket-level, at creation or on empty transition)
gcloud storage buckets create gs://ace-prep-auto-bkt --enable-autoclass
```

### Lab D: Subnet planning exercise (paper + CLI)

Design a custom VPC for 3 tiers in 2 regions without overlaps, then verify syntax:

```bash
gcloud compute networks create corp-vpc --subnet-mode=custom
gcloud compute networks subnets create web-us \
    --network=corp-vpc --region=us-central1 --range=10.10.1.0/24
gcloud compute networks subnets create web-eu \
    --network=corp-vpc --region=europe-west1 --range=10.20.1.0/24
# Later: expand a subnet that ran out of IPs (cannot shrink!)
gcloud compute networks subnets expand-ip-range web-us \
    --region=us-central1 --prefix-length=23
```

### Lab E: Compute-choice katas (do these as thought experiments)

1. A nightly video-transcoding batch job, restartable, cost-sensitive → GCE MIG with **Spot VMs**.
2. A REST API in a container, spiky traffic, zero traffic at night → **Cloud Run** (scale to zero).
3. Thumbnail generation whenever an image lands in a bucket → **Cloud Run function** with a GCS trigger.
4. 40 microservices with service mesh and custom operators → **GKE**.
5. A licensed Windows app requiring a specific kernel driver → **GCE** (sole-tenant if license demands).

## 2.3 Common Exam Pitfalls

1. **"Cheapest" ≠ "smallest machine".** For fault-tolerant batch, Spot beats a smaller standard VM; for steady 24/7 workloads, CUDs beat Spot (Spot has no SLA and gets preempted).
2. **Nearline/Coldline/Archive minimum durations** (30/90/365 days) and retrieval fees: storing then deleting after a week in Coldline still bills 90 days. If data is accessed monthly, Coldline is *wrong* — Nearline is the fit.
3. **Latency is identical across storage classes.** A distractor claims Archive is "slow like tape" — it is not; first-byte latency is milliseconds. The cost model, not speed, differentiates classes.
4. **Bigtable vs BigQuery confusion**: Bigtable = operational NoSQL (low-latency key/wide-column serving); BigQuery = analytical SQL warehouse. "Ad-hoc SQL analysis over TBs" is BigQuery even though "big data" appears in both names.
5. **Spanner is the answer only for global relational + horizontal scale.** For "MySQL app, one region, managed" the answer is Cloud SQL; Spanner distractors cost 10x.
6. **Firestore vs Bigtable**: mobile/web sync and document queries → Firestore; massive throughput time-series/IoT → Bigtable. Bigtable has no free scale-to-zero and needs nodes.
7. **VPC global / subnet regional** — and instances in *different regions in the same VPC* can talk over internal IPs without VPN/peering.
8. **VPC peering is non-transitive** (A↔B and B↔C does not give A↔C) and fails on overlapping CIDRs — both are recurring trick facts.
9. **Regional vs global load balancer**: "users worldwide, single IP, HTTPS" → global external Application LB. "UDP gaming traffic" → passthrough Network LB (App LB cannot do UDP).
10. **Preemptible/Spot cannot live-migrate** and can vanish with 30s notice; regular VMs **live-migrate during host maintenance by default** (no downtime) — know both sides.
11. **App Engine region is permanent** per project (can never be changed); Firestore mode choice (Native vs Datastore) is also permanent per database.
12. **Egress costs**: traffic *into* GCP is generally free; *out* to the internet is billed; between regions is billed; within a zone over internal IP is free. "Reduce cost between VMs" → same zone, internal IPs.

## 2.4 Official References

| Topic | Documentation path / search keywords |
|---|---|
| Compute options comparison | cloud.google.com/hosting-options — "Google Cloud hosting options compared", "Where should I run my stuff" |
| Machine families | cloud.google.com/compute/docs/machine-resource — "GCE machine families guide" |
| Spot VMs | cloud.google.com/compute/docs/instances/spot — "Spot VMs vs preemptible" |
| Discounts (SUD/CUD) | cloud.google.com/compute/docs/instances/sustained-use-discounts, .../committed-use-discounts |
| Storage classes | cloud.google.com/storage/docs/storage-classes — "GCS storage classes minimum duration" |
| Autoclass | cloud.google.com/storage/docs/autoclass |
| Persistent Disk types | cloud.google.com/compute/docs/disks |
| Filestore | cloud.google.com/filestore/docs |
| Database decision guidance | cloud.google.com/products/databases — "Google Cloud database options decision tree" |
| Bigtable overview | cloud.google.com/bigtable/docs/overview |
| Spanner vs Cloud SQL | cloud.google.com/spanner/docs — "Cloud Spanner use cases" |
| VPC overview | cloud.google.com/vpc/docs/vpc — "VPC networks subnets regional global" |
| Shared VPC | cloud.google.com/vpc/docs/shared-vpc |
| VPC peering | cloud.google.com/vpc/docs/vpc-peering |
| Hybrid connectivity | cloud.google.com/network-connectivity/docs — "Choosing a Network Connectivity product" |
| Load balancer selection | cloud.google.com/load-balancing/docs/choosing-load-balancer — "choose a load balancer GCP flowchart" |
| Pricing calculator | cloud.google.com/products/calculator |
# Sub-Agent 3 — Deployment & Implementation Specialist (Domain 3, ~25%)

**Mission**: The heaviest domain. Deploy Compute Engine fleets, GKE workloads, Cloud Run services, data solutions, and networks — with exact commands. Days 3 and 4. If you can type every command in this module from memory, you are most of the way to passing.

## 3.1 Core Concepts & Architecture

### Compute Engine Deployment Stack

- **Instance**: zonal resource. Needs machine type, boot disk image, network/subnet, and optionally tags, metadata (incl. `startup-script`), service account + scopes, external IP or `--no-address`.
- **Instance template**: an immutable *recipe* for instances (machine type, image, disks, network, metadata). Templates are global objects (regional variants exist); you **cannot edit** a template — you create a new version.
- **Managed Instance Group (MIG)**: a fleet of identical instances built from a template. Zonal or **regional** (spread across zones — the HA answer). Provides:
  - **Autoscaling**: on CPU utilization, HTTP LB serving capacity, Cloud Monitoring metrics, or schedules.
  - **Autohealing**: recreate instances failing an application **health check** (different from load balancer health checks — same resource type, separate purpose).
  - **Rolling updates & canary**: replace instances gradually with a new template (`rolling-action start-update`), control `max-surge`/`max-unavailable`.
- **Unmanaged instance groups**: arbitrary dissimilar VMs; no autoscaling/autohealing; only for legacy load balancing — almost always a distractor.
- **Images vs snapshots vs machine images**:
  - **Snapshot**: point-in-time backup of *one disk*; incremental; can be scheduled (snapshot schedule attached to disk); global resource usable across regions.
  - **Custom image**: bootable template made from a disk/snapshot, used to *create instances*; supports families (`--family` returns the newest non-deprecated image).
  - **Machine image**: captures the *entire VM* (all disks + config) — best single-VM backup/clone.

### GKE (Google Kubernetes Engine)

- **Autopilot** (default & Google-recommended): Google manages nodes, node pools, scaling, security hardening; you pay for **pod** resource requests. **Standard**: you manage node pools and pay for **nodes**.
- **Cluster availability**: zonal (one control plane in one zone) vs **regional** (replicated control planes across zones — HA answer; Autopilot clusters are always regional).
- **Release channels**: Rapid / Regular (default) / Stable — auto-upgrades of control plane + nodes.
- **Private clusters**: nodes get only internal IPs; API server access controlled via authorized networks.
- Core Kubernetes objects the exam expects: **Pod** (smallest unit), **Deployment** (replicated stateless pods + rolling updates), **Service** (stable VIP; types `ClusterIP` internal-only, `NodePort`, `LoadBalancer` → provisions a passthrough Network LB), **Ingress** (→ provisions an HTTP(S) Application LB), **HorizontalPodAutoscaler**, ConfigMap/Secret, StatefulSet, DaemonSet, Job/CronJob.
- Three autoscaling layers — do not mix them up: **HPA** (more pods), **VPA** (bigger pods), **Cluster Autoscaler** (more nodes; automatic in Autopilot).

### Cloud Run

- Deploys a container image (or builds from source with Buildpacks) to a fully managed, autoscaling HTTPS endpoint. Key knobs: region, `--allow-unauthenticated` vs IAM-gated (`roles/run.invoker`), concurrency (default 80 requests/instance), `--min-instances` (kill cold starts) / `--max-instances`, CPU/memory, CPU always-allocated vs request-time.
- **Revisions**: every deploy creates an immutable revision; **traffic splitting** between revisions enables canary and instant rollback.
- **Cloud Run jobs**: run-to-completion containers (no HTTP server needed) — batch on serverless.
- **Cloud Run functions** (formerly Cloud Functions; 2nd gen runs on Cloud Run): triggers = HTTP, Pub/Sub topic, Cloud Storage events, and broader **Eventarc** events (e.g., Audit Log events).

### Data Solution Deployment (know the create-and-load commands)

- **Cloud SQL**: pick edition/tier; `--availability-type=REGIONAL` = HA (synchronous standby in another zone; not a read replica). Read replicas scale reads (same/cross region). Connect securely with **Cloud SQL Auth Proxy** or private IP.
- **Firestore**: choose **Native mode** (mobile/web SDKs, real-time) or **Datastore mode** (server workloads) — mode choice is permanent per database.
- **BigQuery**: datasets (regional location) → tables; load from GCS/local (CSV/JSON/Avro/Parquet); query with Standard SQL; `--dry_run` estimates bytes billed.
- **Pub/Sub**: topic + subscription(s). **Pull** (subscriber asks) vs **push** (Pub/Sub POSTs to an HTTPS endpoint, e.g. Cloud Run). Each subscription receives every message once-ish (at-least-once); multiple subscribers on ONE subscription share/split the messages (work-queue), separate subscriptions each get a full copy (fan-out) — classic exam nuance.
- **Dataflow**: for the ACE exam, know how to run a **Google-provided template** (e.g., Pub/Sub → BigQuery).
- **Cloud Storage**: buckets (globally-unique names), `gsutil`/`gcloud storage` for cp/mv/rsync, uniform bucket-level access (recommended) vs fine-grained ACLs.

### VPC & Load Balancer Deployment

- **Firewall rules**: attach to a *VPC network*; direction (ingress/egress), action (allow/deny), **priority 0-65535 (lower number = higher priority**, default 1000), targets (all instances / **network tags** / service accounts), sources (CIDRs, tags, SAs). Implied rules in every VPC: **deny all ingress, allow all egress** (priority 65535). Default network ships with `default-allow-ssh` etc.; custom VPCs have NO ingress allows until you add them — "can't SSH to new VPC instance" → create a firewall rule.
- **Global external Application LB anatomy** (order matters; the exam asks what's missing):
  Global static IP → **Forwarding rule** → **Target HTTP(S) proxy** (+ SSL certificate) → **URL map** → **Backend service** (with named port, timeouts, CDN toggle) → **Backends** (MIGs or NEGs) + **Health check**.
- **Cloud DNS**: managed public and private zones; records via `gcloud dns record-sets` transactions.
- **Cloud NAT** + **Cloud Router**: managed egress for no-external-IP instances.

### Infrastructure as Code & Marketplace

- **Terraform** is Google's recommended IaC (Deployment Manager is legacy/deprecated — if it appears, it's usually a wrong answer now). Know the flow: `terraform init → plan → apply` and that the Google provider manages resources declaratively. **Config Connector** manages GCP resources as Kubernetes CRDs.
- **Cloud Marketplace**: click-to-deploy third-party solutions (e.g., WordPress, packaged as VMs/Helm). You pay infrastructure + (sometimes) license. Fastest answer for "deploy a packaged product with minimal effort".

## 3.2 Hands-on Examples

### Lab A: Instances, templates, MIG + autoscaling + LB

```bash
# 1. A single instance with a startup script and network tag
gcloud compute instances create web-1 \
    --zone=us-central1-a --machine-type=e2-small \
    --image-family=debian-12 --image-project=debian-cloud \
    --tags=http-server \
    --metadata=startup-script='#!/bin/bash
apt-get update && apt-get install -y apache2
echo "Hello from $(hostname)" > /var/www/html/index.html'

# 2. Firewall rule for the tag
gcloud compute firewall-rules create allow-http \
    --network=default --allow=tcp:80 \
    --source-ranges=0.0.0.0/0 --target-tags=http-server

# 3. Instance template (same recipe, reusable)
gcloud compute instance-templates create web-tpl \
    --machine-type=e2-small --tags=http-server \
    --image-family=debian-12 --image-project=debian-cloud \
    --metadata=startup-script='#!/bin/bash
apt-get update && apt-get install -y apache2'

# 4. REGIONAL MIG (HA across zones) with autohealing
gcloud compute health-checks create http hc-web --port=80
gcloud compute instance-groups managed create web-mig \
    --template=web-tpl --size=2 --region=us-central1 \
    --health-check=hc-web --initial-delay=120

# 5. Autoscaling on CPU
gcloud compute instance-groups managed set-autoscaling web-mig \
    --region=us-central1 --min-num-replicas=2 --max-num-replicas=10 \
    --target-cpu-utilization=0.6

# 6. Global HTTP LB on top (backend service → url-map → proxy → fwd rule)
gcloud compute instance-groups managed set-named-ports web-mig \
    --region=us-central1 --named-ports=http:80
gcloud compute backend-services create web-bes \
    --protocol=HTTP --health-checks=hc-web --global
gcloud compute backend-services add-backend web-bes --global \
    --instance-group=web-mig --instance-group-region=us-central1
gcloud compute url-maps create web-map --default-service=web-bes
gcloud compute target-http-proxies create web-proxy --url-map=web-map
gcloud compute forwarding-rules create web-fw --global \
    --target-http-proxy=web-proxy --ports=80

# 7. Rolling update to a new template (canary 1 instance first)
gcloud compute instance-groups managed rolling-action start-update web-mig \
    --region=us-central1 --version=template=web-tpl-v2 \
    --canary-version=template=web-tpl-v2,target-size=1
```

### Lab B: Disks, snapshots, images

```bash
gcloud compute disks create data-disk --size=200GB --type=pd-ssd --zone=us-central1-a
gcloud compute instances attach-disk web-1 --disk=data-disk --zone=us-central1-a
gcloud compute disks snapshot data-disk --snapshot-names=data-snap-1 --zone=us-central1-a
gcloud compute snapshots list
# Custom image from a stopped instance's boot disk, with a family
gcloud compute images create web-img-v1 \
    --source-disk=web-1 --source-disk-zone=us-central1-a --family=web-img
# Machine image = whole-VM capture
gcloud compute machine-images create web-1-backup \
    --source-instance=web-1 --source-instance-zone=us-central1-a
```

### Lab C: GKE end to end

```bash
# Autopilot (recommended; regional by design)
gcloud container clusters create-auto ace-auto --region=us-central1
# Standard, zonal, 3 nodes (know this variant too)
gcloud container clusters create ace-std --zone=us-central1-a --num-nodes=3

# Wire kubectl to the cluster (fetches credentials into kubeconfig)
gcloud container clusters get-credentials ace-auto --region=us-central1

# Deploy, expose, scale
kubectl create deployment hello --image=us-docker.pkg.dev/google-samples/containers/gke/hello-app:1.0
kubectl expose deployment hello --type=LoadBalancer --port=80 --target-port=8080
kubectl get service hello --watch          # wait for EXTERNAL-IP
kubectl scale deployment hello --replicas=5
kubectl autoscale deployment hello --min=3 --max=10 --cpu-percent=70   # HPA

# Update image + rollback
kubectl set image deployment/hello hello-app=...:2.0
kubectl rollout status deployment/hello
kubectl rollout undo deployment/hello

# Standard-cluster node operations (not applicable to Autopilot)
gcloud container clusters resize ace-std --zone=us-central1-a --num-nodes=5
gcloud container node-pools create highmem-pool --cluster=ace-std \
    --zone=us-central1-a --machine-type=n2-highmem-4 --num-nodes=2
```

### Lab D: Cloud Run + functions

```bash
# Deploy a public service from an image
gcloud run deploy hello-run \
    --image=us-docker.pkg.dev/cloudrun/container/hello \
    --region=us-central1 --allow-unauthenticated

# Deploy straight from source (Cloud Build + Buildpacks)
gcloud run deploy myapi --source . --region=us-central1

# Canary: send 10% of traffic to the newest revision
gcloud run services update-traffic hello-run \
    --region=us-central1 --to-revisions=LATEST=10
# Full rollback: pin traffic to a known-good revision
gcloud run services update-traffic hello-run \
    --region=us-central1 --to-revisions=hello-run-00007-abc=100

# Event-driven function: fire on new objects in a bucket
gcloud functions deploy img-thumbs --gen2 --runtime=python312 \
    --region=us-central1 --entry-point=process \
    --trigger-bucket=ace-prep-uploads
# HTTP function
gcloud functions deploy api-fn --gen2 --runtime=nodejs20 \
    --region=us-central1 --entry-point=handler --trigger-http \
    --allow-unauthenticated
```

### Lab E: Data services drill (Cloud SQL, BigQuery, Pub/Sub, GCS)

```bash
# Cloud SQL with HA + a read replica
gcloud sql instances create prod-db --database-version=POSTGRES_16 \
    --tier=db-custom-2-8192 --region=us-central1 \
    --availability-type=REGIONAL
gcloud sql instances create prod-db-replica --master-instance-name=prod-db
gcloud sql databases create appdb --instance=prod-db
gcloud sql backups create --instance=prod-db

# BigQuery: dataset → load → query → extract
bq mk --location=US sales_ds
bq mk --table sales_ds.orders schema.json
bq load --source_format=CSV --skip_leading_rows=1 \
    sales_ds.orders gs://ace-prep-data/orders.csv \
    order_id:INTEGER,total:FLOAT,ts:TIMESTAMP
bq query --use_legacy_sql=false \
    'SELECT COUNT(*) FROM `ace-prep-2026.sales_ds.orders`'
bq query --dry_run --use_legacy_sql=false 'SELECT * FROM sales_ds.orders'
bq extract sales_ds.orders gs://ace-prep-data/export/orders-*.json \
    --destination_format=NEWLINE_DELIMITED_JSON

# Pub/Sub: topic, pull subscription, publish, pull
gcloud pubsub topics create orders-topic
gcloud pubsub subscriptions create orders-sub --topic=orders-topic \
    --ack-deadline=30
gcloud pubsub topics publish orders-topic --message='{"order":42}'
gcloud pubsub subscriptions pull orders-sub --auto-ack --limit=5

# Cloud Storage: bucket + copy + rsync (both syntaxes)
gcloud storage buckets create gs://ace-prep-data --location=us-central1
gcloud storage cp big.dat gs://ace-prep-data/          # new syntax
gsutil -m cp -r ./assets gs://ace-prep-data/assets     # legacy, -m = parallel
gsutil rsync -r ./site gs://ace-prep-data/site
```

### Lab F: Custom VPC + firewall + NAT

```bash
gcloud compute networks create app-vpc --subnet-mode=custom
gcloud compute networks subnets create app-subnet \
    --network=app-vpc --region=us-central1 --range=10.0.1.0/24 \
    --enable-private-ip-google-access

# Allow SSH only through IAP's range (best practice, no public SSH)
gcloud compute firewall-rules create allow-iap-ssh \
    --network=app-vpc --direction=INGRESS --action=ALLOW \
    --rules=tcp:22 --source-ranges=35.235.240.0/20

# Internal-only VM + NAT for outbound updates
gcloud compute instances create app-1 --zone=us-central1-a \
    --network=app-vpc --subnet=app-subnet --no-address
gcloud compute routers create app-router --network=app-vpc --region=us-central1
gcloud compute routers nats create app-nat --router=app-router \
    --region=us-central1 --auto-allocate-nat-external-ips \
    --nat-all-subnet-ip-ranges
```

### Lab G: Terraform starter (recognize, don't memorize)

```hcl
provider "google" {
  project = "ace-prep-2026"
  region  = "us-central1"
}

resource "google_compute_instance" "web" {
  name         = "tf-web-1"
  machine_type = "e2-small"
  zone         = "us-central1-a"
  boot_disk {
    initialize_params { image = "debian-cloud/debian-12" }
  }
  network_interface {
    network = "default"
    access_config {}          # gives an ephemeral external IP
  }
}
```

```bash
terraform init && terraform plan && terraform apply
```

## 3.3 Common Exam Pitfalls

1. **Templates are immutable.** "Update the instance template" = create a new one and run a MIG rolling update; there is no in-place template edit.
2. **Regional MIG = the HA answer** for zone failure. A zonal MIG with many instances still dies with its zone.
3. **Autohealing needs a health check + initial delay.** Symptoms like "MIG keeps recreating instances during boot" → the initial delay is too short.
4. **LoadBalancer Service vs Ingress on GKE**: `type: LoadBalancer` gives an L4 passthrough Network LB; **Ingress** gives the HTTP(S) Application LB (URL routing, CDN, IAP). "Path-based routing to two GKE services" → Ingress.
5. **`get-credentials` is the missing step** when "kubectl cannot connect to the cluster" right after creation.
6. **Autopilot restrictions**: no node access/DaemonSet-style node tinkering, no `clusters resize`; you size pods, not nodes. If the question requires custom nodes/GPU drivers/node SSH, choose Standard.
7. **Cloud Run needs stateless + HTTP** (or jobs). Anything requiring persistent local disk or non-request background daemons is a wrong fit.
8. **`--allow-unauthenticated` vs run.invoker**: a "403 Forbidden" on a new Cloud Run service usually means the service requires authentication; make it public or grant `roles/run.invoker`.
9. **Cloud SQL HA (`REGIONAL`) is not a read replica.** The standby is invisible and takes over on failure; replicas serve reads and can be promoted manually. "Survive zone failure automatically" → HA; "scale read traffic" → read replicas.
10. **Pub/Sub delivery semantics**: at-least-once → consumers must be idempotent; one subscription shared = queue semantics, one subscription per consumer = fan-out. Push subscriptions need a public HTTPS endpoint.
11. **Firewall rule priority runs backwards** (0 beats 1000 beats 65535) and rules are stateful (return traffic auto-allowed). Custom VPCs start with *no* ingress allowed — the #1 "cannot SSH/HTTP" cause.
12. **Bucket names are globally unique** and buckets cannot be renamed or have their location changed — create a new bucket and copy (`gsutil rsync` / Storage Transfer).
13. **`bq --dry_run`** answers "estimate the cost of a query before running it".
14. **Deployment Manager is deprecated** — Google's recommended IaC answers are Terraform (and Config Connector for K8s-style management).
15. **Marketplace deployments** still bill you for the underlying VMs even if the software license is free.

## 3.4 Official References

| Topic | Documentation path / search keywords |
|---|---|
| Creating instances | cloud.google.com/compute/docs/instances/create-start-instance |
| Startup scripts | cloud.google.com/compute/docs/instances/startup-scripts |
| Instance templates | cloud.google.com/compute/docs/instance-templates |
| MIGs, autoscaling, autohealing | cloud.google.com/compute/docs/instance-groups — "regional MIG autohealing initial delay" |
| Rolling updates / canary on MIGs | cloud.google.com/compute/docs/instance-groups/rolling-out-updates-to-managed-instance-groups |
| Snapshots vs images vs machine images | cloud.google.com/compute/docs/machine-images — comparison table on this page |
| GKE Autopilot vs Standard | cloud.google.com/kubernetes-engine/docs/concepts/autopilot-overview |
| GKE deploy walkthrough | cloud.google.com/kubernetes-engine/docs/deploy-app-cluster |
| GKE Services & Ingress | cloud.google.com/kubernetes-engine/docs/concepts/service, .../concepts/ingress |
| kubectl reference | kubernetes.io/docs/reference/kubectl/ — "kubectl cheat sheet" |
| Cloud Run deploying | cloud.google.com/run/docs/deploying — "Cloud Run traffic splitting rollbacks" |
| Cloud Run functions | cloud.google.com/functions/docs — "Cloud Run functions triggers" |
| Cloud SQL HA & replicas | cloud.google.com/sql/docs/mysql/high-availability, .../replication |
| BigQuery bq CLI | cloud.google.com/bigquery/docs/bq-command-line-tool |
| Pub/Sub overview | cloud.google.com/pubsub/docs/overview — "pull vs push subscription" |
| gcloud storage / gsutil | cloud.google.com/storage/docs/discover-object-storage-gcloud, cloud.google.com/storage/docs/gsutil |
| VPC firewall rules | cloud.google.com/firewall/docs/firewalls — "implied rules priority target tags" |
| Cloud NAT | cloud.google.com/nat/docs/overview |
| External Application LB setup | cloud.google.com/load-balancing/docs/https/ext-https-lb-simple — "URL map target proxy forwarding rule" |
| Terraform on Google Cloud | cloud.google.com/docs/terraform — "Terraform google provider get started" |
| Cloud Marketplace | cloud.google.com/marketplace/docs |
# Sub-Agent 4 — Operations & Monitoring Specialist (Domain 4, ~20%)

**Mission**: Keep running solutions healthy — day-2 operations on VMs, GKE, Cloud Run, and storage, plus the whole Cloud Observability suite (Monitoring, Logging, Error Reporting, Trace, Profiler). Day 5 material. Expect many "a VM/metric/log is misbehaving — what do you check first?" questions.

## 4.1 Core Concepts & Architecture

### Compute Engine Operations

- **Lifecycle**: `stop` (billing stops for vCPU/RAM; disks and reserved static IPs still bill), `start`, `reset` (hard reboot, keeps ephemeral IP), `suspend/resume`, `delete`. An **ephemeral external IP changes** on stop/start; reserve a **static** IP to keep it (a reserved-but-unused static IP costs more — trick fact).
- Changing the **machine type requires the VM to be stopped** first (`gcloud compute instances set-machine-type`).
- **SSH access** paths: `gcloud compute ssh` (manages keys via metadata), **OS Login** (ties SSH access to IAM: `roles/compute.osLogin` — the enterprise best practice), and **IAP TCP tunneling** (`--tunnel-through-iap`) for VMs with no external IP. RDP for Windows (`gcloud compute reset-windows-password`).
- **Serial console** access is the debugging answer when SSH itself is broken (networking/sshd issues).
- **Persistent disk resize is online and up-only**; afterwards grow the filesystem in the guest. You can attach a disk in read-only mode to many VMs, but read-write to only one (regular PDs).
- **Moving/cloning a VM across zones/regions**: snapshot (or machine image) → create in target zone. `gcloud compute instances move` exists only for limited same-region cases; snapshots are the safe answer.
- **Snapshot schedules** (resource policies) automate backups; attach the policy to the disk.

### GKE Operations

- **Upgrades**: with release channels, control plane and nodes auto-upgrade (maintenance windows configurable). Standard clusters allow manual `gcloud container clusters upgrade`.
- **Scaling recap**: pods manually (`kubectl scale`), pods automatically (HPA), nodes (cluster autoscaler / `clusters resize` on Standard).
- **Troubleshooting toolbox**: `kubectl get pods` (STATUS column: CrashLoopBackOff, ImagePullBackOff, Pending), `kubectl describe pod` (events — the answer for Pending pods/scheduling failures), `kubectl logs`, `kubectl exec -it pod -- /bin/sh`, `kubectl top pods/nodes`. Node maintenance: `kubectl cordon` (unschedulable) + `kubectl drain` (evict pods) before disruptive work.
- GKE system + workload logs/metrics flow into Cloud Logging/Monitoring automatically.

### Cloud Run & Serverless Operations

- List revisions, watch request logs in Cloud Logging, roll back by shifting 100% traffic to a previous revision (instant — revisions are immutable). Set `--min-instances` to fight cold-start latency complaints.

### Cloud Storage Operations

- **Object Lifecycle Management**: JSON rules per bucket; conditions (age, createdBefore, isLive, matchesStorageClass, numNewerVersions, daysSinceNoncurrentTime) → actions (`Delete`, `SetStorageClass`). The canonical answer to "automatically move objects older than 30 days to Nearline and delete after a year".
- **Object Versioning**: keeps noncurrent versions on overwrite/delete; pair with lifecycle (`numNewerVersions`) to cap copies. Protects against accidental deletion.
- **Retention policies & Bucket Lock**: WORM compliance — objects cannot be deleted before the retention period; locking a policy is **irreversible**.
- **Signed URLs**: time-limited access for people *without* Google accounts (`gcloud storage sign-url`, legacy `gsutil signurl`, requires a service account key). "Share a file with an external partner for 24h" → signed URL.
- **Data transfer chooser**: small/ad-hoc → `gsutil`/`gcloud storage cp`; recurring or cloud-to-cloud (S3→GCS) or big online → **Storage Transfer Service**; tens of TB-PB with limited bandwidth → **Transfer Appliance** (physical device). Rule of thumb: if the transfer would take weeks online, ship the appliance.

### Cloud Observability (formerly Stackdriver)

- **Cloud Monitoring**: metrics, dashboards, **alerting policies** (condition on a metric → notification channels: email, SMS, Slack, PagerDuty, webhooks, Pub/Sub), **uptime checks** (probe public endpoints from global locations — pair with an alert). A **metrics scope** lets one project view metrics of multiple projects (the multi-project monitoring answer).
- **Ops Agent** on VMs: required for **memory utilization, disk space, and application logs** — without it you only get hypervisor-visible metrics (CPU, disk I/O, network). "Memory metric is missing" → install the Ops Agent. Fleet-wide install via agent policies.
- **Cloud Logging**: central log storage. **Log Router** evaluates every entry against **sinks**:
  - Destinations: Cloud Logging buckets, **BigQuery** (SQL analysis), **Cloud Storage** (cheap long-term archive), **Pub/Sub** (stream to external SIEM/Splunk).
  - **Aggregated sinks** at folder/org level capture logs from all child projects — the centralization answer.
  - Retention: `_Required` bucket (admin activity etc.) = **400 days, not configurable**; `_Default` bucket = **30 days**, configurable 1-3650 days. Longer retention cheaply → export via sink to GCS.
- **Log-based metrics**: turn log matches into metrics (e.g., count of 500s) → alert on them.
- **Audit logs** (per service, stored in Cloud Logging):
  - **Admin Activity**: always enabled, cannot be disabled, no charge (400d retention).
  - **Data Access**: **disabled by default** (except BigQuery), can be large/billed; enable per service. "Who read this object?" needs Data Access logs enabled *beforehand*.
  - **System Event** (Google-initiated actions, e.g. live migration) and **Policy Denied**.
- **Network telemetry**: **VPC Flow Logs** (enable per **subnet**; sampled TCP/UDP flow records) and **Firewall Rules Logging** (per rule). "Analyze which IPs talk to my VMs" → Flow Logs (often exported to BigQuery).
- **APM trio**: **Error Reporting** (aggregates & alerts on application exceptions), **Cloud Trace** (distributed latency tracing — "find the slow microservice hop"), **Cloud Profiler** (continuous CPU/heap profiling — "which function burns CPU in production").

## 4.2 Hands-on Examples

### Lab A: VM day-2 operations

```bash
gcloud compute instances stop web-1 --zone=us-central1-a
gcloud compute instances set-machine-type web-1 \
    --zone=us-central1-a --machine-type=e2-standard-4     # must be stopped
gcloud compute instances start web-1 --zone=us-central1-a

# Keep the external IP across restarts: promote it to static
gcloud compute addresses create web-ip --region=us-central1 \
    --addresses=34.72.10.20                                # promote in-use IP

# SSH via IAP to a no-external-IP VM
gcloud compute ssh app-1 --zone=us-central1-a --tunnel-through-iap

# Resize a disk online, then grow the filesystem in-guest
gcloud compute disks resize data-disk --zone=us-central1-a --size=400GB

# Scheduled snapshots
gcloud compute resource-policies create snapshot-schedule nightly \
    --region=us-central1 --max-retention-days=14 \
    --daily-schedule --start-time=03:00
gcloud compute disks add-resource-policies data-disk \
    --zone=us-central1-a --resource-policies=nightly

# Move a VM to another zone: snapshot → disk → instance (or machine image)
gcloud compute disks snapshot web-1 --zone=us-central1-a --snapshot-names=web-1-snap
gcloud compute disks create web-1-disk-eu --zone=europe-west1-b --source-snapshot=web-1-snap
```

### Lab B: GKE operations drill

```bash
kubectl get pods -o wide
kubectl describe pod hello-abc123        # read Events for scheduling errors
kubectl logs hello-abc123 --previous     # logs of the crashed container
kubectl exec -it hello-abc123 -- /bin/sh
kubectl top pods
kubectl cordon gke-node-1 && kubectl drain gke-node-1 --ignore-daemonsets
gcloud container clusters update ace-std --zone=us-central1-a \
    --enable-autoscaling --min-nodes=1 --max-nodes=6 --node-pool=default-pool
```

### Lab C: Bucket lifecycle + versioning

lifecycle.json:

```json
{
  "rule": [
    {"action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
     "condition": {"age": 30}},
    {"action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
     "condition": {"age": 90}},
    {"action": {"type": "Delete"}, "condition": {"age": 365}},
    {"action": {"type": "Delete"}, "condition": {"numNewerVersions": 3}}
  ]
}
```

```bash
gcloud storage buckets update gs://ace-prep-data --lifecycle-file=lifecycle.json
gcloud storage buckets update gs://ace-prep-data --versioning     # enable versioning
gcloud storage ls -a gs://ace-prep-data/report.pdf                # see noncurrent versions

# Signed URL valid for 24 hours (uses a service-account key)
gcloud storage sign-url gs://ace-prep-data/report.pdf \
    --private-key-file=sa-key.json --duration=24h
```

### Lab D: Monitoring & alerting

Console path: **Monitoring → Alerting → Create policy** → select metric (e.g., VM CPU utilization) → threshold > 80% for 5 min → add notification channel (email) → name & save. Uptime check: **Monitoring → Uptime checks → Create** (protocol HTTPS, host, path, 1-min frequency) and attach an alerting policy for failures.

```bash
# Install the Ops Agent on a VM (memory metrics + app logs need it!)
curl -sSO https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh
sudo bash add-google-cloud-ops-agent-repo.sh --also-install

# List notification channels / policies (recognize the surface)
gcloud monitoring channels list
gcloud monitoring policies list
```

### Lab E: Logging, sinks, log-based metrics

```bash
# Query logs from the CLI
gcloud logging read \
  'resource.type="gce_instance" AND severity>=ERROR' \
  --limit=20 --format=json

# Sink: stream all Cloud Run request logs to BigQuery
bq mk --location=US logs_ds
gcloud logging sinks create run-to-bq \
    bigquery.googleapis.com/projects/ace-prep-2026/datasets/logs_ds \
    --log-filter='resource.type="cloud_run_revision"'
# IMPORTANT: grant the sink's writer identity (shown on creation)
# BigQuery Data Editor on the dataset, or the sink silently fails.

# Archive sink to GCS for cheap retention
gcloud logging sinks create archive-sink \
    storage.googleapis.com/ace-prep-log-archive

# Log-based metric: count HTTP 500s, then alert on it
gcloud logging metrics create http500s \
    --description="Count of 500s" \
    --log-filter='resource.type="cloud_run_revision" AND httpRequest.status=500'

# Extend _Default retention to 90 days
gcloud logging buckets update _Default --location=global --retention-days=90
```

## 4.3 Common Exam Pitfalls

1. **Missing memory/disk-space metrics = missing Ops Agent.** Default VM metrics come from the hypervisor (CPU, network, disk I/O); anything inside the guest (RAM, disk %, app logs) requires the agent.
2. **Stopped VMs still cost money** — attached disks and reserved static IPs keep billing. "Minimize cost of a stopped dev VM" → snapshot + delete, or at least release static IPs.
3. **Ephemeral IP changes on stop/start.** If the question's app broke after a restart because clients hardcoded the IP → reserve a static address (or better, use a load balancer/DNS).
4. **Machine type change requires stop first.** No live resize of vCPU/RAM.
5. **Admin Activity vs Data Access audit logs**: Admin Activity is always on and free; Data Access is off by default (except BigQuery) — enable it *before* you need "who read the data". Retention: 400d vs 30d default.
6. **Sink writer identity permissions**: creating a sink prints a service account; until you grant it write access on the destination (e.g., BigQuery Data Editor), no logs arrive. Also, **sinks only export logs received after creation** — never retroactive.
7. **`_Required` bucket (400 days) cannot be changed or disabled**; `_Default` is configurable. Long-term cheap retention → export to Cloud Storage (Coldline/Archive) via sink.
8. **Uptime checks probe from outside** — the endpoint must be publicly reachable (or use private checks); firewall must allow the probes.
9. **VPC Flow Logs are enabled per subnet** (not per VPC or per VM) and are **sampled**, not full packet capture (Packet Mirroring is full capture).
10. **Metrics scope** is the answer for "one dashboard across many projects" — you don't merge projects; you add them to a monitoring metrics scope.
11. **Error Reporting vs Trace vs Profiler**: exceptions → Error Reporting; request latency across services → Trace; CPU/memory hotspots in code → Profiler. The exam loves swapping these.
12. **Cordon+drain before node maintenance** — deleting a node without draining causes avoidable disruption; drain respects PodDisruptionBudgets.
13. **`kubectl describe pod` for Pending, `kubectl logs` for CrashLoopBackOff** — Pending pods have no logs yet; their story is in the events.
14. **Bucket Lock is irreversible** — locking a retention policy can never be undone (short of waiting it out); expect a scare-quote question.
15. **Transfer Appliance vs Storage Transfer Service**: 300 TB over a 100 Mbps link → appliance (months online vs days shipped). S3 → GCS recurring sync → Storage Transfer Service, not gsutil cron jobs.

## 4.4 Official References

| Topic | Documentation path / search keywords |
|---|---|
| Stopping/starting VMs & billing | cloud.google.com/compute/docs/instances/stop-start-instance |
| OS Login | cloud.google.com/compute/docs/oslogin — "OS Login vs metadata SSH keys" |
| IAP TCP forwarding | cloud.google.com/iap/docs/using-tcp-forwarding — "SSH without external IP IAP" |
| Snapshots & schedules | cloud.google.com/compute/docs/disks/scheduled-snapshots |
| Moving VMs across zones | cloud.google.com/compute/docs/instances/moving-instance-across-zones |
| GKE cluster upgrades / release channels | cloud.google.com/kubernetes-engine/docs/concepts/release-channels |
| Troubleshooting GKE workloads | cloud.google.com/kubernetes-engine/docs/troubleshooting |
| Object lifecycle management | cloud.google.com/storage/docs/lifecycle — "GCS lifecycle rules JSON" |
| Object versioning | cloud.google.com/storage/docs/object-versioning |
| Signed URLs | cloud.google.com/storage/docs/access-control/signed-urls |
| Storage Transfer Service / Transfer Appliance | cloud.google.com/storage-transfer/docs, cloud.google.com/transfer-appliance/docs |
| Cloud Monitoring overview | cloud.google.com/monitoring/docs — "metrics scope multiple projects" |
| Ops Agent | cloud.google.com/monitoring/agent/ops-agent — "install Ops Agent memory metrics" |
| Alerting policies & uptime checks | cloud.google.com/monitoring/alerts, cloud.google.com/monitoring/uptime-checks |
| Cloud Logging, Log Router, sinks | cloud.google.com/logging/docs/export — "aggregated sinks", "sink writer identity" |
| Log retention | cloud.google.com/logging/docs/buckets — "_Required _Default retention" |
| Audit logs | cloud.google.com/logging/docs/audit — "Admin Activity vs Data Access audit logs" |
| VPC Flow Logs | cloud.google.com/vpc/docs/flow-logs |
| Error Reporting / Trace / Profiler | cloud.google.com/error-reporting/docs, cloud.google.com/trace/docs, cloud.google.com/profiler/docs |
# Sub-Agent 5 — IAM & Security Specialist (Domain 5, ~20%)

**Mission**: Configure access and security: the IAM model, role selection under least privilege, service accounts (the exam's favorite trap territory), audit visibility, and encryption/secrets basics. Day 6 material. Almost every question here is "choose the least-privileged way to allow X".

## 5.1 Core Concepts & Architecture

### The IAM Model

**Who** (principal) **can do what** (role = bundle of permissions) **on which resource** (attached at org/folder/project/resource level).

- **Principals**: Google Accounts, **service accounts**, Google Groups, Cloud Identity/Workspace domains, and the special `allAuthenticatedUsers` (any Google account anywhere) and `allUsers` (anyone on the internet — makes things public).
- **IAM policy**: a set of **bindings** (role → list of principals) attached to a resource. Policies **inherit down** the hierarchy and the **effective policy is the union** of the resource's policy and everything above it. **You cannot remove an inherited permission at a lower level with allow policies** — grant lower, not higher, when in doubt. (Newer *deny policies* and *IAM Conditions* exist: conditions grant time-/attribute-bounded access, e.g. "expires Dec 31".)
- **Role types**:

| Type | Examples | When |
|---|---|---|
| Basic (a.k.a. primitive) | Owner, Editor, Viewer | Almost never in production — far too broad; classic wrong answer |
| Predefined | roles/compute.instanceAdmin.v1, roles/storage.objectViewer | Default choice — curated, maintained by Google |
| Custom | your own permission bundle | Only when no predefined role fits; created at project or org level (NOT folder); you must maintain them |

- **Predefined roles worth memorizing**:

| Role | Grants |
|---|---|
| roles/viewer, editor, owner | Basic tiers (owner adds IAM + billing control) |
| roles/browser | See the resource hierarchy without accessing resources |
| roles/compute.instanceAdmin.v1 | Full control of VMs (not networks) |
| roles/compute.osLogin / osAdminLogin | SSH via OS Login (without / with sudo) |
| roles/storage.objectViewer / objectCreator / objectAdmin | Read / write-only / full-object control on GCS (admin of objects, not buckets) |
| roles/storage.admin | Buckets + objects |
| roles/bigquery.dataViewer / dataEditor | Read / edit datasets & tables |
| roles/bigquery.jobUser | Run queries (pair with dataViewer for "can query but not modify") |
| roles/pubsub.publisher / subscriber | Publish / consume on Pub/Sub |
| roles/run.invoker | Call a Cloud Run service |
| roles/container.developer / admin | Work with GKE workloads / manage clusters |
| roles/logging.viewer / privateLogViewer | Read logs / including Data Access logs |
| roles/monitoring.viewer | Read dashboards & metrics |
| roles/iam.serviceAccountUser | **Act as / attach** a service account (needed to deploy resources that run as that SA) |
| roles/iam.serviceAccountTokenCreator | Mint tokens = **impersonate** the SA |
| roles/iam.serviceAccountAdmin | Create/manage service accounts |
| roles/resourcemanager.projectIamAdmin | Manage a project's IAM policy |

- **Best practices** the exam grades you on: least privilege; **grant to groups, not individuals** (manage membership in the group as people rotate); prefer predefined over basic; attach at the *lowest* level that satisfies the need; use folders to apply policy to sets of projects.

### Service Accounts (SAs)

- Identity for **workloads** (VMs, GKE pods, Cloud Run, functions). Email form: `NAME@PROJECT_ID.iam.gserviceaccount.com`. No passwords/interactive login; auth is via keys or (preferably) attached identity + metadata-server tokens.
- **Dual nature** — the #1 conceptual trap:
  - SA **as a principal**: grant IAM roles *to* the SA so the workload can access resources ("give the VM's SA storage.objectAdmin on the bucket").
  - SA **as a resource**: grant users roles *on* the SA — `serviceAccountUser` to attach/act-as it, `serviceAccountTokenCreator` to impersonate it. A developer deploying a VM/Cloud Run service that runs as SA X needs `iam.serviceAccountUser` **on SA X**.
- **Default service accounts**: Compute Engine default SA is created with the API and historically gets **Editor** — too broad; best practice is a **user-managed SA per workload with minimal roles** (and org policies to stop the auto-grant).
- **Access scopes** (legacy, VM-level): OAuth scopes on the instance cap what the *default* credentials can do **regardless of IAM roles**. Effective access = **intersection of scopes and IAM roles**. Classic exam bug: "VM's SA has storage admin role but writes to GCS fail with 403" → the VM has the default `devstorage.read_only` scope → stop VM, set `--scopes=cloud-platform` (recommended) and control real access with IAM.
- **SA keys**: downloadable JSON credentials — a security liability (no expiry, leakable). Prefer: attached SAs + Application Default Credentials, **SA impersonation** (`--impersonate-service-account`), **Workload Identity** (GKE pods → SA mapping without keys), and **Workload Identity Federation** (external systems — AWS, GitHub Actions — get GCP tokens without keys). Org policy `iam.disableServiceAccountKeyCreation` can ban keys outright.

### Visibility & Guardrails

- **Audit logs** answer "who did what, where, when" (see Domain 4 for types/retention). Viewing Data Access logs requires `roles/logging.privateLogViewer`.
- **Policy Troubleshooter** (IAM console): "why does/doesn't this user have this permission on this resource?" — the debugging answer for access mysteries.
- **IAM Recommender**: suggests removing unused permissions (least-privilege hygiene at scale).
- **Organization policies** (org/folder/project constraints — different from IAM): e.g., `constraints/compute.vmExternalIpAccess` (block external IPs), `iam.allowedPolicyMemberDomains` (domain-restricted sharing), `iam.disableServiceAccountKeyCreation`. IAM = who can act; org policy = what is allowed at all.

### Encryption & Secrets (associate-level depth)

- Everything is **encrypted at rest by default** (Google-managed keys) — no action needed.
- **CMEK** (Customer-Managed Encryption Keys, via **Cloud KMS**): you control rotation/revocation; compliance answer. **CSEK** (Customer-Supplied): you provide raw keys per request; heavy operational burden — rarely correct.
- **Secret Manager**: store API keys/passwords with versioning + IAM (`roles/secretmanager.secretAccessor`); the answer over "env vars / config files in the image".

## 5.2 Hands-on Examples

### Lab A: Inspecting and granting roles

```bash
# Who can do what in the project?
gcloud projects get-iam-policy ace-prep-2026

# Grant a group (best practice) viewer on the project
gcloud projects add-iam-policy-binding ace-prep-2026 \
    --member="group:devs@example.com" --role="roles/viewer"

# Grant a user query-only BigQuery access (two roles pattern)
gcloud projects add-iam-policy-binding ace-prep-2026 \
    --member="user:ana@example.com" --role="roles/bigquery.jobUser"
bq add-iam-policy-binding --member="user:ana@example.com" \
    --role="roles/bigquery.dataViewer" sales_ds   # dataset-level, least privilege

# Bucket-level grant (resource-level beats project-level for least privilege)
gcloud storage buckets add-iam-policy-binding gs://ace-prep-data \
    --member="user:bob@example.com" --role="roles/storage.objectViewer"

# Time-bound access with an IAM condition
gcloud projects add-iam-policy-binding ace-prep-2026 \
    --member="user:temp@example.com" --role="roles/compute.viewer" \
    --condition='expression=request.time < timestamp("2026-08-01T00:00:00Z"),title=expires-aug1'

# Remove a binding
gcloud projects remove-iam-policy-binding ace-prep-2026 \
    --member="user:bob@example.com" --role="roles/editor"
```

### Lab B: Service account lifecycle, least privilege, impersonation

```bash
# Create a purpose-built SA
gcloud iam service-accounts create app-backend \
    --display-name="App backend SA"

# Grant the SA (as principal) exactly what it needs, at resource level
gcloud storage buckets add-iam-policy-binding gs://ace-prep-data \
    --member="serviceAccount:app-backend@ace-prep-2026.iam.gserviceaccount.com" \
    --role="roles/storage.objectAdmin"

# Let a developer ACT AS the SA (deploy things that run as it)
gcloud iam service-accounts add-iam-policy-binding \
    app-backend@ace-prep-2026.iam.gserviceaccount.com \
    --member="user:ana@example.com" --role="roles/iam.serviceAccountUser"

# Attach the SA to a VM with the recommended broad scope + IAM control
gcloud compute instances create app-2 --zone=us-central1-a \
    --service-account=app-backend@ace-prep-2026.iam.gserviceaccount.com \
    --scopes=cloud-platform

# Impersonation instead of keys (needs serviceAccountTokenCreator on the SA)
gcloud storage ls gs://ace-prep-data \
    --impersonate-service-account=app-backend@ace-prep-2026.iam.gserviceaccount.com

# Keys: know the command AND that it's discouraged
gcloud iam service-accounts keys create key.json \
    --iam-account=app-backend@ace-prep-2026.iam.gserviceaccount.com
gcloud iam service-accounts keys list \
    --iam-account=app-backend@ace-prep-2026.iam.gserviceaccount.com
```

### Lab C: Custom roles

```bash
# Find the permissions a resource type supports
gcloud iam list-testable-permissions //cloudresourcemanager.googleapis.com/projects/ace-prep-2026 | head

# Start from a predefined role and trim
gcloud iam roles describe roles/storage.objectViewer

gcloud iam roles create bucketAuditor --project=ace-prep-2026 \
    --title="Bucket Auditor" \
    --permissions=storage.buckets.get,storage.buckets.list,storage.objects.list \
    --stage=GA

gcloud projects add-iam-policy-binding ace-prep-2026 \
    --member="group:audit@example.com" \
    --role="projects/ace-prep-2026/roles/bucketAuditor"
```

### Lab D: Fixing the classic scopes bug (do this once — it teaches the trap)

```bash
# Symptom: VM's SA has roles/storage.admin but uploads fail with 403 insufficient scopes
gcloud compute instances describe web-1 --zone=us-central1-a \
    --format="value(serviceAccounts[].scopes)"     # shows devstorage.read_only
gcloud compute instances stop web-1 --zone=us-central1-a
gcloud compute instances set-service-account web-1 --zone=us-central1-a \
    --service-account=app-backend@ace-prep-2026.iam.gserviceaccount.com \
    --scopes=cloud-platform
gcloud compute instances start web-1 --zone=us-central1-a
```

### Lab E: Console investigation drills

- **IAM & Admin → Policy Troubleshooter**: pick principal + resource + permission → see exactly which binding grants/denies it.
- **IAM & Admin → IAM**: the "Security insights" / over-granted permissions recommendations (IAM Recommender).
- **Logs Explorer**: filter `protoPayload.methodName="SetIamPolicy"` — who changed permissions and when.

## 5.3 Common Exam Pitfalls

1. **Editor/Owner is (almost) never the answer.** Least privilege means the narrowest predefined role at the narrowest scope. "Grant Editor so they can restart VMs" → wrong; `compute.instanceAdmin.v1` (or narrower) is right.
2. **`serviceAccountUser` vs `serviceAccountTokenCreator`**: attach/act-as when deploying vs actively impersonate/mint tokens. Deploying a Compute/Cloud Run workload running as SA X requires serviceAccountUser **on that SA** — a missing-permission error during deployment even though the user can create VMs is this exact gap.
3. **Scopes ∩ IAM = effective access.** 403s from a VM despite generous IAM roles → check access scopes (default SA + default scopes = storage read-only). Changing scopes requires stopping the VM. Best practice: user-managed SA + `cloud-platform` scope + IAM for control.
4. **Roles are granted, permissions are not.** You can never grant a bare permission (e.g., `compute.instances.start`) directly to a user — it must travel inside a (possibly custom) role.
5. **You can't subtract inherited access with allow policies.** If Editor is granted at the org level, project-level fiddling won't remove it — fix the grant where it lives (deny policies exist but are advanced/rare in ACE).
6. **allUsers vs allAuthenticatedUsers**: "public website bucket" → `allUsers` + storage.objectViewer. `allAuthenticatedUsers` is NOT more secure in any meaningful way (any Gmail account counts) — a favorite distractor.
7. **Groups over individuals**: "New team member needs the same access as the team" → add to the Google Group; do not clone individual bindings.
8. **Custom roles live at project or org level — not folder** — and you own their lifecycle (new permissions for new features are not auto-added, unlike predefined roles).
9. **SA keys are the last resort.** Ranked answers: attached SA/ADC > Workload Identity (GKE) / Workload Identity Federation (external) > impersonation > keys. "GitHub Actions needs GCP access without storing secrets" → Workload Identity Federation.
10. **Default Compute SA has Editor** (legacy behavior) — flagged in questions as the risk to remediate: create dedicated minimal SAs; org policy to disable auto-grants.
11. **"Who deleted the VM?" → Admin Activity audit logs** (always on). "Who downloaded the object?" → Data Access logs, which must have been enabled beforehand — if they weren't, the honest answer is "you can't know".
12. **Org policy ≠ IAM policy.** Blocking ALL external IPs org-wide is an organization policy constraint, not an IAM role trick.
13. **Cloud KMS roles separation**: granting someone `cloudkms.admin` does not let them decrypt (needs `cryptoKeyDecrypter`) — separation of duties by design.
14. **Public means public**: making a bucket public triggers warnings and (often) domain-restricted-sharing org policy blocks; signed URLs are the temporary-external-access answer, not `allUsers`.

## 5.4 Official References

| Topic | Documentation path / search keywords |
|---|---|
| IAM overview & policy inheritance | cloud.google.com/iam/docs/overview — "IAM policy inheritance union" |
| Understanding roles (full role list) | cloud.google.com/iam/docs/understanding-roles — "predefined roles list" |
| IAM best practices | cloud.google.com/iam/docs/using-iam-securely — "least privilege groups" |
| Custom roles | cloud.google.com/iam/docs/creating-custom-roles |
| IAM Conditions | cloud.google.com/iam/docs/conditions-overview |
| Service accounts overview | cloud.google.com/iam/docs/service-account-overview — "service account as resource and principal" |
| Attach SAs to resources | cloud.google.com/iam/docs/attach-service-accounts |
| Access scopes (legacy) | cloud.google.com/compute/docs/access/service-accounts — "access scopes vs IAM roles" |
| SA impersonation | cloud.google.com/iam/docs/service-account-impersonation |
| Workload Identity (GKE) | cloud.google.com/kubernetes-engine/docs/concepts/workload-identity |
| Workload Identity Federation | cloud.google.com/iam/docs/workload-identity-federation |
| Best practices for SA keys | cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys |
| Policy Troubleshooter | cloud.google.com/policy-intelligence/docs/troubleshoot-access |
| Organization policy constraints | cloud.google.com/resource-manager/docs/organization-policy/org-policy-constraints |
| Cloud KMS / CMEK | cloud.google.com/kms/docs — "CMEK vs CSEK vs default encryption" |
| Secret Manager | cloud.google.com/secret-manager/docs |
| Audit logs | cloud.google.com/logging/docs/audit — "GCP audit logs types retention" |

# Day 7 — Full Rehearsal & Exam-Day Playbook

## Morning: Timed Mock

1. Take the **official sample questions** first (linked from the certification page) untimed, as a warm-up.
2. Then sit a full **50-question, 2-hour timed mock** from your chosen practice source. Simulate exam conditions: no docs, no pausing.
3. Scoring rubric for readiness: **≥80%** on a fresh mock = green light; 70-80% = focus remediation on the two weakest domains; <70% = consider rescheduling a few days out.

## Afternoon: Remediation Protocol

For every wrong or lucky-guess answer: (1) identify which domain and which *decision pattern* it tested; (2) reread that section of the relevant Sub-Agent module; (3) rewrite the question's correct reasoning in one sentence in your own words. Re-read all five "Common Exam Pitfalls" lists end to end — they are the distilled trap catalog.

## The Ten Decision Patterns to Rehearse One Last Time

1. Compute chooser: GCE vs GKE vs Cloud Run vs functions (state, containers, ops burden, scale-to-zero).
2. Storage class by access frequency + minimum durations (30/90/365).
3. Database chooser: SQL vs Spanner vs Firestore vs Bigtable vs BigQuery vs Memorystore.
4. Load balancer chooser: protocol + global/regional + internal/external.
5. Least-privilege role selection + group grants + resource-level scope.
6. Service account patterns: act-as vs impersonate vs keys vs Workload Identity; scopes ∩ IAM.
7. HA vs scaling: regional MIG / regional cluster / Cloud SQL HA vs read replicas.
8. Cost levers: Spot vs CUD vs SUD; stopped-VM billing; egress; budgets don't cap.
9. Observability routing: which tool (metric/log/trace/error/profiler) and which log sink destination.
10. Connectivity: VPN vs Interconnect vs peering vs Shared VPC; NAT and Private Google Access for private VMs.

## Exam-Day Tactics

- Time budget: ~2 minutes/question; first pass answer everything, flag ~10 for review; second pass the flags. Never leave blanks — no penalty for guessing.
- Read the last sentence of long scenarios first — it contains the actual question; then scan the scenario for the constraint keywords (cost, HA, least privilege, no code changes, managed).
- Eliminate first: basic roles, Deployment Manager, single-zone answers to HA questions, and "SSH in and fix by hand" answers to automation questions are usually safe eliminations.
- Two answers look right? Prefer the more **managed**, more **least-privileged**, more **Google-recommended** option.
- Online-proctored: test your setup the day before; room scan, one screen, empty desk. Onsite: arrive 30 min early with ID.

Good luck — trust the reps you put in this week.

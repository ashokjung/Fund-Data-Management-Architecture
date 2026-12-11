---
marp: true
theme: fund
paginate: true
size: 16:9
footer: "FUND DATA MANAGEMENT PLATFORM | ARCHITECTURE & DECISIONS | __VERSION__"
title: Enterprise Fund Data Management Platform
description: End-to-end architecture for ingestion, data mastering, real-time distribution and reporting
---

<!-- _class: title -->
<!-- _paginate: false -->

# ENTERPRISE FUND DATA MANAGEMENT PLATFORM

<p class="tag">End-to-end architecture for ingestion, data mastering,<br>real-time distribution and reporting</p>

<div class="row flow">
<div class="card"><b>6 independent providers</b><span>Heterogeneous data, formats and identifiers</span></div>
<div class="card teal ctr"><b>One trusted golden record</b><span>Identity resolution + attribute survivorship</span></div>
<div class="card"><b>Multiple consumers</b><span>Operational APIs + analytical reporting</span></div>
</div>

---

# Business problem and design objectives

<p class="sub">The challenge is trusted consolidation—not simply file ingestion.</p>

<div class="row tight">
<div class="card"><b>Source complexity</b><span>6 providers • CSV / JSON / XML / APIs • different schemas and identifiers</span></div>
<div class="card"><b>Data ambiguity</b><span>Overlap • duplicates • conflicting attributes • freshness differences</span></div>
<div class="card"><b>Consumer expectations</b><span>Low-latency fund lookup • change notifications • historical reporting</span></div>
</div>

<p class="lane t">ILLUSTRATIVE INPUT SCALE</p>
<div class="row tight">
<div class="card teal ctr metric"><b>3,000+</b><span>Fund records / cycle (500 per provider)</span></div>
<div class="card teal ctr metric"><b>50</b><span>Entities per fund</span></div>
<div class="card teal ctr metric"><b>5</b><span>Fields per entity</span></div>
<div class="card teal ctr metric"><b>~750,000</b><span>Field values / cycle</span></div>
</div>

<div class="callout"><strong>Design objective:</strong> create a governed, traceable golden record for each fund/share class, preserve every source value, and publish fit-for-purpose views to operational and analytical consumers.</div>

---

# Architecture principles

<p class="sub">Use the simplest architecture that meets the business latency, quality and control requirements.</p>

<div class="grid3 fill">
<div class="card"><b>Canonical, not provider-led</b><span>Provider adapters translate external schemas into governed business contracts.</span></div>
<div class="card"><b>Mastering is attribute-level</b><span>Authority and survivorship differ by attribute and fund domain.</span></div>
<div class="card"><b>Raw data is immutable</b><span>Retain original payloads for replay, audit and dispute resolution.</span></div>
<div class="card"><b>Separate serving workloads</b><span>Operational APIs and analytical reporting should not compete for the same resources.</span></div>
<div class="card"><b>Events for change propagation</b><span>Consumers subscribe to versioned changes; APIs provide current state.</span></div>
<div class="card teal"><b>Governance by design</b><span>Lineage, data quality, access control and audit span every processing stage.</span></div>
</div>

---

# Logical architecture

<p class="sub" style="margin-bottom:14px">Hybrid batch + event ingestion; centralized mastering; independent operational and analytical serving.</p>

<div class="row tight" style="margin-bottom:12px">
<div class="card xs ctr"><b>Provider 1</b><span>File / API</span></div>
<div class="card xs ctr"><b>Provider 2</b><span>File / API</span></div>
<div class="card xs ctr"><b>Provider 3</b><span>File / API</span></div>
<div class="card xs ctr"><b>Provider 4</b><span>File / API</span></div>
<div class="card xs ctr"><b>Provider 5</b><span>File / API</span></div>
<div class="card xs ctr"><b>Provider 6</b><span>File / API</span></div>
</div>

<p class="lane" style="margin:0 0 4px">INGEST ▼</p>
<div class="row flow" style="margin-bottom:10px">
<div class="card sm ctr"><b>Provider adapters</b><span>SFTP • REST • CSV / XML / JSON</span></div>
<div class="card sm ctr"><b>Event backbone</b><span>Kafka / Pub/Sub • schema registry</span></div>
<div class="card sm ctr"><b>Raw landing / Bronze</b><span>Immutable payloads • manifests • replay</span></div>
</div>

<p class="lane t" style="margin:0 0 4px">PROCESS &amp; MASTER ▼</p>
<div class="row flow" style="margin-bottom:10px">
<div class="card sm ctr"><b>Standardization / Silver</b><span>Mapping • validation • enrichment</span></div>
<div class="card sm ctr"><b>Identity + survivorship</b><span>Match • resolve • exception workflow</span></div>
<div class="card sm teal ctr"><b>Golden record / Gold</b><span>Versioned master • provenance • audit</span></div>
</div>

<p class="lane" style="margin:0 0 4px">SERVE ▼</p>
<div class="row" style="margin-bottom:10px">
<div class="card sm ctr"><b>Operational serving</b><span>PostgreSQL / cache • REST API</span></div>
<div class="card sm ctr"><b>Event distribution</b><span>FundUpdated • NAVUpdated</span></div>
<div class="card sm ctr"><b>Analytical serving</b><span>Lakehouse / warehouse • BI</span></div>
</div>

<p class="small"><strong>Cross-cutting:</strong> IAM • encryption • lineage • data catalog • quality metrics • observability • CI/CD • DR</p>

---

# Ingestion and normalization

<p class="sub">Keep provider-specific complexity at the edge; standardize once at the platform boundary.</p>

<p class="lane">1 · INGEST AT THE EDGE</p>
<div class="row flow">
<div class="card"><b>Provider adapters</b><span>One adapter per provider, file/API parsing, authentication, schema detection</span></div>
<div class="card"><b>Ingestion envelope</b><span>providerId • sourceRecordId • schemaVersion • source timestamp • payload</span></div>
<div class="card"><b>Raw immutable zone</b><span>Original bytes/payload • checksum • arrival metadata • replay key</span></div>
</div>

<p class="lane t">2 · STANDARDIZE ONCE</p>
<div class="row flow">
<div class="card teal"><b>Canonical mapping</b><span>Provider field → canonical field; units, codes, dates and currencies</span></div>
<div class="card teal"><b>Contract validation</b><span>Schema compatibility • required fields • type and domain checks</span></div>
<div class="card teal"><b>Processing controls</b><span>Idempotency • retries • DLQ • replay • batch manifests</span></div>
</div>

<div class="callout"><strong>Design note:</strong> the ingestion envelope is metadata around the source payload; it is not the canonical fund model. Preserve original provider values and schema versions.</div>

---

# Identity resolution and golden record

<p class="sub">Match the fund/share-class identity first; resolve each attribute using its own authority policy.</p>

<div class="row flow">
<div class="card ctr"><b>1. Deterministic matching</b><span>Validated ISIN / LEI / provider cross-reference</span></div>
<div class="card ctr"><b>2. Composite matching</b><span>Name + domicile + currency + legal form</span></div>
<div class="card ctr"><b>3. Fuzzy / human review</b><span>Confidence threshold; ambiguous pairs quarantined</span></div>
</div>

<div class="row flow" style="width:78%;margin:0 auto 18px">
<div class="card ctr"><b>Attribute-level survivorship</b><span>Authority matrix • validity • freshness • quality • policy version</span></div>
<div class="card teal ctr"><b>Golden record</b><span>Master ID • record version • effective dates • selected values • provenance</span></div>
</div>

<p class="note">Example: Provider B may be authoritative for NAV, while Provider A is authoritative for legal domicile.</p>

Never discard losing candidates. Retain source value, source timestamp, validation result, resolution rule and decision history for audit and reconciliation.

---

# Canonical data model and storage

<p class="sub">Separate operational mastering from analytical history; preserve provenance at attribute level.</p>

<p class="lane">CORE ENTITIES</p>
<div class="row flow tight" style="gap:40px">
<div class="card sm ctr"><b>FUND</b><span>fund_id • name • domicile • status</span></div>
<div class="card sm ctr"><b>FUND SHARE CLASS</b><span>share_class_id • fund_id • currency</span></div>
<div class="card sm ctr"><b>FUND ENTITY</b><span>entity_id • type • relationship</span></div>
<div class="card sm ctr"><b>FUND ATTRIBUTE</b><span>attribute • value • effective date</span></div>
</div>

<p class="lane t">GOVERNANCE &amp; TRACEABILITY</p>
<div class="row tight">
<div class="card sm teal ctr"><b>IDENTIFIER CROSS-REFERENCE</b><span>ISIN / LEI / provider ID / internal ID</span></div>
<div class="card sm teal ctr"><b>ATTRIBUTE PROVENANCE</b><span>Provider • source value • source time</span></div>
<div class="card sm teal ctr"><b>RESOLUTION AUDIT</b><span>Policy version • winner • reason • reviewer</span></div>
</div>

<p class="lane">STORAGE PATTERN</p>
<div class="row tight">
<div class="card sm ctr"><b>Object store</b><span>Raw CSV / JSON / XML</span></div>
<div class="card sm ctr"><b>Relational master</b><span>Current state + temporal history</span></div>
<div class="card sm ctr"><b>Cache / read model</b><span>Hot fund lookup</span></div>
<div class="card sm ctr"><b>Lakehouse</b><span>History + BI models</span></div>
</div>

---

# Consumer distribution patterns

<p class="sub">Expose current state through APIs; publish changes as versioned events; isolate reporting workloads.</p>

<div class="row" style="width:40%;margin:0 auto 12px">
<div class="card teal ctr"><b>Golden record / master store</b><span>Authoritative current state</span></div>
</div>
<p class="lane" style="text-align:center">▼ &nbsp; SERVE &nbsp; ▼</p>

<div class="row">
<div class="card ctr"><b>Operational API layer</b><span>REST • OAuth2 • pagination • filters • rate limits</span></div>
<div class="card ctr"><b>Event distribution</b><span>FundCreated • FundUpdated • NAVUpdated • schema version</span></div>
</div>
<p class="lane" style="text-align:center">▼ &nbsp; CONSUME &nbsp; ▼</p>
<div class="row">
<div class="card ctr"><b>Real-time applications</b><span>Query current state; cache; track recordVersion</span></div>
<div class="card ctr"><b>Reporting / analytics</b><span>CDC or event-fed lakehouse; historical snapshots; BI</span></div>
</div>

<div class="callout"><strong>Consumer contract:</strong> at-least-once delivery + idempotent processing; events carry keys and versions, APIs retrieve authoritative current state.</div>

---

# Architecture decisions and trade-offs

<p class="sub">Explain why the selected option fits the business constraints—and where complexity is intentionally avoided.</p>

| Decision | Choice | Trade-off / Rationale |
|---|---|---|
| Batch vs streaming | Hybrid | Batch is cheaper for scheduled files, streaming only where freshness SLA requires it. |
| Point-to-point vs event backbone | Event backbone | Decouples producers and consumers, adds schema and operations discipline. |
| Exact vs fuzzy matching | Hybrid | Deterministic first, fuzzy only with confidence thresholds and review. |
| Monolith vs microservices | Modular first | Volume alone does not justify many services, extract by ownership/scaling boundary. |
| Single DB vs polyglot | Polyglot | Operational consistency and analytical throughput have different access patterns. |
| REST vs events | Both | REST for query/current state, events for change notification and fan-out. |

---

# NFRs, security and operational resilience

<p class="sub">Treat the numbers as proposed starting points; confirm them with business owners and consumers.</p>

<div class="grid3 fill">
<div class="card"><b>API latency</b><span><strong>p95 &lt; 200 ms</strong><br>Cache, indexes, query shaping</span></div>
<div class="card"><b>Availability</b><span><strong>99.95% target</strong><br>Multi-zone, health checks, failover</span></div>
<div class="card"><b>Freshness</b><span><strong>Per-provider SLA</strong><br>Timestamp and staleness indicators</span></div>
<div class="card"><b>Recovery</b><span><strong>Illustrative RPO 5m / RTO 30m</strong><br>PITR, backups, DR exercises</span></div>
<div class="card"><b>Security</b><span><strong>TLS + encryption at rest</strong><br>IAM, KMS, secrets, network controls</span></div>
<div class="card"><b>Auditability</b><span><strong>Attribute-level lineage</strong><br>Immutable audit, policy versioning</span></div>
</div>

<div class="callout">Monitor both service health and data health: a healthy API can still return stale or incomplete fund data. Track freshness, quality, reconciliation and consumer lag as first-class SLOs.</div>

---

# Delivery roadmap and success measures

<p class="sub">Deliver a thin end-to-end slice first, then scale provider coverage and controls.</p>

<div class="row flow tight" style="gap:36px">
<div class="card"><b>1. Foundation</b><span><strong>Weeks 1–4</strong><br>Canonical model • raw zone • provider adapters • first 2 providers</span></div>
<div class="card teal"><b>2. Mastering</b><span><strong>Weeks 5–8</strong><br>Normalization • identity matching • quality • survivorship • exception workflow</span></div>
<div class="card"><b>3. Serving</b><span><strong>Weeks 9–12</strong><br>REST APIs • events • first consumer • analytical pipeline • dashboards</span></div>
<div class="card teal"><b>4. Hardening</b><span><strong>Weeks 13–16</strong><br>Remaining providers • lineage • security • performance • DR • production</span></div>
</div>

<p class="lane" style="font-size:18px;color:#132A4A;margin-top:18px">Measure outcomes</p>
<div class="grid4">
<div class="card sm ctr"><b>Ingestion success</b></div>
<div class="card sm ctr"><b>Golden record coverage</b></div>
<div class="card sm ctr"><b>DQ pass rate</b></div>
<div class="card sm ctr"><b>Manual match rate</b></div>
<div class="card sm ctr"><b>Data freshness</b></div>
<div class="card sm ctr"><b>API P95 latency</b></div>
<div class="card sm ctr"><b>Event lag</b></div>
<div class="card sm ctr"><b>Reconciliation variance</b></div>
</div>

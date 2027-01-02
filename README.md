<!-- AUTO-GENERATED from README.template.md — do not edit by hand -->
<div align="center">

# Himanshu Verma

**Maintainer of [Kepler](https://github.com/sustainable-computing-io/kepler), a CNCF Sandbox project** · Technical Committee member · [listed in MAINTAINERS.md](https://github.com/sustainable-computing-io/kepler/blob/main/MAINTAINERS.md)

Backend & infrastructure

Guest on [Apache PlusOne](https://plusone.apache.org/2026/11/02/apache-hugegraph-with-himanshu-verma/), the official ASF podcast, talking about Apache HugeGraph (Nov 2026)

Member of GitHub's [Maintainer Community](https://github.blog/open-source/maintainers/calling-all-open-source-maintainers/) (Nov 2026)

[Portfolio](https://killl.me) · [LinkedIn](https://linkedin.com/in/himanshu-verma-40755a359) · [X](https://x.com/Bitflicker64)

</div>

Maintainer and Technical Committee member on [Kepler](https://github.com/sustainable-computing-io/kepler), a CNCF Sandbox project that measures the energy use of Kubernetes workloads. I work on its GPU device layer, Helm manifests and e2e/CI, and review across the project.

I work on reliable infrastructure: Docker/ops tooling, networking observability, and production graph systems. **220 merged upstream PRs** across the Apache HugeGraph ecosystem, Cilium, PipeCD, and others — healthchecks, process supervision, networking, auth, CI, and docs that keep systems operable.

Currently contributing around Kubernetes, containerd, Cilium, and chaos/observability tooling.

## Talks and media

- **Apache PlusOne, the official podcast of the Apache Software Foundation (November 2026):** [Apache HugeGraph, with Himanshu Verma](https://www.youtube.com/watch?v=yuq_AQ0C4cI) ([audio and episode page](https://plusone.apache.org/2026/11/02/apache-hugegraph-with-himanshu-verma/)). Why graphs matter for AI retrieval, how HugeGraph compares to Neo4j, JanusGraph and Apache AGE, the 1.8 release work, and how to start contributing.

## Upstream work

| Project | PRs | Focus |
| --- | --- | --- |
| [Apache HugeGraph ecosystem](https://github.com/pulls?q=is%3Apr+author%3Abitflicker64+org%3Aapache+hugegraph) | 152 merged · 12 open | Docker healthchecks, process supervision, bridge networking, CI, auth, and ops docs.<br><sub>Latest: <a href="https://github.com/apache/hugegraph-doc/pull/616">#616</a> — ci: keep repository guides from blocking documentation publication</sub> |
| [Cilium / Hubble](https://github.com/cilium/cilium/pulls?q=is%3Apr+author%3Abitflicker64) | 7 merged | Hubble metrics label parsing, docs fixes, contributor tooling cleanup.<br><sub>Latest: <a href="https://github.com/cilium/cilium/pull/48870">#48870</a> — helm: allow removing port 80 from the cilium-ingress service</sub> |
| [containerd](https://github.com/containerd/containerd/pulls?q=is%3Apr+author%3Abitflicker64) | 0 merged | Content-store size filtering (`AdaptInfo`) and CRI-adjacent work. |
| [Kubernetes ecosystem](https://github.com/pulls?q=is%3Apr+author%3Abitflicker64+(repo%3Akubernetes%2Fkubernetes+OR+repo%3Achaos-mesh%2Fchaos-mesh+OR+repo%3Asustainable-computing-io%2Fkepler+OR+repo%3Apipe-cd%2Fpipecd)) | 7 merged · 3 open | Cluster tooling, chaos e2e hygiene, energy exporter manifests, CD docs.<br><sub>Latest: <a href="https://github.com/sustainable-computing-io/kepler/pull/2600">#2600</a> — ci: add a GPU e2e workflow for the CNCF A10 runner</sub> |

## Open PRs

Live snapshot of open pull requests in upstream orgs (auto-refreshed).

- [apache/hugegraph#3633](https://github.com/apache/hugegraph/pull/3633) — fix(core): don't lose updates or removals in a transaction
- [apache/hugegraph#3627](https://github.com/apache/hugegraph/pull/3627) — fix(server): lock the row during a single REST update
- [apache/hugegraph#3623](https://github.com/apache/hugegraph/pull/3623) — fix(server): keep old values out of the vertex and edge caches
- [apache/hugegraph#3621](https://github.com/apache/hugegraph/pull/3621) — fix(store): fail single-partition reads that may miss writes
- [apache/hugegraph#3615](https://github.com/apache/hugegraph/pull/3615) — fix(server): save the result of a task before its status
- [apache/hugegraph#3612](https://github.com/apache/hugegraph/pull/3612) — fix(server): keep schema changes made through two Servers
- [apache/hugegraph#3606](https://github.com/apache/hugegraph/pull/3606) — fix(server): let one server create the system schema
- [apache/hugegraph#3383](https://github.com/apache/hugegraph/pull/3383) — fix(pd): wait for a ReadIndex before serving get and scanPrefix
- [apache/hugegraph#3382](https://github.com/apache/hugegraph/pull/3382) — fix(pd): make the TTL cleanup delete the expired key under its marker
- [apache/hugegraph-doc#617](https://github.com/apache/hugegraph-doc/pull/617) — docs: align core bilingual guides with master and native OINK components
- [apache/hugegraph-doc#604](https://github.com/apache/hugegraph-doc/pull/604) — docs(auth): clarify logout propagation time
- [apache/hugegraph-doc#596](https://github.com/apache/hugegraph-doc/pull/596) — fix(dist): verify the SDK used to rebuild Computer

## Stats

<p align="center">
  <img height="170em" src="https://github-readme-stats-one-bice.vercel.app/api?username=bitflicker64&show_icons=true&theme=transparent&hide_border=true&title_color=38C2FF&text_color=BDC3CF&icon_color=38C2FF&count_private=true&include_all_commits=true" alt="GitHub stats"/>
  <img height="170em" src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=bitflicker64&layout=compact&theme=transparent&hide_border=true&title_color=38C2FF&text_color=BDC3CF&card_width=445" alt="top languages"/>
</p>

## Tools

Java · Go · Python · JavaScript · SQL · Spring Boot · Kubernetes · Docker · containerd · Cilium · GitHub Actions · Linux

---

<sub>Auto-updated 2027-01-02 06:42 UTC · [workflow](.github/workflows/update-readme.yml)</sub>

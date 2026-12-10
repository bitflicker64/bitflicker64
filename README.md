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

I work on reliable infrastructure: Docker/ops tooling, networking observability, and production graph systems. **126 merged upstream PRs** across the Apache HugeGraph ecosystem, Cilium, PipeCD, and others — healthchecks, process supervision, networking, auth, CI, and docs that keep systems operable.

Currently contributing around Kubernetes, containerd, Cilium, and chaos/observability tooling.

## Talks and media

- **Apache PlusOne, the official podcast of the Apache Software Foundation (November 2026):** [Apache HugeGraph, with Himanshu Verma](https://www.youtube.com/watch?v=yuq_AQ0C4cI) ([audio and episode page](https://plusone.apache.org/2026/11/02/apache-hugegraph-with-himanshu-verma/)). Why graphs matter for AI retrieval, how HugeGraph compares to Neo4j, JanusGraph and Apache AGE, the 1.8 release work, and how to start contributing.

## Upstream work

| Project | PRs | Focus |
| --- | --- | --- |
| [Apache HugeGraph ecosystem](https://github.com/pulls?q=is%3Apr+author%3Abitflicker64+org%3Aapache+hugegraph) | 93 merged · 4 open | Docker healthchecks, process supervision, bridge networking, CI, auth, and ops docs.<br><sub>Latest: <a href="https://github.com/apache/hugegraph/pull/3481">#3481</a> — fix(server): keep schema caches current across HStore Servers</sub> |
| [Cilium / Hubble](https://github.com/cilium/cilium/pulls?q=is%3Apr+author%3Abitflicker64) | 7 merged | Hubble metrics label parsing, docs fixes, contributor tooling cleanup.<br><sub>Latest: <a href="https://github.com/cilium/cilium/pull/48870">#48870</a> — helm: allow removing port 80 from the cilium-ingress service</sub> |
| [containerd](https://github.com/containerd/containerd/pulls?q=is%3Apr+author%3Abitflicker64) | 0 merged · 1 open | Content-store size filtering (`AdaptInfo`) and CRI-adjacent work.<br><sub>Open: <a href="https://github.com/containerd/containerd/pull/13576">#13576</a> — content: support size based filtering in AdaptInfo</sub> |
| [Kubernetes ecosystem](https://github.com/pulls?q=is%3Apr+author%3Abitflicker64+(repo%3Akubernetes%2Fkubernetes+OR+repo%3Achaos-mesh%2Fchaos-mesh+OR+repo%3Asustainable-computing-io%2Fkepler+OR+repo%3Apipe-cd%2Fpipecd)) | 7 merged · 5 open | Cluster tooling, chaos e2e hygiene, energy exporter manifests, CD docs.<br><sub>Latest: <a href="https://github.com/sustainable-computing-io/kepler/pull/2600">#2600</a> — ci: add a GPU e2e workflow for the CNCF A10 runner</sub> |

## Open PRs

Live snapshot of open pull requests in upstream orgs (auto-refreshed).

- [apache/hugegraph#3383](https://github.com/apache/hugegraph/pull/3383) — fix(pd): wait for a ReadIndex before serving get and scanPrefix
- [apache/hugegraph#3382](https://github.com/apache/hugegraph/pull/3382) — fix(pd): make the TTL cleanup delete the expired key under its marker
- [apache/hugegraph#3376](https://github.com/apache/hugegraph/pull/3376) — feat(pd): commit schema keys and a per-graph record as one raft entry
- [apache/hugegraph-doc#560](https://github.com/apache/hugegraph-doc/pull/560) — docs(helm): list Helm under Operate and fix optional engine details
- [containerd/containerd#13576](https://github.com/containerd/containerd/pull/13576) — content: support size based filtering in AdaptInfo
- [kubernetes/kubernetes#142241](https://github.com/kubernetes/kubernetes/pull/142241) — Mask static pod URL headers served by kubelet /configz
- [kubernetes/kubernetes#142240](https://github.com/kubernetes/kubernetes/pull/142240) — controller: pad the pod template hash to a fixed length
- [kubernetes/kubernetes#138949](https://github.com/kubernetes/kubernetes/pull/138949) — cluster/addons/addon-manager: fix stale registry reference in README
- [chaos-mesh/chaos-mesh#4930](https://github.com/chaos-mesh/chaos-mesh/pull/4930) — chore(ui): remove stale jss-to-styled codemod comment
- [chaos-mesh/chaos-mesh#4929](https://github.com/chaos-mesh/chaos-mesh/pull/4929) — fix(ui): add dedicated icon for BlockChaos
- [deepchem/deepchem#5031](https://github.com/deepchem/deepchem/pull/5031) — [Docs] Add contributing your first featurizer developer guide
- [NousResearch/hermes-agent#44751](https://github.com/NousResearch/hermes-agent/pull/44751) — fix(cron): add seconds support and honor sub-minute schedules

## Stats

<p align="center">
  <img height="170em" src="https://github-readme-stats-one-bice.vercel.app/api?username=bitflicker64&show_icons=true&theme=transparent&hide_border=true&title_color=38C2FF&text_color=BDC3CF&icon_color=38C2FF&count_private=true&include_all_commits=true" alt="GitHub stats"/>
  <img height="170em" src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=bitflicker64&layout=compact&theme=transparent&hide_border=true&title_color=38C2FF&text_color=BDC3CF&card_width=445" alt="top languages"/>
</p>

## Tools

Java · Go · Python · JavaScript · SQL · Spring Boot · Kubernetes · Docker · containerd · Cilium · GitHub Actions · Linux

---

<sub>Auto-updated 2026-12-10 09:46 UTC · [workflow](.github/workflows/update-readme.yml)</sub>

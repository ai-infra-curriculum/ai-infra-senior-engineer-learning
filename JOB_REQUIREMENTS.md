# Senior AI Infrastructure Engineer — Job Requirements Report

**Role:** Senior AI Infrastructure Engineer (level 30)
**Repository:** `ai-infra-senior-engineer-learning`
**Research window:** 2026-09-04 → 2026-12-03 (last 90 days)
**Postings analyzed:** 47 (37 carried forward from 2026-11 cycle; 10 added from 2026-11-04 → 2026-12-03; 0 aged out of window)
**Content model:** anthropic/claude-opus-4-7
**Machine-readable source:** [`.aicg/job-requirements.json`](.aicg/job-requirements.json)
**Curriculum-plan delta this cycle:** [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) — **zero additions** (sixth consecutive cycle)

---

## 1. Headline

The 2026-Q4 → 2027-Q1 market for Senior AI Infrastructure Engineers continues to match the existing 10-module + 4-project curriculum cleanly. Across 47 postings from the last 90 days — rolling all 37 from the 2026-11 cycle forward (none aged out) and adding 10 fresh observations covering AI Gateway Staff/Sr Staff roles (Docker, Netskope, Vercel), AI FinOps / Tokenomics Lead roles (NVIDIA Senior Staff, Microsoft, UKG), and senior ML-platform/infra roles (HP, Revolut, Convo, Apple) — the core level-30 stack remains above threshold across the board: advanced Kubernetes **0.72**, GPU cluster ops **0.57**, distributed systems **0.53**, observability/SRE **0.43**, multi-cloud + IaC/GitOps **0.40**, MLOps pipelines **0.38**, LLM serving platforms **0.36** (sixth consecutive cycle above 0.30, owned at level 20). Every requirement that clears both continuity-bias bars (≥ 3 postings AND ≥ 0.30 frequency) *after applying the Ownership Rule* is already owned at level 30 by an existing senior module.

The two **NEW watchlist signals** from the 2026-11 cycle — `watch-ai-gateway` and `watch-finops-cost` — BOTH crossed the ≥3-posting bar this cycle for the first time: AI Gateway grew from 2 → 6 postings (Cloudflare, SentinelOne/Kong, Docker Staff, Netskope Staff/Sr Staff, Vercel; Red Hat llm-d Gateway Inference Extension adjacent), AI FinOps grew from 2 → 5 postings (Schwab, Cargill, NVIDIA Sr Staff FinOps, Microsoft AI FinOps & Token Economics Lead, UKG Staff AI FinOps & Tokenomics). Neither crosses the 0.30 frequency bar (0.13 and 0.11 respectively), so continuity bias holds — but the pattern is clearly consolidating. `watch-agentic-infra` also newly crossed the ≥3-posting bar (Convo joining Gatik AI and Cohere Agent Infra) at 0.06, owned at peer level-30 ML Platform.

The curriculum-plan delta is intentionally empty — see §5. This is the **sixth consecutive** cycle to reach a zero-addition verdict; prior cycles 2026-07, -08, -09, -10, -11 reached the same conclusion with 22, 28, 32, 30, and 37 postings respectively.

---

## 2. How to read this document

- Each requirement is grouped by category, lists the **owner role** (per the curriculum hierarchy), and points to where it is covered in this repo *or* in a lower/peer/higher-level repo.
- Ownership follows the lowest-level rule: a requirement is owned by the lowest level where it is genuinely required, and higher-level roles only re-own it when they need extra depth, architecture context, or leadership context.
- Frequencies are the fraction of postings from the last 90 days (out of 47) that explicitly listed the requirement.
- All evidence postings and quotes are in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) under `postings[]` (referenced by ID below).

---

## 3. Market snapshot (last 90 days)

- **Title soup.** The 2026-11 cycle's title cloud (Senior AI Infrastructure Engineer / Senior ML Infrastructure Engineer / Staff+ Infrastructure Engineer / Member of Technical Staff / Staff SWE Managed-K8s / Staff SWE Foundational-Model-Serving / Senior SRE DGX Cloud / Senior Engineering Manager / Forward Deployed Engineer vLLM / Senior Systems Engineer AI Gateway / Senior AI Platform Engineer / AI FinOps Development Engineer / AI Platform FinOps Senior Engineer / Senior Inference Engineer / Principal AI/ML Infra SWE GPU Clusters / Senior Cloud Infrastructure & Network Operations SA / ML Engineer Distributed vLLM / Senior Staff SWE AI Runtime) is now joined by three **new archetype clusters**:
  - **AI Gateway Staff / Sr Staff / SWE** — Docker (Staff SWE, AI Gateway), Netskope (Staff / Sr Staff Engineer, AI Gateway), Vercel (SWE, AI Gateway).
  - **AI FinOps & Tokenomics Lead / Sr Staff / Staff** — NVIDIA (Senior Staff FinOps Engineer), Microsoft (AI FinOps & Token Economics Lead), UKG (Staff AI FinOps & Tokenomics Lead).
  - **Senior ML Platform / Senior AI Platform** — HP (Senior ML Platform Engineer, GPU/LLM & MLOps), Revolut (Senior AI Platform Engineer — GPU/MLOps/K8s), Convo (Senior AI Platform Engineer — K8s & GitOps), Apple (Senior ML Infrastructure Engineer — VE Algorithms).
- **Experience band.** 5–8 years remains the dominant ask for the base senior tier. The Staff+/Principal band continues to broaden with NVIDIA Senior Staff FinOps (12+ years), NVIDIA Principal AI/ML Infra GPU Clusters (15+ years), Databricks Senior Staff AI Runtime (15+ years), Docker Staff SWE AI Gateway (8+ years), Netskope Staff / Sr Staff AI Gateway, Microsoft AI FinOps Lead. All retained as they define what a Senior graduates into.
- **Salary band.** USD ~$100k–$500k+ base. Representative bands this cycle: NVIDIA Senior Level 4/5 $168K–$356.5K, NVIDIA Sr Staff FinOps $172.5K–$325K, xAI MTS $180K–$440K, Docker Staff SWE AI Gateway $170K–$275K, Uniphore Senior Inference $200K–$350K, UKG Staff AI FinOps & Tokenomics $102.3K–$161.8K, Ai2 Senior Eng Manager $146.9K–$220.3K, CrowdStrike $140K–$215K, Firmus SGD 140K–220K.
- **Stable core stack (≥ 30% of postings this cycle):**
  - advanced Kubernetes **0.72** (from 0.76)
  - GPU cluster ops **0.57** (from 0.65)
  - distributed systems design **0.53** (from 0.59)
  - observability/SRE **0.43** (from 0.38) — ↑
  - multi-cloud + IaC/GitOps **0.40** (from 0.38) — ↑
  - MLOps pipelines **0.38** (from 0.30) — ↑
  - LLM serving frameworks **0.36** (from 0.35; owned at lower level)
- **Below 0.30 this cycle (still covered, no change):**
  - model optimization & serving **0.21** (from 0.27) — covered at level 30 by mod-204
  - distributed training **0.19** (from 0.22)
  - technical leadership **0.21** (from 0.22)
  - systems programming **0.17** (from 0.16; owned at level 20)
  - security & compliance **0.11** (from 0.14)
- **Movement vs. 2026-11 cycle:**
  - `req-k8s-advanced` 0.76 → **0.72**: sample broadened further into AI Gateway, AI FinOps, and senior ML platform cohorts. Still dominant.
  - `req-gpu-cluster-ops` 0.65 → **0.57**: new AI Gateway and AI FinOps postings do not operate GPUs directly. HP, Revolut, Apple add fresh GPU-core senior ML platform roles.
  - `req-distributed-systems` 0.59 → **0.53**: AI Gateway roles contribute explicit proxy/routing/failover-at-scale depth. Sampling variation.
  - `req-observability-sre` 0.38 → **0.43** — ↑ on AI Gateway OpenTelemetry/Prometheus/Grafana mentions + AI FinOps treating cost attribution as an SLI family.
  - `req-multi-cloud-iac` 0.38 → **0.40** — ↑ on NVIDIA FinOps (AWS/OCI/Azure/GCP), Microsoft FinOps, HP (AWS/Azure), Revolut, Convo.
  - `req-mlops-pipelines` 0.30 → **0.38** — ↑ as AI FinOps (model-registry-driven cost pipelines) and ML platform (HP, Revolut, Convo, Apple) roles consistently name registries, CI/CD, model versioning.
  - `req-llm-serving-link` 0.35 → **0.36** — sixth consecutive cycle above threshold. Docker, Netskope, Vercel, HP add AI Gateway unified-LLM-API consumers; runtime-internals vocabulary (KV cache, prefill/decode, continuous batching, chunked prefill, speculative decoding, MoE routing) still only in Uniphore, Red Hat llm-d, stack8s.
  - `req-model-serving-optimization` 0.27 → **0.21** — continues below threshold; covered.
  - `req-systems-programming` 0.16 → **0.17** — mild recovery on Docker (Go/Rust) + Netskope (Golang) AI Gateway roles.
  - `req-distributed-training` 0.22 → **0.19** — Apple Sr ML Infra VE Algorithms adds a fresh training role; dilution from new non-training postings.
  - `req-technical-leadership` 0.22 → **0.21** — Microsoft + UKG FinOps Lead roles add leadership signal.
  - `req-agentic-workflows` 0.05 → **0.06** — Convo joins Gatik AI and Cohere Agent Infra at 3 postings; still peer level-30.
- **Watchlist signals that moved this cycle:**
  - `watch-ai-gateway` 2 → **6** postings (0.05 → 0.13) — first cycle to comfortably clear the ≥3-posting bar. Cloudflare + SentinelOne/Kong + Docker Staff + Netskope Staff/Sr Staff + Vercel SWE explicit; Red Hat llm-d Gateway Inference Extension adjacent. Still below 0.30 frequency bar.
  - `watch-finops-cost` 2 → **5** postings (0.05 → 0.11) — first cycle to clear the ≥3-posting bar. Schwab + Cargill + NVIDIA Sr Staff FinOps + Microsoft AI FinOps & Token Economics Lead + UKG Staff AI FinOps & Tokenomics. Title convention consolidating: "AI FinOps," "Tokenomics," "Token Economics" are repeated verbatim across US financial services, APAC industrial, Big Tech, HR SaaS, GPU vendor. Still below 0.30 frequency bar.
  - `watch-agentic-infra` 2 → **3** postings (0.05 → 0.06) — Convo joins Gatik AI and Cohere Agent Infra. First to clear ≥3 bar. Owned at peer level-30 ML Platform.
  - `watch-moe-serving` flat at 3 (0.08 → 0.06 on wider denominator).
  - `watch-blackwell-nvl72` flat at 4 (0.11 → 0.09 on wider denominator).
  - `watch-confidential-ai`, `watch-custom-accelerator` flat at 2.
  - `watch-kueue-batch` flat at 1.

---

## 4. Requirements by category

### 4.1 Owned at level 30 in this repo ✅ (covered)

| ID | Requirement | Freq. (90d) | Coverage | Evidence |
|----|-------------|------------:|----------|----------|
| req-k8s-advanced | **Advanced Kubernetes** (operators/CRDs, admission controllers, multi-cluster, GPU scheduling, service mesh, Kueue/Ray) | 0.72 | [`lessons/mod-201-advanced-kubernetes/`](lessons/mod-201-advanced-kubernetes/), [`projects/project-204-k8s-operator/`](projects/project-204-k8s-operator/) | p01, p03, p04, p07, p08, p12, p13, p14, p15, p16, p17, p18, p19, p20, p21, p22, p23, p24, p26, p27, p28, p29, p30, p31, p33, p34, p37, p42, p43, p44, p47, p48, p51, p52 |
| req-gpu-cluster-ops | **GPU cluster ops** (NVIDIA GPU Operator, MIG, CUDA drivers, H100/H200/B200/Blackwell GB200/GB300, NVLink/NVSwitch, profiling, cost, bare-metal ops) | 0.57 | [`lessons/mod-203-gpu-computing/`](lessons/mod-203-gpu-computing/) | p01, p03, p04, p06, p10, p12, p13, p14, p17, p18, p19, p20, p21, p22, p23, p24, p27, p28, p29, p30, p31, p32, p34, p40, p47, p48, p52 |
| req-distributed-systems | **Large-scale distributed systems design** (capacity, HA, cross-region, debugging at 1000+ GPUs) | 0.53 | [`lessons/mod-201-advanced-kubernetes/`](lessons/mod-201-advanced-kubernetes/), [`lessons/mod-202-distributed-training/`](lessons/mod-202-distributed-training/), [`projects/project-203-multi-region/`](projects/project-203-multi-region/) | p01, p03, p06, p08, p10, p13, p14, p15, p17, p18, p19, p20, p22, p26, p29, p31, p32, p33, p35, p36, p40, p42, p43, p44, p45 |
| req-observability-sre | **Observability & SRE** (Prometheus, Grafana, OpenTelemetry, distributed tracing, SLI/SLO, incident response, chaos) | 0.43 | [`lessons/mod-207-observability-sre/`](lessons/mod-207-observability-sre/) | p07, p08, p12, p14, p15, p27, p28, p29, p30, p32, p36, p37, p38, p39, p43, p44, p45, p46, p49, p50 |
| req-multi-cloud-iac | **Multi-cloud + IaC/GitOps** (AWS/GCP/Azure, Terraform, Pulumi, Ansible, Helm, ArgoCD/Flux) | 0.40 | [`lessons/mod-205-multi-cloud/`](lessons/mod-205-multi-cloud/), [`lessons/mod-208-iac-gitops/`](lessons/mod-208-iac-gitops/), [`projects/project-203-multi-region/`](projects/project-203-multi-region/) | p01, p04, p06, p13, p15, p16, p17, p19, p21, p28, p29, p36, p38, p39, p46, p47, p48, p49, p51 |
| req-mlops-pipelines | **MLOps pipelines** (Kubeflow, Airflow, Argo Workflows, MLflow, feature stores, model registry, CI/CD for ML) | 0.38 | [`lessons/mod-206-advanced-mlops/`](lessons/mod-206-advanced-mlops/) | p03, p04, p07, p10, p12, p16, p24, p26, p27, p38, p39, p46, p47, p48, p49, p50, p51, p52 |
| req-model-serving-optimization | **Model optimization & serving** (TensorRT, ONNX, quantization, dynamic batching, Triton) | 0.21 | [`lessons/mod-204-model-optimization/`](lessons/mod-204-model-optimization/), [`projects/project-202-model-serving/`](projects/project-202-model-serving/) | p07, p08, p10, p12, p13, p23, p27, p33, p35, p41 |
| req-technical-leadership | **Technical leadership** (RFCs, code reviews, mentoring, cross-team initiatives, technology evaluation) | 0.21 | [`lessons/mod-210-technical-leadership/`](lessons/mod-210-technical-leadership/) | p06, p08, p16, p20, p22, p26, p31, p40, p49, p50 |
| req-distributed-training | **Distributed training** (PyTorch DDP/FSDP, DeepSpeed, Ray Train, Megatron-LM, JAX, checkpointing) | 0.19 | [`lessons/mod-202-distributed-training/`](lessons/mod-202-distributed-training/), [`projects/project-201-distributed-training/`](projects/project-201-distributed-training/) | p03, p04, p21, p24, p26, p34, p40, p41, p52 |
| req-security-compliance | **Security & compliance** (multi-tenant RBAC, secrets management, network policies, GDPR/SOC2/ISO-27001, secure sandboxes) | 0.11 | [`lessons/mod-209-security-compliance/`](lessons/mod-209-security-compliance/) | p14, p16, p19, p30, p37 |

Every level-30-owned requirement above is already covered by an existing module or project. Three requirements rose above threshold more comfortably this cycle (`req-observability-sre` 0.38 → 0.43, `req-multi-cloud-iac` 0.38 → 0.40, `req-mlops-pipelines` 0.30 → 0.38); each is already covered, so no new content is proposed. `req-model-serving-optimization` 0.21, `req-technical-leadership` 0.21, `req-distributed-training` 0.19, `req-security-compliance` 0.11 remain below 0.30 but fully covered — frequencies reflect sampling variation on a broader-than-prior sample, not falling relevance.

### 4.2 Owned at level 20 — linked, not duplicated

| ID | Requirement | Freq. (90d) | Owner (level) | Where it lives |
|----|-------------|------------:|---------------|----------------|
| req-llm-serving-link | **LLM serving frameworks** (vLLM, SGLang, TensorRT-LLM, TGI, Triton, Ray Serve, KServe, BentoML; AI Gateway unified LLM provider APIs) | 0.36 | `ai-infra-engineer-learning` (20) primary; `ai-infra-ml-platform-learning` (30 peer) for platform-level | [ai-infra-engineer-learning Module 10 — LLM Infrastructure](https://github.com/ai-infra-curriculum/ai-infra-engineer-learning/blob/main/CURRICULUM.md#module-10-llm-infrastructure); peer platform coverage: [ai-infra-ml-platform-learning JOB_REQUIREMENTS.md — req-llm-serving-platform](https://github.com/ai-infra-curriculum/ai-infra-ml-platform-learning/blob/main/JOB_REQUIREMENTS.md). |
| req-systems-programming | **Python + one systems language** (Go / Rust / C++) for infra tooling; Linux internals | 0.17 | `ai-infra-engineer-learning` (20) | [ai-infra-engineer-learning — Modules 01, 04, 07](https://github.com/ai-infra-curriculum/ai-infra-engineer-learning) — this senior curriculum builds on it directly in [`project-204-k8s-operator/`](projects/project-204-k8s-operator/) (Go with operator-sdk). Mild recovery 0.16 → 0.17 with Docker (Go/Rust) and Netskope (Golang) AI Gateway Staff roles. |

**Why we still do NOT propose adding a Senior-track LLM-serving module (unchanged from 2026-07, -08, -09, -10, and -11):** the frequency threshold is cleared for the sixth consecutive cycle (0.36 ≥ 0.30, 17 postings ≥ 3), but the Ownership Rule places it at **level 20** — `mod-110-llm-infrastructure` already teaches vLLM, RAG, quantization, TGI, LangChain, LoRA. The senior curriculum's `mod-204-model-optimization` already carries the transferable optimization skill that generalizes to any serving runtime. This cycle's new AI Gateway cohort (Docker, Netskope, Vercel) references LLM provider APIs as *unified-API consumers*, not as serving-runtime internals — same Ownership Rule applies. Runtime-specific detail from Red Hat llm-d, Uniphore, stack8s also still only appears in those level-20-adjacent postings. Pulling runtime-specific coverage into senior would anchor 2026-Q4 phrasing on a curriculum that lives multiple years. If the market pushes even harder, the right home is `ai-infra-ml-platform-learning`, not this repo.

### 4.3 Owned at level 30 (peer) — linked, not duplicated

| ID | Requirement | Freq. (90d) | Owner (level) | Where it lives |
|----|-------------|------------:|---------------|----------------|
| req-agentic-workflows | **Agentic workflows in infra tooling** (LangGraph, AutoGen, CrewAI, MCP, sandboxed code execution) | 0.06 | `ai-infra-ml-platform-learning` (30 peer) | [ai-infra-ml-platform-learning](https://github.com/ai-infra-curriculum/ai-infra-ml-platform-learning) — the ML Platform peer owns agentic frameworks as a platform surface (LLM gateway, eval harness, sandboxing). Convo Senior AI Platform (K8s + GitOps + MCP servers) joins Gatik AI and Cohere Agent Infra this cycle — first time at ≥3 postings. Still 0.06, well below 0.30. Watchlist mirror: `watch-agentic-infra`. |

### 4.4 Owned at level 35 — linked, not duplicated

| ID | Requirement | Freq. (90d) | Owner (level) | Where it lives |
|----|-------------|------------:|---------------|----------------|
| req-hpc-slurm-link | **Slurm / HPC schedulers** (Slurm/LSF/PBS, MPI, Enroot/Singularity, Charliecloud) | 0.09 | `ai-infra-performance-learning` (35) | [ai-infra-performance-learning](https://github.com/ai-infra-curriculum/ai-infra-performance-learning). Flat 4 postings. Senior postings that require Slurm continue to pair it with Kubernetes — that intersection is already exercised by [`mod-201-advanced-kubernetes/`](lessons/mod-201-advanced-kubernetes/) + [`projects/project-204-k8s-operator/`](projects/project-204-k8s-operator/). A standalone Slurm module would duplicate the level-35 owner. |
| req-nccl-networking | **High-performance networking depth** (NCCL, RDMA, InfiniBand, RoCE, EFA, NVLink/NVSwitch fabric ops, topology-aware scheduling) | 0.09 | `ai-infra-performance-learning` (35) | [ai-infra-performance-learning](https://github.com/ai-infra-curriculum/ai-infra-performance-learning) — Performance track owns the tuning depth. The NVIDIA Cloud Infra & Network Ops posting (p32) raises the operator-depth ceiling by naming NMX-C/NMX-M partition management on GB200/GB300 NVL72 and Spectrum-X Ethernet, but this remains a Performance-track specialization. The senior curriculum introduces NCCL in [`mod-202-distributed-training/`](lessons/mod-202-distributed-training/) and [`mod-203-gpu-computing/`](lessons/mod-203-gpu-computing/), and touches CNI (Cilium) in [`mod-201-advanced-kubernetes/`](lessons/mod-201-advanced-kubernetes/), which matches the level of *reasoning about* the fabric expected at senior. Optimization depth stays with Performance. |
| req-cuda-kernel-link | **Custom CUDA / Triton kernel authoring** (CUTLASS, Tensor Cores, Nsight profiling) | 0.04 | `ai-infra-performance-learning` (35) | [ai-infra-performance-learning](https://github.com/ai-infra-curriculum/ai-infra-performance-learning). Flat at 2 (Databricks Senior Staff AI Runtime + Uniphore Senior Inference Engineer). Owner at level 35 unchanged. |

For each item above, the senior curriculum already provides the awareness / reasoning layer (e.g., "why NCCL topology matters for FSDP throughput", "when to reach for Slurm vs. KubeRay", "when to hand off to a Performance Engineer") that a senior needs to make architecture decisions and hand off tuning depth to a Performance Engineer.

### 4.5 Watchlist (sub-threshold this cycle — not tracked as requirements yet)

| Signal | Postings | Notes |
|--------|---------:|-------|
| **AI Gateway as discrete platform layer** (traffic shaping, provider routing/failover, rate limiting, token metering, cost attribution across model providers) | 6/47 (p36 Cloudflare, p37 SentinelOne/Kong, p33 Red Hat llm-d Gateway Inference Extension, p43 Docker Staff, p44 Netskope Staff/Sr Staff, p45 Vercel SWE) | **Crossed the ≥3-posting bar this cycle** for the first time (2 → 6). Still 0.13, well below the 0.30 frequency bar. Candidate ID: `req-ai-gateway`. Staff/Sr-Staff title cluster (Docker, Netskope) suggests the natural owner is adjacent to level 30 — ML Platform peer (ai-infra-ml-platform-learning) owns LLM gateway surface, and a chunk of this depth (policy engines, OPA, OAuth 2.1) belongs at level 20 security foundations. Senior-level framing — "when to reach for a gateway vs. service mesh vs. direct serving-runtime routing, and how to reason about failover SLOs" — is already carried by [`mod-201`](lessons/mod-201-advanced-kubernetes/) (service mesh) + [`mod-207`](lessons/mod-207-observability-sre/) (SLOs). If next cycle crosses 0.30, the correct lever is an exercise inside [`mod-205`](lessons/mod-205-multi-cloud/) (gateway as a multi-cloud/multi-provider pattern) or [`mod-207`](lessons/mod-207-observability-sre/) (token metering / cost attribution as an SLI family), not a new module. |
| **AI FinOps / token economics / unit-cost platforms** (cost attribution, chargeback, budget guardrails, business-value tracking for AI consumption — distinct from generic observability-sre) | 5/47 (p38 Schwab AI FinOps Dev Engineer, p39 Cargill AI Platform FinOps Sr Engineer, p46 NVIDIA Senior Staff FinOps Engineer, p49 Microsoft AI FinOps & Token Economics Lead, p50 UKG Staff AI FinOps & Tokenomics Lead) | **Crossed the ≥3-posting bar this cycle** for the first time (2 → 5). Still 0.11, well below the 0.30 frequency bar. Title convention consolidating across US financial services, APAC industrial, Big Tech, HR SaaS, GPU vendor: "AI FinOps," "Tokenomics," "Token Economics" appear verbatim. Candidate ID: `req-finops-cost-platform`. If next cycle crosses 0.30, the right lever is an exercise inside [`mod-207`](lessons/mod-207-observability-sre/) (cost attribution as an SLI family, OTel GenAI semantic conventions, token-metering SLOs) or [`mod-206`](lessons/mod-206-advanced-mlops/) (model-registry-driven chargeback and FinOps tagging), not a new module. |
| **Agentic AI infra / MCP server platforms** | 3/47 (p04 Gatik AI, p42 Cohere Agent Infra, p51 Convo Senior AI Platform) | **Crossed the ≥3-posting bar this cycle** (watchlist mirror of req-agentic-workflows). 0.06 is well below 0.30. Owned at peer level-30 ML Platform. |
| **MoE / KV-cache / prefill-decode / continuous batching / speculative decoding / chunked prefill** (LLM serving runtime internals) | 3/47 (p23 stack8s vLLM, p33 Red Hat llm-d, p41 Uniphore Senior Inference Engineer) | Flat at 3 postings on a wider denominator (0.08 → 0.06). Serving-runtime-specific detail that anchors 2026-Q4 phrasing — belongs at level 20 mod-110 / peer level-30 ML Platform regardless. |
| **Blackwell GB200/GB300 NVL72/NVL36 fabric specifics** | 4/47 (p17 NVIDIA DGX, p21 Cohere HPC, p22 Lambda, p32 NVIDIA Cloud Infra Network Ops — explicit NMX-C/NMX-M + Spectrum-X) | Flat at 4 (0.11 → 0.09). [`mod-203`](lessons/mod-203-gpu-computing/) already generalizes across GPU generations — the Blackwell NVL72 topology story is a specialization of concepts already taught. External NVIDIA Quantum-X800 / NVL72 reference material already linked in §6. |
| **Confidential / sovereign AI** (TEE, Nitro Enclaves, EU AI Act, private inference, tenant isolation for regulated workloads) | 2/47 (p16 JPM, p19 Firmus) | Flat below the ≥3-posting bar. mod-209 continues to cover sovereign data residency + multi-tenant isolation at the depth senior expects. |
| **Custom accelerator fleets** (TPU / Trainium / Inferentia / AMD MI300X) | 2/47 (p06 Anthropic Node Infra — explicit 'every GPU, TPU and Trainium node'; p21 Cohere HPC — GPU/TPU superclusters) | Flat 2 postings. [`mod-203`](lessons/mod-203-gpu-computing/) already teaches heterogeneous device abstractions; external Neuron / TPU / ROCm docs linked in §6. |
| **Kueue / Volcano batch scheduling** on Kubernetes | 1/47 (p22 Lambda) | Flat at 1 posting. If it clears both bars in future, the right lever is a small exercise inside [`mod-201`](lessons/mod-201-advanced-kubernetes/), not a new module. |

---

## 5. Curriculum-plan delta this cycle — zero additions

See [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json). Every one of `modules`, `exercises`, and `projects` is intentionally an empty array — the **sixth consecutive** cycle with this verdict.

**Rationale in one paragraph** (also in the delta JSON):

Across 47 senior-band postings from the last 90 days (2026-09-04 → 2026-12-03) — rolling all 37 postings forward from the 2026-11 cycle (none aged out) and adding 10 fresh observations from 2026-11-04 to 2026-12-03 — no requirement clears the ≥ 0.30 frequency + ≥ 3-posting bar AND is owned at level 30 AND is not already covered by an existing senior module. Seven requirements cleared both bars this cycle (`req-k8s-advanced` 0.72, `req-gpu-cluster-ops` 0.57, `req-distributed-systems` 0.53, `req-observability-sre` 0.43, `req-multi-cloud-iac` 0.40, `req-mlops-pipelines` 0.38, `req-llm-serving-link` 0.36 — owned at level 20); every one is covered by an existing senior module/project (mod-201 through mod-210, project-201 through project-204) or linked to the level-20 owner. Three requirements that were above threshold last cycle moved more comfortably above (`req-observability-sre` 0.38 → 0.43, `req-multi-cloud-iac` 0.38 → 0.40, `req-mlops-pipelines` 0.30 → 0.38) — all already covered. The two **NEW watchlist signals** from the 2026-11 cycle BOTH crossed the ≥3-posting bar this cycle for the first time: `watch-ai-gateway` 2 → 6 postings (Cloudflare, SentinelOne/Kong, Red Hat llm-d Gateway Inference Extension, Docker Staff, Netskope Staff/Sr Staff, Vercel SWE) and `watch-finops-cost` 2 → 5 postings (Schwab, Cargill, NVIDIA Sr Staff FinOps, Microsoft AI FinOps & Token Economics Lead, UKG Staff AI FinOps & Tokenomics). Neither crosses the 0.30 frequency bar (0.13 and 0.11 respectively). Per continuity bias and the Ownership Rule, neither warrants a module yet — and if either crosses 0.30 in 2027-01, the correct lever is an exercise inside an existing module (mod-205 or mod-207 for ai-gateway; mod-207 or mod-206 for finops-cost), not a new module. `watch-agentic-infra` also newly crossed the ≥3-posting bar (Convo joining Gatik AI and Cohere) at 0.06, owned at peer level-30 ML Platform. Continuity bias — the correct default per the packet spec and the verdict of the prior five consecutive cycles — applies again, now for the sixth consecutive time.

### 5.1 Candidate additions we considered and rejected (this cycle)

| Tempting addition | Why we rejected it |
|-------------------|--------------------|
| New `mod-211-llm-serving-platforms` (vLLM/SGLang/Triton) | Same reason as 2026-07, -08, -09, -10, and -11: owned at level 20 in [`mod-110-llm-infrastructure`](https://github.com/ai-infra-curriculum/ai-infra-engineer-learning/blob/main/CURRICULUM.md#module-10-llm-infrastructure) and as the flagship level-30 peer gap in `ai-infra-ml-platform-learning`. Senior-track already teaches the *transferable* optimization skill in [`mod-204-model-optimization/`](lessons/mod-204-model-optimization/). Sixth consecutive cycle rejecting this. |
| New `mod-211-ai-gateway-platforms` (traffic shaping, provider routing, token metering, cost attribution) | **Crossed ≥3-posting bar this cycle** (2 → 6). Still 6/47 = 0.13, well below the 0.30 frequency bar. The pattern is clearly consolidating (Docker Staff, Netskope Staff/Sr Staff, Vercel SWE joining Cloudflare + SentinelOne/Kong), and Staff/Sr-Staff titles mean a chunk of this depth belongs at ML Platform peer (gateway surface) and level 20 (policy/auth foundations). Adding a senior module on a 0.13 signal would violate continuity bias. If 2027-01 crosses 0.30, the right lever is an exercise inside [`mod-205-multi-cloud/`](lessons/mod-205-multi-cloud/) (gateway as a multi-cloud/multi-provider pattern) or [`mod-207-observability-sre/`](lessons/mod-207-observability-sre/) (token metering / failover SLOs as an SLI family), not a new module. |
| New `mod-212-ai-finops` (unit cost models, token economics, chargeback) | **Crossed ≥3-posting bar this cycle** (2 → 5). Title convention consolidating across US financial services (Schwab), APAC industrial (Cargill), GPU vendor (NVIDIA Sr Staff), Big Tech (Microsoft Lead), HR SaaS (UKG Staff). Still 5/47 = 0.11, well below the 0.30 bar. If 2027-01 crosses 0.30, the right lever is an exercise inside [`mod-207-observability-sre/`](lessons/mod-207-observability-sre/) (cost attribution as an SLI family, OTel GenAI semantic conventions) or [`mod-206-advanced-mlops/`](lessons/mod-206-advanced-mlops/) (model-registry-driven chargeback and FinOps tagging), not a new module. |
| New exercise "Deploy vLLM behind Triton with KV cache offload" in mod-204 | Would violate the Ownership Rule — every serving-framework-specific exercise anchors runtime versions (vLLM KV-cache semantics change with every minor release) and belongs at level 20 / peer level 30. |
| New exercise on prefix caching / speculative decoding / chunked prefill / KV-cache offload | Serving-runtime-specific detail (Red Hat llm-d, Uniphore, stack8s vLLM postings). `watch-moe-serving` flat at 3; 0.06 well below 0.30, and content anchors 2026-Q4 phrasing and belongs at level 20 mod-110 / peer level-30 ML Platform. |
| New `mod-213-observability-llm-workloads` (OTel semantic conventions for GenAI, token-rate SLOs) | req-observability-sre 0.43 is already covered by [`mod-207-observability-sre/`](lessons/mod-207-observability-sre/). Pulling in GenAI semantic conventions would anchor 2026-Q4 OTel spec phrasing; link externally in §6 instead. |
| New `mod-214-sovereign-ai-and-confidential-inference` (TEE / EU AI Act / Nitro Enclaves) | `watch-confidential-ai` flat at 2 postings. mod-209 covers sovereign data residency and multi-tenant isolation at the depth senior expects. |
| New exercise on Blackwell (GB200 NVL72 / GB300 NVL36) fabric specifics / NMX-C/NMX-M | 4 postings flat with sharper operator depth, but mod-203 already generalizes across GPU generations. Adding NMX-C/NMX-M bullets would anchor 2026-Q4 hardware phrasing on a curriculum that lives multiple years; link externally in §6 instead. |
| New exercise on custom-accelerator fleets (Trainium/TPU/Inferentia) in mod-203 | 2 postings flat (Anthropic Node Infra, Cohere HPC). Below both bars. mod-203 already teaches heterogeneous device abstractions; a link in resources is sufficient. |
| New `mod-215-agentic-workflows-in-infra-tooling` | 3 postings (Gatik AI, Cohere Agent Infra, Convo) — first cycle at ≥3, but 0.06 well below 0.30. Owned at peer level-30 ML Platform. |
| New `mod-216-kueue-batch-scheduling` | 1 posting (Lambda only). Well below the ≥3-posting bar. mod-201 already introduces batch/GPU scheduling. |

---

## 6. External resources for out-of-scope items

For learners who want to extend beyond the level-30 senior scope during or after this track:

- **LLM serving depth** — [vLLM docs](https://docs.vllm.ai/), [llm-d project](https://github.com/llm-d), [NVIDIA Triton](https://docs.nvidia.com/deeplearning/triton-inference-server/), [SGLang GitHub](https://github.com/sgl-project/sglang), [TensorRT-LLM repo](https://github.com/NVIDIA/TensorRT-LLM), [KServe docs](https://kserve.github.io/website/), [BentoML docs](https://docs.bentoml.com/).
- **LLM serving internals** (KV cache, prefill/decode disaggregation, continuous batching, speculative decoding, chunked prefill, MoE routing) — [vLLM design docs](https://docs.vllm.ai/en/latest/design/arch_overview.html), [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo), Anyscale Ray Serve LLM patterns.
- **AI gateways** — [Cloudflare AI Gateway docs](https://developers.cloudflare.com/ai-gateway/), [Kong AI Gateway](https://konghq.com/products/kong-ai-gateway), [LiteLLM proxy](https://docs.litellm.ai/), [Portkey AI gateway](https://portkey.ai/), Red Hat llm-d Gateway Inference Extension API, [Docker AI Gateway](https://docs.docker.com/ai/), Vercel AI Gateway. Policy and auth depth (OPA, OAuth 2.1, secrets): see level 20 security foundations.
- **AI FinOps / token economics** — [FinOps Foundation AI FinOps WG](https://www.finops.org/community/working-groups/), [OpenCost](https://www.opencost.io/), model-provider pricing APIs (OpenAI, Anthropic, Google) + chargeback patterns, [OpenTelemetry semantic conventions for GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) (for cost-per-span / tokens-per-tenant SLI shapes).
- **Slurm & HPC** — SchedMD Slurm docs; [NVIDIA DGX SuperPOD reference architectures](https://docs.nvidia.com/dgx-superpod/); [NCCL user guide](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/).
- **Batch scheduling on Kubernetes** — [Kueue docs](https://kueue.sigs.k8s.io/), [Ray KubeRay operator](https://ray-project.github.io/kuberay/), Volcano.
- **CUDA kernel authoring** — [NVIDIA CUTLASS](https://github.com/NVIDIA/cutlass), [Triton language docs](https://triton-lang.org/), Nsight Compute training.
- **RDMA / InfiniBand / Blackwell fabrics** — Mellanox / NVIDIA InfiniBand admin guides; NCCL tuning knobs (`NCCL_IB_HCA`, `NCCL_NET_GDR_LEVEL`); [NVIDIA Quantum-X800 InfiniBand overview](https://www.nvidia.com/en-us/networking/quantum-x800/); [NVIDIA GB200 NVL72 reference](https://www.nvidia.com/en-us/data-center/gb200-nvl72/); NVIDIA NMX-C / NMX-M partition management guides (fabric-depth operator reference, Performance-track territory).
- **LLM-workload SRE / observability** — Anthropic's AI reliability engineering posts; SRE Book chapters on capacity planning; [OpenTelemetry semantic conventions for GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/).
- **Agentic workflows in infra tooling** — LangGraph tutorials, AutoGen docs, CrewAI docs, [Model Context Protocol (MCP) spec](https://modelcontextprotocol.io/).
- **Custom accelerators** — [AWS Neuron SDK (Trainium/Inferentia)](https://awsdocs-neuron.readthedocs-hosted.com/), [Google Cloud TPU docs](https://cloud.google.com/tpu/docs), [AMD ROCm docs](https://rocm.docs.amd.com/).
- **Confidential AI / TEE / sovereign cloud** — [NVIDIA H100 Confidential Computing](https://docs.nvidia.com/confidential-computing/), [AWS Nitro Enclaves](https://docs.aws.amazon.com/enclaves/latest/user/nitro-enclave.html), [Azure Confidential Computing](https://learn.microsoft.com/en-us/azure/confidential-computing/), EU AI Act reference material.

These are reference-only and intentionally not pulled into the level-30 senior curriculum this cycle.

---

## 7. Methodology

- **Sources.** Greenhouse (`job-boards.greenhouse.io`, `job-boards.eu.greenhouse.io`, `boards.greenhouse.io`), Workday (`crowdstrike.wd5.myworkdayjobs.com`, `nvidia.wd5.myworkdayjobs.com`, `jobs.nvidia.com`, `schwabjobs.com`), Ashby (`jobs.ashbyhq.com`), Lever (`jobs.lever.co`), company career portals (Together AI, Scale AI, NVIDIA, Anthropic, Perplexity, Databricks, xAI, Oracle, JPMorgan, Tencent, Anduril, Firmus, CrowdStrike, Ai2, Lambda, Red Hat, Cohere, Apple, Adobe, Mirantis, Sesterce, stack8s, Finoit, Gatik AI, Fireworks AI, Cloudflare, SentinelOne, Uniphore, Charles Schwab, Cargill, Docker, Netskope, Vercel, Microsoft, UKG, HP, Revolut, Convo), Built In (`builtin.com` / `builtinsf.com` / `builtinnyc.com` / `builtinboston.com`), Simplify / Zapply / Dreamwork / Freehire / Dice / Accel / aiengineerjobs.com portfolio/aggregator boards.
- **Date window.** 2026-09-04 → 2026-12-03 (last 90 days). 47 postings — all within the window. Sample composition: 37 postings carried forward from the 2026-11 cycle (none aged out), 10 postings added from 2026-11-04 → 2026-12-03 observations.
- **Frequency denominator.** 47. Frequencies count postings that explicitly listed the requirement based on retrievable snippet or body text; frequencies may underestimate for postings where only aggregator snippets were available.
- **Continuity bias.** Applied per packet spec: default to no change, propose additions only when ≥ 3 distinct postings from the last 90 days show a gap, requirement frequency ≥ 0.30, and no existing module can be incrementally extended. In addition, the Ownership Rule was applied — even threshold-clearing items that belong at another level are linked, not duplicated.
- **Comparison to prior cycles.** The 2026-07 cycle analyzed 22 postings, 2026-08 analyzed 28, 2026-09 analyzed 32, 2026-10 analyzed 30, 2026-11 analyzed 37 — all concluded zero additions. This cycle's 47-posting sample continues that trajectory. Movements this cycle (K8s 0.76 → 0.72, GPU ops 0.65 → 0.57, dist-sys 0.59 → 0.53, model-serving-opt 0.27 → 0.21, obs-sre 0.38 → 0.43 ↑, multi-cloud-iac 0.38 → 0.40 ↑, mlops 0.30 → 0.38 ↑, llm-serving-link 0.35 → 0.36, systems-programming 0.16 → 0.17, security-comp 0.14 → 0.11, hpc-slurm 0.11 → 0.09, nccl 0.11 → 0.09, dist-training 0.22 → 0.19, tech-leadership 0.22 → 0.21, cuda-kernel 0.05 → 0.04, agentic 0.05 → 0.06) are dominated by a sample broadening to include 10 fresh roles: 3 AI Gateway Staff/Sr (Docker, Netskope, Vercel), 3 AI FinOps/Tokenomics (NVIDIA Sr Staff, Microsoft Lead, UKG Staff Lead), and 4 senior ML platform / infra postings (HP, Revolut, Convo, Apple). Two NEW watchlist signals from the prior cycle BOTH crossed the ≥3-posting bar for the first time (`watch-ai-gateway` 2 → 6, `watch-finops-cost` 2 → 5); `watch-agentic-infra` also newly crossed the ≥3-posting bar (2 → 3). Core ownership assignments and coverage decisions are unchanged.
- **Verdict.** Zero additions. The 10-module + 4-project curriculum continues to match the current market cleanly.

---

**Maintained by VeriSwarm.ai**

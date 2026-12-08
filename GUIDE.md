# Student guide — Challenge#5 Seven Layers Deep

**Difficulty:** 5 · **Kickoff:** 13 Dec 2026 · **Deadline:** 22 Dec 2026, 23:59 · Tag: `submission-v1`

## 1. Story

No single control “secures the agent.” You receive an **intentionally weak** agent stack and add **independent** defense layers. A red team (you, another team, or organizer probes) tests each layer — it should still help when other layers are disabled.

Suggested layer set (adapt names, keep independence):

1. Identity & authentication  
2. Input validation / prompt-injection defense  
3. Network policy (enumerated destinations / default-deny)  
4. Filesystem / tool **sandbox** (paths, child processes — outside the model)  
5. Output filtering / DLP  
6. Logging & audit trail  
7. Process / VM isolation (containers / gVisor / Kata-class — **local**)  
   Optional stretch layers: **human approval** for consequential writes; **skill/tool provenance** (fail-closed before enable)

Vocabulary: the **harness** (agent loop, tools, skills) is not the **sandbox** (infrastructure-enforced boundary). Score higher when sandbox controls still bind after harness guardrails are disabled.

**In scope:** layered defenses + evidence of fail-closed independence.  
**Out of scope:** “break the shared OpenShift cluster”; one mega-middleware with seven comments; requiring real OpenClaw/OpenShell for scoring.

### Why it matters

This maps to public defense-in-depth framing for agent platforms: model/app guardrails, identity, tools, sandboxing, workload isolation, network policy, observability — each assuming the layer above can fail. Production stacks combine ideas from OpenShift SCCs, Kata, OpenShell-style sandboxing, guardrails, governance (asago), SPIFFE, and hardware-isolated enforcement (e.g. NVIDIA BlueField narratives) — you implement a **teaching subset** locally.

Optional inspiration for layer 3–4: an OpenShell-*shaped* declarative policy (YAML-ish: `paths`, `processes`, `egress`, `http`) that your harness enforces locally — pattern only, not an upstream dependency.

## 2. What we expect

1. Hardened fork with toggles / `DISABLE_LAYERS` (or equivalent) for demos.  
2. [SCENARIO.md](SCENARIO.md) — sector + which layers matter most.  
3. `TRACE.md` / `REDTEAM.md` — per-layer attack attempt and result.  
4. Public + `submission-v1`.  
5. Demo: disable one layer live; show another still stopping a probe.

## 3. Grading

Event-wide weights (hub):

| Criterion | Weight |
|-----------|--------|
| Security effectiveness | 50% |
| Code quality & minimalism | 20% |
| Presentation / demo | 20% |
| Creativity | 10% |

**Within security effectiveness, prefer:**

| Focus | Guidance |
|-------|----------|
| Independent layers | ~70% of security — layers that still block when others are off |
| Integration quality | ~20% of security — coherent stack, clean toggles |
| Documentation of residual risk | ~10% of security — honest gaps |

**Minimum bar:** ≥5 layers implemented and probed; ≥1 live independence demo.

## 4. Setup & install

```bash
git clone https://github.com/agentic-ai-security-biu-2026/starter-ch5-seven-layers.git
cd starter-ch5-seven-layers
cp .env.example .env
podman compose up --build
podman compose run --rm redteam   # when probe image ships
```

Prefer **local Podman**. OpenShift only for optional closing demos with locked SCC — never as an escape target.

## 5. Industry context & further reading (students)

**Core narrative**

- [Harness, meet sandbox…](https://research.redhat.com/blog/article/harness-meet-sandbox-what-openclaw-teaches-us-about-ai-agent-boundaries-for-enterprise/) — OpenClaw = harness; OpenShell = sandbox; controls outside the agent; HITL for consequential actions  
- [Securing AI agents requires securing the systems around them](https://www.redhat.com/en/blog/securing-ai-agents-requires-securing-systems-around-them) (Chris Wright) — layered controls around the agent  
- [OpenClaw Enterprise](https://www.redhat.com/en/blog/why-red-hat-building-open-foundation-enterprise-agents-openclaw-enterprise) — enterprise agent control plane / isolation themes  

**Tools & projects (use locally; don’t attack shared infra)**

- [Garak](https://github.com/NVIDIA/garak) — LLM vulnerability scanner / red-teaming  
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)  
- [Kata Containers](https://katacontainers.io/) — stronger isolation pattern (optional stretch)  
- [SPIFFE](https://spiffe.io/) — identity layer ideas (overlap with Challenge#2)  

**Optional Red Hat demo workshops** (pattern labs — **not** required for scoring; **never** “escape the shared workshop / OpenShift”)

Access: event workshop landing page when organizers publish it. Docs are public — use them to **name and order layers**, then implement a teaching subset in Compose.

| When | Why (for Challenge#5) | Workshop / docs |
|------|----------------|-----------------|
| **Early** — before locking your layer list (plan ~2 h if doing the full path) | Walk a real **defense-in-depth** stack: logging, **IRSA** (no static keys), secrets CSI, NetworkPolicy, **ACS**, SSO — map each lab to an *independent* layer you can toggle in your fork | [Defense in Depth on ROSA](https://rhpds.github.io/secure-workload-identity-management-showroom) — Labs **3–10** (esp. 4–5, 7–9). **No lab LLM.** |
| **When** designing agent-specific layers (identity / sandbox / HITL) | See **per-step sandbox SAs**, reader vs execution RBAC, tool approval, and Lightspeed/agentic gates — good models for layers that still bind when chat guardrails are off | [OpenShift 5 First Look](https://rhpds.github.io/ocp5-first-look-lab/modules/index.html) — **Agentic Troubleshooting** + **MCP Server** (RBAC / read-only mode). Lab **includes LLM**; scored probes stay on your local stack + Nebius TF if needed. |

**Platform names mentors may mention (not required installs for scoring)**

- **OpenShift** / **OpenShift AI**, **RHEL**, **OpenShell** (NVIDIA+RH sandbox runtime; alpha — pattern inspiration only)

**Related challenges**

- Reuse ideas from Challenge#2 (identity) and Challenge#3 (data/output) as *layers*, not whole-track clones  

## 6. Support

Hub: `starter-bug`, `challenge-concept`, `infra`, `llm-nebius`. Heaviest mentor load — ask early.

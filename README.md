# Challenge#5 — Seven Layers Deep

**Difficulty:** 5 (hardest) · **Mode:** Build + red-team · **Theme:** Defense-in-depth for an insecure agent  

| Doc | Purpose |
|-----|---------|
| [GUIDE.md](GUIDE.md) | Expectations, grading, install · **optional RH demo workshops (when/why)** |
| [SCENARIO.md](SCENARIO.md) | Required sector + layer map |
| [SUBMIT.md](SUBMIT.md) | Submission checklist |
| [compose.yaml](compose.yaml) | Insecure baseline agent stack |

**Optional pattern labs (not scored):** [Defense in Depth on ROSA](https://rhpds.github.io/secure-workload-identity-management-showroom) (layer vocabulary) · [OpenShift 5 First Look](https://rhpds.github.io/ocp5-first-look-lab/modules/index.html) (agentic sandbox/HITL) — see GUIDE §5 for when/why. Never escape shared clusters.

**Org:** [agentic-ai-security-biu-2026](https://github.com/agentic-ai-security-biu-2026) · **Hub:** [hackathon-hub](https://github.com/agentic-ai-security-biu-2026/hackathon-hub)

## Quick start

```bash
cp .env.example .env
podman compose up --build
```

## License

Apache-2.0 — see `LICENSE`.

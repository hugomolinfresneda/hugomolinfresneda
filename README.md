# Hugo Molín — Linux Infrastructure & Operations

**Reproducible Docker Compose stacks with ops-first tooling:** CI validation, healthchecks, backups/DR, and observability (metrics/logs/dashboards/alerts/runbooks).

## Links

- **Portfolio** (case study + assets): [hugomolinfresneda/portfolio][portfolio]
- **Technical repo** (stacks + ops tooling): [hugomolinfresneda/homelab-stacks][tech]
- **Case study** (2–3 min): [Homelab stacks — case study][case-study]
- **Interview walkthrough** (monitoring demo script): [Demo walkthrough][demo]
- **CV** (PDF): [EN][cv-en] · [ES][cv-es]
- **LinkedIn**: [hugomolinfresneda][linkedin]

## What this portfolio proves

- **Observability end-to-end:** Prometheus + Grafana + Loki + Alertmanager integration, curated dashboards, actionable alerts, and runbooks aligned with real failure modes.
- **Backups & DR with guardrails:** Restic workflows, restore procedures, verification steps, and safety rails for high-risk operations.
- **Reproducible ops workflow:** Makefile-first targets, lint/validate CI, consistent stack conventions, and documented runtime-only overrides.
- **Operability by design:** troubleshooting guides tied to alerts, common failure modes, and clear operator actions.

## How to evaluate quickly

Use the portfolio README review path (~5 minutes): screenshots/diagram → case study → tech repo → optional demo. See: [portfolio][portfolio].

## Toolbox (selected)

- **Linux ops:** Debian-based Linux, systemd, shell tooling (grep/sed/awk), Git.
- **Ops workflow:** GNU Make as the primary interface; CI validation (lint/validate) with an explicit public/runtime contract and runtime-only overrides.
- **Containers + observability:** Docker + Docker Compose (healthchecks, override patterns); Prometheus, Grafana, Loki, Alertmanager; Restic (backup/restore + verification).

## Contact

- hugomolinfresneda@gmail.com

[portfolio]: https://github.com/hugomolinfresneda/portfolio
[tech]: https://github.com/hugomolinfresneda/homelab-stacks
[case-study]: https://github.com/hugomolinfresneda/portfolio/blob/main/case-studies/homelab-stacks.md
[demo]: https://github.com/hugomolinfresneda/portfolio/blob/main/demos/homelab-stacks-demo.md
[cv-en]: https://github.com/hugomolinfresneda/portfolio/blob/main/docs/cv-hugo-molin-en.pdf
[cv-es]: https://github.com/hugomolinfresneda/portfolio/blob/main/docs/cv-hugo-molin-es.pdf
[linkedin]: https://www.linkedin.com/in/hugomolinfresneda/

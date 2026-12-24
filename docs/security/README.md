# Citadel security review records

Revision S3-02 (24 December 2026). Change history: S3-01 linked Architecture v2; S3-02 adds the new v1 threat model; past reviews retained. The draft uses the reviewed [Architecture v2](../architecture/v2/README.md) with its [handover](../architecture/v2/traceability-and-handover.md). No risk accepted or control marked met.

- Session 3: [Threat model v1 — 24 December 2026](2026-12-24_threat-model_v1.md). Includes flow-by-flow STRIDE, LINDDUN, AI and cloud threats, requirements, tests, risk register, incident playbooks and proposed hand-backs; Chief sign-off outstanding.

- Current security assessment: [security-review-v2.md](security-review-v2.md).
  Recommendations belong to the Security Engineer, not the Product Owner.
- Securing the Architect response:
  [securing-architect-response-v2.md](securing-architect-response-v2.md).
  Maps each proposed logical component to safeguards and planned checks.
- Architect input:
  [architect-response-v2.md](../architecture/architect-response-v2.md).
- Historical generated assessment:
  [security-review-v2-original.md](security-review-v2-original.md).
  Preserved reference only; its Product Owner reply labels were incorrect.
- Step 17 role changes: [step-17-skill-changes.md](step-17-skill-changes.md).

Workflow: Product Owner requirements → Architect explains how to build them and
needed changes → Security Engineer specifies how to secure the design and needed
changes. Architect integrates design changes; Product Owner records agreed effects.
The founder remains the accountable Security Engineer and human decision-maker.

These are planning/review records, not implemented safeguards or passing tests.
V1/v2 requirements are unchanged by this role correction. Current planning
records were published through merged PR #4; implementation, control verification
and release sign-off remain pending.

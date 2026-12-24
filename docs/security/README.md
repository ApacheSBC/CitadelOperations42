# Citadel security review records

Revision S3-01 (24 December 2026). Change history: link current production-design security handover; past specialist reviews retained. The next full threat model must use the reviewed [Architecture v2](../architecture/v2/README.md) and [handover](../architecture/v2/traceability-and-handover.md), AI path first. No additional threats or risks have been accepted here.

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

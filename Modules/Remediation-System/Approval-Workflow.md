# Approval Workflow

> **Status as of March 2026:** Manual approval is the current default. Draft-PR delivery
> is partially shipped — `POST /remediations/{id}/apply` creates a fix branch and opens a
> draft PR, but it must be called explicitly (not auto-triggered on completion). Optional
> auto-delivery on AI worker completion is available behind `SOLODEV_AI_REMEDIATION_CREATE_FIX_BRANCH`
> (default `false`). Confidence-based auto-merge and Solo Gate integration are not yet connected.

## Purpose

The Approval Workflow defines the gates between AI-generated patches and their application to the codebase. It determines whether a fix proceeds automatically, requires human review, or is discarded.

## Inputs

- Completed remediation task with patch diff and confidence score
- Solo Gate enforcement mode for the space
- Configurable approval thresholds (planned)

## Processing

### Current Implementation

The current approval workflow is manual with optional draft-PR delivery:

1. AI Worker generates a patch and stores it with status `completed`
2. Developer views the patch via web dashboard, REST API, or MCP tools
3. Developer calls `POST /remediations/{id}/apply` (or `remediation_apply` via MCP)
4. The delivery service creates a fix branch (`solodev/rem-{id}`), applies the patch, and opens a draft PR
5. Remediation status becomes `applied`, delivery state becomes `applied`, `pr_link` is set
6. Developer reviews and merges the draft PR manually

Alternatively, if `SOLODEV_AI_REMEDIATION_CREATE_FIX_BRANCH=true`, the AI worker auto-delivers after generating the patch (steps 3-5 happen automatically).

### Planned: Automated Approval

The planned workflow introduces automation gates:

```
Completed Remediation
        │
        ▼
┌─────────────────┐
│ Confidence Check │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
   High      Low
    │         │
    ▼         ▼
 Auto-PR   Flag for
 + merge   review
```

1. **High confidence + strict mode** — Create PR, require manual merge
2. **High confidence + balanced mode** — Create PR, auto-merge if tests pass
3. **High confidence + prototype mode** — Auto-merge directly
4. **Low confidence (any mode)** — Create PR, require manual review
5. **Very low confidence** — Mark as failed, do not create PR

### Solo Gate Integration

The Solo Gate enforcement mode influences the approval workflow:

| Mode | High Confidence | Low Confidence |
|------|----------------|----------------|
| Strict | PR with manual merge | PR with manual review |
| Balanced | PR with auto-merge | PR with manual review |
| Prototype | Direct apply | PR with auto-merge |

## Outputs

- Approval decision (auto-apply, create PR, require review, discard)
- PR creation with AI analysis as description (planned)
- Status update on the remediation task

## Key Paths

| Purpose | Path |
|---------|------|
| Remediation status management | `app/api/controller/airemediation/controller.go` |
| Solo Gate engine | `app/services/sologate/engine.go` |

## Status

**Partial** — Manual approval with draft-PR delivery is implemented. Auto-delivery on completion is available behind a config flag. Confidence-based auto-merge and Solo Gate integration are planned.

## Future Work

- Confidence-based auto-merge with Solo Gate integration
- Validation of applied remediations via real pipeline execution
- Approval history and audit trail
- Notification system for pending reviews

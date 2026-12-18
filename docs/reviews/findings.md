# Review Findings

Review baseline: main, December 2026. Static review only; no tests executed for these findings. Priorities are proposed. All resolutions are pending.

| ID | Title | Category | Priority | Status |
|---|---|---|---|---|
| RF-001 | Exclusive aggregate ownership | Domain defect | High | Open |
| RF-002 | Incorrect expense exception | Domain defect | High | Open |
| RF-003 | Closing and balance transfer documentation | Documentation inconsistency | High | Open |
| RF-004 | Resolved open questions | Documentation inconsistency | Medium | Open |
| RF-005 | Concurrent aggregate modifications | Risk | High | Open |
| RF-006 | Aggregate loading cost | Risk | Medium | Open |
| RF-007 | Money specification alignment | Documentation/design review | Medium | Open |
| RF-008 | Closing response reconciliation | UX improvement | Medium | Open |
| RF-009 | Event partial filename typo | Maintenance | Low | Open |
| RF-010 | Carry-forward from incomplete expenses | Risk | Medium | Open |
| RF-011 | Adjacent-period navigation and generation UX | Design review | Medium | Open |

## RF-001 — Exclusive aggregate ownership
Evidence: BR-001; `src/Beridian.Domain/FinancialPeriods/FinancialPeriod.Composition.cs`; `src/Beridian.Domain/Expenses/Expense.cs`.

AddExpense, AddIncome and AddInvestment only check duplicate IDs in the current collection. The same mutable instance can be added to two open aggregates in memory. Production reachability is not established.

Proposed resolution: evaluate explicit owner identity and assignment rules while preserving polymorphic AddExpense(Expense). Review persistence mapping and other internal entities, including ExpenseDetail, for analogous risks.

Acceptance: regression tests reject cross-period reuse, preserve both aggregates after rejection, allow distinct identities, preserve carry-forward and persistence rehydration. Verify persistence constraints separately.

Resolution: pending.

## RF-002 — Incorrect expense exception
Evidence: `src/Beridian.Domain/Expenses/Expense.cs`, parameterless Enter(); `src/Beridian.Domain/Exceptions/Expenses/ExpenseHasNoDetailsException.cs`.

When details count is zero, Enter() throws ExpenseHasDetailsException instead of the existing ExpenseHasNoDetailsException.

Proposed resolution: verify expected API mapping and use the correct exception.

Acceptance: domain regression test for no details; API error contract verified; valid detail-based entry and direct-entry rejection remain correct.

Resolution: pending.

## RF-003 — Closing and balance transfer documentation
Evidence: BR-007; `docs/analysis/006-financial-period-user-flow/flows/003-financial-period-closing.md`.

UF-003 says other open periods remain unchanged, but BR-007 requires transfer of the definitive balance to the next period.

Acceptance: align flow, final state and diagram with agreed transfer rule; verify application behavior and tests for an existing next period.

Resolution: pending.

## RF-004 — Resolved open questions
Evidence: `docs/analysis/005-open-questions.md`, OQ-001; BR-023.

Reopening remains listed as unanswered although BR-023 matrix prohibits reopening. The document maintenance policy also lacks the agreed status/history approach.

Acceptance: reconcile OQ-001 with BR-023, preserve resolution history, review remaining questions without assuming they are resolved.

Resolution: pending.

## RF-005 — Concurrent aggregate modifications
Evidence: review scenario: closing and adding a pending expense from separate loaded instances. Risk, not confirmed defect.

Acceptance: inspect EF mapping, repository, transaction boundaries and concurrency strategy; integration tests demonstrate that concurrent closing/modification cannot violate invariants. Also verify duplicate period creation and conflict handling.

Resolution: pending.

## RF-006 — Aggregate loading cost
Evidence: earlier repository review identified full aggregate loading with split queries; reverify during Infrastructure review.

Acceptance: measure representative aggregate sizes, SQL count and latency; agree acceptable thresholds; document results before changing aggregate boundaries.

Resolution: pending.

## RF-007 — Money specification alignment
Evidence: `docs/architecture/domain-model/value-objects/money.md`, INV-061 and currency configuration; implementation review of Money and Currency.

Documentation describes broader arithmetic and currency precision/configuration than currently verified. Missing optional operations are not automatically defects.

Acceptance: distinguish MVP requirements from future capabilities; verify precision policy and align documentation or implementation accordingly.

Resolution: pending.

## RF-008 — Closing response reconciliation
Evidence: UF-003 technical failure flow.

A timeout can leave the client uncertain whether closing committed. Proposed improvement: retrieve authoritative state before retrying an ambiguous closing request.

Acceptance: define and test closed/open/unknown reconciliation paths; no false confirmation.

Resolution: pending.

## RF-009 — Event partial filename typo
Evidence: `src/Beridian.Domain/FinancialPeriods/FinantialPeriod.Events.cs` (observed in earlier tree review).

Acceptance: verify filename and rename to FinancialPeriod.Events.cs if still present; build and tests pass.

Resolution: pending.

## RF-010 — Carry-forward from incomplete expenses
Evidence: RecurringExpense.CopyToNextPeriod uses ActualAmount; BR-005 permits generating before closing. Risk, not confirmed defect.

Acceptance: establish expected planned amount when previous expense is Created or partially entered; inspect generator and tests; align behavior with approved rule.

Resolution: pending.

## RF-011 — Adjacent-period navigation and generation UX
Evidence: earlier UF-002/UF-004 review; UF-003 leaves generation offer open.

Acceptance: decide how adjacent availability is determined and how manual generation is offered; preserve no-mutation navigation and distinguish deferred catch-up from MVP.

Resolution: pending.

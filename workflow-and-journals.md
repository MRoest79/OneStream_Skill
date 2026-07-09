# Workflow and Journals

This file summarizes the likely OneStream workflow, journals, forms, and data-quality architecture based on extracted controller names, domain types, and assembly relationships.

## Important note

This document includes:
- **confirmed evidence** from service/controller names, visible closures, and shared contract/domain objects
- **inference** about end-to-end process flow

Use confirmed evidence first.

# 1. Main conclusion

Workflow, journals, forms, and data-quality functionality appear to be exposed very clearly through the service layer, especially in `OneStreamWcfService`.

Key controller areas include:
- `XfasWorkflowController`
- `XfasJournalsController`
- `XfasFormsController`
- `XfasDataQualityController`

This strongly suggests that these areas are major functional domains in OneStream, with service actions layered on top of shared domain objects and engine logic.

# 2. Workflow

## Key service evidence
`XfasWorkflowController` is strong evidence of a dedicated workflow service surface.

Visible closure method names include:
- `LockWorkflowUnit`
- `UnlockWorkflowUnit`
- `UnlockAndUncertifyWorkflowUnitAncestors`
- `LockWorkflowUnitDescendants`
- `UnlockWorkflowUnitDescendants`

### Interpretation
This strongly suggests workflow operations such as:
- locking
- unlocking
- ancestor/descendant propagation behavior
- uncertification or status rollback behavior

Workflow likely depends on:
- shared contract/domain objects
- shared engine logic
- metadata/context about workflow units

# 3. Journals

## Key service evidence
`XfasJournalsController` is strong evidence of a dedicated journals service surface.

Visible closure method names include:
- `ApproveJournal`
- `ApproveJournals`
- `CreateAutoApprovedJournal`
- `DeleteJournalOrTemplate`
- `DeleteJournalsOrTemplates`
- `GetCopyOfTemplateForNewJournal`
- `GetJournalsInitInfo`
- `GetJournalOrTemplate`
- `GetJournalTemplatesInGroup`
- `ImportAndProcessJournals`
- `PostJournal`
- `PostJournals`
- `QuickPostJournal`
- `QuickPostJournals`
- `RejectJournal`
- `RejectJournals`
- `SaveJournalOrTemplateUsingMemberNames`
- `CopyJournals`
- `SubmitJournal`
- `SubmitJournals`
- `UnpostJournal`
- `UnpostJournals`
- `UpdateWorkflow`
- `ValidateJournal`
- `TestJournalAllocation`

### Interpretation
This is very strong evidence that journal functionality includes:
- journal lifecycle actions
- template usage
- posting/unposting
- approval/rejection
- import and processing
- workflow coupling
- validation and allocation testing

This is one of the clearest functional areas in the extracted service layer.

# 4. Forms

## Key service evidence
`XfasFormsController` is strong evidence of a dedicated forms service surface.

Visible closure method names include:
- `CompleteForms`
- `CompleteAllFormsCompressed`
- `SaveFormData`
- `ImportCellDetail`
- `GetFormTemplate`
- `RevertForms`
- `RevertAllFormsCompressed`
- `UpdateWorkflow`
- `UpdateWorkflows`
- `ImportAndProcessForms`

### Interpretation
This strongly suggests forms functionality includes:
- data save/update behavior
- completion flows
- revert/reset flows
- import of cell detail
- workflow coupling
- batch/compressed operations

# 5. Data quality

## Key service evidence
`XfasDataQualityController` is strong evidence of a dedicated data-quality/certification service surface.

Visible closure method names include:
- `ExecuteConfirmation`
- `SignOffCertificationGroups`
- `SignOffCertificationProfile`
- `SignOffCertificationProfileCompressed`
- `SignOffAutomatic`
- `SignOffAutomaticCompressed`
- `SaveCertificationQuestions`
- `StartProcessCube`
- `AddICMatchStatusInfo`

### Interpretation
This strongly suggests functionality around:
- certification and sign-off
- automatic and compressed sign-off variants
- certification questions
- cube processing
- IC/intercompany match status behavior
- confirmation flows

# 6. Shared domain and engine relationship

Although the clearest evidence is in the service/controller layer, these domains likely depend on:
- `OneStream.SharedWcfContract` for shared business/domain objects
- `OneStream.SharedEngine` / `SharedEngineBase` for shared execution behavior
- `OneStream.SharedCommonBase` for foundational shared types
- `OneStream.FinanceEngine` when journal or workflow actions affect finance processing

# 7. Workflow coupling across domains

A recurring pattern in journals and forms is `UpdateWorkflow`.

This strongly suggests:
- workflow status is tightly integrated with business actions
- journals and forms are not separate from workflow
- user actions in those modules can advance or update workflow state

# 8. Import/process coupling

Journals and forms both show service actions like:
- `ImportAndProcessJournals`
- `ImportAndProcessForms`

This suggests a common design pattern:
- ingest domain data
- process it
- likely validate/update workflow or domain state

# 9. What the skill should do for these questions

When the user asks about:
- workflow locking/unlocking
- certification
- journals
- posting/unposting
- forms save/complete/revert
- data quality actions

the skill should:

1. start with the relevant controller area in `OneStreamWcfService`
2. use `SharedWcfContract` for shared domain objects where needed
3. use `SharedEngine` and `SharedCommonBase` for likely shared logic foundations
4. mention finance linkage when journals or process cube behavior implies it
5. mark exact underlying engine behavior as inferred unless directly confirmed

# 10. Likely question patterns and routing

## “How does workflow locking work?”
Check:
- `XfasWorkflowController`
- `SharedWcfContract`
- `SharedEngine`

## “How are journals posted or approved?”
Check:
- `XfasJournalsController`
- `SharedWcfContract`
- `FinanceEngine` if finance impact is relevant

## “How do forms update workflow?”
Check:
- `XfasFormsController`
- `XfasWorkflowController`
- `SharedEngine`

## “How does certification/sign-off work?”
Check:
- `XfasDataQualityController`
- `SharedWcfContract`
- `SharedEngine`

# 11. Practical answering rules

When answering workflow, journal, forms, or data-quality questions:

- Use controller names as strong evidence of exposed capabilities.
- Do not claim exact internal implementations unless they are visible in extracted types.
- Emphasize that journals, forms, and data quality appear workflow-aware.
- Mention shared domain/engine layers as likely underlying foundations.
- Prefer concrete operation names like `PostJournal`, `LockWorkflowUnit`, or `SignOffAutomatic` when explaining what the platform supports.

# 12. Best concise summary

A good short explanation is:

OneStream’s workflow, journals, forms, and data-quality features are strongly represented in the service layer through dedicated controllers such as `XfasWorkflowController`, `XfasJournalsController`, `XfasFormsController`, and `XfasDataQualityController`. The visible service operations show clear support for locking/unlocking workflow units, journal lifecycle actions, form completion and revert flows, and certification/sign-off processes. This suggests a service-driven application layer built on top of shared domain objects and shared engine logic, with workflow tightly integrated across multiple functional areas.
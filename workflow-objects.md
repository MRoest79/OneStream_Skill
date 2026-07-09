# Workflow Objects

This file summarizes the likely object families behind workflow, journals, forms, and certification/sign-off behavior.

## Important note

This file uses strong service/controller evidence and moderate architectural inference.

# 1. Main conclusion

Workflow-oriented questions should usually involve:

- `OneStream.SharedWcfContract`
- `OneStream.SharedEngine`
- `OneStream.SharedCommonBase`
- `OneStreamWcfService`

The most visible workflow-related capabilities are exposed through:
- `XfasWorkflowController`
- `XfasJournalsController`
- `XfasFormsController`
- `XfasDataQualityController`

# 2. Likely workflow object families

## A. Workflow unit/status objects
Suggested by operations like:
- lock
- unlock
- lock descendants
- unlock descendants
- unlock and uncertify ancestors

## B. Journal objects
Suggested by operations like:
- approve
- reject
- post
- unpost
- validate
- import/process
- copy
- submit

## C. Forms objects
Suggested by operations like:
- save form data
- complete forms
- revert forms
- import/process forms
- update workflow

## D. Certification/sign-off objects
Suggested by operations like:
- sign off automatic
- sign off certification groups/profile
- save certification questions
- execute confirmation

# 3. Practical answering rules

When the user asks about workflow objects:
- begin from the functional area first
- identify the corresponding controller/service surface
- explain the likely shared domain object family underneath
- mention engine/shared layers only after the service capability is established

# 4. Best concise summary

A good short explanation is:

OneStream workflow-related object families appear to include workflow-unit/status objects, journal lifecycle objects, forms processing objects, and certification/sign-off objects. The clearest evidence comes from dedicated service controllers, which strongly suggests that workflow is a first-class cross-functional domain tied into journals, forms, and data quality.
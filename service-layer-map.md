# Service Layer Map

This file summarizes the main service/application surface visible in `OneStreamWcfService` and related service-host assemblies.

## Important note

This map is based mainly on:
- controller names
- visible DTO names
- visible closure method names
- known service/support classes

It is best used to understand:
- exposed capability areas
- API/controller grouping
- likely module boundaries

# 1. Main conclusion

`OneStreamWcfService` appears to be a major application/service surface that exposes much of OneStream’s functionality through organized controllers and service-support classes.

Rather than being a narrow transport host, it appears to sit above multiple functional domains including:
- calculate
- metadata
- cube admin
- workflow
- journals
- forms
- stage data
- attachments
- data quality
- environment
- file system
- security
- SQL
- smart links
- spreadsheets

# 2. Core controller groups

## Calculation
- `XfasCalculateController`

Likely responsibilities:
- calculate
- translate
- consolidate
- start consolidation
- calculation-related service actions

## Workflow
- `XfasWorkflowController`
- `WorkflowAdminServiceController`
- `WorkflowAjaxServiceController`

Likely responsibilities:
- workflow unit actions
- locking/unlocking
- workflow admin operations
- workflow status/change operations

## Journals
- `XfasJournalsController`

Likely responsibilities:
- journal creation and templates
- import/process journals
- approve/reject
- post/unpost
- validation
- allocation testing
- workflow updates related to journals

## Forms
- `XfasFormsController`

Likely responsibilities:
- form save and complete actions
- revert operations
- import/process forms
- form templates
- workflow updates related to forms

## Data quality
- `XfasDataQualityController`

Likely responsibilities:
- sign-off
- certification questions
- confirmation
- process cube
- IC match status behavior

## Cube and metadata
- `CubeService`
- DTOs under `OneStream.Shared.Wcf.CubeServiceDto`
- `XfasMetadataController`
- `XfasMetadataPovController`
- `XfasMetadataWorkflowController`

Likely responsibilities:
- cube retrieval and save/delete
- metadata browsing and editing
- POV-related metadata operations
- workflow-related metadata interactions

## Stage
- `XfasStageDataController`
- `XfasStageMetadataController`
- `StageAdminServiceController`
- `StageProcessingServiceController`

Likely responsibilities:
- parse/transform/load actions
- stage result retrieval
- preservation of stage data
- transform rule changes
- stage admin operations

## Attachments
- `XfasAttachmentsController`

Likely responsibilities:
- save attachments
- delete attachments
- insert/update/delete data attachments

## File system
- `XfasFileSystemController`

Likely responsibilities:
- upload file
- select POV file
- file-related user operations

## Environment
- `XfasEnvironmentController`
- `XFEnvironmentAjaxServiceController`
- `SystemServiceController`

Likely responsibilities:
- environment/system operations
- session/environment information
- system-level services

## Security
- `XfasSecurityController`

Likely responsibilities:
- security-related service operations

## SQL / admin SQL / data access
- `XfasSqlController`
- `XFSqlAjaxServiceController`

Likely responsibilities:
- SQL-related operations
- admin or utility data access surfaces

## Smart links / integrations
- `XfasSmartLinkController`

Likely responsibilities:
- smart-link driven actions or integrations

## User activity
- `UserActivityAjaxServiceController`
- `XfasUserActivityController`

Likely responsibilities:
- user activity and audit-style operations

## Spreadsheets
- `SpreadsheetController`

Visible actions suggest responsibilities such as:
- submit workbook
- submit worksheet
- save document
- save cube view connection
- save/remove table view definition
- reset state and get partial view

## Reports / XBRL / XML extract
- `XtraReportViewerAjaxServiceController`
- `XbrlAjaxServiceController`
- `XmlLoadExtractServiceController`

Likely responsibilities:
- reporting
- XBRL-related operations
- XML load/extract actions

# 3. Supporting service classes

## `CubeService`
This is one of the clearest non-controller service classes.

Confirmed methods indicate:
- get cube
- enumerate cubes
- save cube
- delete cube
- cube admin init info
- dimension enumeration

This suggests there are dedicated service classes behind controller actions, not only controllers.

## `CoreServicesStartup`
This strongly suggests hosted service startup/configuration infrastructure inside the service layer.

## `WebSessionHelper`
This suggests service-side session handling for web requests.

# 4. DTO pattern

The extracted classes show DTO namespaces such as:
- `OneStream.Shared.Wcf.CubeServiceDto`

This suggests a consistent service pattern:
- controller/service action
- request DTO
- likely domain/service execution
- result returned via shared domain or transport types

# 5. How to use this file in the skill

Use this file when the user asks:
- which controller or service area owns a capability
- how a domain is exposed over APIs/services
- which operations seem available in the web/service surface
- how OneStream modules are divided at the service layer

## Working rule
If the user asks “where would this live?” or “what service probably handles this?”, check this file first.

# 6. Practical routing examples

## “Which controller handles journals?”
→ `XfasJournalsController`

## “Which service area handles workflow locks?”
→ `XfasWorkflowController`

## “Which service area handles stage parsing and load results?”
→ `XfasStageDataController`

## “Which service area handles form imports and workflow updates?”
→ `XfasFormsController`

## “Which service area handles sign-off and certification?”
→ `XfasDataQualityController`

## “Which service/service-support class handles cubes?”
→ `CubeService`, plus metadata-related controllers

# 7. Best concise summary

A good short explanation is:

`OneStreamWcfService` appears to be the main application/service surface for OneStream, exposing major capability areas through clearly named controllers such as `XfasCalculateController`, `XfasWorkflowController`, `XfasJournalsController`, `XfasFormsController`, `XfasDataQualityController`, and `XfasStageDataController`. Supporting service classes such as `CubeService` and request DTO namespaces confirm a structured service-layer design rather than a single monolithic endpoint.
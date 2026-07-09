# Known Object Families

This file provides a fast classification map for major OneStream object families.

# 1. Cube and metadata family
Typical concepts:
- cube
- cube info
- cube dimensions
- cube view
- cube binding
- metadata definitions

Primary assemblies:
- `SharedWcfContract`
- `FinanceEngineMetadata`

# 2. Data buffer family
Typical concepts:
- data buffer
- data buffer cell
- cell key/identity
- result/write-back patterns

Primary assemblies:
- `FinanceEngine`
- `SharedEngine`

# 3. Finance execution family
Typical concepts:
- calculate
- consolidate
- translate
- finance processing helpers

Primary assemblies:
- `FinanceEngine`
- `SharedEngine`
- `SharedEngineBase`

# 4. Stage family
Typical concepts:
- parse
- transform
- load
- stage metadata
- stage results

Primary assemblies:
- `StageEngine`
- `StageAbstractions`
- `StageDatabaseTables`

# 5. Workflow family
Typical concepts:
- workflow units
- lock/unlock
- certification
- sign-off
- workflow updates

Primary assemblies:
- `SharedWcfContract`
- `SharedEngine`
- `OneStreamWcfService`

# 6. Journals family
Typical concepts:
- approve/reject
- post/unpost
- validate
- import/process
- templates

Primary assemblies:
- `SharedWcfContract`
- `OneStreamWcfService`

# 7. Forms family
Typical concepts:
- form data
- complete/revert
- import/process forms
- update workflow

Primary assemblies:
- `SharedWcfContract`
- `OneStreamWcfService`

# 8. Service/controller family
Typical concepts:
- controllers
- DTOs
- request/response patterns
- service host infrastructure

Primary assemblies:
- `OneStreamWcfService`
- `SharedCoreWcf`
- `SharedWeb`

# 9. Authentication family
Typical concepts:
- SSO settings
- provider types
- certificate helpers
- auth requests

Primary assemblies:
- `Authentication.*`
- `IAM.Authentication.*`

# 10. UI/web family
Typical concepts:
- dashboards
- web components
- client rendering
- UI helpers

Primary assemblies:
- `OneStreamWebUI.Client`
- `ClientSharedUI`
- `SharedWeb`

# 11. Practical answer rule

When the user asks about a specific class or concept, first classify it into one of these families before searching deeper.
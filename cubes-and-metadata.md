# Cubes and Metadata

This file explains the OneStream cube and metadata model based on extracted class and dependency information.

## Important note

This document is built from:
- public class names
- constructors
- properties
- methods
- assembly relationships

It contains both:
- **confirmed information** from the extracted class index
- **inference** about how those types are used together

Use confirmed type information first.

# 1. Main conclusion

The cube and metadata model appears to be centered in:

- `OneStream.SharedWcfContract`
- `OneStream.FinanceEngineMetadata`
- `OneStream.SharedDatabaseTables`
- `OneStream.FinanceDatabaseTables`

The strongest evidence comes from `OneStream.SharedWcfContract`, which contains rich public types such as:

- `Cube`
- `CubeInfo`
- `CubeSummaryInfo`
- `CubeDim`
- `CubeDims`
- `CubeDimPk`
- `CubeReference`
- `CubeReferencePk`
- `CubeDataAccessItem`
- `CubeDataBindingDefinition`
- `CubeDefinition`
- `CubeView`

This strongly suggests that OneStream uses shared business/domain objects to represent cube and metadata concepts across multiple layers.

# 2. Core cube types

## `Cube`

### Confirmed purpose
`OneStream.Shared.Wcf.Cube` appears to be the main domain object representing a cube definition.

### Confirmed properties include
- identity and naming
  - `CubeId`
  - `Name`
  - `Description`
  - `CubeTypeId`

- workflow/top-level cube behavior
  - `IsTopLevelCubeForWorkflow`
  - `TopLevelCubeWFPSuffixesNoRecursion`

- dimension structure
  - `CubeDims`

- business rule assignments
  - `BusinessRule1Name`
  - `BusinessRule2Name`
  - `BusinessRule3Name`
  - `BusinessRule4Name`
  - `BusinessRule5Name`
  - `BusinessRule6Name`
  - `BusinessRule7Name`
  - `BusinessRule8Name`

- currency / FX settings
  - `DefaultCurrencyId`
  - `FxRateTypeIDForRevExp`
  - `FxRuleTypeIdForRevExp`
  - `FxRateTypeIDForAssetLiab`
  - `FxRuleTypeIdForAssetLiab`

- algorithm settings
  - `ConsAlgorithmType`
  - `TransAlgorithmType`

- no-data behavior flags
  - `CalcNoneConsIfNoData`
  - `CalcLocalCurrIfNoData`
  - `CalcTransCurrsIfNoData`
  - `CalcOwnerPreAdjIfNoData`
  - `CalcShareIfNoData`
  - `CalcElimIfNoData`
  - `CalcOwnerPostAdjIfNoData`

- security and access-related values
  - `AccessGroupUniqueID`
  - `MaintenanceGroupUniqueID`
  - `AccessLevel`

- references and access rules
  - `CubeReferences`
  - `CubeDataCellAccessItems`
  - `CubeConditionalInputItems`
  - `CubeDataMgmtAccessItems`

- binding and relationship behavior
  - `CubeDataBinding`
  - `UseParentSecurityForRelationshipConsMembers`

### Confirmed methods include
- `HasAssignedBusinessRule(...)`
- `CreateCubeForAllMember()`
- `CreateCubeForDefaultPOVMember()`
- `CreateUnknown()`
- `IsUnknown()`
- workflow/top-level cube name helpers such as:
  - `CreateTopLevelCubeWFPName(...)`
  - `GetTopLevelCubeWFPNameNoRecursion(...)`
  - `GetTopLevelCubeWFPSuffixNoRecursion(...)`

### Interpretation
This is not a lightweight DTO. It appears to be a rich cube configuration/domain object that includes:
- structural metadata
- finance behavior settings
- workflow behavior
- security/access configuration
- references to dimensions and related cubes
- binding definitions
- business rule assignments

## `CubeInfo`

### Confirmed purpose
`CubeInfo` appears to be a richer wrapper around `Cube`, adding relationship and workflow context.

### Confirmed properties include
- `Cube`
- `RecursiveCubeReferenceIds`
- `ParentCubeId`
- `TopLevelCubeIdForWorkflow`
- `TopLevelCubeNameForWorkflow`
- `TopLevelCubeWFPSuffixes`

### Confirmed methods include
- `GetScenarioTypesUsedByTopLevelCubeWFPName(...)`
- `GetTopLevelCubeWFPNames(...)`
- `GetTopLevelCubeWFPName(...)`

### Interpretation
`CubeInfo` likely represents a cube plus its higher-level placement in workflow and reference structures.

## `CubeSummaryInfo`

### Confirmed purpose
A lightweight summary version of cube metadata.

### Confirmed properties include
- `CubeId`
- `Name`
- `Description`
- `CubeTypeId`

### Interpretation
This is likely used for listings, lookups, selectors, or admin summaries.

# 3. Cube dimension model

## `CubeDims`

### Confirmed purpose
Represents the set of dimensions assigned to a cube.

### Confirmed properties include
- `CubeId`
- `CubeDimsDictionary`

### Confirmed methods include
- `GetDimId(...)`
- `GetStoredDimId(...)`
- `GetEntityDimId()`
- `GetScenarioDimId()`
- `HasDimsForNonDefaultScenarioType(...)`

### Interpretation
This appears to be the main object for resolving which dimensions are attached to a cube, potentially with scenario-aware behavior.

## `CubeDim`

### Confirmed purpose
Represents a single cube-dimension relationship.

### Confirmed properties include
- `CubeDimPk`
- `DimId`

### Interpretation
This looks like a join/domain object between cube identity and dimension identity.

## `CubeDimPk`

### Confirmed purpose
A composite identity for a cube-dimension relationship.

### Confirmed properties include
- `CubeId`
- `DimTypeId`
- `ScenarioTypeId`

### Interpretation
This strongly suggests cube dimensions may vary by dimension type and scenario type.

# 4. Cube references and relationships

## `CubeReference`

### Confirmed purpose
Represents a relationship from one cube to another cube.

### Confirmed properties include
- `CubeReferencePk`
- `ReferencedCubeId`

## `CubeReferencePk`

### Confirmed properties include
- `CubeId`
- `ReferencedEntityDimId`

### Interpretation
These types suggest cubes can reference other cubes, and those references may be connected through entity dimension identity.

This likely supports:
- top-level cube relationships
- workflow-related cube structures
- recursive cube reference scenarios

# 5. Cube data access model

## `CubeDataAccessItem`

### Confirmed purpose
Represents cube-level data access rules or behaviors.

### Confirmed properties include
- identity and order
  - `UniqueID`
  - `CubeId`
  - `ProcessingOrder`

- classification
  - `Category`
  - `Description`
  - `CubeDataAccessType`

- group/filter-related configuration
  - `GroupUniqueID`
  - `MemberFilters`

- access behaviors
  - `BehaviorInGrpInFilter`
  - `BehaviorInGrpNotInFilter`
  - `BehaviorNotInGrpInFilter`

- access levels
  - `AccessLevelInGrpInFilter`
  - `AccessLevelInGrpNotInFilter`
  - `AccessLevelNotInGrpInFilter`

### Confirmed methods include
- `GetCombinedMemberFilterString()`
- `EqualsExcludingUniqueIDCubeIdCubeDataAccessTypeAndProcessingOrder(...)`

### Interpretation
This appears to model rule-based cube access behavior depending on:
- membership in a group
- membership in a filter
- resulting access level or behavior

This is likely important for security, conditional input, or data management access.

## Related enums
Confirmed related enums include:
- `CubeDataAccessItemBehavior`
- `CubeDataAccessType`

These likely define behavior and access categories used in `CubeDataAccessItem`.

# 6. Cube data binding model

## `CubeDataBindingDefinition`

### Confirmed purpose
Represents binding settings for how cube data is sourced or connected.

### Confirmed properties include
- `DataBindingType`
- `DataBindingSource`
- `MemberFilters`
- `MemberFiltersToExclude`
- `PreAggregatedMembers`
- `Options`

### Interpretation
This suggests OneStream supports configurable cube data binding, potentially including:
- source cube usage
- business rule-driven binding
- filtering and pre-aggregation configuration

## `CubeDataBindingType`

A confirmed enum representing the binding type.

## `CubeDataBindingTypeHelper`

### Confirmed methods include
- `GetDynamicDataBindingType(...)`
- `IsUsingBusinessRule(...)`
- `IsUsingSourceCube(...)`

### Interpretation
This strongly supports the idea that cube data binding may be driven either by:
- business rules
- source cubes
- dynamic binding modes

## `CubeDefinition`

### Confirmed purpose
A simplified serializable definition of cube-related configuration.

### Confirmed properties include
- `TopLevelCubeWFPSuffixes`
- `UseParentSecurityForRelationshipConsMembers`
- `CubeDataBinding`

### Confirmed methods include
- `ReadFromXmlReader(...)`
- `ReadXmlString(...)`
- `WriteXmlString(...)`
- `WriteToXmlWriter(...)`

### Interpretation
This suggests OneStream has XML-based serialization for cube definitions/configuration.

# 7. Cube views

## `CubeView`

### Confirmed purpose
Represents a cube view definition or report-style structure.

### Strong evidence
The constructor is very large and includes configuration for:
- page caption
- data modification permissions
- calculate/translate/consolidate permissions
- suppression behavior
- logging settings
- report format and paper settings
- export and print configuration
- row/column sharing
- row/column headers
- POV members
- cube association
- culture and display settings

### Interpretation
`CubeView` appears to be a major configurable object for:
- reporting
- display
- possibly data entry
- export/print behavior
- POV/header-driven layout

This suggests cube views are a core feature modeled as first-class domain objects.

# 8. Service layer evidence for cubes

## `CubeService` in `OneStreamWcfService`

### Confirmed methods include
- `GetCube(...)`
- `EnumCubes(...)`
- `GetCubeAdminInitInfo(...)`
- `SaveCube(...)`
- `DeleteCube(...)`
- dimension enumeration helpers such as:
  - `EnumDims(...)`
  - `EnumEntityDims(...)`

### Constructor dependencies include
- `IDataProxy`
- `IFrameworkProxy`
- `IMetadataProxy`
- `IMetadataAdminProxy`
- `ISecurityProxy`

### Interpretation
This suggests:
- shared cube/domain objects are used by the service layer
- cube operations cross metadata, framework, data, and security concerns
- cube administration is an explicit service capability

## `CubesWcf`

### Confirmed purpose
A static helper/service-style class for cube operations.

### Confirmed methods include
- `GetCubeInfo(...)`
- `GetCubeInfos(...)`
- `GetListOfMergedDimsForCube(...)`
- `GetTopLevelCubeInfosForWorkflow(...)`
- `GetDefaultCurrencyId(...)`
- `GetFxRuleTypeForAssetLiability(...)`
- `GetFxRuleTypeForRevenueExpense(...)`
- `GetFxRateTypeForAssetLiability(...)`
- `GetFxRateTypeForRevenueExpense(...)`
- `AddCube(...)`
- `UpdateCube(...)`
- `RemoveCube(...)`

### Interpretation
This is strong evidence that cube operations connect:
- domain objects
- database connections
- FX configuration
- workflow/top-level cube logic
- merged dimensions

# 9. What this means for coding questions

## If the user asks:
- how cubes are modeled
- how cube dimensions are stored
- how cube views work
- how cube access is configured
- how cube bindings work
- how top-level workflow cubes behave

### Check first
- `OneStream.SharedWcfContract`
- `OneStreamWcfService`
- `OneStream.FinanceEngineMetadata`

## Likely response strategy
1. Start with confirmed domain objects like `Cube`, `CubeInfo`, `CubeDims`, `CubeView`.
2. Then explain service exposure via `CubeService` and `CubesWcf`.
3. Then explain likely metadata/storage interaction using database table assemblies if needed.

# 10. Practical answering rules for the skill

When a cube or metadata question comes in:

- Prefer `Cube`, `CubeInfo`, `CubeDims`, `CubeView`, `CubeDataBindingDefinition`, and related types first.
- Treat these as confirmed domain-model evidence.
- Use service-layer classes like `CubeService` only after explaining the domain objects.
- When discussing persistence, mention that database table assemblies likely back these models, but mark that as inferred unless directly confirmed.
- Be careful not to invent exact workflow/runtime behavior that is not supported by the extracted types.

# 11. Best concise summary

A good short explanation is:

OneStream appears to model cubes through rich shared domain objects in `OneStream.SharedWcfContract`, especially `Cube`, `CubeInfo`, `CubeDims`, `CubeView`, and related access and binding types. These objects are then used by service-layer classes such as `CubeService` and `CubesWcf`, which expose retrieval, save, delete, and admin-style operations. This suggests the cube and metadata model is a first-class shared business model reused across services and likely backed by finance/shared database structures.
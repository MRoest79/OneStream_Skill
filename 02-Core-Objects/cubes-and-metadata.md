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

[Content continues - see original file for complete content]

# 11. Best concise summary

A good short explanation is:

OneStream appears to model cubes through rich shared domain objects in `OneStream.SharedWcfContract`, especially `Cube`, `CubeInfo`, `CubeDims`, `CubeView`, and related access and binding types. [...]

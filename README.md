# OneStream_Skill - Comprehensive Knowledge Base

**A curated OneStream DLL decompilation knowledge base for AI-assisted development.**

This repository contains extracted and organized OneStream assembly metadata, architecture patterns, and coding guidance to enable high-quality OneStream development assistance.

---

## 📖 Quick Start

If you're new here:

1. **Understand OneStream architecture** → Read [`01-Foundation/architecture.md`](01-Foundation/architecture.md)
2. **Learn what assemblies matter** → Check [`01-Foundation/assembly-priority.md`](01-Foundation/assembly-priority.md)
3. **Find your domain** → Use [`domain-routing.md`](domain-routing.md) to locate the right references
4. **Dive into your topic** → Browse sections below

---

## 📁 Repository Structure

### **[01-Foundation](01-Foundation/)**
*Foundational architecture and assembly organization*

- **architecture.md** - High-level OneStream layered architecture (shared base, contracts, engine, service, UI)
- **assembly-priority.md** - Which assemblies to check first by importance tier
- **known-object-families.md** - Fast classification map for major OneStream object families
- **metadata-objects.md** - Metadata model beyond cubes (dimensions, members, scenarios)

### **[02-Core-Objects](02-Core-Objects/)**
*Major domain object families and their structure*

- **cubes-and-metadata.md** - Complete cube model: Cube, CubeInfo, CubeDims, CubeView, bindings
- **stage-objects.md** - Stage domain object families (parse, transform, load, results)
- **workflow-objects.md** - Workflow, journals, forms, and certification objects
- **finance-engine-objects.md** - Finance execution objects (buffers, calculations, consolidation)

### **[03-Processing-Logic](03-Processing-Logic/)**
*How OneStream executes and processes data*

- **databuffer.md** - DataBuffer: the central in-memory finance data structure
- **databuffer-patterns.md** - 14+ reusable patterns (read, filter, transform, aggregate, etc.)
- **databuffer-examples.md** - Conservative, grounded code examples for each pattern
- **stage-processing.md** - Parse/transform/load architecture and stage-to-finance bridges
- **calculation-and-consolidation.md** - Finance calculation, translation, and consolidation layers
- **domain-routing.md** - Route questions to the right domain and assemblies

### **[04-Business-Rules](04-Business-Rules/)**
*Guidance for business rule development*

- **business-rules.md** - BR object families and shared BR helper assemblies
- **workflow-and-journals.md** - Workflow state, journals, forms, and data quality lifecycles
- **uncertainty-rules.md** - Keep answers accurate: confirmed vs inferred evidence

### **[05-Reference](05-Reference/)**
*Quick reference and example guides*

- **service-layer-map.md** - OneStream service controllers and their responsibilities
- **service-and-dto-patterns.md** - Service/DTO design patterns
- **Examples.md** - Answer style templates and grounded example patterns
- **SKILL.md** - Skill configuration and core behavior rules

### **[06-Indexes](06-Indexes/)**
*Raw extracted data for detailed lookups*

- **class-index.json** - Complete class, method, property, enum index (~15.7 MB)
- **assembly-index.json** - Assembly metadata and dependencies
- **dependency-graph.json** - Assembly dependency relationships

---

## 🔍 By Use Case

### Working with Cubes & Metadata?
→ Start: [`01-Foundation/architecture.md`](01-Foundation/architecture.md)  
→ Then: [`02-Core-Objects/cubes-and-metadata.md`](02-Core-Objects/cubes-and-metadata.md)  
→ Reference: [`01-Foundation/metadata-objects.md`](01-Foundation/metadata-objects.md)

### Building Finance Logic?
→ Start: [`03-Processing-Logic/databuffer.md`](03-Processing-Logic/databuffer.md)  
→ Patterns: [`03-Processing-Logic/databuffer-patterns.md`](03-Processing-Logic/databuffer-patterns.md)  
→ Examples: [`03-Processing-Logic/databuffer-examples.md`](03-Processing-Logic/databuffer-examples.md)  
→ Execution: [`03-Processing-Logic/calculation-and-consolidation.md`](03-Processing-Logic/calculation-and-consolidation.md)

### Working with Stage/Import?
→ Start: [`02-Core-Objects/stage-objects.md`](02-Core-Objects/stage-objects.md)  
→ Flow: [`03-Processing-Logic/stage-processing.md`](03-Processing-Logic/stage-processing.md)

### Business Rules Development?
→ Start: [`04-Business-Rules/business-rules.md`](04-Business-Rules/business-rules.md)  
→ Domain routing: [`03-Processing-Logic/domain-routing.md`](03-Processing-Logic/domain-routing.md)

### Workflow, Journals, Forms?
→ Start: [`04-Business-Rules/workflow-and-journals.md`](04-Business-Rules/workflow-and-journals.md)  
→ Objects: [`02-Core-Objects/workflow-objects.md`](02-Core-Objects/workflow-objects.md)

### Service/API Questions?
→ Start: [`05-Reference/service-layer-map.md`](05-Reference/service-layer-map.md)  
→ Patterns: [`05-Reference/service-and-dto-patterns.md`](05-Reference/service-and-dto-patterns.md)

### Need Examples?
→ [`05-Reference/Examples.md`](05-Reference/Examples.md)

---

## 🎯 Key Concepts

### Assembly Tiers

**Tier 1 (Check First)**  
- `OneStream.FinanceEngine` / `SharedEngine` / `SharedEngineBase` — Core runtime logic
- `OneStream.SharedWcfContract` — Business domain objects
- `OneStream.StageEngine` / `StageAbstractions` — Stage execution
- Database table assemblies — Persistence backing

**Tier 2 (Supporting)**  
- `OneStream.Data.DataFrame.*` — Tabular data handling
- `OneStream.CodeServices.*` — Service infrastructure
- `OneStream.SharedCoreWcf` / `SharedWeb` — Web/WCF hosting

**Tier 3 (Specialized)**  
- Authentication/IAM assemblies — For SSO/auth questions only
- UI/Client assemblies — For UI/dashboard questions only
- `OneStreamWcfService` — Service/controller exposure

### Core Mental Models

**1. Layered Architecture**
```
Shared Base ↓
Shared Contracts (Domain Objects) ↓
Database Tables ↓
Engine (Finance/Stage/Shared) ↓
Service Layer ↓
UI/Client Layer
```

**2. DataBuffer Pattern** (Most important for finance rules)
```
Source Buffer → Filter/Transform → Result Buffer → Write Back
```

**3. Domain Routing**
- Cube/Metadata → `SharedWcfContract` + `FinanceEngineMetadata`
- Finance → `FinanceEngine` + `SharedEngine`
- Stage → `StageEngine` + `StageAbstractions`
- Workflow → `SharedWcfContract` + `OneStreamWcfService`

---

## 📊 Evidence Classification

Answers distinguish between two types of evidence:

**✅ Confirmed Evidence**
- Assembly names, namespaces, class names
- Public methods, properties, constructors
- Interfaces and enums
- Explicit dependencies
- Controller/service names

**🔍 Inferred Evidence**
- Runtime call order
- Internal execution paths
- Private implementation details
- Naming-based reasoning

When uncertain, we say so explicitly. See [`uncertainty-rules.md`](04-Business-Rules/uncertainty-rules.md).

---

## 🔄 Common Workflows

### "How do I...?"

1. **Identify your domain** — Use [`domain-routing.md`](03-Processing-Logic/domain-routing.md)
2. **Find relevant assemblies** — Check [`assembly-priority.md`](01-Foundation/assembly-priority.md)
3. **Read curated guides** — Section 02-05 above
4. **See examples** — [`Examples.md`](05-Reference/Examples.md)
5. **Confirm types** — Look up in `class-index.json` from [`06-Indexes`](06-Indexes/)

### "What object is this?"

1. Check [`known-object-families.md`](01-Foundation/known-object-families.md)
2. Find matching section in Section 02-04
3. Consult the domain-specific curated file

### "Where does X live?"

1. Check [`service-layer-map.md`](05-Reference/service-layer-map.md) if it's a service/controller
2. Check [`domain-routing.md`](03-Processing-Logic/domain-routing.md) for architectural location
3. Use [`assembly-priority.md`](01-Foundation/assembly-priority.md) to find the assembly tier

---

## 📚 File Legend

| File | Purpose | When to Use |
|------|---------|-------------|
| architecture.md | Layered architecture overview | First read; understand platform structure |
| assembly-priority.md | Which assemblies matter most | Route any question to right tier |
| domain-routing.md | Route by question domain | Decide which files to read |
| cubes-and-metadata.md | Complete cube object model | Cube/metadata questions |
| databuffer.md + patterns + examples | DataBuffer in-memory structure | Finance logic, data manipulation |
| business-rules.md | BR helper families | Writing business rules |
| workflow-and-journals.md | Workflow/journal/form objects | Workflow and certification questions |
| stage-objects.md + stage-processing.md | Stage domain architecture | Import/parse/transform questions |
| service-layer-map.md | OneStream service surface | Service/API/controller questions |
| Examples.md | Answer style templates | How to structure explanations |
| uncertainty-rules.md | Confirmed vs inferred evidence | Keep answers trustworthy |
| class-index.json | All classes, methods, properties | Confirm exact type/member names |

---

## 🚀 Key Files to Read First

**For OneStream developers:**
1. `01-Foundation/architecture.md` — Understand the platform
2. `01-Foundation/assembly-priority.md` — Know your resources
3. `03-Processing-Logic/domain-routing.md` — Route your question
4. Your domain-specific section (02-04) — Dive deep

**For AI assistants using this knowledge:**
- Follow SKILL.md core behavior rules
- Use `uncertainty-rules.md` to distinguish evidence quality
- Prefer curated files over raw indexes
- Always ground code examples in known types

---

## 📝 Notes

- **Size**: Large JSON indexes (~15.7 MB for class-index) — use local search when possible
- **Decompilation basis**: Extracted from OneStream DLL assemblies through reflection/decompilation
- **Not official**: This is research-based, not OneStream-official documentation
- **Confidence levels**: Curated .md files are high-confidence; raw indexes require confirmation

---

## 🔗 Quick Links by Role

**OneStream Developer** → Start with `01-Foundation/`, then your domain (02-04)

**AI Assistant/Copilot** → Read `SKILL.md`, then domain files as needed

**Technical Architect** → `01-Foundation/architecture.md` → `service-layer-map.md`

**Rule Developer** → `03-Processing-Logic/databuffer*` + `04-Business-Rules/business-rules.md`

---

**Last Updated**: 2026-07-09  
**Status**: Organized and curated knowledge base ready for AI-assisted development

# Uncertainty Rules

Use this file to keep OneStream answers accurate and trustworthy.

# 1. Confirmed evidence

Treat these as confirmed:
- assembly names
- namespaces
- class names
- interface names
- enum names
- constructors
- visible properties
- visible methods
- explicit dependencies between assemblies/types
- controller/service names
- DTO names

# 2. Inferred evidence

Treat these as inferred unless directly confirmed:
- exact runtime call order
- exact internal engine execution path
- exact meanings of undocumented flags or settings
- hidden/private implementation behavior
- whether a class is the only or main implementation
- exact code required to instantiate runtime objects

# 3. Required wording

Use language like:
- “confirmed extracted types show…”
- “the service layer clearly exposes…”
- “this strongly suggests…”
- “this part is inferred from naming and dependencies…”
- “the exact runtime implementation is not fully confirmed…”

# 4. Avoid

Do not:
- invent methods
- invent overloads
- invent namespaces
- claim exact engine behavior without evidence
- present inference as certainty

# 5. Code rule

When generating code:
- ground it in known types or known patterns
- label illustrative skeletons clearly
- be explicit when exact retrieval/write APIs are uncertain

# 6. Best concise summary

The skill should always prioritize confirmed extracted evidence first, then add carefully labeled inference only where helpful.
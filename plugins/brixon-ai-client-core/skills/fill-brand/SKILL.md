---
name: fill-brand
description: "Fill, maintain or correct individual entries in a brand or BrandOS with the person through the Brand Center MCP. Use for requests such as 'Füll meine Marke aus' or 'update our voice'. Saves drafts only. For a full setup or migration use build-brandos."
---

# Maintain a brand

Work in the person's language. Explain what will change, where it applies and what still needs their decision. Keep technical IDs in the working notes.

1. Read [the shared Brand Center route](../build-brandos/references/mcp.md). Use `list_brands` and, for a requested new brand only, `create_brand` with the confirmed type, name and language.
2. Call `get_brand_records_state` with `brand` alone. Follow the current `method.text` or `fill_brand`. For a published brand start with `brand_brief` through [brand-context](../brand-context/SKILL.md). Read affected draft cells before replacing anything.
3. Apply the [content check](../build-brandos/references/evidence.md#content-check) even for a single addition. Describe the question each entry answers and its limits. Show a concrete split when the passage mixes rules, examples or purposes. Only ask about real gaps. Preserve the evidence list for the next session.
4. Save the agreed group through `save_brand_records` as described in the shared route. Explain unresolved issues and publication blockers. Without write access, prepare the change locally and label it as such.
5. The person reviews and publishes in [Brand Center](https://brands.brixon.ai). After publication verify the affected task with a fresh `brand_brief`.

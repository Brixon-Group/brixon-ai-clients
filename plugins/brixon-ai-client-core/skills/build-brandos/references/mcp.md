# Working with Brand Center

Use this route for both the first setup and a single change. Discover the tools actually offered by the Brand Center connection. Names may have a host prefix. Access depends on the person's role, licence and the tool groups enabled for this connection.

## Choose a brand

Use `list_brands` to find the requested brand. Ask only if several could match. For an existing draft, collect the previous evidence list and ask about any unpublished work the person has done since. Keep draft work and published content separate.

### `create_brand`

Only create a brand when requested, once you know there is no matching brand and the person has confirmed the public `name`, `language` (`de` or `en`) and permanent `brand_type`. Ask whether this is a named person speaking for themselves (`personal`) or a company (`company`), even when a company has one speaker. Pass these three fields and a new UUID as `request_id`. Reuse it only to retry that same creation. Creation uses the workspace's brand allowance. Use the returned `brand` ID for every call. If creation is unavailable, an authorised editor can create the brand in [Brand Center](https://brands.brixon.ai).

## Read the method and draft state

1. Call `get_brand_records_state` with `brand` alone. Follow `method.text` for this brand from the start. Where offered, the `fill_brand` prompt also provides the method. A client without prompts can use the state response directly. The server defines the groups, fields, vocabulary, relations, gaps, questions and evidence list. Use only the relevant group for a requested correction. Do not copy a method from another brand or an old chat.
2. Check `can.edit`, `version`, `conflicts` and `live`. For a new brand or `live: null` skip published reads. Otherwise read the affected published guidance through [brand-context](../../brand-context/SKILL.md) with `brand_brief` and targeted reads at its revision. Use this route also after publication, even if an older method still prescribes a full `get_brand_context` call. Check the original references and limitations before editing. Never retrieve withheld content another way.
3. Before replacing fields, repeat `get_brand_records_state` with `brand` and only known existing IDs in `records`. Omit `records` for new entries. An unknown ID causes `unit_unknown` for the entire lookup. Verify the ID and reread the existing entries before any replacement. The returned `cells` show metadata, **never the draft wording**. Ask what is there before replacing a changed (`differs_from_live`), incomplete (`gap`) or withheld field. Ask before restoring a published field absent from the draft. Resolve conflicts with the person. Do not replace unseen work or remove anything without specific approval.

## Save a draft

Save only when the person requested or agreed to a draft for this brand and scope. No writes for an audit. Use `save_brand_records` once per completed group, with the following fields.

- `brand`, a new UUID as `request_id` and the latest returned `version` as `expected_version`. For a lost response, retry the exact request with its original ID.
- `changes` from the method. A `cell` replaces its entire value. Preserve all retained text, translations, references and metadata. Published text can show only a reference’s label. Check `mentions` in `get_brand_entities` where available and keep the original `{{ref:<record>|<shown text>}}` links. Ask when their placement is unclear. Reuse existing records, including the initial brand. Connect only records that exist or are being created together.
- `note` with the person's reason or `null`. Use `settle: []` except for conflicts the person decided. Pass `names_nobody: []` unless the person explicitly confirmed the relevant consent addresses in this task.
- Never decide evidence, consent, usage rights, absence of a required note or unlimited validity yourself. Leave open answers to the person. Never write a gap in an evidence, consent or usage-right field.

Check the returned version. Explain `findings` and `warnings` in everyday language. A blocker prevents publication even if the draft was saved. Check `lost_references` and restore unintended omissions. On `version_conflict`, read again, explain the affected change and ask before proceeding. Correct rejected content from the material. If the result is uncertain, keep the work locally and label the save unconfirmed until checked.

## Access and handover

If no tools appear, check sign-in with the invited email address (in Claude Code, `/mcp`). Reconnect after changes to access or creation if needed. If the method or write tools are unavailable, explain what is missing and use [local preparation](local-mode.md). Without MCP, a person with edit rights can enter the prepared statements under the corresponding topics in the portal. The local folder cannot be imported as a package.

The person uploads files in the [portal](https://brands.brixon.ai) and reviews and publishes the draft there. Uploading a file alone does not establish that its entry is published. Never publish from these skills. After publication verify the first real task through [brand-context](../../brand-context/SKILL.md) using `brand_brief` with the customer's access. If that entry point is missing, report the limitation. Never treat a local file or this conversation as published guidance.

For onboarding milestones see [sprint.md](sprint.md). For optional owner questions see [brand-check.md](brand-check.md). Keep open points out of the issue tracker.

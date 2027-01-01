# Local Brand Standard 2 outline

Use this outline only for offline preparation. The paths, headings and completeness levels organise local work. No file is an import format or a publication test. For connected work use [the server method](mcp.md).

## Contents

- [Languages and required levels](#languages-and-required-levels)
- [Documents](#documents)
- [Document shapes](#document-shapes)
- [Resources outside the documents](#resources-outside-the-documents)
- [Writing rules](#writing-rules)
- [Completeness check](#completeness-check)
- [Transfer to Brand Center](#transfer-to-brand-center)

## Languages and required levels

- Brand language (the main language): `de` or `en`, declared once in `BRAND.md` as `language`. All headings and content use it.
- `output_languages` lists languages the person publishes in. Keep any approved translated wording with its language.
- Required levels:
  - **block** marks a key part of a complete local draft.
  - **gap** marks a useful addition.
  - **optional** may be absent.
- Mark consequential gaps with `GAP: [G01] what is missing. Clarified by: role.` Number them across the brand and reuse the IDs in questions. Leave personal approvals for the owner.

## Documents

Headings are matched exactly against the catalog heading in the brand language, ignoring case. A section under a different heading is not found and counts as missing. Each document starts with an H1 title (for example `# Strategie`); catalog sections are H2 unless noted.

| Document | Path | Level | Sections: German heading / English heading [level] |
|---|---|---|---|
| Brand / Marke | `BRAND.md` | block | Kern / Essence [block] |
| Strategy / Strategie | `guidelines/strategy.md` | block | Kategorie und Kunde / Category and customer [block]; Positionierung / Positioning [block]; Botschaftssäulen / Message pillars [block]; Alternativen / Alternatives [gap] |
| Audiences / Zielgruppen | `guidelines/audiences.md` | block, at least 1 entry | per entry (H2 = audience name), H3 sections: Wer und Rolle / Who and role [block]; Situation und Probleme / Situation and pains [block]; Gewünschte Ergebnisse / Desired outcomes [gap]; Einwände und Antworten / Objections and answers [gap]; Sprachhinweise / Language notes [optional] |
| Personas | `guidelines/personas/*.md` | optional | Rolle und Situation / Role and situation; Beobachtete Signale / Observed signals; Ziele und Kaufkriterien / Goals and buying criteria; Einwände und Sprache / Objections and language; Quellen und Sicherheit / Sources and confidence; Offene Fragen / Unknowns; Nutzung für Interviews und QA / Interview and QA use [all block within a persona] |
| Offers / Angebote | `guidelines/offers.md` | block, at least 1 entry | per entry (H2 = offer name), H3 sections: Was es ist / What it is [block]; Zielgruppen / Audiences served [block]; Gelöstes Problem / Problem solved [block]; Was es nicht ist / What it is not [optional]; Kaufmännische Regeln / Commercial rules [optional]; Belegte Aussagen / Supported claims [optional]; Pflichthinweise / Required notes [optional] |
| Voice / Sprache und Ton | `guidelines/voice.md` | block | Tonalität / Tone [block]; Stilmittel / Signature moves [block]; Wortschatz / Vocabulary [block]; Umschreibungen / Rewrite pairs [optional] |
| Claims | `guidelines/claims.md` | block | claim entries, see below |
| Rules / Regeln | `guidelines/rules.md` | block | Grundregeln / Non-negotiables [block] |
| Design / Gestaltung | `guidelines/design.md` | block | Gestaltungsprinzipien / Visual principles [block]; Erkennungsmerkmale / Signature elements [gap]; Bildsprache / Imagery [gap]; Logoeinsatz / Logo usage [gap]; Typografie / Typography [gap]; Farbe / Color [gap]; Komponenten / Components [gap]; Designbeispiele / Design examples [gap] |
| Channel / Kanal | `guidelines/channels/*.md` | block, at least 1 file | Rolle / Role [block]; Plattformgrenzen / Platform limits [gap]; Stilvorgaben / Style defaults [optional]; Handlungsaufforderung / Call to action [optional]; Zusätzlich laden / Also load [optional] |
| Sender / Absender | `guidelines/senders/*.md` | optional | Wer diese Person ist / Who this person is [block] (for `kind: organization` also Wer diese Organisation ist / Who this organization is); Abweichungen im Ton / Voice deltas [block]; Themen / Topics [optional] |
| Example / Beispiel | `guidelines/examples/*.md` | optional | Beispiel / Example [block]; Warum es funktioniert / Why it works [block]; Grenzen / Limits [optional]. An approved text, verbatim; never evidence for facts |
| Image prompts / Bild-Prompts | `resources/documents/image-prompts.md` | gap | Grundstil / Base style [gap], then one H2 per image style |
| Design example / Designbeispiel | `resources/documents/design-examples/*.md` | gap, at least 1 | Einsatz / Use when [block]; Aufbau / Structure [block]; Komponenten / Components [optional]; Vorschau / Preview [optional]; Code / Code [optional] |
| Shared layout / Gemeinsames Layout | `resources/documents/design-examples/shared-layout.md` | optional | Code / Code [block] |

Keep scope and purpose per statement in the progress notes. Use the actual sender for personal brands. Keep supplied company data separate from claims.

## Document shapes

### Frontmatter

| Document | Required fields | Optional | Allowed values |
|---|---|---|---|
| `BRAND.md` | `brand`, `standard`, `language`, `owner`, `updated` | `output_languages` | `standard: 2`; `language: de` or `en`; `updated: YYYY-MM-DD` |
| `guidelines/channels/*.md` | `profile` | | `social`, `web`, `sales` |
| `guidelines/personas/*.md` | `owner`, `updated`, `status`, `usage` | `audience` | `status: research`; `usage: target` or `comparison` |
| `guidelines/senders/*.md` | | `kind` | `person` (default) or `organization`; the file name is the sender ID |
| `guidelines/examples/*.md` | `channel` | | |

```markdown
---
brand: nordlicht
standard: 2
language: de
output_languages: [en]
owner: Anna Beispiel
updated: 2026-11-11
---

# Nordlicht

## Kern

GAP: [G01] Der Kern der Marke in zwei Sätzen ist noch nicht beschrieben. Klärt Geschäftsführung.
```

### Entries (audiences, offers)

```markdown
# Zielgruppen

## IT-Leitung im Mittelstand

### Wer und Rolle
…

### Situation und Probleme
…

### Gewünschte Ergebnisse
GAP: [G07] … Klärt Vertrieb.

### Einwände und Antworten
GAP: [G08] … Klärt Vertrieb.
```

Offers name their audiences by the exact H2 heading from `audiences.md`. Prices appear only as a claim ID, for example `CLM-003`. `Belegte Aussagen` / `Supported claims` lists the claim IDs that apply to this offer, and `Pflichthinweise` / `Required notes` the claim IDs of notes that must appear whenever the offer is named (such as "zzgl. MwSt."); each ID written out, never a range such as CLM-001 to CLM-013, and never a superseded claim. An offer that names a claim ID anywhere, for example in its commercial rules, also lists it under `Belegte Aussagen`. These two sections take only IDs that exist in `claims.md`: an unknown CLM ID is a broken reference, and a K number or other text is reported. While the claim is only a candidate, leave the section out or write a GAP line.

Text between the H1 title and the first entry of `audiences.md` or `offers.md` is the shared introduction: it applies to every entry, for example shared exclusions or portfolio-wide commercial rules, and is delivered with each one. Write such content there once instead of repeating it per entry.

In `strategy.md`, list each supplied message pillar as its own H3 under `## Botschaftssäulen` / `## Message pillars`.

### Claims

Heading pattern `^(CLM-\d{3})\s+[—–-]\s+(.+)$`, as H2. Below it an optional first line `Status: abgelöst` / `Status: superseded` for a claim that no longer applies, then the claim text in the brand language, then `### en` or `### de` with its wording when the other Brand Center language is an output language. Details in [claims.md](claims.md).

### Image prompts

`## Grundstil` (or `## Base style`) first, then one H2 per style: a one-line "use when", one fenced prompt, optional reference images as `[label](asset:<id>)`. Details in [design-and-assets.md](design-and-assets.md).

## Resources outside the documents

Keep exact tokens, design maps and UI components outside the prose. Use [the design handover](design-and-assets.md).

## Writing rules

| Rule | Meaning |
|---|---|
| one-fact-one-place | Each fact lives in exactly one document; others refer to it. |
| prices-as-claims | Prices and other checkable statements exist only as claims; other documents cite the claim ID. |
| channel-deltas-only | A channel document states only what differs for that channel. |
| owner-decided-limits | A restriction exists only where the owner decided it, and names the permitted route in the same place. |
| source protection | Preserve source content. Removing any rule needs explicit authorisation. |
| no-process-docs | Brand documents describe the brand, not how agents or tools work. |
| code-in-design-examples | Keep original HTML and CSS examples intact with their conditions. |
| no-dated-content | Keep one-off campaigns in project briefings. Preserve dates needed for validity and all original examples. |
| one-language | Use the brand language for headings and guidance. Preserve supplied language variants and examples verbatim. |

## Completeness check

Check the local draft against the outline. Flag empty key sections, including those containing only a GAP line. Name unresolved claims, missing languages, broken references, duplicate statements, unclear applicability, unsupported details and important open questions. Explain which inputs matter to the first real tasks. Only Brand Center can report actual publication blockers.

## Transfer to Brand Center

Map the statements to entries as in [local-mode.md](local-mode.md#getting-the-files-into-brand-center). The person reviews and publishes the draft in the portal.

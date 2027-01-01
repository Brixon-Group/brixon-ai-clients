# Working with local files (modes B and C, and when saving fails)

Use this route without write access or when the connection breaks. Preserve unresolved work locally. For an uncertain save, check the original request before attempting transfer. Resolve content errors with the method.

This is a working folder. Transfer its contents into records later. Begin and end with a clear statement such as **"Das ist ein lokaler Entwurf. Er ist noch nicht im Brand Center gespeichert oder veröffentlicht."**

## Folder layout

```text
<brand-slug>/
  BRAND.md                                ← local outline
  guidelines/
    strategy.md
    audiences.md
    offers.md
    voice.md
    claims.md
    rules.md
    design.md
    channels/<channel>.md                 ← at least one, e.g. linkedin.md (profile: social)
    personas/<id>.md                      ← optional
    senders/<sender>.md                   ← optional, recommended per person or the company itself that publishes (kind: person | organization)
    examples/<name>.md                    ← optional
  resources/
    documents/
      image-prompts.md
      design-examples/<name>.md
  source-material/                        ← working files, never transferred to Brand Center
    inbox/                                ← new material anyone adds: website exports, decks, emails, notes (no logos, fonts or images)
    progress/                             ← one file per part someone started (see parallel-work.md)
    handover.md                           ← written at the handover (see below)
```

Keep scope, purpose and references for each statement in its part’s progress notes, along with the brand type and typical tasks. Keep the exact example and its restrictions together. Use [the content check](evidence.md#content-check) throughout.

Rules for the brand documents:

- Only Markdown at those paths. No `AGENTS.md`, `CLAUDE.md`, `README.md`, `PROGRESS.md` or notes beside them, no other top-level folders.
- No `resources/design/`, no logos, fonts or images: tokens are a Brixon step, binaries go through the upload (see [design-and-assets.md](design-and-assets.md)). Logos, fonts and images are not copied into the folder at all; note them under `Für die Übergabe` / `For the handover` in the progress file, and the handover lists them in `source-material/handover.md` for the upload.
- File names: lowercase, digits, hyphens, `.md`.
- Every file complete: frontmatter where required, H1 title, all catalog headings of that document in the brand language, each section with content or a GAP line.

The source list and the open questions of a part live in its progress file (format in [parallel-work.md](parallel-work.md#the-progress-file)), so that several people never write into the same list. Together, the progress files are the brand's source list.

If you have no file system (a chat client), output each file as its own Markdown block with the path on the line directly above it, and only the files changed in this chapter. Then output the progress file of this part as one block the person saves into `source-material/progress/` and uploads again in the next chat.

## Skeleton

Create the skeleton once at the start, when the folder has no `BRAND.md` yet, so headings are right from the beginning. If another person already created it, never create it again. Example for a German brand (`language: de`); for English use the English headings from [brand-standard.md](brand-standard.md).

`guidelines/strategy.md`:

```markdown
# Strategie

## Kategorie und Kunde

GAP: [G02] In welcher Kategorie die Marke antritt und für wen. Klärt Geschäftsführung.

## Positionierung

GAP: [G03] Wodurch sich die Marke von Alternativen unterscheidet. Klärt Geschäftsführung.

## Botschaftssäulen

GAP: [G04] Drei bis fünf tragende Botschaften. Klärt Marketing.

## Alternativen

GAP: [G05] Drei Wettbewerber oder Alternativen, mit denen Kunden vergleichen. Klärt Vertrieb.
```

Fill GAP lines as evidence arrives; replace a GAP line once its content is supported. Do not change frontmatter or headings afterwards.

## The handover file

`source-material/handover.md` is written once, at the handover, in the brand language, from the `Für die Übergabe` / `For the handover` sections of all progress files and the source list. People read it; it is never transferred. Leave out a section with nothing in it. German shape:

```markdown
# Übergabe: Nordlicht Logistik

Das ist ein lokaler Entwurf. Er ist noch nicht im Brand Center gespeichert oder veröffentlicht.

## In Brand Center übernehmen

Welche Einträge fertig sind, welche noch in Arbeit sind und wer sie überträgt.

## Hochladen

| Datei | Art | Beschreibung | Schlagwörter | Lizenz |
|---|---|---|---|---|

## Für Brixon: Designwerte

Die Tabelle `Designwerte für Brixon` aus dem Teil Gestaltung.

## Absender, Kanäle, Sprachen

| Absender | Art | Kanal | Sprache | Beispieltexte |
|---|---|---|---|---|
| anna-beispiel | Person | linkedin | de | 3, in der Quellenliste |

## Nicht verwenden

| Falscher Wortlaut | Richtige Fassung | Sprache | Quelle |
|---|---|---|---|

## Offene Punkte

| GAP | Frage | Rolle |
|---|---|---|
```

English headings include `Handover`, `Transfer into Brand Center`, `Upload`, `For Brixon: design values`, `Senders, channels, languages`, `Do not use` and `Open points`. Flag missing senders and channels. Keep obsolete wording in the handover as a reference.

## Several people, one folder

When the folder is shared (a Teams, SharePoint or OneDrive folder, a network drive, a Git repository) or `source-material/progress/` already holds files, read [parallel-work.md](parallel-work.md) before you write anything: each part someone works on is marked as taken, and nobody else writes into it until it is done.

## Checking locally

Run the completeness checklist in [brand-standard.md](brand-standard.md#completeness-check) yourself over the brand documents. There is no tool for checking a loose folder; the real check runs only inside Brand Center. Say that the check was done by you, not by Brand Center.

## Getting the files into Brand Center

Only transfer completed parts. Check shared progress first. A local Markdown folder is working material. There is no whole-folder import.

**Without a write connection**, an authorised editor compares each statement with the existing entry in Brand Center, then adds or updates the corresponding fields, scope and links. Review the draft there before a person publishes it.

**With editing rights through the AI**, use [the shared route](mcp.md).

1. Read `get_brand_records_state` with `brand` alone. Follow `method.text` or `fill_brand` where supplied. Map local sections into individual records and relations, including scope, purpose and the original examples. Reuse existing IDs. Never upload local Markdown as a replacement document.
2. Skip published reads for a new brand or `live: null`. Otherwise follow [brand-context](../../brand-context/SKILL.md) with `brand_brief`. Use `get_brand_records_state` with `records` only for known existing IDs. Omit `records` for new entries. On `unit_unknown` verify the IDs and reread existing entries before replacing anything. Skip confirmed matches. Where there is a competing edit or unknown draft wording, let the person resolve it before replacing anything.
3. Save agreed groups through `save_brand_records`. Record only confirmed transfers in progress notes with their date and draft version. Report blockers and outstanding decisions.
4. The person reviews and publishes in the portal. Verify the affected task with `brand_brief`.

Keep the inbox, progress notes, source list, questions and handover outside the brand. Enter only the required evidence and answers the person provided.

## Continuing later

Resume from the working files and progress notes. Once connected, check current draft state and published guidance before continuing.

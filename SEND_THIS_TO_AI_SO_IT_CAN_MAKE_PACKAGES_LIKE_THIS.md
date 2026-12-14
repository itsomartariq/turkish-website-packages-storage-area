---
name: turkish-package-builder
description: Convert any textbook, word list, dialogue, or notes into a valid JSON package file ready to upload to the GitHub `(packages)` storage repository for the Turkish vocabulary app.
---

# Turkish Vocabulary Package Builder

Use this skill whenever the user gives you raw material (markdown, PDF text, word list, article, class notes, etc.) and asks you to create a Turkish vocabulary package file.

## Target Repository

Upload generated `.json` files to:
`https://github.com/itsomartariq/turkish-website-packages-storage-area/tree/main/(packages)`

The website automatically reads every `.json` file in `(packages)` via the GitHub Contents API, caches it locally in IndexedDB, and preserves learner FSRS progress across package edits, splits, renames, and toggles.

## Exact JSON Schema

Every file must have `.json` extension and UTF-8 encoding with this exact top-level structure:

```json
{
  "name": "Short Package Title",
  "description": "One clear sentence explaining what this package teaches.",
  "cefr": "A1",
  "content": [
    {
      "en": "water",
      "tr": "su",
      "theme": "Drinks",
      "pos": "n",
      "ipa": "[su]",
      "role": "food"
    }
  ]
}
```

### Top-Level Fields
- **`name`** *(string, required)*: Human-readable package title shown in Decks & Packages (e.g., `"A1 · Temel 1"`, `"Medical Turkish"`, `"Street Market Dialogues"`).
- **`description`** *(string, required)*: Short summary of what the package covers.
- **`cefr`** *(string, required)*: One of `"A1"`, `"A2"`, `"B1"`, `"B2"`, `"C1+"`.
- **`content`** *(array, required, non-empty)*: Ordered list of vocabulary items (put highest-frequency / foundational words first).

### Item Fields inside `content[]`
- **`en`** *(string, required)*: Primary everyday English meaning shown as the prompt.
- **`tr`** *(string, required)*: Clean canonical Turkish answer the learner types (e.g., `"içmek"`, `"güzel"`, `"Ne var ne yok?"`).
- **`theme`** *(string, optional, recommended)*: Topic/deck name used to group cards inside **Decks** (e.g., `"Restaurant"`, `"Greetings"`). Defaults to the package `name` if omitted.
- **`pos`** *(string, optional)*: Part of speech — one of `"n"`, `"v"`, `"adj"`, `"adv"`, `"pron"`, `"prep"`, `"conj"`, `"num"`, `"phrase"`. Infinitive verbs should end in `-mak` / `-mek` with `"pos": "v"`.
- **`ipa`** *(string, optional)*: Square-bracketed IPA pronunciation shown after checking (e.g., `"[tʃaɪ]"`).
- **`alts`** *(array of strings, optional)*: Acceptable alternative Turkish spellings/synonyms accepted when grading.
- **`role`** *(string, optional)*: Set on single-word concrete nouns (`"place"`, `"food"`, `"animal"`, `"person"`, `"object"`) so the offline grammar engine can generate occasional noun combinations (`çiftlikte balık`, `restoranın burgeri`).

## Authoring Rules (Quality Bar)

1. **Always use the #1 everyday meaning in `en`**:
   - Put `"to drink"` for `içmek` (not `"to smoke"`).
   - Put `"language"` or `"tongue"` clearly without obscure jargon.
   - Strip noisy dictionary parentheticals like `(vt)`, `(vi)`, `(adj)`, `(adv)`, `(sb)`, `(sth)` and trailing ellipses `…`.
   - For verbs, start English prompts with `"to "` (`"to come"`, `"to go"`, `"to drink"`).
2. **One canonical Turkish entry per word**:
   - Do not include duplicates that differ only by capitalization or punctuation (`Ne?` vs `ne` → keep `ne` with `"en": "what"`).
   - Keep `tr` properly spelled with Turkish diacritics (`ç`, `ğ`, `ı`, `İ`, `ö`, `ş`, `ü`).
   - Do not include bare grammatical suffix fragments like `"-e"`, `"-den"`, `"-ki"`.
3. **Preserve clean file naming**:
   - Use lowercase kebab-case ASCII filenames ending in `.json`, e.g. `travel-essentials.json`, `yeni-hitit-unit-3.json`.

## Validation Checklist Before Returning a Package

- Valid UTF-8 JSON (no trailing commas, no comments).
- `name`, `description`, `cefr` (`A1`/`A2`/`B1`/`B2`/`C1+`), and non-empty `content` array present.
- Every item has non-empty `en` and `tr`.
- Zero duplicate Turkish headwords inside `content` after Turkish lowercase + punctuation normalization.
- Zero `-` suffix-only entries, zero trailing `…`, and zero `(vt)`/`(adj)` dictionary tags in `en`.

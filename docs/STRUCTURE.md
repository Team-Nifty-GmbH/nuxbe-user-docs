# Structure of the user docs

User guide for flux-core (Nuxbe core). `src/NuxbeUserDocsServiceProvider.php` registers `docs/de` and `docs/en` with the knowledge base.

## Tree

```
docs/
  de/                       German, "Sie"
    0-index.md
    1-erste-schritte/ ... 15-tabellen/   one directory per module, each with 0-index.md
    screenshots/            flat, global numeric prefix, German UI
  en/                       English mirror, same topics
    0-index.md
    1-getting-started/ ... 15-tables/
    screenshots/            flat, own numbering, English UI
  STRUCTURE.md
```

## Conventions

- One page per task, numeric prefixes unique within a directory, every directory has `0-index.md`.
- German pages use "Sie" and `> **Hinweis:**`, English pages `> **Note:**`.
- UI labels in bold, exactly as `lang/de.json` of flux-core shows them.
- Images are referenced relative as `../screenshots/<file>`; the caption goes into the alt text.
- New text uses real umlauts and no dashes as punctuation.
- de and en are matched by topic, not by number.

## Status

| Page (de / en) | Status | Depends on |
|---|---|---|
| 5-buchhaltung/10-verrechnung-im-zahlungslauf.md / 5-accounting/10-offsetting-in-payment-runs.md | written, screenshots done | flux-core #2008, #2478 |
| 5-buchhaltung/8, 9 / 5-accounting/8, 9 (payment run, preview) | updated to positions and grouped preview | flux-core #2008 |
| 14-einstellungen/22 / 14-settings/22 (clearing ledger account) | section added | flux-core #2478 |

## Screenshots

Screenshots 236 to 242 (de) and 199 to 205 (en) come from a local flux-core instance: the PR branch checked out in a worktree, Pest browser tests (`tests/Browser`, Playwright) against a throwaway MySQL container, with invented suppliers (Holzbau Brenner GmbH, Druckerei Albrecht KG, Elektro Vogt e. K.) and example IBANs. Viewport 1440x900, user language set to de or en, cropped to the relevant area, red outline on the element of the step, JPG quality 80. No customer instance and no real data.

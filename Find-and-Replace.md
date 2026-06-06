# Find & Replace

Search across every saved request in your collections and bulk-replace text in a single, reviewable pass — swap a hostname, bump an API version, rename a header, or fix a value everywhere at once.

Open it from the status bar **Tools → Find and replace**, or press **Ctrl+H** (**⌘H** on macOS). It opens as a single, persistent tab.

## Searching

Type in the **Find** box — results appear as you type, grouped by collection then request, with the matching text highlighted and a live count.

Options:

- **Regex** — treat the query as a regular expression
- **Ignore case** — case-insensitive (on by default)
- **Whole word** — match complete words only

Each request row has an **Open in builder** action to jump to that request. Switching away keeps your results; they're cleared only when you close the Find & Replace tab.

Find is useful on its own for **auditing** — "which requests still point at `staging`?", "where is `{{token}}` used?" — without replacing anything.

**What's searched:** request name, URL, query params, headers, non-secret auth fields, body (raw / form / urlencoded / GraphQL), pre-request & test scripts, descriptions, and folder/collection names.

## Replacing

1. Enter the new text in **Replace with**
2. Tick the matches to change — selection cascades (collection → request → individual matches); **Select all** is one click
3. Click **Replace N selected**

Every replace is a single **undoable** action — **Ctrl+Z** reverts the whole batch. Open request tabs refresh automatically.

## Privacy & safety

- **Secrets are never searched or replaced.** Find & Replace works on raw stored values (templates with `{{variables}}`), never resolved secrets, and skips secret auth fields (passwords, client secrets, tokens, private keys, API-key values). The **Vault is excluded**.
- Replace is always **preview-first**, **selective**, and **undoable** — nothing changes until you pick matches and confirm.

## Scope

This first release covers **collections** (all saved requests). Environments, globals, workflows, mock servers, and databases — plus a dedicated variable-rename mode — are planned for later updates.

## Keyboard

- **Ctrl+H** / **⌘H** — open Find & Replace
- **Ctrl+Z** — undo a replace

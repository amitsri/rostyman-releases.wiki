# Create Request from Code

Paste a code snippet and Rostyman turns it into a request — **method, URL, query parameters, headers, and body**. It works **entirely offline** with built-in parsers (no AI), so you can drop in a cURL command, a Postman-generated C# `HttpClient` call, a Python `requests` script, a `fetch`, and more.

## Opening it

- Click the **`</>`** icon in the request toolbar, **or**
- Right-click a collection or folder in the sidebar → **Import from Code**.

## Paste, detect, preview

Paste your snippet into the box. Rostyman **auto-detects the language** (override it any time with the dropdown) and shows a **live preview** of exactly what it will create — method, URL, params, headers, body — flagging anything it couldn't map.

## Import vs Create

- **Import** — replace the **current** request tab with the parsed request (the scripts on that tab are kept).
- **Create** — open it in a **new tab**, or save it as a new request inside the collection/folder you right-clicked.

## Supported languages

cURL · HTTPie · C# `HttpClient` · PowerShell · Python `requests` · Python `httpx` · JavaScript `fetch` · `axios` · Node.js `fetch` · PHP cURL · Go `net/http` · Ruby `net/http` · Java `HttpClient` · Kotlin OkHttp · Swift `URLSession` · Dart `http` · Rust `reqwest` — **17 in total**.

Rostyman also **generates** snippets in these same languages (from a request, via the Code panel), so you can round-trip code in and out.

## What's parsed

Method, URL (query params split into the **Params** tab), headers (including `Authorization`), and the request body — raw JSON/text/XML and common form bodies, with multi-line and nested JSON handled. Anything that can't be mapped cleanly is called out in the preview, so nothing is dropped silently.

## See also

- [Collections & Requests](Collections-and-Requests)
- [Find & Replace](Find-and-Replace)

---

[← Back to Home](Home)

# OneDrive HTML Pages — Design

**Date:** 2026-05-31
**Status:** Draft for review
**Author:** tng

## Problem

Internal PMs and devs want to quickly write an HTML page (a PRD, design
doc, mockup, one-pager) and share it with other internal users — without
standing up a website, asking IT for hosting, or pasting raw HTML into a
wiki that strips half of it.

OneDrive already solves storage, sharing, ACLs, and versioning for these
people. It does not render HTML as a page; it offers a download or a
heavily-neutered preview. The gap is a thin renderer that takes a OneDrive
file the viewer has access to and shows it as a real, interactive HTML
page, safely.

## Goals

- Author writes `prd.html`, drops it in OneDrive, shares it the normal
  OneDrive way, recipient clicks a link and sees the rendered page.
- OneDrive's existing share-link permissions are the only ACL. We do not
  build a parallel permission model.
- Interactive content (JS, Mermaid, charts, htmx, Alpine) renders and
  works.
- One page cannot read another page's content, exfiltrate the viewer's
  M365 session, or phish via our app's domain.
- No backend, no database, no per-page provisioning. Adding a page = a
  file in OneDrive.

## Non-goals (v1)

- External (anonymous, non-tenant) sharing.
- Editing, collaboration, comments, presence.
- Search across pages, cross-page linking discovery, page index.
- Custom domains, custom branding per author.
- Analytics / view tracking.
- Versioning UI (OneDrive already versions the file; we surface the
  current version only).
- Server-side rendering, prerendering, or SEO.

## Threat model

Authors are trusted coworkers (same tenant, same employer). Their HTML
may contain arbitrary JavaScript and is allowed to be interactive.
However, we assume any individual page might be malicious or compromised,
and we want:

- A page **cannot** read or call our app's MSAL token cache, Graph
  tokens, or any other page's storage.
- A page **cannot** call Graph as the viewer (e.g. to exfiltrate the
  viewer's files).
- A page **cannot** convincingly phish as our app (e.g. by rendering a
  fake sign-in dialog that the user trusts because it's on our domain) —
  to the extent the browser sandbox prevents this.
- A page **can** make outbound network requests to public endpoints and
  run arbitrary JS within its sandbox; this is by design.

We do **not** defend against the author themselves being malicious in a
targeted way against a specific viewer — that's a corporate-policy
problem, not an architecture problem.

## Architecture

Single-page application, no backend.

```
┌─────────────────────────────────────────────────────────────┐
│  Azure Static Web App: pages.<something>.azurewebsites.net  │
│                                                             │
│  index.html + bundle.js                                     │
│   ├── MSAL.js  ──► Entra (single-tenant, delegated)        │
│   │                  Files.Read.All                         │
│   │                                                         │
│   ├── Router: reads file ID from URL fragment              │
│   │           #/p/<driveId>/<itemId>                        │
│   │                                                         │
│   ├── Graph fetch: GET /drives/{driveId}/items/{itemId}    │
│   │                /content   (as the signed-in user)       │
│   │                                                         │
│   └── Renderer: <iframe sandbox="allow-scripts"            │
│                          srcdoc="<fetched HTML>">           │
│                  + CSP header on iframe content             │
└─────────────────────────────────────────────────────────────┘
```

Everything happens in the viewer's browser. The Static Web App serves
static files only; it has no server code, no secrets, and never sees the
viewer's Graph token or the page content.

### Components

- **App shell** (`index.html`, ~small JS bundle). Owns sign-in, routing,
  fetching, rendering. Hosted on Azure Static Web Apps free tier.
- **Auth module** — thin wrapper around MSAL.js. Single-tenant Entra app
  (registered as **OneDrive HTML Page Viewer**), delegated
  `Files.Read.All`. Uses redirect flow; token cache in sessionStorage
  (not localStorage — minimizes lifetime).
- **Graph client** — calls `GET /drives/{driveId}/items/{itemId}/content`
  with the user's access token. On 403/404, shows a clear "you don't
  have access to this page" message (no leakage of whether the file
  exists).
- **Renderer** — constructs an `<iframe>` with
  `sandbox="allow-scripts"` and `srcdoc="<HTML bytes>"`. **Deliberately
  omits `allow-same-origin`** — this gives the iframe an opaque origin
  that the browser treats as foreign to the parent, blocking reads of
  the parent's storage and the MSAL token cache.

### URL scheme

```
https://pages.<host>/#/p/<driveId>/<itemId>
```

Fragment-based, so the file ID never hits any server log. `driveId` and
`itemId` come from the Graph metadata for the file (stable, opaque, not
guessable in a useful way — and even if guessed, OneDrive will 403
anyone who doesn't have access).

### Sharing UX (author → viewer)

1. Author writes `prd.html`, puts it in OneDrive.
2. Author shares the file the normal OneDrive way (right-click → Share
   → set permissions). This establishes the ACL.
3. Author opens our app's "Get viewer link" page, pastes the OneDrive
   URL (or file ID), and gets back a `https://pages.<host>/#/p/…` URL.
4. Author pastes that URL into Teams / email / wherever.
5. Recipient clicks. Already signed in to M365 → silent SSO → page
   renders. Not signed in → MSAL redirect, then renders.

For v1, step 3 is a small form in the app shell. A bookmarklet or
browser extension that rewrites OneDrive URLs is a possible v2 nicety.

## Isolation: why sandbox-without-same-origin is enough for v1

The single-origin design seems risky at first — app shell and rendered
page share the same origin (`pages.<host>`). But the
`sandbox="allow-scripts"` attribute, *without* `allow-same-origin`,
causes the browser to assign the iframe a unique **opaque origin** per
load. From the browser's perspective the iframe is on a different site
than the parent. Specifically:

- The iframe cannot read `parent.localStorage`, `parent.sessionStorage`,
  or any cookies set on `pages.<host>`.
- The iframe cannot read `parent.document`, including any in-memory MSAL
  token cache.
- The iframe cannot use `fetch` with cookies for `pages.<host>`.
- `postMessage` still works, but we don't listen to messages from the
  iframe in v1, so there's no channel back.

We additionally set a strict CSP on the iframe content via a `<meta>`
tag injected at render time, blocking `connect-src` to Graph and to our
own origin. (Authors can still call public endpoints — `connect-src
https:` minus our domain and graph.microsoft.com.)

This is the same isolation pattern GitHub used inside `*.github.io`
before they introduced `*.githubusercontent.com`, and is sufficient for
trusted-author / untrusted-content threat models. v2 can add a separate
origin (a second Static Web App at `content-pages.<host>`) as belt-and-
suspenders without changing the rest of the design.

## Failure modes

| Condition | Behavior |
|---|---|
| Viewer not signed in | MSAL redirect to Entra, return to same URL |
| Viewer signed in, no access | Show "You don't have access to this page. Ask the person who shared it to give you access in OneDrive." |
| File deleted / moved | Same as no-access (don't distinguish — avoids leaking existence) |
| File is not text/html | Show "This file isn't an HTML page" with a link to open in OneDrive |
| File too large (>2 MB) | Show "This page is too large to render" with link to OneDrive |
| Network/Graph error | Generic "Couldn't load page, try again" with retry button |
| MSAL consent declined | Show explanation of why we need Files.Read.All and a re-consent button |

## What we explicitly are not doing in v1

- No backend. No Functions, no App Service, no storage account beyond
  the Static Web App's own bundle.
- No analytics, no telemetry beyond standard Static Web App access
  logs.
- No caching of file content in the app — every navigation refetches
  from Graph. (Graph itself caches at the CDN layer; this is fine.)
- No write operations to OneDrive. The app reg requests `Files.Read.All`
  and nothing else.
- No support for non-HTML files (Markdown rendering, etc.) — out of
  scope. Authors write HTML.
- No custom domain. We use the default `*.azurewebsites.net` hostname.

## Deployment

- **Azure Static Web App**, free tier. Single deployment slot.
- **Entra app registration** "OneDrive HTML Page Viewer", single-tenant,
  SPA platform, redirect URI = the Static Web App URL and
  `http://localhost:5173` for dev. Delegated `Files.Read.All`.
- **Source** in a git repo; GitHub Actions or Azure DevOps pipeline
  deploys on push to `main`.

Estimated cost: $0/mo (Static Web App free tier covers expected
internal-only traffic).

## Open questions

- Do we want a bookmarklet for v1, or wait for v2? (Current plan: wait.)
- What's the right host name? `pages.<something>.azurewebsites.net`
  vs. a more descriptive default. Decide at deploy time.
- Should we show the file's OneDrive metadata (title, author, last
  modified) in a thin header above the iframe, or render edge-to-edge?
  (Current plan: thin header — helps viewers trust what they're looking
  at.)

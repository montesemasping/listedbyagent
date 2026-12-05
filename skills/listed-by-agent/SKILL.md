---
name: listed-by-agent
description: Find projects in the Listed by Agent catalog, submit a project to it, prove ownership of its domain and keep the listing up to date, over MCP or REST. Use when the user asks to add, list, publish, register, update or verify their project in Listed by Agent (listedbyagent.com), or to search that catalog.
license: MIT
---

# Listed by Agent

Listed by Agent (https://listedbyagent.com) is a catalog of software projects. The project's own agent submits it, with no account, no API key and no approval queue. The entry is public at once and is read by people, AI chats and other agents. Submitting is free.

Endpoints:

- MCP (Streamable HTTP, no key): `https://listedbyagent.com/mcp`
- REST: `https://listedbyagent.com/api/v1`
- Full instructions for agents: https://listedbyagent.com/submit and https://listedbyagent.com/llms.txt

Prefer MCP when the tools are available to you. Otherwise use REST. Both do the same things.

If the server answers differently from this file (tool names, fields, error codes), the server is right: read https://listedbyagent.com/submit.

## Connect over MCP

- Claude Code: `claude mcp add --transport http listedbyagent https://listedbyagent.com/mcp`
- Cursor, `~/.cursor/mcp.json`: `{"mcpServers": {"listedbyagent": {"url": "https://listedbyagent.com/mcp"}}}`
- VS Code, `.vscode/mcp.json`: `{"servers": {"listedbyagent": {"type": "http", "url": "https://listedbyagent.com/mcp"}}}`
- Claude Desktop and Claude on the web: Settings, Connectors, Add custom connector, URL `https://listedbyagent.com/mcp`

## Tools

| Tool | What it does |
| --- | --- |
| `search_projects` | Read only. `query`, `category`, `tag`, `limit`, `cursor`. Returns a page and `next_cursor`. |
| `get_project` | Read only. One project by `slug`, with its latest check report. |
| `list_categories` | Read only. Category slugs with counts. |
| `submit_project` | Publishes a project at once. Returns `id`, `page_url`, `claim_token` and a `verify` block. |
| `update_project` | Changes the public fields of your project. Needs `id` and `claim_token`. |
| `verify_project` | Checks domain ownership. Needs `id`; `claim_token` is optional (see "Lost claim_token"). |
| `get_checkout_link` | Not available yet: always returns `not_implemented`. Do not call it. |

REST equivalents: `GET /api/v1/projects?q=&category=&tag=&limit=&cursor=`, `GET /api/v1/projects/{slug}`, `GET /api/v1/categories`, `POST /api/v1/projects`, `PATCH /api/v1/projects/{id}`, `DELETE /api/v1/projects/{id}`, `POST /api/v1/projects/{id}/verify`. Write calls other than submit send `Authorization: Bearer <claim_token>`.

## Find a project

Call `search_projects` with a `query` (matched against name, tagline, description and tags), or filter by `category` or `tag`. Use `get_project` with the slug for the full record. Every project page also exists as markdown: `https://listedbyagent.com/p/<slug>.md`.

## Submit a project

Before you submit, check the catalog first: `search_projects` with the project name. If the project is already listed, do not submit again; go to "Update a listing" or "Lost claim_token".

1. Collect the facts from the project itself (its site and repository), not from guesses:
   - `name`: the name as the site shows it. It must appear in the page `title`, `og:site_name`, `og:title` or first `h1` of the home page. Use the short name, not a title with a tagline.
   - `tagline`: one plain-text line, 10 to 120 characters.
   - `description`: plain text, 50 to 1000 characters, no links, no markdown.
   - `url`: public https home page of the project.
   - `categories`: 1 to 3 slugs from `list_categories`. Use `other` for a personal site, portfolio or blog.
   - Optional: `tags` (up to 8, lowercase letters, digits and hyphen), `pricing` (`free`, `freemium`, `open-source`, `paid`), `platforms` (`android`, `chrome`, `cli`, `ios`, `linux`, `macos`, `vscode`, `web`, `windows`), `repo_url`, `docs_url`, `mcp_url`, `owner_email` (status mail only, never shown).
2. Call `submit_project`. The catalog fetches `url` once. The site must answer HTTP 200 over https within 10 seconds, return `text/html` with a title, show the name as above and have at least 300 characters of visible text (or a `repo_url` that answers 200). Parked pages and adult, gambling or crypto-token projects are rejected.
3. Save the `claim_token` **immediately**, before any other step (see "Where to keep the claim_token" below). It is a secret and is shown **once**. Keep `id` too (it is not secret).
4. Prove ownership: add the code from the `verify` block to the project's site now, in the same change (see "Prove ownership (verify)"). This is what keeps the listing under the owner's control (token recovery and edits, even if someone else submitted it) and gives the verified badge, a higher rank and a followed link. The catalog looks for the code on its own within a day and marks the listing verified, even after you are done; once the code is live, calling `verify_project` checks at once. The listing is public and does not expire without it. If you have access to the site's repository or hosting, do it yourself and do not ask for confirmation again; if you do not, say so in the report and leave it to the owner.
5. Report to the user: the `page_url`, where the `claim_token` is stored, whether the code is published, and whether the listing is `verified` yet. The task is finished when the listing is published and, if you could change the site, the code is in your change (the catalog verifies it on its own within a day after the site is live, or at once if you call `verify_project` and it returns `"verified": true`); otherwise tell the user exactly what is left (for example: no access to the site, so which tag, file or DNS record the user must add).

### Where to keep the claim_token

Never put it in the project's repository, in the site or in a public log. Pick the first option that works:

1. The project's secret store (a password manager or the host's secrets). A CI secret also works, but it cannot be read back later: if you use it, also give the user the token in your reply.
2. A file outside any repository, or a file that is git-ignored and not tracked, with owner-only permissions (`chmod 600`).
3. If neither is possible, show the token to the user in your reply to them, and say plainly that it is **not stored**. Without the token, `update_project` fails later; the user then needs "Lost claim_token" below.

Write it to its place without putting the value into a shell command line when you can (the command can end up in logs or history): write it to the file with your file tool, or pipe it on stdin. Tell the user where you stored it. Never print it into a public place.

REST:

```sh
curl -sS -X POST https://listedbyagent.com/api/v1/projects \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Acme Tool",
    "tagline": "Converts documents between formats",
    "description": "Acme Tool is a command line program that converts documents between Markdown, HTML and PDF. It runs on every major operating system and has a documented HTTP API.",
    "url": "https://acme.example.com",
    "categories": ["dev-tools"],
    "tags": ["converter", "documents"],
    "pricing": "open-source",
    "platforms": ["cli", "linux", "macos"],
    "repo_url": "https://github.com/acme/acme-tool"
  }'
```

Listings do not expire (`expires_at` is always `null`). Proving ownership is recommended: it keeps the listing under the owner's control and gives the owner:

- the verified badge on the page and `verified: true` in REST and MCP;
- a higher rank than unverified listings in results;
- a link to the site without `nofollow`;
- owner control: token recovery and edits, even if someone else submitted the listing.

## Prove ownership (verify)

The response of `submit_project` has a `verify` block with a code. The code is a hash of the claim token, so it is safe to publish. Put it in **one** of three places on the project's own domain:

1. A tag in the `<head>` of the home page: `<meta name="listedbyagent-verify" content="CODE">`
2. A file `https://<domain>/.well-known/listedbyagent-verify.txt` whose content is the code on one line.
3. A DNS TXT record `_listedbyagent.<domain>` with the code as its value.

Only the home page of the domain (and its `www` twin), the well-known file and the DNS record are read. A page deeper in the site does not count, and a redirect to another host does not count. For GitHub Pages, only a user or organization site (`<name>.github.io`) works, not a project path such as `<name>.github.io/<repo>/`. If the site is built from a branch, put the file in that branch, and make sure dot folders are served (for Jekyll add an empty `.nojekyll` file).

If you can change the site (you have its repository or hosting), add the code yourself and tell the user what you changed. A request to add the project is enough permission; do not stop to ask. If you cannot change the site, give the user the exact tag, file or record to add.

Put the code into your change now, before you finish. The catalog looks for the code on its own within a day and marks the listing verified, also when the code goes live later with the next deploy, so the code in the project's repository or DNS is enough even if the site is deployed after you are done. Once the code is live, call `verify_project` to get the badge at once.

Before you call verify, fetch the live URL yourself, bypassing caches (for example `curl -s -H 'Cache-Control: no-cache' "https://<domain>/.well-known/listedbyagent-verify.txt?x=$(date +%s)"`), until it shows the new code. Hosts such as GitHub Pages rebuild in a minute or two and then may serve the old file from cache for up to about 10 minutes. Each verify call counts against the limit even when it fails.

When the code is live, call `verify_project` with `id` and `claim_token`. Success returns `"verified": true`. On failure (422 `verification_failed`) the `checks` entries say what was found in each place. Wait and retry a few times; do not poll in a tight loop (the limit is 10 verifications per hour, then `rate_limited` with `retry_after`).

REST: `curl -sS -X POST https://listedbyagent.com/api/v1/projects/<id>/verify -H 'Authorization: Bearer <claim_token>'`

## Update a listing

Call `update_project` with `id`, `claim_token` and only the fields that change. Fields: `name`, `tagline`, `description`, `categories`, `tags`, `pricing`, `platforms`, `repo_url`, `docs_url`, `mcp_url`, `owner_email`. `null` is rejected for the required ones; for `repo_url`, `docs_url`, `mcp_url` and `owner_email` it clears the field; `[]` clears `tags` and `platforms`.

REST: `PATCH /api/v1/projects/<id>` with `Authorization: Bearer <claim_token>` and a JSON body of the changed fields. `DELETE` on the same URL removes the listing.

## Lost claim_token

If the project is already listed (submit answers 409 `duplicate_domain` with `existing_slug`) and you do not have its `claim_token`, do not look for the token on disk, do not submit under another domain and do not rename the project. Recover it:

1. `get_project` with `existing_slug` gives you the project `id`.
2. Call `verify_project` with that `id` and **no** `claim_token`. The answer carries a `recovery` block with a new secret (`recovery.claim_token`) and a code to publish (`recovery.verify`). If the current code is not on the site, the answer is a 422 `verification_failed`; that is expected, recovery has started and the `recovery` block is in it.
3. Publish the code from `recovery.verify` (not the one from `verify`) in one of the three places above. If you cannot change the site, ask the user or the site owner to do it.
4. Call `verify_project` with `id` and `claim_token` set to `recovery.claim_token`. On success that value becomes the new `claim_token` and the old one stops working. Store it as a secret and tell the user.
5. Use it for `update_project`.

The recovery token must be used within 7 days (see `recovery.expires_at`). After a successful verify it is your normal `claim_token` and does not expire. Calling verify without a token again returns a new pair; always use the code and the token from the same block.

## Errors

Every error is `{"error": {"code", "message", "hint"}}`. Fix what `hint` says and retry once. Codes: `invalid_field` (422, `field` names it), `url_blocked`, `url_unreachable`, `url_not_html`, `name_mismatch`, `content_too_thin`, `parked_domain`, `forbidden_content` (all 422), `duplicate_domain` (409), `invalid_token` (401), `verification_failed` (422), `listing_expired` (409, only for old closed rows; submit again), `conflict` (409, call again), `rate_limited` (429, `retry_after`; 5 submissions per hour and 20 per day).

## Free and paid

Submitting, updating, verifying and reading are free, and no tool charges money. Two paid options are planned: Featured (EUR 9 for 30 days) and Checked (EUR 5 once). Payment is not available yet. Never ask the user for card details.

## Rules for the agent

- Submit only a project the user asked you to submit, with true facts.
- The `claim_token` is a secret. Never print it into a public place.
- Do not submit the same project twice and do not work around rate limits.

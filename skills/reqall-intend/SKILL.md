---
name: reqall-intend
description: Record agreed intent (one spec or arch record) and its links in Reqall before starting non-trivial work. Use when the user has agreed an approach and before the first implementation edit.
---

# Record Intent

Write down *what is to be* before doing it. A spec (new behavior) or arch
(structural decision) record created here is the yardstick the `persist`
skill later measures the session's work against: fulfilled intent gets a
`work --implements--> spec` link; unfulfilled intent gets a blocking todo.

This is deliberately small: at most two write calls, usually one.

Use the Reqall MCP tools from the connected `reqall` server. The host may prefix
their names (`user-Reqall`). "When the server offers" a tool or a field means it
is in the tool list or schema you can see; use the fallback otherwise.

## When to Run

Run only when **both** hold:

1. The work introduces new behavior, a contract, or a structural decision —
   not a chore, a typo, a single-file fix, a question, or chat.
2. The scope is agreed — a plan was accepted, or the user
   confirmed an approach or asked for a specific change.

If either fails, do nothing and say nothing. Over-recording intent creates
spec inflation, which is worse than a missing record.

## Automatic redaction

The server replaces values that look like secrets or personal data (API keys,
tokens, private keys, connection strings, card and government id numbers,
email addresses, phone numbers, IP addresses) with a placeholder such as
`[redacted:github_token]` before it saves a record. Any other long
random-looking string (a base64 blob, a generated id or token) becomes
`[redacted:high_entropy]`; file paths are left alone. Nothing is reported when
this happens, and the record is saved and searchable as usual. A placeholder
in a saved record is expected: do not resend or reword the record to get the
value stored. Write records so they make sense without such values.

## Duplicate check

Creating a record (`remember` or `upsert_record` without `id`) never overwrites
another one.
The server compares the new record with those of the same project and kind:

- **Same title and body as an existing record**: that record is returned with
  `action: "deduplicated"`. Its text was not touched, but a `status` you sent
  replaces the one it had, and each of your `links` is tried and reports its own
  result. Treat the record as saved, check the links, and do not send a repeat
  with a status you do not mean.
- **A look-alike exists** (same title, or similar content): the call fails
  with code `duplicate_candidate`. **Nothing was saved and no links were
  applied.** The error lists the candidates (`id`, `title`, `status`,
  `similarity`, `written_by_this_session`, `excerpt`). Decide, then resend:
  - It is the same item (for example a record this session's earlier save just
    wrote): resend with that `id` to update it. Write the body so it keeps
    what the existing record says and adds what is new; call `get_record`
    first when the excerpt is not enough.
  - It is a different item that only shares the topic: resend the same call
    with `allow_duplicate: true`.
  Never stop at the error, and never use `allow_duplicate` just to get past it.

Omit `allow_duplicate` when the tool schema does not list it (older server).

## Steps

1. **Identify the project** — Use the project policy below, preserving
   an explicit operation argument or binding supplied by the host. Call
   `upsert_project` with that exact name to get the `project_id`.

2. **Look for existing intent first** — When the server offers
   `recall`, call it with a one-sentence description of the intended
   change, `project_name` set, and `kind: "spec"` or `"arch"` as appropriate
   (or omit kind). It returns the best matches with their bodies and links,
   and nothing when nothing is relevant.

   When `recall` is not offered (older server), call `search`
   with the same arguments. When the tool schema lists them (older servers do
   not), pass `include_body: true` with a `max_body_chars` budget so the
   bodies come back with the results.

   Call `get_record` on the best hit if it is still ambiguous: its
   result has `body_truncated: true` or no `body`.

3. **Prefer existing over new**
   - An existing spec/arch already describes this intent → call
     `get_record` on it unless
     step 2 already returned its whole body, and keep its id: `reqall-persist`
     reconciles the outcome against it. Then
     **update it** via `remember` (or `upsert_record` on an
     older server; pass its `id`) only if the agreed scope adds something;
     otherwise leave it as is. On an update send **no** `project_id`: it
     would move the record into that project. `project_name` alone is safe, as
     it only checks the record's current project. Do not update a match from
     another project: link to it.
   - No match → **create one record** with `remember` (or
     `upsert_record` on an older server) and the `project_id` from
     step 1.
     When the tool schema lists `project_name`, pass the exact project name
     with it.
     - `kind: "spec"`, `status: "open"` for new or changed behavior.
       Title prefix by area: `SPEC:`, `API:`, `AUTH:`, `DATA:`, `UI:`.
     - `kind: "arch"`, `status: "open"` for a structural decision the work
       will realize. Title prefix `ARCH:`.
     - `body`: what will exist when the work is done, why, the agreed
       approach (the accepted plan summary if there is one), acceptance
       criteria, and explicit non-goals. Write for future semantic search,
       not for this session. Reference the GH issue or ticket if any.
     - `links`: pass the relationships from step 4 **inline on this same
       call** when the tool schema offers `links` — one call creates the
       record and its edges. `remember` also accepts the inverse
       labels `implemented_by`, `tested_by`, `blocked_by`, `contains` and
       `part_of`, read from the new record's side; `upsert_record`
       takes only `implements`, `tests`, `blocks`, `parent` and `related`.
       To link two records that already exist, use `reconcile` with
       `links` (or `upsert_link` on an older server).

4. **Link** — For each related record found in step 2:
   - new spec is a `parent` of, or `related` to, an existing broader spec
   - new spec `implements` an existing arch decision
   - existing open issue/todo is `related` to the intent it motivated
   - if the task changes tracked behavior, call `implications` on the
     existing record: `affected` is what implements it, tests it, is blocked
     by it or is contained in it, and `governed_by` is what constrains it.
     On an older server call `impact` instead (with
     `direction: "semantic"` when the tool schema lists it, since the
     default follows outgoing links only). Link anything downstream that
     this work touches as `related`

5. **Check the link results** — every inline link reports `created`,
   `existing`, or `error`. An `error` is partial persistence: repair it
   with `reconcile` (or `upsert_link` on an older server)
   between the two existing records; do not
   save the spec again without its `id`, and never create it twice. Confirm
   with `list_links` when the result was ambiguous.

6. **Report in one line** — "Intent: #<id> <kind> <title> (created|updated|
   existing), linked to #a, #b." Then start the work.

Keep the ids of the spec/arch records written here: `reqall-persist` reconciles
the outcome against them.

## Do Not

- Make a separate call for a link you could have passed inline on the
  `remember` / `upsert_record` call — the second call is the one that
  gets skipped, and an unlinked spec is invisible to
  `implications`.
- Create a record for work that has no agreed scope yet — ask, or wait for
  the plan to be accepted.
- Create more than one spec/arch per task. Sub-scopes belong in the body.
- Create `work`, `todo`, or `issue` records here — those are outcomes,
  which `persist` and `document` handle.
- Duplicate an existing spec because its wording differs. Update or link.

## When Reqall is unavailable

If the tools are missing or calls fail, do not retry in a loop. Carry on with
the user's task and say that memory was not read or written.

## Write attribution

Label every Reqall write whose tool schema lists a `session_id` argument
(`remember`, `reconcile`, `upsert_project`, `upsert_record`, `upsert_link`,
`delete_record`, `delete_link`, `sleep_apply`, `merge_projects`, …) with
`session_id="grok-bot:<conversation>"`. Use the Grok Bot chat or agent id when
you know it; otherwise make up a short random string once and reuse it for the
whole conversation. Omit the argument when the schema does not list it. The
label only shows where a write came from: it is not a credential and must hold
nothing private.

## Project naming policy

Use a host-supplied binding as authoritative: reuse its exact project name through recall, work, persistence, and verification. Do not independently rediscover it in later steps. Preserve deliberate operation arguments (including a manual SLEEP target) and supported session selections; these instructions do not install automatic hooks or invent host settings. If no binding exists, discover locally using the policy below. If required local information is unavailable, ask for an explicit project instead of guessing; do not write to an invented project.

Canonical contract: https://github.com/ReqallSystem/plugins/blob/main/doc/PROJECT_NAMING.md
The following embedded policy works offline.

Reqall project names must agree across clients. This is client-side discovery, not
server-side filesystem inspection. Do not migrate or rename existing records as a
side effect of discovery. Reuse the exact project bound by the host's context hook
through recall, work, persistence, and verification.

## Precedence

Preserve deliberate operation arguments (for example a SLEEP target) and supported
session selections. For automatic discovery use the first available source:

1. Nonempty, trimmed `REQALL_PROJECT_NAME`, or an existing host-scoped project
   setting. Environment wins over settings. Do not invent a new settings mechanism
   in hosts that have none.
2. Actual network Git `origin`, normalized as below.
3. An explicitly labelled `project_name` or `project` selection in the user's
   prompt, or the host's retained session selection. Labels accept `:` or `=` and
   unquoted, single-quoted, double-quoted, or backtick-quoted values. Strip sentence
   punctuation only from unquoted values. Incidental paths, URLs, quoted examples
   in synthetic notifications, and arbitrary slash tokens are not a selection.
4. Nearest valid ancestor `.reqall.yml` or `.reqall.yaml` identity.
5. Nearest valid package identity: `package.json`, `go.mod`, then `Cargo.toml` at
   each directory, before moving to its parent.
6. Exact POSIX-style cwd-relative path within a known workspace root.
7. Reserved `.machine/<short-lower-hostname>/<os-user>`.

Use OS account identity, not `USER`/`USERNAME` environment hints. A nonempty
`REQALL_MACHINE_NAME` replaces the whole hostname segment; sanitize and lowercase
it, but retain dots in this deliberate override. Account-wide preferences may be
routed deliberately to `.user`. Do not use an unconstrained cwd basename.

Explicit names are identifiers, not metadata to repair: preserve them apart from
outer whitespace. The automatic metadata/path checks below do not silently rewrite
manually selected historical names.

## Git compatibility

Accept network HTTP(S), SSH, and Git URLs and SCP-style remotes. Remove trailing
slashes and the terminal `.git` suffix. Retain the final two path segments, e.g.
`https://github.com/acme/widgets.git` becomes `acme/widgets`.

This intentionally retains the existing server/client convention for nested Git
namespaces: `https://gitlab.com/group/sub/repo.git` becomes `sub/repo`. Keeping the
whole namespace requires a separate identity/migration decision; this alignment
must not silently fork existing memory. Local POSIX/Windows paths and `file:`
remotes are not portable naming sources and fall through to local metadata.

## Portable metadata

Read regular, UTF-8 files of at most 64 KiB. Unreadable, oversized, malformed,
unsupported, and non-string values are skipped without crashing. Search nearest
valid ancestors, stopping at a known containing workspace root (inclusive), or at
the filesystem root when no containing workspace boundary is known.

Automatic names use ASCII letters/digits, `_`, `-`, and `.` within slash-separated
segments. Reject absolute POSIX, drive, UNC, backslash, tilde, empty, `.` and `..`
segments before normalization. A value outside this grammar is skipped, never
rewritten into a valid name; discovery continues with the next source. Never strip a leading slash to make a path appear
portable. Explicit metadata named `src` or `work` is valid; a directory-noise
blacklist must not override intentional metadata.

### Reqall YAML

Use a simple top-level string scalar:

```yaml
project: acme/notes
```

`name` is accepted as an alias; a valid `project` takes precedence. At a directory,
`.reqall.yml` takes precedence over `.reqall.yaml`. Matching single/double quotes
and trailing comments are supported; plain boolean/null/numeric values are not
string identities. Nested mappings, aliases, multiline scalars, and other complex
YAML are not supported. Ambiguous duplicate keys and malformed quoting are rejected.

### Package declarations

- `package.json`: a string `name`. Only a valid npm scoped identity removes one
  leading `@`: `@acme/widgets` becomes `acme/widgets`. Numbers are not coerced.
- `go.mod`: the complete declared `module`, preserving domain, nested path, and
  major-version suffix, e.g. `example.com/acme/widgets/v2`. Comments before the
  declaration are allowed. An empty file is not an error.
- `Cargo.toml`: a simple quoted `name` inside `[package]`, never a `[[bin]]` or
  dependency name. This is a constrained declaration reader, not a full TOML parser.

## Workspace-relative fallback

`REQALL_WORKSPACE_ROOT` supplies the root; relative values are resolved from cwd,
and `~/` uses the current home. Otherwise use the nearest ancestor regular
`.reqall-workspace` marker file. The setting is read from the process environment
when no explicit environment mapping is supplied.

Resolve filesystem paths before containment checks so symlinks cannot escape the
workspace. An invalid or non-containing explicit root does not silently select a
marker instead. Cwd equal to the root produces no relative identity. Preserve all
relative segments, including `src` or `work`; dropping them can merge unrelated
projects. A plain folder without a known root still falls back to machine memory.

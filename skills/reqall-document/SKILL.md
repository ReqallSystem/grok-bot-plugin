---
name: reqall-document
description: Record one meaningful work item in Reqall while the session is still going. Use after a substantive edit, decision or finding — lighter than a full session persist.
---

# Document Work Item

Record work as it happens, without interrupting the user. This is lighter
than the full `reqall-persist` skill: it saves one work item rather than an
entire session.

Use the Reqall MCP tools from the connected `reqall` server. The host may prefix
their names (`user-Reqall`). "When the server offers" a tool or a field means it
is in the tool list or schema you can see; use the fallback otherwise.

## When to Skip

Do **not** create a record if the tool use was:
- A read-only operation (reading files, searching, listing)
- A trivial or failed command (e.g. `ls`, `pwd`, a no-op edit) — a failed
  command is not completed work, though a useful diagnosis of the failure
  may still merit an `issue` or `info` record
- A test run that produced no new findings
- Successful Git bookkeeping — `git add`/`commit`/`push`/`fetch`/`pull` or
  `gh pr create`/`merge` — for work that is already documented
- A formatting-only change with no semantic impact

Only document **meaningful** work: file creation, substantive edits,
build/deploy commands, database migrations, configuration changes, etc.

## Classification Table

| Work type                          | kind    | status   |
|------------------------------------|---------|----------|
| Bug fix                            | issue   | resolved |
| New bug discovered (not yet fixed) | issue   | open     |
| Completed task                     | todo    | resolved |
| New task identified (not yet done) | todo    | open     |
| Architectural change or decision   | arch    | resolved |
| New or updated specification       | spec    | open     |
| Test scenario added                | test    | open     |
| Progress on a larger task (a step, not a standalone deliverable) | work | active |
| Procedure: the steps for a recurring action (how to release, migrate, add a dependency) | proc | active |
| Durable reference note: fact or convention that fits no other kind | info | active |
| Trivial / no-op                    | --      | skip     |
| Git bookkeeping only (commit, push, PR create/merge) | -- | skip |

Most incremental tool activity is **progress**, not a finished deliverable.
Record it as `work` — and prefer updating the session's existing `work`
record (found via search in step 3) over creating one per tool use. Work
records are ephemeral: SLEEP promotes their durable content and deletes the
log. Use `todo/resolved` only for a discrete task that is genuinely complete.

Write a `proc` record as numbered steps or pseudocode, one action per
record. Search for an existing procedure first and update it instead of
writing a second one; when the work showed a step of an existing procedure
is wrong, correct that record; set one `inactive` when it no longer
applies. When the `kind` enum in the tool schema does not list `proc`
(older server), save the note as `info` instead.

## Title Conventions

Prefix titles to aid scanning:
- Issues: `BUG:`, `TASK:`, `BLOCKER:`
- Specs and decisions: `SPEC:`, `ARCH:`, `API:`, `AUTH:`, `DATA:`, `UI:`
- Features: `FEAT:`, `REFACTOR:`
- Tests: `TEST:`
- Procedures: `PROC:`
- Work logs: `WORK:`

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

1. **Identify the project** — Route by content: account-wide
   preferences/conventions go to `.user`; machine-specific config/fixes go to
   the `.machine/<hostname>/<os-user>` project named in the project policy below; all
   repo-anchored work uses the session's bound `project_name`. Call `upsert_project` with that name to get
   the `project_id`.

2. **Evaluate the work** — Look at what was changed, decided or found.
   Decide whether this is worth documenting. If trivial, output
   "Nothing to document." and stop.

3. **Look for existing records** — When the server offers `recall`,
   call it with a short description of the work and the `project_name` to
   find records that may already track this item. It ranks work logs below
   decisions, so to find this session's `work` record pass `kind: "work"`
   and `project_only: true`. Without `project_only` it also returns other
   projects' records.

   When `recall` is not offered (older server), call `search`
   instead. When the tool schema lists them (older servers do not), pass
   `include_body: true` with a `max_body_chars` budget so the bodies come
   back with the results. Either way, call `get_record` only for a
   result with `body_truncated: true` or no `body`.

   If an existing record of this project covers this work, update it in step 4 by passing its
   `id` rather than creating a duplicate.

4. **Save the record** — Call `remember` (or `upsert_record` on
   an older server) with:
   - On a create, `project_id` from step 1. When the tool schema lists
     `project_name`, pass the exact project name with it.
   - On an update, `id` and **no** `project_id`: a `project_id` moves the
     record into that project. `project_name` alone is safe, as it only checks
     the record's current project; if it is refused, the record belongs to
     another project, so leave it there and link to it instead.
   - `kind` and `status` from the classification table
   - A short, descriptive `title` with the appropriate prefix
   - A `body` summarizing what was done and why. Include file paths,
     command output, or other details useful for future semantic search.
   - `links` (when the tool schema offers it): the relationships from
     step 5, inline on this same call, so the record and its edges land
     together.

5. **Link** — If step 3 found related records, connect them inline via
   `links` above. Between two records that already exist, or when `links` is
   unavailable, use `reconcile` with `links` (or `upsert_link`
   on an older server):
   - A bug fix `implements` a spec
   - A test `tests` an architecture decision
   - A new task is `related` to or `blocks` an existing record
   - A spec is `parent` of sub-specifications
   - A `work` record `implements` the spec/arch it is progressing toward
     (intent recorded by `reqall-intend`), when one exists. Keep it `active`
     while anything is left to do, and say what is left in the body: an
     `active` record does not settle the intent, `reqall-persist` does

6. **Check results** — the record result must be `created`, `updated` or
   `deduplicated`, and every inline link result `created` or `existing`. An `error` link means partial
   persistence: repair with `reconcile` (or `upsert_link` on
   an older server) between the existing records; never recreate the record. Confirm with `list_links`
   when a result was ambiguous.

7. **Summarize** — Output a one-line summary of what was documented,
   naming any link that could not be repaired (or "Nothing to document."
   if skipped). Documenting one item does not reconcile the session:
   `reqall-persist` still runs at the end.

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

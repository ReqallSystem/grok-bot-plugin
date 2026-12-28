---
name: reqall-persist
description: Save everything this session did, decided and discovered to Reqall, and reconcile it against recorded intent. Use before ending a non-trivial turn or when the user asks to save session memory.
---

# Persist Work

Classify the work completed in this session and save it to the Reqall
knowledgebase. Create one record per distinct work item — sessions often
produce multiple artifacts worth tracking.

Use the Reqall MCP tools from the connected `reqall` server. The host may prefix
their names (`user-Reqall`). "When the server offers" a tool or a field means it
is in the tool list or schema you can see; use the fallback otherwise.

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
| Session progress log: what was done, in what order, against which intent | work | resolved (or `active` if the task continues next session) |
| Procedure: the steps for a recurring action (how to release, migrate, add a dependency) | proc | active |
| Durable reference note: fact or convention that fits no other kind | info | active |
| Trivial / Q&A / unclassifiable     | --      | skip     |
| Git bookkeeping only (`git add`/`commit`/`push`, `gh pr create`/`merge`) | -- | skip |

Prefer **one `work` record per session** over a pile of `todo/resolved`
records for finished steps. Work records are ephemeral: SLEEP later promotes
their durable content into spec/arch/info/proc records and deletes the log, so
they are the right place for "what happened" narrative. Reserve `todo` for
things still to do and `issue` for bugs.

Write a `proc` record as numbered steps or pseudocode, one action per
record. Search for an existing procedure first and update it instead of
writing a second one; when the work showed a step of an existing procedure
is wrong, correct that record; set one `inactive` when it no longer
applies. When the `kind` enum in the tool schema does not list `proc`
(older server), save the note as `info` instead.

## Title Conventions

Prefix titles to aid scanning:
- Issues and tasks: `BUG:`, `TASK:`, `BLOCKER:`
- Features: `FEAT:`, `REFACTOR:`
- Specs and decisions: `SPEC:`, `ARCH:`, `API:`, `AUTH:`, `DATA:`, `UI:`
- Tests: `TEST:`
- Work logs: `WORK:`
- Procedures: `PROC:`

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

   **Routing:** account-wide preferences, conventions, and general knowledge go
   to the `.user` project; machine-specific configuration, environment fixes,
   and system wrangling go to the machine project
   `.machine/<hostname>/<os-user>` (see the project policy
   below). Repo-anchored work stays in the repo project — when in doubt,
   prefer the repo project.

   A session can have items for more than one of these. Treat each destination
   as its own project below: call `upsert_project` for it, and use that
   name and `project_id` for the search, the write, the `reconcile` call and
   the final check of its items. Never write an item with another's id.

2. **Analyze the session** — Review the conversation to identify all
   distinct work items. Scan each category explicitly:
   - Files created or modified
   - Bugs fixed or discovered
   - Architectural or design decisions made
   - Specs written, changed, or discussed
   - Tests added or updated
   - Tasks identified for future work
   - Procedures worked out, corrected, or found to be obsolete (how a
     recurring action is done), even when no code changed
   - Work, plans and findings produced by delegated agents. When one reports that
     it saved a record, read the record back rather than trusting the report

   A session may produce multiple records, e.g. a bug fix
   (issue/resolved), a new spec (spec/open), and a follow-up task
   (todo/open).

3. **Create or update records** — First look for a record that already
   covers each item: you may already know the records this session wrote;
   otherwise call `recall` with the item's description, `project_name`
   and `project_only: true` (`search` on an older server). Update a
   match by its `id`; create only when there is none.

   For each non-trivial work item, call
   `remember` (or `upsert_record` on an older server) with:
   - On a create, the `project_id` of the item's destination. When the tool schema lists
     `project_name`, pass the exact project name with it.
   - On an update, `id` and **no** `project_id`: a `project_id` moves the
     record into that project. `project_name` alone is safe, as it only checks
     the record's current project; if it is refused, the record belongs to
     another project, so leave it there and link to it instead.
   - `kind` and `status` from the classification table
   - A short, descriptive `title` with the appropriate prefix
   - A `body` summarizing what was done, why, and any relevant context.
     Include enough detail for semantic search to find this later.
   - `links` (when the tool schema offers it): the record's relationships
     from steps 4 and 5, inline — e.g. the `work` record with
     `{target_id: <spec>, relationship: "implements"}`, a gap `todo` with
     `{target_id: <spec>, relationship: "blocks"}`. One call, no separate
     link call to forget. Each inline link succeeds or fails on its own
     and the result lists which.

4. **Reconcile intent** — Nothing tracks intent for you, so go back over the
   conversation. For each
   spec/arch record written or agreed this session:
   - Call `get_record` if you need its acceptance criteria. Do not
     resolve intent whose acceptance criteria are unverified, and never
     mark a spec resolved as a substitute for the `implements` link.
   - **Fulfilled** by the session's work → the `work` record `implements`
     the intent record (inline `links` on its own write, or
     `reconcile` when both records already exist), and set the `work` record `status: "resolved"`.
     Leave the spec itself `open` unless the user treats specs as tickets
     to close.
   - **Partly or not fulfilled** → create a `todo`/`open` naming the gap
     (what remains, why it was deferred) with an inline link that `blocks`
     the intent record. Keep the `work` record `active`.
   - **Superseded** (the agreed approach changed mid-session) → update the
     intent record's body to the approach actually taken, and note the
     change in the `work` record. Do not leave a stale spec behind.

   When links are missing between records that already exist, or statuses
   need to change, and the server offers `reconcile`, make **one**
   call with the `project_id`, the `links`
   (`{source_id, target_id, relationship}`) and the `status_updates`
   (`{id, status}`), at most 20 of each. It applies them and returns the
   project's link gaps as they stand afterwards. Read every entry of
   `links_applied` and `status_updates_applied`: each can fail on its own.
   Status updates reach only records in that project. Act on a gap only when
   it concerns this session's records; the rest is for `reqall-check`.
   On an older server use `upsert_link` and `upsert_record`.

5. **Create links** — For each other meaningful relationship between
   records: inline via `links` on the record's own write, or in the
   `reconcile` call above (`upsert_link` on an older server)
   between two records that already exist:
   - A bug fix `implements` a spec
   - A test `tests` an architecture decision
   - A new task is `related` to or `blocks` an existing record
   - A spec is `parent` of sub-specifications

   Use `recall` to find existing records worth linking to; it returns
   their bodies and current links. When it is not offered (older server), use
   `search`. When the tool schema lists them (older servers do not), pass `include_body: true`
   with a `max_body_chars` budget so the bodies come back with the results;
   call `get_record` only for a result with `body_truncated: true`
   or no `body`.

6. **Summarize** — Tell the user what was persisted: records
   created/updated, links established, intent fulfilled or blocked.

7. **Verify** — Call `list_records` with the `project_id` to
   review the records just created or updated, and `list_links` on
   the work record when any link result was not `created` /
   `existing`. Cross-check against the work items identified in step 2. If
   anything was missed, create it now. Say
   something was saved only when its write and links are confirmed; report
   anything that failed as not saved.

## Inline links and verification

Pass `links` on `remember` or `upsert_record` (at most 20). Each entry names
`target_id`, `relationship`, and, when it matters, `target_table` (`records` or
`projects`) and `direction` (`outgoing`: this record → target, the default;
`incoming`: target → this record). Use `implements` for outcome → intent,
`tests` for evidence → subject, `blocks` for blocker → blocked item, and
`parent` / `related` only when justified. `remember` and `reconcile` also
accept the inverse labels `implemented_by`, `tested_by`, `blocked_by`,
`contains` and `part_of`; an inverse label already sets the direction, so leave
`direction` out. The result reports the link as stored: `implemented_by` comes
back as `implements` with `direction: "incoming"`.

Check the record result **and every per-link result**: `action: created` or
`existing` succeeds; `error`, a missing entry, or a count mismatch is partial
persistence even though the record saved. Repair a missing link with
`reconcile`, or `upsert_link` on an older server (reverse the
endpoints for an incoming link) — never
recreate a record that already saved. When in doubt, read back the record
with `get_record` and its edges with `list_links` before
reporting success. Report remaining failures rather than treating a
successful transport response as persistence.

## When to Skip

If the session was purely Q&A, informational, or trivial (no code changes,
no decisions made), do not create any records. Say "Nothing to persist."
The same applies to a turn that only committed, pushed, or merged work that
was already persisted: successful Git bookkeeping is operational evidence,
not a work item, and never warrants a record of its own. Substantive edits,
findings, test results, and open commitments still need persisting, as does
a failed or surprising Git operation worth a diagnosis.

## Safety

Never persist secrets, credentials or unrelated private data. Prefer a status
change to deletion, and delete only when the user explicitly asks. If Reqall is
unavailable, say that persistence did not run.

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

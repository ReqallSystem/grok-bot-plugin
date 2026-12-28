---
name: reqall-check
description: Check whether the project's specs, work and tests are linked in Reqall, and fix what the evidence supports. Use when the user asks for a project check or about missing links.
disable-model-invocation: true
---

# Check Links

Are this project's specs, work and tests connected? `reconcile` (or
`check_project` on a server without it) reports the gaps. This skill decides
what each one means and, with the user's agreement, fixes what the evidence
supports.

`review` walks through open records. `check` looks at links.

A gap is a missing link: nothing is stored, and the gap disappears when the
link is added. **A pass means someone linked the records.** It does not mean
the implementation is correct or complete, or that a test was run and passed.

Use the Reqall MCP tools from the connected `reqall` server. The host may prefix
their names (`user-Reqall`). "When the server offers" a tool or a field means it
is in the tool list or schema you can see; use the fallback otherwise.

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

## What counts as evidence

The check counts an `implements` or `tests` link into a spec only when
the record it comes from is evidence:

| Kind | Counts when |
|------|-------------|
| `todo`, `issue` | `resolved` (anything else is planned or abandoned) |
| `arch` | `resolved` or `active` |
| `work` | any status |
| `info`, `proc`, `test` | any status except `inactive` |
| `spec` | never: specs use `implements` among themselves as a hierarchy |

A test counts when it `tests` the spec, or `tests` a record that `implements`
the spec. One step only.

Specs that are `resolved` or `active` are checked. A cancelled spec is
`inactive` and a superseded one is `archived`; neither is checked.

## Steps

1. **Identify the project** — Use the project policy below, preserving
   an explicit operation argument or binding supplied by the host. Call
   `upsert_project` with that exact name to get the `project_id`. If
   neither `reconcile` nor `check_project` is offered, the server
   is older: say so and stop.
   Do not rebuild the check from `list_records` and `list_links`.

2. **Run the check** — Call `reconcile` with the `project_id` and
   **without** `links` or `status_updates`: that is a read-only audit. When it is
   not offered, call `check_project`, which returns the same rules. Pass
   the exact project name as `project_name` when the tool schema lists it. If the
   user named a rule (`spec_implemented`, `spec_tested`, `spec_unblocked`,
   `work_implements`, `spec_open_implemented`), pass it as `rule`. Show the
   counts per rule. Results cover only records you can read, so another reader
   of a shared project may see different gaps. If you know the user cannot
   write to the project (it is shared as view-only, it is someone else's public
   project, or there is no active plan), report the findings and stop here. If
   a write is refused for that reason later, stop and report; do not retry.

3. **Group the findings by record** — One spec can appear under several rules.
   Take up to 10 records, `should` rules before `info` rules, and say how many
   are left for another run. Compare each finding with the spec's `blocked_by`:
   call `get_record` on each blocker, and when `blocked_by_total` is
   larger than the list, page through `list_links` (`direction:
   "incoming"`, `relationship: "blocks"`). Skip a finding that an open blocker
   already names and say it is tracked, but keep the spec's other findings: a
   tracked missing implementation does not cover a missing test.

4. **Investigate each one** — Read the record (`get_record`) and its
   links (`list_links`), search the project (`search`), and look
   at the repository: commits, pull requests, test files. When the search
   schema lists them (older servers do not), pass `include_body: true` with a
   `max_body_chars` budget, and read a search result with `get_record`
   only when it has `body_truncated: true` or no `body`.

5. **Choose an action for each finding** — One record may need more than one.

   | What you find | What to do |
   |---------------|------------|
   | A record already describes the work or the test | Add the link from that record. Link a test to the spec or to a lasting record, not to a `work` log: Sleep removes logs |
   | There is proof but no record (a commit, a pull request, a test file) | Create a `todo` (`resolved`) or a `test` that names the proof, with the link |
   | The kind or status is wrong | Correct the record |
   | A blocker is only a follow-up | Add a `related` link, then delete the `blocks` link |
   | The spec was cancelled or superseded | Set it to `inactive`, or to `archived` with a `related` link to its replacement |
   | An open spec is finished (`spec_open_implemented`) | Set it to `resolved`, if the user treats specs that way |
   | The work or the test does not exist | Create an `open` todo that `blocks` the spec and names the gap |
   | Nothing is wrong, or it is unclear | Leave it and say why |

6. **Show the proposed changes and ask once before writing** — For each: the
   evidence, the project it will be written to, and who can read that project.
   Apply only what the user agrees to. A declined proposal is left alone and
   reported as declined.

7. **Write, then check every result** — In this order, so that the last call
   sees every change:
   1. New records, and changes to a title, body or kind: `remember` (or
      `upsert_record`) with inline `links`. A create can come back as a
      duplicate candidate (see Duplicate check).
   2. A `blocks` link the user agreed to replace: put its `related` replacement
      in place first, then `delete_link`. Nothing else is deleted.
   3. Links between existing records and status changes: one
      `reconcile` with the approved `links` and `status_updates` (at most
      20 of each; send more in a further call). It applies them and runs the
      check again. On an older server use `upsert_link` and
      `upsert_record`.

   Every link reports `created`, `existing` or `error`, and every status update
   `updated`, `unchanged` or `error`. A saved record, or a batch that returned
   normally, can still hold a failed one. Repair a failed link with
   `reconcile` (or `upsert_link`), never by creating the record
   again. Fix or report each one; never assume.

8. **Compare before and after** — Take the "after" counts from the last
   `reconcile` call. If anything was written after it, or it was not
   offered, run the check from step 2 again, with the same `rule` if one was
   named. Report per rule, naming every link added, every record created or
   changed, and everything that was declined, skipped as tracked, or failed.

## Guardrails

- **Do not add a link to make the check pass.** Every new link must name what
  supports it: a commit, a pull request, a test file or a recorded run. "The
  tests pass" is not evidence that this spec is tested. A list that never
  reaches zero is expected.
- **Do not move private evidence into a wider audience.** If the proof is in a
  private project or repository and the spec is shared or public, do not
  describe it in a record there unless the user approves that disclosure. A
  link alone reveals nothing: it is shown only to someone who can read both
  ends.
- **A status change is not evidence.** Do not resolve a spec because the user
  says the work is done; link the record that shows it.
- **A real gap stays visible.** An open todo that `blocks` the spec keeps the
  spec flagged as blocked. That is intended: it is not finished. Resolving the
  todo clears it.
- **Never delete a record here.** The only deletion is a `blocks` link the user
  agreed to replace with `related`.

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

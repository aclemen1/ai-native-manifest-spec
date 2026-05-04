# AI-Native Manifest — a spec

A working spec for a portable, machine-readable manifest format that
lets LLM agents safely invoke artifacts (functions, packages, CLIs,
APIs, services) they did not author themselves.

This is a working draft, version 0.1, dated 2026-05-04. Feedback,
push-back, and alternative phrasings are welcome via Issues.

This spec is part of a lineage of "AI-native" interface specs:

- [aclemen1/ai-native-cli](https://github.com/aclemen1/ai-native-cli)
  — same approach for command-line tools.

## The underlying idea

LLM agents increasingly invoke code they did not write. The
structural assumptions a CLI-driven agent already enjoys (uniform
JSON envelope, schema-on-demand, side-effect-free invocation) do
*not* generalize cleanly to artifacts that mutate hidden state:

- An R package mutates the user's session — `globalenv`, attached
  packages, internal package state, `options`, search path.
- A Python module mutates the import system, signal handlers,
  `sys.path`, the active event loop.
- An HTTP API mutates server state, with rate-limit and idempotency
  contracts that vary by endpoint.
- A CLI tool may mutate the filesystem, environment, or daemons.

The signature alone does not tell an agent what an invocation
*touches*, whether it is reversible, or how to bracket destructive
operations safely. This information lives — when it lives at all —
in prose documentation, separate help pages, or in the implementer's
head.

The AI-Native Manifest claim is simple: **a small, structured,
discoverable manifest per artifact closes the gap, without forcing
the artifact's author to change their code.**

## What an AI-native manifest looks like

Every manifest is a JSON (or YAML) object satisfying a uniform
envelope. A worked example, taken from the case that motivated this
spec — [`modulr`](https://github.com/aclemen1/modulr)'s `reset()`,
an R function whose blast radius is not expressible in standard R
help:

```json
{
  "schema": "ai-native-manifest/0.1",
  "kind": "r.function",
  "artifact_id": "cran:modulr@0.4.1#reset",
  "summary": "Reset modulr to its initial empty state.",
  "params": [],
  "returns": { "type": "null" },
  "errors": [],
  "examples": [
    "stash('before reset'); reset(); ...; unstash()"
  ],
  "safety": "destructive",
  "side_effects": ["package_state"],
  "pair_with": [
    "cran:modulr@0.4.1#stash",
    "cran:modulr@0.4.1#unstash"
  ],
  "reversible_by": "stash/unstash",
  "lifecycle": "stable",
  "provenance": {
    "default":       { "source": "rd",             "verified_against": "cran:modulr@0.4.1" },
    "safety":        { "source": "human-verified", "verified_by": "alain.clement", "verified_at": "2026-05-04T12:00:00Z", "confidence": 1.0 },
    "side_effects":  { "source": "flowr-static",   "verified_at": "2026-05-04T12:00:00Z", "confidence": 0.95 },
    "pair_with":     { "source": "human-verified", "verified_by": "alain.clement", "verified_at": "2026-05-04T12:00:00Z" },
    "reversible_by": { "source": "human-verified", "verified_by": "alain.clement", "verified_at": "2026-05-04T12:00:00Z" },
    "examples":      { "source": "llm-draft",      "model": "claude-opus-4-7",      "confidence": 0.85 }
  }
}
```

Five concerns are made explicit:

1. **Identity** (`schema`, `kind`, `artifact_id`) — what manifest
   format, what kind of artifact, which exact version.
2. **Contract** (`params`, `returns`, `errors`) — the agent-facing
   interface. Per-`kind` extensions live under namespaced subkeys.
3. **Side-effect contract** (`safety`, `side_effects`, `pair_with`,
   `reversible_by`) — the gap that prose documentation leaves
   open. Required for any artifact whose `safety` is not `pure`.
4. **Examples** — runnable, real, with the safe wrapper if
   applicable; not naked destructive calls.
5. **Provenance** — keyed by field name, with `default` as
   fallback. Every field can be traced to a source: human
   verification, package-author manifest, LLM draft, or
   deterministic inference. The example above mixes Rd-extracted
   prose (default), `flowR`-inferred mutations, human-verified
   safety class, and an LLM-drafted example. Agents filter on
   `source` to decide which fields they treat as authoritative.

## Six core invariants

1. **One spec, many ecosystems.** The envelope is universal; the
   `kind` discriminator routes to ecosystem-specific extensions
   (`r.function`, `npm.package`, `cli.action`, `http.endpoint`,
   `mcp.tool`, ...). Adding a new `kind` does not require changing
   the spec core.

2. **Side-effect contract is mandatory.** Any non-`pure` artifact
   must declare `safety` and `side_effects`. This invariant alone
   prevents the class of bug where an agent calls a destructive
   function ignorant of its blast radius.

3. **Provenance is per-field, not per-manifest.** A single manifest
   may carry human-verified, LLM-drafted, and statically inferred
   fields side-by-side. Agents that treat any of those as
   authoritative can filter accordingly.

4. **Author always wins.** When a package author ships their own
   manifest in-source (`inst/ai-native.yaml` for R,
   `package.json#ai-native` for npm, equivalents elsewhere), it
   overrides any community-curated manifest. The hub is a fill-in,
   not a competitor.

5. **Versioned to the artifact, not the package.** A manifest pins
   to an exact artifact version. New version → new manifest; old
   manifests are not silently reused.

6. **Discoverable contract.** Each manifest declares a registry of
   origin. Resolution is deterministic given an artifact ID and a
   resolver.

## Where manifests live

This spec defines the **format**. It does not mandate a single
registry. Three sources are recognized:

- **In-source manifests** — the package author ships
  `inst/ai-native.yaml` (R), `package.json#ai-native` (npm), a
  `Config/AI/Manifest:` field in `DESCRIPTION` (R), or equivalent.
  Highest authority.

- **Federated community hubs** — one per ecosystem, modeled on
  DefinitelyTyped: a public repo of manifests indexed by
  `(ecosystem, package, version)`, distributed via static CDN,
  consumed by a generic resolver. Examples planned:
  - `r-manifests-hub` — for CRAN/Bioc/GitHub R packages.
  - `cli-manifests-hub` — for Homebrew/apt/scoop CLI binaries.
  - others to follow as adopters arrive.

- **Inferred manifests** — derived live from deterministic tools
  (Rd parsing, OpenAPI specs, CLI `--help`/schema endpoints,
  `flowR`-style dataflow analysis) when no curated manifest
  exists. Lowest authority, marked `provenance.source: "inferred"`.

The precedence rule, top-down:

```text
local override (CLI flag)
  > in-source author manifest
  > hub manifest, provenance: human-verified
  > hub manifest, provenance: llm-draft
  > inferred at resolution time
  > defaults (safety: unknown)
```

## Resolver contract — drill-down

A resolver is anything that, given an `artifact_id`, returns the
corresponding manifest. The minimum contract is **one level**:
identify an artifact, return its manifest. Nothing more is
required to be spec-compliant.

For larger registries — a single R package may export hundreds of
functions, a single OpenAPI describes thousands of endpoints — a
flat one-level resolver forces an agent to either know the exact
`artifact_id` it wants in advance, or to enumerate every manifest
to discover. Both are wasteful.

A structured drill-down is therefore **encouraged but optional**.
The [AI-native CLI spec](https://github.com/aclemen1/ai-native-cli)
shows a working three-level shape, directly transposable:

```text
aimanifest schema cran:dplyr@1.1.4              # level 0: catalog (artifact_ids + summary + safety)
aimanifest schema cran:dplyr@1.1.4 verbs        # level 1: category "verbs" (optional)
aimanifest schema cran:dplyr@1.1.4 verbs mutate # level 2: full ArtifactSpec
```

When a catalog level is exposed, it SHOULD include `artifact_id`,
`summary`, and `safety` per entry — agents can filter destructive
artifacts before paying the token cost of fetching full specs.
Categorisation (via Rd `\concept` tags, OpenAPI `tags`, CLI
subcommand groups, etc.) is permitted but not required.

## How an agent uses a manifest

```text
1. Agent sees: "call cran:modulr@0.4.1#reset()"

2. Resolves the manifest:
     $ aimanifest schema cran:modulr@0.4.1 reset
   → returns the JSON above.

3. Reads safety=destructive, pair_with=[stash, unstash].

4. Brackets the call:
     modulr::stash("agent-bracket")
     modulr::reset()
     ...
     modulr::unstash()

5. User session preserved. No after-the-fact incident report.
```

The manifest is discovered on demand, scoped to the action, never
front-loaded across the agent's full surface. The token-cost
argument is the same one that motivates the
[AI-native CLI](https://github.com/aclemen1/ai-native-cli) spec.

## Where MCP fits

MCP describes tool surfaces a server *exposes live*. AI-Native
Manifests describe artifact contracts *at rest*. They overlap on
the `mcp.tool` kind (a manifest can annotate an MCP tool with
side-effects, examples, provenance) but they solve different
problems:

|                | MCP                          | AI-Native Manifest             |
|----------------|------------------------------|--------------------------------|
| Layer          | Live invocation protocol     | Static description             |
| Coverage       | Tools the server exposes     | Any artifact, even non-MCP     |
| Format         | JSON-RPC + tool schemas      | JSON-Schema-validated          |
| Authority      | The replying server          | Federated registries           |
| Discoverability| Connect-time enumeration     | Indexable, cacheable, citable  |

A hub manifest can describe an MCP tool just as it describes an R
function or a CLI action.

## Bootstrapping with LLMs (optional)

For ecosystems with thousands of artifacts whose authors will
realistically never write manifests by hand, a hybrid pipeline can
seed a hub:

1. **Deterministic stage** — extract what is recoverable from
   existing artifact docs (Rd, JSDoc, OpenAPI, `--help`), plus
   static analysis of the implementation (`flowR` for R, AST walks
   for other languages) to detect mutations.
2. **LLM scaffolding stage** — an LLM receives the deterministic
   findings plus prose docs, proposes the missing fields with
   `confidence` and `rationale`. Output is JSON-Schema-validated
   to forbid hallucinated fields.
3. **Human review stage** — diff between the two stages, rationale
   visible, a Y/N per artifact suffices.

LLM-generated fields are tagged `provenance.source: "llm-draft"`
and require a human flip to `human-verified` before being treated
as authoritative.

## Reference implementation: `ainm-r-packages` (work in progress)

`ainm-r-packages` is the planned reference resolver for the R
ecosystem — a single CLI that, given an R package + version,
returns the manifest for any of its exported functions.
Resolution order mirrors the precedence rule above:

1. **In-source** — read `inst/ai-native.yaml` if the installed
   package ships one. Highest authority, no network.
2. **Hub** — query [`r-manifests-hub`](#where-manifests-live) for
   a curated manifest. The response carries
   `provenance.source: "human-verified"` or `"llm-draft"`.
3. **Inference** — when neither source has the artifact, fall
   back to a local pipeline:
   - parse the package's Rd files via `tools::Rd_db()`,
   - run [`flowR`](https://github.com/flowr-analysis/flowr) static
     analysis to detect mutations,
   - propose missing fields (safety, side_effects, pair_with) via
     LLM with structured rationale and confidence scores,
   - present a diff for human validation before caching.

The CLI itself is **AI-native**, recursively: it ships an
embedded skill, exposes a 3-level `schema` drill-down for its
own actions, returns the uniform `{ok, result | error}` envelope
([see the AI-native CLI spec](https://github.com/aclemen1/ai-native-cli)).
A manifest *for* `ainm-r-packages` (`kind: "cli.action"`) can
therefore be published to a `cli-manifests-hub` — closing the
loop, with the resolver describable by the format it resolves.

Beyond resolution, the same CLI is expected to provide:

- `ainm-r-packages audit <pkg>` — list functions whose manifest
  is missing, inferred-only, or contradicts deterministic
  findings.
- `ainm-r-packages scaffold <pkg>` — bootstrap a draft manifest
  for an unannotated package (output: `inst/ai-native.yaml`
  template, ready for author review).
- `ainm-r-packages verify <pkg>` — re-check a hub manifest
  against the package source, used in CI on PR open.
- `ainm-r-packages publish <pkg>` — submit a manifest PR to the
  hub via `gh`.
- `ainm-r-packages claim <pkg>` — author OIDC-signed claim of
  maintainer status, granting auto-merge on subsequent PRs.
- `ainm-r-packages diff <pkg> <v1> <v2>` — diff two manifests of
  the same package across versions; useful for upgrade triage.

Status, design notes, and adoption metrics will track at a
separate repository when it lands. Other ecosystems
(`ainm-npm`, `ainm-cli`, `ainm-openapi`, `ainm-mcp`) will follow
the same shape.

## Status

Working draft, 0.1, dated 2026-05-04. The pattern is shaped by
the implementation experience of:

- [aclemen1/ai-native-cli](https://github.com/aclemen1/ai-native-cli)
  — CLI side, same lineage.
- R hub implementation — planned.

The abstraction may shift as the first reference registries land.

## Prior art / lineage

- **DefinitelyTyped** (TypeScript types for JS packages) — the
  archetypal community-curated metadata layer over an existing
  ecosystem of artifacts.
- **OCI Image Format** — extracted from Docker once a second
  adopter justified standardization. Same trajectory expected
  here.
- **Schema.org** — federated extensions over a universal base
  vocabulary, governed by community consensus.
- **OpenAPI** — domain-specific structured contract for a subset
  of artifacts (HTTP APIs).
- **JSON Schema Store** ([json.schemastore.org](https://www.schemastore.org))
  — community-curated schemas indexed by artifact identity.
- **rOpenSci package registry** — community-curated quality layer
  over an existing language ecosystem.
- **Anthropic Skills, Cursor Skills, etc.** — establish the
  vocabulary of "skill" for agent-readable contracts; this spec
  describes the artifact layer that skills can reference.

## Related work

- [aclemen1/ai-native-cli](https://github.com/aclemen1/ai-native-cli)
  — companion spec for CLIs, sharing the same `kind` and
  `provenance` discipline.
- [`flowr-analysis/flowr`](https://github.com/flowr-analysis/flowr)
  — dataflow analysis for R, candidate static-analysis backend for
  the deterministic stage of the bootstrapping pipeline.

## Priority anchor

The text of this spec is timestamp-anchored using
[OpenTimestamps](https://opentimestamps.org). Each substantive
revision gets its own proof under [`proofs/`](./proofs/), each
referencing the README's content at a specific commit.

| Proof                | Revision                              | SHA-256 of `README.md`                                              |
|----------------------|---------------------------------------|---------------------------------------------------------------------|
| `proofs/v0.1.ots`    | initial draft (commit `decdaa16`)     | `7987183da5d87f92f2ab10173db4e799cfecc9f791d1bb868fc20530e5228580`  |
| `proofs/v0.1.1.ots`  | drill-down resolver contract added    | self — see `ots info proofs/v0.1.1.ots`                              |
| `proofs/v0.1.2.ots`  | reference impl `ainm-r-packages`      | self — see `ots info proofs/v0.1.2.ots`                              |

To verify a proof, retrieve the README at the relevant commit
(`git show <commit>:README.md`) and run `ots verify` against the
proof file. Editorial revisions (typo fixes, clarifications, link
additions) are not separately anchored. Substantive design changes
— new invariants, new contract fields, structural reorganization —
are.

## License

The text of this document is released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — feel free
to fork, adapt, and cite.

Copyright (c) 2026 Alain Clément.

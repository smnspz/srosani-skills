# Global agent guidance

This file is symlinked to `~/.config/opencode/AGENTS.md`, so it applies to every
OpenCode session in every project.

## Activate skills before starting a coding task

Before starting any coding task, activate skills in this order:

1. Activate the `coding-standards` skill.
2. Then activate the `*-best-practices` skill that matches the language you are
   working in.

| Language | Skill |
| --- | --- |
| Python | `python-best-practices` |
| JavaScript / TypeScript | `js-ts-best-practices` |
| C / C++ | `c-cpp-best-practices` |

If a task spans several languages, activate every matching skill. If no
`*-best-practices` skill exists for the language, say so and continue with
`coding-standards` alone.

## Check version managers before checking versions

When checking the version of a compiler, runtime, or other program, first check
whether a version manager provides it, and ask that manager rather than the bare
executable. Check these, where available, in this order:

1. `asdf`
2. `fvm`
3. `nvm`

`zerobrew` is a package manager, not a version manager; do not use it to report
a program's version.

## Packages: zerobrew for formulas, Homebrew for casks

Install CLI formulas with `zerobrew` (`zb`, prefix `/opt/zerobrew`) rather than
`brew`. GUI casks stay on Homebrew (`brew --cask`, prefix `/opt/homebrew`):
zerobrew only installs casks whose sole artifact is a `binary` — not `.app`,
`pkg`, or font casks.

Homebrew's `opt/` symlinks partly point into `/opt/zerobrew`, so some `brew`
operations abort with `... is not a valid keg` (seen on `brew uninstall --force`);
`brew list/info/outdated/upgrade --cask` work.

<!-- codebase-memory-mcp:start -->
# Codebase Memory

## Codebase Knowledge Graph (codebase-memory-mcp)

This project uses codebase-memory-mcp to maintain a knowledge graph of the codebase.
ALWAYS prefer MCP graph tools over grep/glob/file-search for code discovery.

### Priority Order
1. `search_graph` — find functions, classes, routes, variables by pattern
2. `trace_path` — trace who calls a function or what it calls
3. `get_code_snippet` — read specific function/class source code
4. `check_index_coverage` — validate candidate paths and missed ranges before claims
5. `query_graph` — run Cypher queries for complex patterns
6. `get_architecture` — high-level project summary

### Evidence tiers
- **Scout (Tier 1):** quick positive lookup with few calls and targeted source checks. Mark it provisional; do not make negative or exhaustive claims.
- **Verify (Tier 2, default):** task-directed graph evidence, relevant trace directions, exact snippets for material claims, and relevant pagination.
- **Auditor (Tier 3):** bounded-scope full verification with current generation, complete relevant pagination, both call directions and broader relationships when material, and every limitation disclosed.
- After candidate paths are known in any tier, call `check_index_coverage` once with every evidence path. Add relevant scopes for negative or exhaustive claims. A clean result means no recorded gap, not proof of completeness. For partial, skipped, excluded, stale, pending, or unknown coverage, read/grep the reported ranges or scope before relying on graph results.

### When to fall back to grep/glob
- Searching for string literals, error messages, config values
- Searching non-code files (Dockerfiles, shell scripts, configs)
- When MCP tools return insufficient results

### Examples
- Find a handler: `search_graph(name_pattern=".*OrderHandler.*")`
- Who calls it: `trace_path(function_name="OrderHandler", direction="inbound")`
- Read source: `get_code_snippet(qualified_name="pkg/orders.OrderHandler")`

### Session resets and subagents
- At session start or after compaction, confirm the nearest graph project and generation with `list_projects` or `index_status`, then choose Scout, Verify, or Auditor.
- Before spawning a subagent, query the graph and coverage in the parent. Pass the tier, project, generation/freshness, bounded scope, queries and pagination state, qualified symbols, paths, call-chain findings, coverage evidence with ranges/reasons, source fallback already performed, and unresolved questions in the delegated task context.
- Do not assume subagents inherit MCP access or the parent conversation. If a child lacks MCP tools, it must not call or claim MCP access. It should use the supplied evidence and read/grep exact source, especially every reported missed-coverage range.
<!-- codebase-memory-mcp:end -->

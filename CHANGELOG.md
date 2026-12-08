# Changelog

Every manifest in this repository carries the same version. Claude Code updates an installed
plugin only when that version changes.

## 1.0.4

Wording only; the skill's instructions and the manifests' connection are unchanged.

- The README and the skill's compatibility line no longer suggest the local `npx -y lookprep-mcp`
  bridge. Every manifest already connects the hosted server, and the Claude plugin directory
  refuses plugin text that points to a server the plugin does not declare.

## 1.0.3

Wording only; the skill and the manifests' connection are unchanged.

- The manifest descriptions and the README no longer call the plugin read-only. They say the
  hosted server's optional Creator tools send one sign-up email and store the request, which the
  Claude plugin directory requires.

## 1.0.2

No change to the skill or the manifests' connection.

- The repository no longer ships `scripts/` (its own checks now run from LookPrep's source when a
  release is made) or the two wordmark SVGs, so it holds only the skill, the manifests, the
  licence, the documents and images. This meets the Claude plugin directory's file rules.

## 1.0.1

README only; the skill and the manifests' connection are unchanged.

- The README no longer calls the hosted server read-only: it says the server also lists four
  Creator tools, one of which sends one email, and that the skill never uses them.

## 1.0.0

First public release.

- The `lookprep` Agent Skill: explain named lip looks, compare looks and amounts on stored demo
  simulations, quote prices, prepare consultation questions, and hand the person to lookprep.com
  with their chosen looks already selected.
- Plugin manifests for Claude Code, Codex (Agent Plugins 1.0.0), Cursor and Gemini CLI, all
  connecting the hosted, read-only MCP server at `https://mcp.lookprep.com/mcp`.

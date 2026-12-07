<!-- Generated from docs/guide/README.md. Edit that file, not the wiki. -->

# tokensave Documentation

tokensave gives AI coding agents a pre-indexed semantic code graph through an
MCP server, so they spend fewer tokens and tool calls exploring a codebase.
The [project README](https://github.com/tokensave-dev/tokensave-cli/blob/master/README.md) is the short introduction; these pages hold
the details.


## Guide

<!-- wiki-sidebar:start -->
- [Installation and Upgrades](Installation-and-Upgrades): install methods, language tiers, self-upgrade, versioning, building from source
- [Agent Integrations](Agent-Integrations): `tokensave install`, supported agents, project-local setup, what is written for Claude Code
- [Indexing and Freshness](Indexing-and-Freshness): `init` and `sync`, project discovery, index freshness, crash-resilient sync, what gets indexed
- [MCP Tools](MCP-Tools): the tools and resources exposed to agents, cross-project queries
- [Multi-Branch Indexing](Multi-Branch-Indexing): per-branch graphs, automatic tracking, branch quality regressions
- [Token Tracking and Cost](Token-Tracking-and-Cost): per-call metrics, savings ledger, cost, monitor, memory diagnostics
- [CLI Reference](CLI-Reference): every command at a glance
- [Open Knowledge Format](Open-Knowledge-Format-OKF): validate, export and import OKF bundles; search imported knowledge
- [Supported Languages](Supported-Languages): languages and feature tiers
- [Network Calls and Privacy](Network-Calls-and-Privacy): what leaves your machine and how to opt out
- [Troubleshooting](Troubleshooting): `tokensave doctor` and common problems
- [Benchmarks](Benchmarks): `tokensave bench`, the `tokensave-benchmarks` suite, the MCP test-matrix probe
- [Comparisons](Comparisons): tokensave compared with CodeGraph and other tools
<!-- wiki-sidebar:end -->

## In-depth references

These documents stay in the repository and are linked from the wiki:

- [User Guide](https://github.com/tokensave-dev/tokensave-cli/blob/master/docs/USER-GUIDE.md): a long-form walkthrough of everyday use
- [Multi-Branch Indexing Guide](https://github.com/tokensave-dev/tokensave-cli/blob/master/docs/BRANCHING-USER-GUIDE.md)
- [Database compatibility](https://github.com/tokensave-dev/tokensave-cli/blob/master/docs/DATABASE-COMPATIBILITY.md),
  [database recovery](https://github.com/tokensave-dev/tokensave-cli/blob/master/docs/DATABASE-RECOVERY.md) and
  [periodic integrity checks](https://github.com/tokensave-dev/tokensave-cli/blob/master/docs/DATABASE-INTEGRITY.md)
- [Versioning policy](https://github.com/tokensave-dev/tokensave-cli/blob/master/TOKENSAVE-VERSIONING.md)
- [Changelog](https://github.com/tokensave-dev/tokensave-cli/blob/master/CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](https://github.com/tokensave-dev/tokensave-cli/blob/master/CONTRIBUTING.md) for how to build, test, and send
changes. Documentation changes follow the
[documentation rules](https://github.com/tokensave-dev/tokensave-cli/blob/master/CONTRIBUTING.md#documentation): update these pages in
the same change as the behavior they describe.

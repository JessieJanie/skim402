# Claude plugin reviewer documentation

The directory plugin lives in **plugins/skim**, not the repository root.

See [the plugin README](plugins/skim/README.md) and [reviewer notes](plugins/skim/CLAUDE-PLUGIN.md).

Version 1.0.2 is a remote-only plugin named `skim-web-reader` (**Skim Web Reader**). It connects to https://skim402.com/mcp and does not ship a local server. When resubmitting the existing directory entry, the plugin folder stays **plugins/skim** in JessieJanie/skim402. The separate npm client remains outside that folder.

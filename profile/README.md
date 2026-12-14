# secondglance

Small deterministic tools for the parts of a pull request a green check does not show. No LLM calls in the engines. Each one runs locally or in your own CI.

- [DoNotEdit](https://github.com/secondglance/donotedit) blocks hand edits to generated files and points you to the source and regeneration command instead. CLI, pre-commit hook, GitHub Action, and MCP server.
- [FourEyes](https://github.com/secondglance/foureyes) shows who gains or loses CODEOWNERS review authority in a change, and can require approval from the current owners.
- [OffScript](https://github.com/secondglance/offscript) is a paired-patch corpus for checking whether PR gates flag violations while leaving legitimate edits alone.

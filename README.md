# .github

Org-wide defaults for [chaosbit-dev](https://github.com/chaosbit-dev). GitHub reads this repo
specially: nothing here is code.

| Path | What GitHub does with it |
|---|---|
| [`profile/README.md`](profile/README.md) | Shown on the org's page at github.com/chaosbit-dev. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Default contributing guide for any repo without its own. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Default code of conduct. |
| [`SECURITY.md`](SECURITY.md) | Default security policy: how to report a vulnerability privately. |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Default bug and feature forms; blank issues off, security routed to SECURITY.md. |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Default PR description. |

A repo that has its own copy of any of these files uses its own instead.

## Publishing a repo

The public half of the org's publish checklist. Steps that need credentials or internal
tooling live in the maintainers' own checklist; this list covers what anyone can see on the
repo afterwards, so every public project reads the same.

**Before it goes public**

- [ ] Scan the full history, every branch included, for secrets and personal data. If
  anything turns up, publish a scrubbed copy as a **new** repo instead of flipping
  visibility: GitHub keeps `refs/pull/*` for every PR ever opened, and nobody can delete them.
- [ ] `LICENSE` (MIT for code), `license = "MIT"` in `pyproject.toml`, and a `## License`
  section in the README.

**Repo settings**

- [ ] About: a description in the form `MCP server for <thing>: <what it does>.`, website
  `https://chaosbit.dev`, and topics. MCP servers carry `mcp`, `model-context-protocol`,
  `mcp-server`, `python`, `claude`, `homelab` and `self-hosted`, plus a few for their domain.
- [ ] Security: secret scanning with push protection, Dependabot alerts and security
  updates, and private vulnerability reporting ([`SECURITY.md`](SECURITY.md) sends
  reporters there).
- [ ] Wiki off; delete head branches on merge.
- [ ] A `main` ruleset: pull request required, squash merges only, CI's required check, no
  force-push or deletion. Require only checks that can run on that repo: a check no
  installed App reports blocks every merge.

**Presence**

- [ ] A social preview in [brand](https://github.com/chaosbit-dev/brand)'s `social/`, in
  the shared frame. Upload the rendered PNG under Settings → General → Social preview;
  GitHub has no API for it.
- [ ] A row in the table in [`profile/README.md`](profile/README.md).
- [ ] An entry in the site's project list, `src/data/projects.ts` in
  [chaosbit.dev](https://github.com/chaosbit-dev/chaosbit.dev). It's hand-maintained, so
  nothing picks a new repo up on its own.
- [ ] Add the profile row and the site entry only after the repo is public: until then
  they're dead links.

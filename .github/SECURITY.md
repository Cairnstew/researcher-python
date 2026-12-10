# Security policy

## Supported versions

`master` is the only supported branch. Fixes land there; CI builds every
release candidate from it. No older release line is maintained.

## Reporting a vulnerability

Do **not** open a public issue for a security problem. Use GitHub's private
vulnerability reporting:

<https://github.com/Cairnstew/researcher-python/security/advisories/new>

Please include the affected version (or commit), a minimal reproduction, and
the impact you believe it has. Run the repository's offline check first so the
report is not an ordinary configuration failure:

```bash
just ci
```

## Scope

In scope:

- the package and MCP server under `researcher_python/`;
- the Nix package, dev shell and flake outputs;
- the CI workflows and repository automation.

Out of scope:

- vulnerabilities in the upstream scholarly APIs (report them to the provider);
- secrets you place in `./.env` — that file is gitignored and must never be
  committed;
- denial of service caused by your own unthrottled live queries.

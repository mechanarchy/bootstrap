# bootstrap

Public entry point for bringing up a new personal machine.

This repository is deliberately public and deliberately tiny. It exists to solve
one problem: getting the bootstrap script onto a bare machine **without needing
the self-hosted stack to be running**. Everything else — configuration, package
lists, scripts — lives in a private repository that this script clones.

## Usage

```bash
curl -fsSL https://raw.githubusercontent.com/mechanarchy/bootstrap/main/dotfiles-bootstrap | bash
```

To pin to a known-good revision instead of tracking `main` (recommended — see
[Security](#security)):

```bash
curl -fsSL https://raw.githubusercontent.com/mechanarchy/bootstrap/<commit-sha>/dotfiles-bootstrap | bash
```

The script will:

1. Install prerequisites (`curl`, `git`, `wget`, `github-cli`)
2. Authenticate to GitHub via `gh auth login` (device code flow)
3. Clone the private dotfiles repo as a bare repo into `~/.dotfiles`
4. Check out the dotfiles into `$HOME`, moving any colliding skeleton files to `<name>.bak`
5. Print the remaining steps

It does **not** install packages or configure the system — that is
`~/.local/bin/dotfiles-setup`, which lives in the private repo and runs next.

### Environment variables

| Variable | Effect |
|---|---|
| `DOTFILES_REPO` | Override the repo to clone (default `mechanarchy/dotfiles`) |
| `DOTFILES_NO_BACKUP` | Fail instead of moving colliding files to `<name>.bak` |

## Why this is a separate public repo

The private dotfiles repo is hosted on GitHub rather than the self-hosted Gitea
precisely so that standing up a new machine does not depend on the self-hosted
stack being available — Gitea is part of that stack, so cloning from it is a
chicken-and-egg problem.

But the private repo still needs a credential to clone. Putting just the
bootstrap script somewhere world-readable means a bare machine needs exactly one
authentication step, to GitHub, and nothing else.

This script is **the only copy** — it is not tracked in the dotfiles repo. That
is intentional: a second copy would need syncing, and an out-of-sync duplicate is
exactly the failure mode this arrangement is meant to avoid.

## Security

This file is world-readable. Two consequences worth being explicit about:

- **No secrets, tokens, or internal hostnames belong here.** CI runs `gitleaks`
  on every push as a backstop, but the rule is the primary control, not the scan.
- **`curl | bash` trusts this repository at the moment you run it.** If you want
  that closed off, pin the URL to a commit SHA rather than `main`, as above.

## Supported platforms

Arch family (Arch, Manjaro, EndeavourOS, Garuda), Debian family (Debian, Ubuntu,
Pop!\_OS, Mint), RPM family (Fedora, RHEL, CentOS, Rocky), and macOS via
Homebrew. Adding another distro means extending `detect_distro_family` and
`pkg_install` here, and the matching functions in `dotfiles-setup`.

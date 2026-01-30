# Dotfiles (chezmoi)

This repository contains my personal dotfiles managed with
[chezmoi](https://www.chezmoi.io/).

The goal is to keep a reproducible, portable shell environment across machines,
while keeping secrets out of version control.

## What’s included
- Zsh configuration:
  - `.zshenv`
  - `.zshrc`
- Templates for environment variables
- Machine-agnostic configuration

Secrets are **never stored in this repository**.

## Secrets
Secrets are fetched at apply time from **Bitwarden Vault** using the `bw` CLI.
Only templates are committed.

## Requirements
- `chezmoi`
- `git`
- `bw` (Bitwarden CLI)

## Bootstrap (new machine)
```bash
chezmoi init <GITHUB_USERNAME>
chezmoi apply
```

## Update
```bash
chezmoi update
```

## Notes

This repository contains only source state (~/.local/share/chezmoi).
No private keys or tokens are committed.

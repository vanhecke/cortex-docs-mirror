# Cortex docs pack

This folder is an unofficial offline copy of the Palo Alto Cortex documentation
portal, the analytics / AppSec / posture rule references, and a small search
index. Coding agents read it; people can too.

It is generated from [vanhecke/cortex-docs-mirror](https://github.com/vanhecke/cortex-docs-mirror)
branch `main` and published as a single commit on branch `pack`. `main` keeps
the daily history. `pack` is replaced in full on every publish.

## Install

```sh
git clone --branch pack --single-branch --depth 1 \
  git@github.com:vanhecke/cortex-docs-mirror.git cortex-docs-pack
```

Point Claude Code, opencode or Grok at that directory. `AGENTS.md` is the
router; `CLAUDE.md` includes it. Rules search needs Python 3:

```sh
python3 bin/cortex-rules search "rare domain" --kind analytics
```

## Refresh

```sh
git -C cortex-docs-pack fetch --depth 1 origin pack
git -C cortex-docs-pack reset --hard FETCH_HEAD
```

`pack.json` names the mirror commit this pack was built from.

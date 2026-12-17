# omaflake-catalog (w41x)

Recipes for [omaflake](https://github.com/omaflake/omaflake), built only from the modules, looks and key bindings of
the official catalog ([omaflake/catalog](https://github.com/omaflake/catalog)) – this repository adds no Nix code.

| Recipe | What is in it |
|---|---|
| `w41x/macos/music` | Steinberg's Download Assistant (Cubase, Dorico, Nuendo …), VLC, Google Drive; sound, microphone and MIDI |
| `w41x/macos/office` | Microsoft 365, Claude (app and Claude Code), KeePassXC, Xcode |

## Use it

```
omaf sources add https://github.com/w41x/omaflake-catalog
omaf build w41x/macos/music
```

or in the app: Settings → Sources → Add. omaflake takes the modules from the official catalog, so keep that source on.

## Signatures

Every recipe here is signed by w41x (`<folder>.sig`, copied into `catalog.json`), so omaflake shows it as verified.
omaflake learns an author's key the first time it sees a valid signature; this is w41x's key:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGkF7jK/HnS1cfs12woieZNYnZFmIqncbyjjkIWsIElF
```

## Change it

Recipes live in `recipes/<author>/<platform>/<name>/recipe.toml`. After a change run `python3 tools/catalog.py`
(a copy of the official catalog's tool) and commit `catalog.json` with it. A changed recipe needs a new signature
(`python3 tools/catalog.py sign <key> w41x`, or the workflow `sign`). How a catalog like this one works:
[FORKING.md](https://github.com/omaflake/catalog/blob/main/FORKING.md).

Licence: MIT.

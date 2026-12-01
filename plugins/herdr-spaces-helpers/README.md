# Spaces Helpers

The helpers your agents start, folded under the space that started them.

![Spaces Helpers](preview.png)

Built on [Spaces Status](../herdr-spaces-status/): the same glows and silver contour, plus one quiet count on every space whose agents run helpers.

- **Folded** by default: `2 active`, `1 waiting` or `3 done` at the end of the row.
- **Unfolded:** one row per helper with its model and effort. A click opens it: its tab, or a peek if it has none.
- **Same colors:** working breathes in silver, waiting takes the blocked orange, done stays silent.

## Install

Ask your agent:

> Install <https://github.com/filipores/herdr-plugins/tree/main/plugins/herdr-spaces-helpers>. Read RECIPE.md and the code in that directory first. Don't overwrite an existing mod.

Or by hand, from `plugins/herdr-spaces-helpers/` in your [monorepo clone](../../README.md#install):

1. Copy `mods/spaces-helpers/` into `~/.config/herdr-app/mods/`.
2. In a personal layout, set the Spaces block's `content.mod` to `spaces-helpers`. Keep its id `sidebar`.
3. Run `herdr-app check ~/.config/herdr-app/mods/spaces-helpers`.

To undo, set `content.mod` back to `spaces`.

## Helpers as tabs

A helper is any terminal an agent starts with `hc run`. `bin/hc-tab` gives each one its own tab in the caller's space:

```sh
hc-tab research ~/code/app pi --model gpt-6.1-terra "Map the auth flow. Report with: hc send $HC_TERMINAL_ID"
```

It stays the caller's child, so `hc wait --children` and `hc send` work as before.

## Notes

- Reads only. Like Spaces Status it runs `git status` and `hc machine ls`; no network, no dependencies.
- Optional commands `spaces-helpers.first_done` and `spaces-helpers.next_working` work as in Spaces Status.
- Checked with Herdr App 0.1.11 on macOS.

Run checks from `plugins/herdr-spaces-helpers/`:

```sh
node --experimental-vm-modules checks/spaces-helpers.cjs
herdr-app check mods/spaces-helpers
```

## License

[Apache-2.0](LICENSE). Derived from Herdr's Spaces mod through Spaces Status; see [NOTICE](NOTICE).

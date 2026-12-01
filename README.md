# Herdr Plugins

Community mods for the [Herdr](https://herdr.dev) desktop app.

| Plugin | What it does |
| --- | --- |
| [herdr-session-details](plugins/herdr-session-details/) | Model, effort and context for your focused Herdr terminal, with subscription usage where supported. |
| [herdr-spaces-status](plugins/herdr-spaces-status/) | Agent status directly on your Herdr spaces. No separate Agents section needed for status monitoring. |
| [herdr-spaces-helpers](plugins/herdr-spaces-helpers/) | The helpers your agents start, folded under the space that started them. |

## Install

```sh
git clone https://github.com/filipores/herdr-plugins.git
cd herdr-plugins
```

Follow the linked README for your plugin. If you've already cloned this repository, skip any clone step and start in the plugin's directory under `plugins/`. Spaces Status and Spaces Helpers replace the same Spaces sidebar, so choose one per layout.

## Licenses

Each plugin has its own `LICENSE` file: MIT for Session Details, Apache-2.0 for Spaces Status and Spaces Helpers.

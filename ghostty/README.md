# rtemis for Ghostty

Each Ghostty theme uses the background, text, cursor, selection, and 16 ANSI colors from the corresponding VS Code integrated terminal theme.

| Theme | Background |
|-------|------------|
| `rtemis-dark` | Near black |
| `rtemis-dark-gray` | Dark gray |
| `rtemis-gray` | Gray |
| `rtemis-light` | Near white |
| `rtemis-light-gray` | Light gray |

From the repository root, copy the themes into the Ghostty themes directory.

```sh
theme_dir="${XDG_CONFIG_HOME:-$HOME/.config}/ghostty/themes"
mkdir -p "$theme_dir"
cp ghostty/themes/rtemis-* "$theme_dir/"
```

Set `theme` in the Ghostty config to follow the system appearance.

```ini
theme = light:rtemis-light,dark:rtemis-dark-gray
```

To use one theme at all times, set `theme` to its name alone. Reload the configuration to apply the change. Color settings in the Ghostty config take precedence over the theme. [Ghostty theme documentation](https://ghostty.org/docs/features/theme)

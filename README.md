# i3 pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [i3](https://i3wm.org).

## Set up

```bash
pimp module install i3
```

On every theme apply the module writes `pimp.conf` to `$XDG_CONFIG_HOME/i3`, which defaults to `~/.config/i3`, then runs `i3-msg reload` when i3 is running. The file sets the font, gaps, borders, window colors and an i3bar with i3status.

Remove the font, gaps, `client.*` colors and the `bar {}` block from your i3 config, then add this line to it. If you set `XDG_CONFIG_HOME`, use that folder instead of `~/.config`:

```
include ~/.config/i3/pimp.conf
```

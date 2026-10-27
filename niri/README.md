# Niri host settings

`config.kdl` contains the shared layout and shortcuts used with Noctalia.
Flux selects `hosts/horus.kdl` or `hosts/shu.kdl` by hostname and links it to
`~/.config/niri-host.kdl`, which is included last. Other hosts use the shared
defaults when that optional file is absent.

Both hosts use Super for `Mod` shortcuts. Horus uses mouse `accel-speed -0.4`;
Shu uses the default mouse speed (`0.0`). Mouse speed ranges from `-1.0`
(slowest) to `1.0` (fastest). Edit the matching host file to tune it.

Add host-specific `binds` entries to the matching file to override shared
shortcuts. Explicit `Super+Alt` shortcuts for locking and Orca remain unchanged;
`mod-key` changes shortcuts written with `Mod`.

After pulling changes on either machine, run
`flux --config ~/.dotfiles/config.toml apply --dry-run --diff`, inspect the
preview, then run `flux --config ~/.dotfiles/config.toml apply` to install
the host link. Niri reloads included configuration files automatically.

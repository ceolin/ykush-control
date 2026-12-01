# ykush-control

Switch power on [Yepkit YKUSH](https://www.yepkit.com/) USB hub ports by
device name.

`ykushcmd` addresses ports by board serial and port number. With several
boards on a bench that gets hard to remember. `ykush-control` reads a config
file that maps each device to its board and port, so you can run:

```
ykush-control up frdm_k64f
ykush-control down frdm_k64f
```

Supported boards: YKUSH, YKUSH3 and YKUSHXS.

## Requirements

- Python 3.11 or newer (uses `tomllib`, no other dependencies)
- [`ykushcmd`](https://github.com/Yepkit/ykush) in `PATH`
- Permission to access the boards' USB devices (a udev rule or running as
  root)

## Install

```
install -m 755 ykush-control ~/.local/bin/
mkdir -p ~/.config/ykush-control
cp config.example.toml ~/.config/ykush-control/config.toml
```

Then edit the config with your boards' serials and your devices.

## Usage

```
ykush-control up ALIAS        # or -u ALIAS
ykush-control down ALIAS      # or -d ALIAS
ykush-control cycle ALIAS     # or -c ALIAS: off, wait, on
ykush-control status [ALIAS]  # or -g [ALIAS]: table of port states
ykush-control list            # or -l: configured devices
```

Options:

| Option            | Description                                      |
|-------------------|--------------------------------------------------|
| `-C`, `--config`  | Config file to use                               |
| `-w`, `--wait`    | Seconds between off and on for `cycle` (default 1) |
| `-h`, `--help`    | Show help                                        |

`status` with no alias shows every configured board. With an alias it shows
only the board that device is on. Device aliases appear next to the port
state:

```
| Board            | Port 1         | Port 2           | Port 3 |
|------------------|----------------|------------------|--------|
| bench1 (YK12345) | ON (frdm_k64f) | OFF (nrf52840dk) | OFF    |
```

The exit status is 0 on success and 1 on failure, including when
`ykushcmd` cannot open the board (it reports that on stdout and exits 0
itself, so the wrapper checks its output).

## Configuration

The config file is TOML. The first one found is used:

1. `-C FILE` / `--config FILE`
2. `$YKUSH_CONTROL_CONFIG`
3. `$XDG_CONFIG_HOME/ykush-control/config.toml`
   (default `~/.config/ykush-control/config.toml`)
4. `/etc/ykush-control/config.toml`

Declare each board under `[boards.NAME]`, then map devices to a board and
port under `[devices]`:

```toml
[boards.bench1]
serial = "YK12345"
model = "ykush"      # ykush (default), ykush3 or ykushxs

[boards.bench2]
serial = "Y3N10673"
model = "ykush3"

[devices]
frdm_k64f = { board = "bench1", port = 1 }
nrf52840dk = { board = "bench1", port = 2 }
rpi4 = { board = "bench2", port = 3 }
```

`port` is 1, 2, 3, or `a` for all ports. YKUSHXS boards have one port, so
leave `port` out for devices on them.

Find serials with:

```
ykushcmd -l           # YKUSH
ykushcmd ykush3 -l    # YKUSH3
ykushcmd ykushxs -l   # YKUSHXS
```

See [`config.example.toml`](config.example.toml) for a complete example.

## License

Apache License 2.0. See [LICENSE](LICENSE).

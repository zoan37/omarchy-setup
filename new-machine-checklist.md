# New machine checklist (fresh Omarchy install)

Condensed order of operations. Details in the per-topic files.

Machine-specific pages: [Dell XPS 16](xps16-notes.md),
[Beelink SER8 quiet fan setup](ser8-quiet-fan.md),
[ASUS Zephyrus M16 quiet/power setup](zephyrus-m16-quiet-power.md),
[GMKtec K8 Plus setup](k8-plus-setup.md),
[GMKtec EVO X3 setup](evo-x3-setup.md),
[4× R9700 tower setup](tower-setup.md),
[MacBook Neo setup](macbook-neo-setup.md),
[MacBook Pro M1 Pro setup](macbook-pro-m1-setup.md). Identify the machine with
`cat /sys/class/dmi/id/product_name` and its speaker/display variant with
`cat /sys/class/dmi/id/product_sku`.

## First: sync the pacman databases

A fresh install has **no** package databases, so `pacman -Si <pkg>` reports
"package not found" for packages that exist — easy to misread as a missing
package. Sync before installing anything:

```sh
sudo pacman -Sy
```

## GitHub / git

```sh
gh auth login -h github.com -p https -w
gh auth setup-git
git config --global user.name "zoan37"
git config --global user.email "104385984+zoan37@users.noreply.github.com"
```

## Chrome

**SER8 exception:** the existing machine is trying
[OpenGL ANGLE with Vulkan retained](chrome-ser8-flicker-trial.md) for toolbar
flicker. When reproducing that machine's current setup, use that page's flags
and checks instead of the Vulkan ANGLE configuration below. It is still a
trial; it has not replaced the laptop configuration or proven a flicker fix.

1. Install Chrome (Quattro may already ship it), then edit
   `~/.config/chrome-flags.conf`. A fresh install already has an
   `--enable-features=` line, so **merge** rather than adding a second one:
   ```
   --enable-features=TouchpadOverscrollHistoryNavigation,Vulkan,DefaultANGLEVulkan,VulkanFromANGLE,VaapiVideoDecoder,VaapiIgnoreDriverChecks
   ```
2. On Intel machines: `sudo pacman -S intel-media-driver` (VA-API decode).
   AMD needs nothing extra.
3. Launch via `google-chrome-stable` (never trust the in-app Relaunch button
   to pick up conf changes — see [chrome-vulkan-white-video.md](chrome-vulkan-white-video.md)).
4. Verify: `chrome://gpu` → Vulkan Enabled, ANGLE on Vulkan, *Video Decode:
   Hardware accelerated*. Make sure nothing in `chrome://flags` is set to
   Disabled; a Disabled entry overrides the conf file
   ([xps13-freezes-scrolling-x.md](xps13-freezes-scrolling-x.md)).

## Terminal

Quattro installs foot and makes it the default, so set this *before* touching
any terminal config — otherwise you tune a terminal you are not running, and
foot's lack of tabs gets mistaken for a broken Ghostty
([quattro-lua-migration.md](quattro-lua-migration.md)).

```sh
omarchy-default-terminal            # what is actually launching
omarchy-default-terminal ghostty    # writes ~/.config/xdg-terminals.list
```

Existing windows keep their old terminal; open a new one to verify.

Font (ghostty only):

- `~/.config/ghostty/local.conf` → `font-size = 11` (both machines)
- append to `~/.config/ghostty/config`:
  `config-file = ?"~/.config/ghostty/local.conf"`
- Set global: `omarchy display text size 12`

## Touchpad / scrolling

**SER8 Logitech mouse and keyboard:** use the
[Logi Bolt setup and scroll fix](ser8-logi-bolt.md) for Solaar pairing and
wheel-speed verification. The touchpad steps below apply to the laptops.

- `sudo pacman -S cmake` and then `hyprpm update` **first** — a fresh install
  has no Hyprland headers and no cmake, and the failure misreports itself as
  "Headers outdated" ([hyprpm-notes.md](hyprpm-notes.md)).
- Install [hypr-momentum](https://github.com/zoan37/hypr-momentum) via hyprpm
  (`hyprpm add https://github.com/zoan37/hypr-momentum && hyprpm enable momentum`).
- Add `o.exec_on_start("hyprpm reload -n")` to `~/.config/hypr/autostart.lua`.
- After any `omarchy update` that bumps Hyprland: `hyprpm update` to rebuild —
  see [touchpad-momentum-scroll.md](touchpad-momentum-scroll.md).

## Hyprland config tweaks

Apply the input/looknfeel/bindings/monitors edits from
[hyprland-shell-tweaks.md](hyprland-shell-tweaks.md) (Alt/Super swap, natural
scroll, 3-finger swipe tuning, border resize, group tab-reorder binds), and
disable the hover-reveal dock with `omarchy dock visibility off`.

**On a MacBook:** skip the Alt/Super swap, since Command is already Super, and
keep `disable_while_typing` on. See [macbook-neo-setup.md](macbook-neo-setup.md).

Any binding that collides with an Omarchy default needs `hl.unbind` before the
`o.bind`, or the default wins. `SUPER + SHIFT + S` (screenshot vs. the stock
Google Maps webapp) is the one that bites — verify with
`omarchy menu keybindings --print`.

## Speakers

**XPS 14/16 (SKU `0DB9`/`0DBA`): nothing to do** — Omarchy's shipped
`dell-xps-2026` tuning auto-matches and is already on. Confirm with
`omarchy audio tuning status`, then skip to the next section.

### Zenbook A16 (UX3607OA) only

After the UCM fix, run `bash assets/zenbook-a16/speaker-boost/install-speaker-boost.sh` as the user. Without it
the tweeters stay silent. Details: [section 14 of the Zenbook notes](zenbook-a16-omarchy-snapdragon.md#14-speakers-tweeters-were-silent-plus-a-limited-6-db-boost-2026-09-26).

### XPS 13 only (SKU `0E53`)

1. `sudo pacman -S lsp-plugins-lv2`
2. Copy `assets/xps13-speaker-tuning/` from this repo to
   `~/.local/share/omarchy-xps13-tuning/`, then
   `sudo bash ~/.local/share/omarchy-xps13-tuning/restore.sh` and
   `omarchy audio tuning on`.
3. Copy `assets/xps13-speaker-tuning/90-speaker-no-suspend.conf` to
   `~/.config/wireplumber/wireplumber.conf.d/` and
   `systemctl --user restart wireplumber`.
   Details: [xps13-speaker-pops-and-eq.md](xps13-speaker-pops-and-eq.md).

## XPS 13 display (Wildcat Lake only)

Panel Replay/PSR boot workaround — see
[xps13-panel-replay-scroll-judder.md](xps13-panel-replay-scroll-judder.md)
(check first whether the kernel quirk for DX13260 has landed; then it's
unnecessary).

## Zenbook A16 display (OLED)

In `~/.config/hypr/monitors.lua`, after the default `hl.monitor` line:
```lua
hl.monitor({ output = "eDP-1", mode = "preferred", position = "auto", scale = omarchy_monitor_scale, bitdepth = 10, cm = "edid" })
```
Then `hyprctl reload && hyprctl configerrors`. Colors become correct for the wide-gamut panel, and text is sharper
and easier to focus on. It was a big everyday improvement. Details: [section 17 of the Zenbook notes](zenbook-a16-omarchy-snapdragon.md#17-display-10-bit-composition-and-edid-color-management-2026-10-02).
Any other wide-gamut screen will probably benefit from `cm = "edid"` too.

## Services

### SER8 fan noise

On the SER8, start with `omarchy powerprofiles set ac power-saver` so Omarchy
remembers the choice at startup; on the verified
8745HS setup this also disables CPU boost. If the idle fan remains audible,
follow [ser8-quiet-fan.md](ser8-quiet-fan.md) to identify the IT8613E controller
and reproduce the automatic curve using `assets/ser8-quiet-fan/`. The helper
is scoped to the recorded SER8 BIOS and controller configuration. Do not
apply the curve to the Dell machines or bypass a failed hardware check.

For a visible power-mode control on the desktop, install the local
[SER8 power selector](ser8-power-selector.md) from its restore assets. The
stock power widget hides itself on machines without a battery.

### Zephyrus M16 fans, power, and GPU

Follow [zephyrus-m16-quiet-power.md](zephyrus-m16-quiet-power.md) in order:
Quiet profile in asusd **and** `omarchy powerprofiles set ac|battery power-saver`,
the EPP fix (asusd `BalancePerformance` + the PPD `--block-driver=intel_pstate`
drop-in; **verify boost after a reboot**), the Quiet fan curve,
`omarchy toggle hybrid gpu` (reboot; HDMI likely stops working), then boot
sound off, keyboard color, and `asusctl battery limit 80`. The file copies in
`assets/zephyrus-m16/` are for reference; apply changes with the commands so a newer asusd
can write its own format.

### General services

- `sudo pacman -S syncthing && systemctl --user enable --now syncthing` (not
  installed by default; starts at login, not boot)
- **Open the firewall, or nothing is reachable.** `ufw` is active out of the box
  and there is no `omarchy firewall` helper, so a fresh machine drops all
  inbound — syncthing and sshd included:
  ```sh
  sudo ufw allow syncthing
  sudo systemctl enable --now sshd                                # off by default
  sudo ufw allow from 192.168.0.0/24 to any port 22 proto tcp     # LAN-scoped
  ```
  Full writeup, including why two machines each report the other as having no
  services: [syncthing-and-ufw.md](syncthing-and-ufw.md).
- **Make SSH key-only before taking the laptop out.** "LAN-scoped" means
  `192.168.0.0/24`, and plenty of café and hotel networks use that range too,
  so the login prompt is reachable there. Arch leaves `PasswordAuthentication`
  at its default of yes, so without this change people there could keep
  guessing passwords. Add the other machines' keys to `~/.ssh/authorized_keys`
  first, then:
  ```sh
  printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/10-keys-only.conf
  sudo sshd -t && sudo systemctl reload sshd
  ssh -o PubkeyAuthentication=no localhost   # → Permission denied (publickey)
  ```

### Bar clock after resume

Install the sleep hook that refreshes the bar clock on wake. Without it, the
clock shows the pre-sleep time for up to a minute:

```sh
pkexec install -Dm755 assets/clock-refresh-on-resume/omarchy-clock-refresh \
  /usr/lib/systemd/system-sleep/omarchy-clock-refresh
```

Why it's needed and how to verify it: [bar-clock-stale-after-resume.md](bar-clock-stale-after-resume.md).

## Useful references

- Omarchy Quattro plugin directory: <https://omarchyplugins.com>

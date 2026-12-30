# DGX Spark: `bluetoothd` at ~81% CPU from GDM + lingering WirePlumber loop

**Not an Omarchy machine.** The NVIDIA DGX Spark (GB10) runs DGX OS (Ubuntu 24.04 base) headlessly at the
GDM login screen with `Linger=yes` enabled for background user services. It's documented here alongside the
[DGX Spark GPU clock cap](dgx-spark-gpu-clock-cap.md). Date: 2026-12-29.

## Symptom

After ~35 days of uptime, `bluetoothd` was burning **~81% of a CPU core** (`1d 19h 26m` cumulative CPU time)
and holding **~242 MB RSS** (normal fresh start is ~2–6 MB), even with **zero** Bluetooth devices paired or
connected (`bluetoothctl devices` empty).

`journalctl -u bluetooth` showed `bluetoothd` registering and unregistering all 13 A2DP audio endpoints on
every SSH session churn, with D-Bus unique sender IDs up past `:1.3699xx` (~370,000 reconnect cycles):

```text
spark-xxxx wireplumber[2698]: listen(): Address already in use
spark-xxxx wireplumber[2698]: RegisterProfile() failed: org.bluez.Error.NotPermitted
spark-xxxx bluetoothd[1819]: src/profile.c:register_profile() :1.369911 tried to register 0000111f-0000-1000-8000-00805f9b34fb which is already registered
spark-xxxx bluetoothd[1819]: src/profile.c:register_profile() :1.369911 tried to register 0000111e-0000-1000-8000-00805f9b34fb which is already registered
spark-xxxx bluetoothd[1819]: Endpoint registered: sender=:1.369911 path=/MediaEndpoint/A2DPSource/ldac
... (13 A2DP endpoints registered, then immediately unregistered on session close) ...
spark-xxxx bluetoothd[1819]: Endpoint unregistered: sender=:1.369911 path=/MediaEndpoint/A2DPSource/opus_05_duplex
```

## Root cause

Two standard behaviors collide on a headless Ubuntu 24.04 / GNOME system:

1. **Two WirePlumber (`0.4.17`) instances running simultaneously.** The GDM login screen (`gdm`) runs its
   own `pipewire` + `wireplumber` (for accessibility audio) and holds BlueZ's HFP/HSP headset profiles
   (`0000111e` / `0000111f`). Meanwhile, the regular user has `Linger=yes` enabled (`loginctl show-user
   "$USER" -p Linger`), which also runs a background `pipewire` + `wireplumber` instance.
2. **SSH session churn + BlueZ leak.** BlueZ only allows one client to register HFP/HSP profiles, so the
   lingering user's `wireplumber` fails with `org.bluez.Error.NotPermitted`. On every SSH login/logout,
   `logind` session state changes cause the user's `wireplumber` to re-register and then tear down all 13
   A2DP endpoints. Over weeks of uptime, `bluetoothd` leaks memory and degrades in CPU time (~2.2 MB →
   ~6.3 MB in the first 25 s after a fresh restart, reaching 242 MB and 81% CPU after 35 days).

## Diagnose

```sh
ps -eo pid,user,%cpu,%mem,rss,etime,comm --sort=-%cpu | head -n 10
ps -ef | grep -iE 'wireplumber|pipewire|bluetooth'
journalctl -u bluetooth -n 30 --no-pager
wireplumber --version                 # libwireplumber 0.4.17
loginctl show-user "$USER" -p Linger  # Linger=yes
bluetoothctl devices                  # check if anything is actually paired
```

## Fix applied: mask `bluetooth.service`

A plain `sudo systemctl restart bluetooth` drops `bluetoothd` back to `0%` CPU / ~2 MB RAM temporarily,
and a plain `sudo systemctl stop bluetooth` does **not** stick — `wireplumber` D-Bus-activates
`bluetooth.service` back up within one second.

Because Bluetooth isn't used on the Spark, masking `bluetooth.service` stops `bluetoothd` and blocks D-Bus
reactivation:

```sh
sudo systemctl mask --now bluetooth.service
```

### Verify

```sh
systemctl is-enabled bluetooth.service   # masked
systemctl is-active bluetooth.service    # inactive
pgrep -a bluetoothd                      # (no output)
```

After masking, Spark dropped from ~81% single-core `bluetoothd` CPU to **99.3% idle** (load `0.10`).

### Undo

```sh
sudo systemctl unmask bluetooth.service
sudo systemctl enable --now bluetooth.service
```

## Alternative (if Bluetooth keyboards/mice are needed later)

If Bluetooth HID is ever needed without Bluetooth audio spam from GDM/SSH, unmask `bluetooth.service` and
disable WirePlumber 0.4's Bluetooth **audio** monitor instead (note: WirePlumber `0.4.x` uses Lua drop-ins,
not `0.5.x` SPA-JSON `.conf` files):

```sh
sudo install -Dm644 /dev/stdin /etc/wireplumber/bluetooth.lua.d/50-disable-bluez.lua <<'EOF'
bluez_monitor.enabled = false
EOF
systemctl --user restart wireplumber
```

Remove `/etc/wireplumber/bluetooth.lua.d/50-disable-bluez.lua` and restart `wireplumber` to revert.

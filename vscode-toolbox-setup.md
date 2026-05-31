# VS Code in a Fedora 44 Toolbox — Setup & Lessons Learned

## Goal

Run Microsoft VS Code inside a Fedora 44 toolbox container with full desktop integration:
native Wayland window, dock icon, OS keyring persistence, browser-based auth, and a
`code` command that works from both the terminal and the dock shortcut.

---

## 1. Create the Toolbox and Install VS Code

```bash
# Create a Fedora 44 toolbox named "vscode"
toolbox create --assumeyes --image registry.fedoraproject.org/fedora-toolbox:44 --container vscode

# Add Microsoft's RPM repo and install VS Code inside the toolbox
toolbox run --container vscode sudo bash -c '
  rpm --import https://packages.microsoft.com/keys/microsoft.asc
  cat > /etc/yum.repos.d/vscode.repo << EOF
[code]
name=Visual Studio Code
baseurl=https://packages.microsoft.com/yumrepos/vscode
enabled=1
autorefresh=1
type=rpm-md
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc
EOF
  dnf install -y code
'
```

---

## 2. Extract the Icon from the Package

The VS Code RPM ships a 1024×1024 PNG icon. Copy it out to the host icon directory so
the desktop file can reference it without depending on the container being mounted.

```bash
toolbox run --container vscode cat /usr/share/pixmaps/vscode.png \
  > ~/.local/share/icons/vscode.png
```

---

## 3. Shell Script — `~/bin/code`

The wrapper detects whether it is running on the host or already inside the container
via `/run/.containerenv`, then `exec`s the appropriate path. Using `exec` (not `& disown`)
is critical — it keeps VS Code in the desktop session's process tree so Wayland window
management works correctly.

```bash
#!/usr/bin/env bash
# Wrapper that routes execution into the vscode toolbox when called from the
# host, then execs the real VS Code binary with all arguments unchanged.

# If we're on the host, hand off to the vscode toolbox directly.
# Use the absolute path to avoid calling this wrapper again.
if [ ! -f /run/.containerenv ]; then
    exec toolbox run --container vscode /usr/bin/code "$@"
fi

# Exec the real binary with every argument the user supplied.
exec /usr/bin/code "$@"
```

Make it executable:

```bash
chmod +x ~/bin/code
```

### Key lessons

- **Use `exec`**, not `& disown`. Backgrounding with `& disown` orphans VS Code from the
  desktop session; Wayland surface creation fails silently and no window appears.
- **Do not pass Wayland flags on the command line.** Put them in `argv.json` instead
  (see §5) so they apply unconditionally regardless of how VS Code is launched.
- **Do not use `--disable-gpu`.** On Wayland, Electron needs EGL to create surfaces.
  Disabling the GPU prevents the window from appearing entirely.

---

## 4. Desktop File — `~/.local/share/applications/code.desktop`

```ini
[Desktop Entry]
Name=Visual Studio Code
Exec=/var/home/brad/bin/code %F
Icon=/var/home/brad/.local/share/icons/vscode.png
Type=Application
StartupWMClass=Code
Categories=Development;TextEditor;
MimeType=text/plain;inode/directory;
Terminal=false
```

### Key lessons

- **The desktop file must be named `code.desktop`** (matching VS Code's Wayland `app_id`
  of `code`, from `applicationName` in `/usr/share/code/resources/app/product.json`).
  A name mismatch causes GNOME Shell to show the generic binary icon for the running
  window instead of the VS Code icon.
- **The `Exec` line must call `~/bin/code`**, not `toolbox run` directly. Calling
  `toolbox run` directly from the desktop file bypasses the wrapper's session-context
  handling and can produce the same no-window failure.
- After any change, refresh the database: `update-desktop-database ~/.local/share/applications/`

---

## 5. Wayland and Password Store Flags — `~/.config/Code/argv.json`

Flags placed in `argv.json` are applied by Electron before any command-line processing,
making them more reliable than CLI flags and keeping the shell script and desktop file clean.

```json
{
    "ozone-platform": "wayland",
    "enable-features": "WaylandWindowDecorations",
    "password-store": "gnome-libsecret"
}
```

`~/.config/Code` lives in the host home directory (bind-mounted into the toolbox), so
this file persists across container restarts automatically.

---

## 6. Remove the Old Flatpak Alias

The pre-existing flatpak alias in `~/.bashrc` must be removed so the new `~/bin/code`
wrapper takes precedence in new shells.

Removed from `~/.bashrc`:
```bash
# alias code='flatpak run com.visualstudio.code'   ← deleted
```

---

## 7. libsecret and the OS Keyring

VS Code displays *"OS keyring is not available for encryption"* if `libsecret` and
`gnome-keyring` are not present in the toolbox.

```bash
toolbox run --container vscode sudo dnf install -y libsecret gnome-keyring
```

The host's gnome-keyring daemon is reachable from inside the toolbox via the shared
D-Bus session bus (`DBUS_SESSION_BUS_ADDRESS=/run/user/1000/bus`). Secrets stored via
libsecret are written to the host keyring and persist across container restarts.

Verified with:
```bash
toolbox run --container vscode bash -c '
  secret-tool store --label="test" key val <<< "secret"
  secret-tool lookup key val
  secret-tool clear key val
'
```

---

## 8. Browser Launch for Authentication

VS Code triggers browser-based OAuth flows (GitHub, Microsoft, etc.) via `xdg-open`.
Inside the toolbox no browser is installed, so `xdg-open` fails. The fix is a wrapper
at `/usr/local/bin/xdg-open` (takes precedence over `/usr/bin/xdg-open` in PATH) that
delegates to the host via `flatpak-spawn --host`:

```bash
toolbox run --container vscode sudo bash -c 'cat > /usr/local/bin/xdg-open << EOF
#!/bin/bash
exec flatpak-spawn --host xdg-open "\$@"
EOF
chmod +x /usr/local/bin/xdg-open'
```

`flatpak-spawn` is pre-installed in Fedora toolbox containers.

---

## Summary of Files

| File | Purpose |
|------|---------|
| `~/bin/code` | Host/container-aware wrapper script |
| `~/.local/share/applications/code.desktop` | Dock/app-grid shortcut |
| `~/.local/share/icons/vscode.png` | Icon extracted from the RPM |
| `~/.config/Code/argv.json` | Wayland + keyring flags for Electron |
| `/usr/local/bin/xdg-open` *(inside toolbox)* | Browser delegation via flatpak-spawn |

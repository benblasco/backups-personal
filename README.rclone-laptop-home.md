# Rclone laptop home backup

Syncs the entire laptop home directory (`/var/home/bblasco/`) to `micro.lan:/mnt/wd_xfs1/laptop_home/` over SFTP using rclone. The job is a **manual-only** systemd user unit (no timer).

## Prerequisites

- Network reachability to `micro.lan`.
- SSH key access to `micro.lan` as `bblasco` (same as other home-lab backups).
- `rclone` installed on the laptop (`dnf list installed rclone`).
- Destination directory on the server (one-time on `micro.lan`):

```bash
sudo mkdir -p /mnt/wd_xfs1/laptop_home
sudo chown bblasco:bblasco /mnt/wd_xfs1/laptop_home
```

- Signal notification settings in `group_vars/all/backups-config.yml` (see `backups-config.yml.example` and [Signal notifications](README.signal-notifications.md)).
- Optional: user lingering if the backup must keep running after logout: `loginctl enable-linger bblasco`.

## Rclone configuration

The laptop playbook ensures a `micro` SFTP remote exists in `~/.config/rclone/rclone.conf` (between Ansible markers). It uses:

```ini
[micro]
type = sftp
host = micro.lan
port = 22
user = bblasco
key_file = /var/home/bblasco/.ssh/id_rsa
```

`files/rclone.conf` is gitignored. If you keep a copy under `files/rclone.conf`, the playbook installs it first, then merges in the `micro` section. Re-run the playbook after editing the marked block so changes stay managed.

Preflight checks (as `bblasco`):

```bash
rclone lsd micro:/mnt/wd_xfs1/laptop_home
rclone sync --dry-run /var/home/bblasco/ micro:/mnt/wd_xfs1/laptop_home/ \
  --filter-from ~/.config/rclone/rclone-laptop-home-filter.txt
```

The job uses **`rclone sync`**: the destination mirrors the laptop. Files removed on the laptop are removed on the server on the next successful run. Excluded paths (see below) are not sent; data already on the server under excluded paths is not necessarily deleted—re-run `--dry-run` after filter changes.

## Excluded paths

Filter rules live in [`files/rclone-laptop-home-filter.txt`](files/rclone-laptop-home-filter.txt) and are deployed to `~/.config/rclone/rclone-laptop-home-filter.txt`. They skip typical caches, trash, and regenerable data, including:

- `.cache` and nested `**/.cache/**`
- Browser and app `Cache` / `cache` directories
- `.local/lib/python*` (pip `--user` site-packages)
- `.local/share/containers/` (rootless Podman local store)
- `.local/share/Trash`, `.Trash/**`, `.Trash-*/**`
- GVFS mounts and metadata (`.gvfs/**`, `.local/share/gvfs-metadata/**`)
- Session and tooling noise: `.dbus/**`, `.docker/**`, `.ccache/**`, `**/__pycache__/**`, `**/*.pyc`, `.bash_history*`
- Firefox `cache2`, Flatpak `cache`, npm `_cacache`, Steam `downloading`
- Cursor / VS Code / Codex caches and logs (not user settings or state): `.config/Cursor/CachedData`, `logs`, `GPUCache`, `Code Cache`; `.cursor/plugins/cache/**`; `.config/Code` cache and extension VSIX caches; `.codex/packages`, `.codex/cache`; `.config/Codex` component CRX, revocation, Widevine, Wasm TTS, GPU persistent cache, `artifact-sessions`
- Regenerable dev trees: PowerShell `Modules`, `node_modules/**`, `**/.venv/**`, `**/venv/**`, `.cargo/registry/**`, `.rustup/toolchains/**`
- `rclone_logs/**` — the unit writes `~/rclone_logs/laptop-home.log` inside the sync tree; excluding it avoids “source file is being updated” failures while the job appends to its own log
- `.dropbox-dist/**` — Dropbox’s packaged app directory is often not readable (`permission denied`); exclude it unless you need that tree on the server

**Still backed up:** `~/Downloads/**`, Dropbox sync folders, `~/.config/Cursor/User/settings.json`, `~/.config/Cursor/User/globalStorage/**`, git repos, and project source (minus excluded `node_modules` / venv trees).

Edit the file in the repo or on disk, redeploy with `ansible-playbook -i inventory.yml rclone-laptop-home.yml --ask-become-pass` (or copy to `~/.config/rclone/rclone-laptop-home-filter.txt`), then verify with `rclone sync --dry-run` before the next backup.

## Deploying the systemd unit

Install collections, configure `group_vars/all/backups-config.yml`, then run the dedicated playbook on the laptop:

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory.yml rclone-laptop-home.yml --ask-become-pass
```

This installs:

- `rclone-laptop-home.service` as a user unit for `bblasco`
- `~/.config/rclone/rclone-laptop-home-filter.txt`
- `/var/usrlocal/bin/rclone-notify.sh` (from the repo template)

No timer is installed; start backups only when you choose.

## Running a backup manually

```bash
systemctl --user start rclone-laptop-home.service
```

Follow progress:

```bash
journalctl --user -fu rclone-laptop-home.service
```

Logs are also written to `~/rclone_logs/laptop-home.log`.

## Signal notifications

After each run, `ExecStopPost` calls the same script as cloud rclone jobs. See [Signal notifications — Rclone](README.signal-notifications.md#rclone).

Test manually:

```bash
SERVICE_RESULT=test /var/usrlocal/bin/rclone-notify.sh rclone-laptop-home ~/rclone_logs/laptop-home.log
```

## Rclone command (reference)

Equivalent to the systemd unit `ExecStart` (run as `bblasco`):

```bash
rclone sync /var/home/bblasco/ micro:/mnt/wd_xfs1/laptop_home/ \
  --filter-from ~/.config/rclone/rclone-laptop-home-filter.txt \
  --log-file ~/rclone_logs/laptop-home.log \
  --log-level=INFO --stats-log-level NOTICE
```

On RHEL or Fedora, confirm tooling:

```bash
getenforce
systemctl --user status rclone-laptop-home.service
```

# Synchronization `chromedriver` ↔ `Google Chrome` (Ubuntu)

**Last update:** 2025-11-03 15:15

This guide explains how to keep **chromedriver** automatically aligned with the installed version of **Google Chrome**.
It includes: a robust script (`/home/scripts/chromeDriver.sh`) and a scheduling through **cron** (or, as an option, a **systemd timer**).

---

## 🎯 Objective
Avoid errors of the type:
> The chromedriver version ... might not be compatible with the detected chrome version ...

By downloading **exactly** the matching version from **Chrome for Testing** and installing it in `/usr/local/bin/chromedriver`.

---

## ✅ Prerequisites
- Ubuntu (or Debian-like) with `curl`, `unzip` and `util-linux` (for `flock`)
- Chrome installed (`google-chrome --version` must work)
- `root` rights to install in `/usr/local/bin`

```bash
sudo apt update
sudo apt install -y curl unzip
```

---

## 🧩 Script installation
1) Create the scripts folder (if necessary):
```bash
sudo mkdir -p /home/scripts
```

2) Create/update the script `/home/scripts/chromeDriver.sh`:
```bash
sudo nano /home/scripts/chromeDriver.sh
```

3) Paste **the content below**, save, make executable:
```bash
sudo chmod +x /home/scripts/chromeDriver.sh
```

### Recommended content of `/home/scripts/chromeDriver.sh`
```bash
#!/usr/bin/env bash
set -Eeuo pipefail

# -- Config --
DRIVER_DST="/usr/local/bin/chromedriver"

# -- Utility functions --
log(){ printf "[%(%F %T)T] %s\n" -1 "$*"; }
die(){ log "❌ $*"; exit 1; }

# -- Find Google Chrome --
if command -v google-chrome >/dev/null 2>&1; then
  CHROME_BIN="google-chrome"
elif command -v google-chrome-stable >/dev/null 2>&1; then
  CHROME_BIN="google-chrome-stable"
else
  die "Google Chrome introuvable. Installe-le puis relance le script."
fi

CHROME_VER="$($CHROME_BIN --version | awk '{print $3}')"
[[ -n "${CHROME_VER:-}" ]] || die "Impossible de lire la version de Chrome."

# -- If chromedriver already exists, compare the versions --
CURRENT_DRV_VER=""
if [[ -x "$DRIVER_DST" ]]; then
  CURRENT_DRV_VER="$( "$DRIVER_DST" --version 2>/dev/null | awk '{print $2}' )" || true
fi

if [[ "$CURRENT_DRV_VER" == "$CHROME_VER" ]]; then
  log "✅ Déjà à jour : chromedriver=$CURRENT_DRV_VER | chrome=$CHROME_VER"
  exit 0
fi

# -- Download the matching driver through Chrome for Testing --
URL="https://storage.googleapis.com/chrome-for-testing-public/${CHROME_VER}/linux64/chromedriver-linux64.zip"
TMPDIR="$(mktemp -d)"
cleanup(){ rm -rf "$TMPDIR"; }
trap cleanup EXIT

log "⬇️  Téléchargement : $URL"
curl -fL --connect-timeout 10 --retry 3 --retry-delay 1 -o "$TMPDIR/chromedriver.zip" "$URL" \
  || die "Téléchargement impossible pour la version $CHROME_VER (URL invalide ? Chrome pas encore à jour côté Google ?)"

log "📦 Décompression"
unzip -o -q "$TMPDIR/chromedriver.zip" -d "$TMPDIR"

log "🛠️  Installation vers $DRIVER_DST"
install -m 0755 "$TMPDIR/chromedriver-linux64/chromedriver" "$DRIVER_DST"

NEW_VER="$( "$DRIVER_DST" --version | awk '{print $2}' )"
if [[ "$NEW_VER" != "$CHROME_VER" ]]; then
  die "Mismatch après installation: driver=$NEW_VER vs chrome=$CHROME_VER"
fi

log "✅ chromedriver $NEW_VER installé (aligné sur Chrome $CHROME_VER)"
```

4) Manual test:
```bash
sudo /home/scripts/chromeDriver.sh
chromedriver --version
google-chrome --version
```

---

## ⏱️ Scheduling with `cron`
Edit the **root crontab**:
```bash
sudo crontab -e
```
Add **one** line (run every Friday at 08:00):
```cron
0 8 * * 5 bash /home/scripts/chromeDriver.sh
```

---

## 🧪 Robot Framework smoke test
`sanity.robot`:
```robot
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
Sanity Chrome
    Open Browser    https://example.com    chrome
    Page Should Contain    Example Domain
    [Teardown]    Close Browser
```

Execution:
```bash
which robot || python3 -m pip install -U robotframework selenium robotframework-seleniumlibrary
robot sanity.robot
```

---

## 🛠️ Troubleshooting
- **Persistent mismatch**: an old `chromedriver` may be lying around in the PATH:
  ```bash
  type -a chromedriver
  sudo rm -f /usr/bin/chromedriver ~/.local/bin/chromedriver
  ```
- **Proxy**: set `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY` if needed.
- **Permissions**: the script installs in `/usr/local/bin` → requires `root`.

---

## ✅ Summary
- Robust script: `/home/scripts/chromeDriver.sh`
- Installation in: `/usr/local/bin/chromedriver`
- Scheduling through cron
- Compatible with Ubuntu 24.04+ (Noble) / stable Chrome

Happy testing! 🧪🚀

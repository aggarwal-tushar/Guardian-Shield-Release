# Guardian Shield — Release (`v1.0.8`)

Official Android APK release repository for **Guardian Shield** (for parents' Android phones) and **Guardian Family View** (for Family Admin phones).

> **Latest Release:** [`v1.0.8`](https://github.com/aggarwal-tushar/Guardian-Shield-Release/releases/latest)

---

## Apps Included

| APK | App Name | Install On | Purpose |
| --- | --- | --- | --- |
| `parent-shield-release.apk` | **Guardian Shield** | Parent's phone | Blocks scam/phishing domains locally, locks sideloading & sensitive Settings behind Family PIN, warns on call/screen-share banking traps, and forwards app installs, unfamiliar domains, and bank/UPI transaction alerts. |
| `admin-companion-release.apk` | **Guardian Family View** | Family Admin's phone | Connects to one or more parent phones using their Pairing Passcode, sets the Family PIN remotely, and displays real-time end-to-end encrypted alerts. |

---

## Quick Setup Guide

1. **Download both APKs** from the [Latest Release](https://github.com/aggarwal-tushar/Guardian-Shield-Release/releases/latest).
2. Install **`parent-shield-release.apk`** on the parent's phone and **`admin-companion-release.apk`** on the Family Admin's phone.
3. Open **Guardian Shield** on the parent's phone to view its Pairing Passcode (**Show (30s)**).
4. Open **Guardian Family View** on the Admin phone, tap **+ Add Phone**, enter a label, the Pairing Passcode, and a 5+ digit **Family PIN**.
5. Complete **Step 2 (Turn On Shields)** on the parent's phone:
   - On **Android 13+**, if *Website & Settings Guard* or *Payment Notification Reader* is greyed out, tap **Open App Info** → **⋮** (top-right) → **Allow restricted settings**.

---

## Privacy & Security
- **End-to-End Encrypted Alerts:** Alerts are encrypted on-device with AES-256-GCM using keys derived from the Pairing Passcode before crossing `ntfy.sh` (or your own self-hosted `ntfy` server).
- **Local-Only DNS Shield:** Guardian Shield's VPN filter (`VpnService`) runs strictly on-device to inspect DNS queries—no web traffic is routed through a remote VPN server.
- **In-Place Updates:** All releases are signed with the same persistent release key, and both apps automatically notify you when a new version is available here.

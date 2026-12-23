# PostPilot

Stop switching between API client, DB tools, and JSON viewers.

## Why I built this

I kept doing this all day:

- Call API → get response
- Copy ID
- Open DB tool → paste → query
- Go back to API → repeat

Too much context switching. Too much copy-paste.

So I built PostPilot to keep everything in one flow.

https://github.com/user-attachments/assets/a759e944-c214-4c7a-95f5-134420f69963

---

## Download

### Free 14-Day Trial — no credit card required

| Platform | File | Requirement |
|----------|------|-------------|
| Windows | `PostPilot_VERSION_x64-setup.exe` | Windows 10 or later |
| macOS | `PostPilot_VERSION_aarch64.dmg` | macOS 10.15 or later, Apple silicon |
| Linux | `PostPilot_VERSION_amd64.AppImage` | x86-64 Linux |

Get installers and release notes from [GitHub Releases](../../releases).

---

## Features

- **Fully Local** — Work offline with full privacy. All requests, queries, and data live safely on your device.
- **All in One Place** — API client, database client, and JSON/XML inspector in a single workspace.
- **Variables & Collections** — Define reusable variables, group requests, and resume your workspace where you left off.
- **Lightweight** — Fast startup, minimal UI, no bloat.

---

## What You Can Do

| Feature | Details |
|---------|---------|
| **API Testing** | Send HTTP requests (method, URL, headers, body)<br>Inspect responses with built-in JSON viewer<br>Extract and reuse values from responses as variables<br>Save and organize requests in collections |
| **Database Query** | Connect to PostgreSQL, MySQL, SQLite and more<br>Run SQL queries and browse table metadata<br>Extract values from results as variables<br>Save and reuse queries |
| **Data Inspection** | Import JSON/XML from clipboard, file, or API response<br>Format, validate, and search by key or value<br>Run multiple JSONPath queries at once |
| **Environment & Variables** | Define variables at workspace or environment scope<br>Reference variables across API requests and queries<br>Switch environments without rewriting requests |
| **Private Workspace** | All data stored locally on your device<br>No cloud sync, no account required<br>Workspace persists across sessions |

---

## Verify your download

Always download PostPilot over HTTPS using the links on [postpilot.dev](https://postpilot.dev) or directly from our [official GitHub Releases](https://github.com/postpilot-dev/postpilot-dev/releases).

For an extra check before your first install, use Minisign to confirm that your download matches the file we signed. Follow the steps below. For later upgrades, use the in-app updater, which verifies each update before installing it.

Starting with 1.7.2, PostPilot publishes a Minisign signature for each Windows installer, macOS disk image, and Linux AppImage.

1. Install [Minisign](https://jedisct1.github.io/minisign/).
2. From the same [GitHub release](../../releases), download the installer and its matching `.minisig` file. Save both beside the [PostPilot public key](postpilot.minisign.pub).
3. Run the command for your download. Replace `1.7.2` in both filenames if you downloaded a different version.

| Platform | Verification command |
|----------|----------------------|
| Windows | `minisign -Vm PostPilot_1.7.2_x64-setup.exe -x PostPilot_1.7.2_x64-setup.exe.minisig -p postpilot.minisign.pub` |
| macOS | `minisign -Vm PostPilot_1.7.2_aarch64.dmg -x PostPilot_1.7.2_aarch64.dmg.minisig -p postpilot.minisign.pub` |
| Linux | `minisign -Vm PostPilot_1.7.2_amd64.AppImage -x PostPilot_1.7.2_amd64.AppImage.minisig -p postpilot.minisign.pub` |

- **Verification passes** → Continue with installation.
- **Verification fails** → Stop and download the files again from GitHub Releases.

For older Linux releases that include a GPG signature, use the [legacy GPG public key](linux/postpilot-linux-signing-public.asc).

## Installation

### Windows

Starting with 1.7.2, the Windows installer ships without Authenticode signing. [Microsoft Defender SmartScreen](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation) may show a warning.

1. Run the `.exe` installer.
2. Follow the setup wizard and launch PostPilot from the Start menu.

### macOS

[Gatekeeper](https://support.apple.com/en-us/102445) applies Apple's signing and notarization checks when you launch a downloaded app.

1. Open the `.dmg`.
2. Drag PostPilot to Applications and launch it from there.

### Linux

1. Run `chmod +x PostPilot_VERSION_amd64.AppImage` on the downloaded AppImage.
2. Run `./PostPilot_VERSION_amd64.AppImage`. Replace `VERSION` in both commands with the version you downloaded.

---

## Pricing

**Desktop Pro — $40 one-time**

- 14-day free trial, no credit card required
- Perpetual license — pay once, own forever
- 1 year of updates included
- 1 device license

After 1 year: keep using your current version forever, or optionally renew for new features.

---

## License & Privacy

**License**: The desktop app requires periodic online verification. After the 14-day trial, a $40 license is required. See [Terms of Service](https://www.postpilot.dev/terms-of-service).

**Privacy**: All workspace data is stored on your device. No cloud sync. Anonymous telemetry is opt-out. See [Privacy Policy](https://www.postpilot.dev/privacy-policy).

---

## Getting Started

1. Download and install for your platform
2. Launch — your 14-day free trial starts automatically
3. Create API requests, database queries, or inspect data
4. Use variables and collections to organize your work
5. After 14 days, purchase a $40 license to keep going

Docs and guides: [www.postpilot.dev](https://www.postpilot.dev)

---

## Frequently Asked Questions

<details>
<summary>How does the 14-day trial work?</summary>

Starts automatically on first launch. No credit card required. Full access to all features. After 14 days, purchase a $40 license to continue.

</details>

<details>
<summary>What happens after 1 year?</summary>

Your license never expires. Keep using your current version indefinitely. Renew only if you want new features and updates.

</details>

<details>
<summary>Can I use PostPilot on multiple devices?</summary>

The $40 license covers 1 device. You'll need a separate license for each additional device.

</details>

<details>
<summary>What if I change my computer?</summary>

Email anlac96.it@gmail.com to transfer your license to a new device.

</details>

<details>
<summary>Do I need an internet connection?</summary>

The app requires periodic online verification for license validation. After that, you can work fully offline.

</details>

<details>
<summary>Is my data secure and private?</summary>

Yes. All workspace data is stored locally. We never access your API requests, queries, or any sensitive data. See [Privacy Policy](https://www.postpilot.dev/privacy-policy).

</details>

<details>
<summary>Can I get a refund?</summary>

Since PostPilot has a 14-day free trial, we encourage you to fully evaluate before purchasing. Refund policy is as displayed at time of purchase.

</details>

---

## Looking for a Free Alternative?

Try the **[free web version](https://www.postpilot.dev/workspace)** — no install, works in your browser.

| | Web (Free) | Desktop Pro ($40) |
|--|--|--|
| API client | ✅ | ✅ |
| Data inspector | ✅ | ✅ |
| Environment variables | ✅ | ✅ |
| Database client | ❌ | ✅ |
| Offline mode | ❌ | ✅ |
| No account required | ✅ | ✅ |

---

## Support

- **Website**: [www.postpilot.dev](https://www.postpilot.dev)
- **Issues**: [GitHub Issues](../../issues)
- **Email**: anlac96.it@gmail.com

---

## Legal

- [Terms of Service](https://www.postpilot.dev/terms-of-service)
- [Privacy Policy](https://www.postpilot.dev/privacy-policy)

---

**© 2026 Lac Tran An. All rights reserved.**

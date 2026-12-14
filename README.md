# Omarchy Face Auth Plugin

An [Omarchy](https://omarchy.org/) shell bar widget plugin (`anansi.face-auth`) for monitoring and managing active 850nm IR face authentication directly from the Omarchy bar.

![Face Auth Bar Widget](preview.png)

## Features

- **Active 850nm IR readiness indicator** — Bar icon and `PopupCard` status pill reflect live daemon and hardware state (`Active`, `Disabled`, `Unenrolled`, `Daemon Offline`, `No IR Strobe`, `Models Missing`, `Lid Closed`) with zero idle polling.
- **Quick enable / disable toggle** — Toggle face authentication on or off via `ToggleSwitch` without leaving the desktop.
- **Test Verify** — Trigger a live verification check against enrolled templates and inspect match label, confidence score, and latency in the result banner.
- **Preset-based enrollment** — Enroll new 3-sample face templates using built-in presets (**Front**, **Glasses**, **Low Light**).
- **Template management & deletion** — View enrolled templates with localized timestamps, remove entries with two-step delete confirmation, and inspect the last verification summary.
- **Live translations & theme integration** — Ships English (`en`) and Brazilian Portuguese (`pt-BR`) catalogs via `Commons.Translations` (including CLDR pluralization and localized numbers/dates) and uses Omarchy `qs.Commons` / `qs.Ui` theme tokens and motion guidelines.

## Prerequisites & Manual Setup

This bar widget is a UI frontend for the **`omarchy-face-auth`** system daemon and CLI:

- **`omarchy-face-auth` (`omarchy-faced` & `/usr/bin/omarchy-face-ctl`)** — Install the system daemon, ONNX models, PAM module, and lock-screen integration by following the setup instructions in [`damiaojr/omarchy-face-auth`](https://github.com/damiaojr/omarchy-face-auth).
- **Active 850nm IR camera & strobe driver** — Compatible hardware with a working IR strobe driver (for example, [`damiaojr/surface-ir-ov7251`](https://github.com/damiaojr/surface-ir-ov7251) on Microsoft Surface Laptop 1).
- **Polkit (`pkexec`)** — Required for privileged actions triggered from the popup (enabling/disabling face auth, enrolling templates, and deleting templates).

## Installation

Install directly with the Omarchy CLI and place the widget in the bar tray:

```bash
omarchy plugin add https://github.com/damiaojr/omarchy-face-auth-plugin --enable
omarchy bar put anansi.face-auth --section tray
```

## Controls & Interactions

| Interaction | Action |
| --- | --- |
| **Left-click bar icon** | Toggle the Face Auth `PopupCard` (refreshes status and template list on open) |
| **Right-click bar icon** | Refresh daemon readiness status |
| **Face authentication switch** | Enable or disable face authentication (`pkexec /usr/bin/omarchy-face-ctl set-enabled`) |
| **Test Verify** | Run a verification scan (`/usr/bin/omarchy-face-ctl verify --json`) |
| **Enroll Face** | Capture 3 samples using the selected preset (`Front`, `Glasses`, `Low Light`) |
| **Delete template** | Two-step confirmation (`Confirm?`) before removing an enrolled template |

## Security & UI Safety

- **Plain-text rendering**: All plugin-owned labels use [`PlainText.qml`](PlainText.qml) (`textFormat: Text.PlainText`) so daemon output or template labels can never be interpreted as rich text.
- **Markup & input neutralization**: [`Sanitize.js`](Sanitize.js) strips C0/C1 control characters and Unicode bidi overrides, neutralizes `<`, `>`, and `&` before passing strings to Omarchy-owned `AutoText` tooltips, validates template IDs and enrollment labels, and enforces size/count caps on parsed JSON payloads.
- **Argv-only command execution**: Every command executes through Quickshell `Process` with explicit argv arrays — never through a shell or string interpolation.
- **Polkit privilege separation**: Read-only status/list queries and test verification call `/usr/bin/omarchy-face-ctl` directly, while state-changing actions (`set-enabled`, `enroll`, `delete`) elevate explicitly through `pkexec`.

## Removal

```bash
omarchy plugin remove anansi.face-auth
```

## Tests & Validation

```bash
node tests/test_sanitize.mjs
omarchy plugin validate .
```

## License

MIT — see [LICENSE](LICENSE).

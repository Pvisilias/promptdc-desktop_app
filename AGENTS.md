> Source paths and IPC channel names below refer to the private desktop source; this public repository carries documentation only.

# PromptDC Desktop agent operating guide

This guide is for computer-use agents operating the installed macOS or Windows Electron app through the OS accessibility tree. Prefer the accessible window title, accessible name, and `data-agent` selector; do not locate controls from screen coordinates.

## Install, first run, and sign-in

- Current desktop version is 0.4.2 (released 2027-01-01; macOS 12.0 or later, Apple silicon and Intel; Windows 10 and 11). Packaged macOS builds are DMGs named `PromptDC-<arch>.dmg`; open the DMG and copy PromptDC to Applications. Packaged Windows builds use the `PromptDC.exe` NSIS installer (Windows builds are not code-signed yet, so SmartScreen may warn on first run).
- New in 0.4.2: On Mac, Replace is more reliable in browsers, code editors and terminals, including after you move the review window. On Mac, multi-line terminal prompts are replaced in full, and Replace stops if you switch to another window. Requests with your own API key can run longer, so slower models can finish. “Share usage analytics” now includes the names of the apps and websites where you use PromptDC, never your text.
- For a repository run, use `npm install`, `npm run build`, then `npm run dev`. Do not run an Electron instance against an absent renderer build.
- First run opens the window titled `PromptDC – Welcome and setup`. Move with `[data-agent="onboarding-next"]`, `[data-agent="onboarding-back"]`, or a `[data-agent="onboarding-step"]` whose accessible name identifies the numbered step.
- On macOS, grant PromptDC Accessibility access when prompted with `[data-agent="enable-accessibility"]`. The system path is System Settings > Privacy & Security > Accessibility. A development run may appear there as Electron and/or the terminal that launched it. Windows does not require this macOS permission.
- Setup finishes by enabling `[data-agent="onboarding-next"]` with accessible name `Get started`; Settings then opens.
- The signed-out window title is `PromptDC – Sign in`. Use `[data-agent="sign-in"]` for Google or `[data-agent="sign-in-apple"]` for Apple, finish OAuth in the system browser, and return to PromptDC. Both providers return through `promptdc://auth?code=...`. Sign-in and an internet connection are required for enhancement.

The tray/menu bar is a native Electron surface, so it has labels rather than DOM selectors. Its actionable labels are `Open PromptDC`, `Settings…`, `Profiles`, the `Active profile` submenu and its profile-name radio items, `Check for Updates`, and `Quit PromptDC`. The tray tooltip is `PromptDC`.

## Enhance selected text

1. Focus the source app and select existing text.
2. Press `Cmd+Shift+E` on macOS or `Ctrl+Shift+E` on Windows. The default flow enhances immediately and opens `PromptDC – Review enhancement`. If `Start enhancing immediately on shortcut` is off, the review window opens ready for profile selection and `[data-agent="enhance"]`.
3. Review the result. Switch with `[data-agent="changes-view"]` or `[data-agent="edit-view"]`; the editable result is `[data-agent="enhanced-result"]`.
4. Choose `[data-agent="replace"]` to paste over the source selection or `[data-agent="copy"]` to leave the source untouched and copy the result.

On macOS, Replace clears the current terminal input line with Ctrl+E, Ctrl+U and Ctrl+K before pasting. It does not send Ctrl+C, so it does not interrupt a running process, but any text already typed on that line is cleared. Replace never presses Enter. In other source apps it overwrites the selected text. `Copy` is the safer terminal action when the current process must not be interrupted. Supported terminal coding CLIs: Claude Code, Codex CLI, Gemini CLI, Grok, and Agy (Antigravity CLI) on macOS and Windows, plus OpenCode on Windows only. The Code profile uses one universal system prompt across every coding tool and AI model. You can view, edit, save, and reset it to the default. PromptDC detects the app, site or CLI to capture and replace text and choose the default profile, never to select a system prompt. When enabled, usage analytics can include app, site or CLI names. For websites this is the main domain only, such as example.com. The rewrite instructions belong to PromptDC or the user; other tools' internal instructions are not accessed.

The floating panel is opened with `Cmd/Ctrl+Shift+U`, native `Open PromptDC`, or a tray click. Enter source text in `[data-agent="text-input"]`, choose `[data-agent="profile-select"]`, and use `[data-agent="enhance"]`; panel results expose `[data-agent="copy"]` and `[data-agent="undo"]`.

There is no supported external command, deep link, local HTTP endpoint, or CLI flag that starts an enhancement. The supported computer-use trigger for selected text is the global keyboard shortcut. The internal renderer-only `enhance` IPC call powers the floating panel; it does not capture an OS selection or create the review/paste-back session.

## Profiles, formats, one-off instructions, and BYOK

Output follows the language of your text. To translate or write in another language, name it in an Action or a custom profile, such as "translate this to Chinese".

- Use profiles terminology. Open native `Profiles` or Settings > `[data-agent="settings-profiles"]`. `[data-agent="profile-select"]` sets the active profile; options/rows use `[data-agent="profile-item"]`. `[data-agent="new-profile"]` opens creation. Custom profile fields are `[data-agent="profile-name-input"]` and `[data-agent="profile-prompt-input"]`.
- In the panel or review window, `[data-agent="profile-select"]` switches the current profile. A selection in an already-enhanced review window re-runs the original selection with that profile.
- On macOS, Settings > App defaults (`[data-agent="settings-app-defaults"]`) assigns a per-app profile with `[data-agent="app-profile-select"]`. A per-app rule wins over the active profile when that app is frontmost.
- Code-profile output controls appear after expanding the Code `[data-agent="profile-item"]`: `[data-agent="enhancement-mode-select"]` chooses Simple or Structured output, `[data-agent="format-select"]` chooses Regular/JSON/XML/YAML, and `[data-agent="always-include-input"]` supplies the saved extra instruction. These three settings apply only to the Code profile.
- For a one-off instruction, activate `[data-agent="action-toggle"]`, fill `[data-agent="instruction-input"]`, and activate `[data-agent="enhance"]` (or `[data-agent="try-again"]` after a result already exists). The instruction is not a saved profile.
- BYOK is visible only for lifetime plans in Settings > General. Choose `[data-agent="provider-select"]`, fill `[data-agent="api-key-input"]`, optionally choose `[data-agent="model-select"]` or fill `[data-agent="custom-model-input"]`, and save with `[data-agent="byok-save"]`. Supported providers are OpenAI, Anthropic, Google (Gemini), and xAI (Grok). The desktop client stores keys in the device's local settings and forwards them per request through PromptDC's edge function to the selected provider.
- Settings > Shortcuts (`[data-agent="settings-shortcuts"]`) exposes every accelerator as `[data-agent="shortcut-setting"]`. Focus one and press a modified key combination; Escape/Delete/Backspace clears it. The defaults are `Cmd/Ctrl+Shift+U` for the panel and `Cmd/Ctrl+Shift+E` for selected text.

## Stable accessibility selectors

Repeated selectors identify a control family; combine them with the exposed accessible name/value to choose a particular member.

| Surface | Exact selectors |
| --- | --- |
| Review window | `[data-agent="profile-select"]`, `[data-agent="profile-search"]`, `[data-agent="profile-item"]`, `[data-agent="instruction-input"]`, `[data-agent="action-toggle"]`, `[data-agent="changes-view"]`, `[data-agent="edit-view"]`, `[data-agent="enhanced-result"]`, `[data-agent="email-subject-input"]`, `[data-agent="email-subject-copy"]`, `[data-agent="try-again"]`, `[data-agent="enhance"]`, `[data-agent="replace"]`, `[data-agent="copy"]`, `[data-agent="error-action"]`, `[data-agent="close"]` |
| Floating panel | `[data-agent="panel-pin"]`, `[data-agent="action-toggle"]`, `[data-agent="panel-hide"]`, `[data-agent="instruction-input"]`, `[data-agent="profile-select"]`, `[data-agent="profile-search"]`, `[data-agent="profile-item"]`, `[data-agent="text-input"]`, `[data-agent="changes-view"]`, `[data-agent="edit-view"]`, `[data-agent="enhance"]`, `[data-agent="copy"]`, `[data-agent="undo"]` |
| Sign-in | `[data-agent="sign-in"]`, `[data-agent="sign-in-apple"]`, `[data-agent="terms"]` |
| Settings navigation/links | `[data-agent="settings-general"]`, `[data-agent="settings-profiles"]`, `[data-agent="settings-app-defaults"]`, `[data-agent="settings-shortcuts"]`, `[data-agent="settings-tested-apps"]`, `[data-agent="logout"]`, `[data-agent="upgrade"]`, `[data-agent="open-accessibility-settings"]`, `[data-agent="install-update"]`, `[data-agent="tutorials"]`, `[data-agent="affiliate"]`, `[data-agent="report-issue"]`, `[data-agent="manage-subscription"]` |
| General settings | `[data-agent="appearance-setting"]`, `[data-agent="login-setting"]`, `[data-agent="dock-setting"]` (macOS), `[data-agent="popover-setting"]`, `[data-agent="action-default-setting"]`, `[data-agent="auto-enhance-setting"]` |
| BYOK | `[data-agent="api-key-info"]`, `[data-agent="provider-select"]`, `[data-agent="provider-item"]`, `[data-agent="api-key-input"]`, `[data-agent="api-key-reveal"]`, `[data-agent="model-select"]`, `[data-agent="model-item"]`, `[data-agent="custom-model-input"]`, `[data-agent="byok-save"]` |
| Profiles | `[data-agent="profile-select"]`, `[data-agent="profile-search"]`, `[data-agent="profile-item"]`, `[data-agent="new-profile"]`, `[data-agent="profile-name-input"]`, `[data-agent="profile-prompt-input"]`, `[data-agent="profile-create"]`, `[data-agent="profile-create-cancel"]`, `[data-agent="profile-reorder"]`, `[data-agent="profile-edit"]`, `[data-agent="profile-delete"]`, `[data-agent="profile-save"]`, `[data-agent="profile-edit-cancel"]`, `[data-agent="enhancement-mode-select"]`, `[data-agent="enhancement-mode-item"]`, `[data-agent="format-select"]`, `[data-agent="format-item"]`, `[data-agent="always-include-input"]` |
| App defaults/shortcuts | `[data-agent="refresh-apps"]`, `[data-agent="app-search"]`, `[data-agent="app-profile-select"]`, `[data-agent="app-profile-item"]`, `[data-agent="shortcut-setting"]` |
| Onboarding | `[data-agent="enable-accessibility"]`, `[data-agent="onboarding-step"]`, `[data-agent="onboarding-back"]`, `[data-agent="onboarding-next"]` |

## Existing programmatic entry points

These are an implementation inventory, not a supported external automation API.

### Protocol URLs

- `promptdc://auth?code=<authorization-code>` completes a pending PKCE OAuth flow. `&sb_flow_id=<flow-id>` is optional; accepted flow IDs match `[A-Za-z0-9_-]{8,64}`. Error callbacks may use `promptdc://auth?error_description=<message>` or `promptdc://auth?error=<message>` when no code is present.
- `promptdc://auth-success?state=<state>` only brings an already-visible Settings window forward. The current desktop source does not implement the relay polling/session handoff described by older comments; this URL does not sign in or enhance text.
- Other `promptdc://` hosts are logged and ignored. There are no profile/settings/enhancement deep links.

### Process flags

- `--promptdc-onboarding` forces onboarding to open.
- `--opened-at-login` marks a login-item launch and suppresses the once-per-version Settings window.
- `--promptdc-supabase-url=<url>`, `--promptdc-supabase-anon-key=<key>`, and `--promptdc-userdata=<path>` are internal `webPreferences.additionalArguments` injected by main into preload. They are not app-level user flags and do not trigger a surface or enhancement.

### Internal Electron bridge and IPC

`src/preload.js` exposes `window.promptdcDesktop` only inside context-isolated PromptDC renderers. Several main handlers additionally validate the sending BrowserWindow. External processes and accessibility agents cannot call these channels directly.

- Invoke channels: `get-app-version`, `open-external` (`http`/`https` only), `appearance:get`, `appearance:set`, `dock:get`, `dock:set`, `login-item:get`, `login-item:set`, `get-shortcuts`, `profile:get-active`, `apps:list`, `apps:recent`, `enhance-prefs:get`, `enhance-prefs:set`, `onboarding:complete`, `onboarding:permissions`, `onboarding:request-accessibility`, `onboarding:open-accessibility-settings`, `auth:get-session`, `auth:get-access-token`, `auth:set-code-verifier`, `auth:sign-out`, `popover:set-editable-focus`, `popover:reserve-menu-space`, `get-enhance-popover`, `get-auto-enhance-on-shortcut`, `get-action-mode-default`, `panel:get-always-on-top`, `panel:set-always-on-top`, `enhance`, `get-llm-settings`, and `set-llm-settings`.
- One-way renderer-to-main channels: `hide-panel`, `sync-shortcuts`, `shortcut-capture`, `sync-profile-cache`, `profile:set-active`, `profiles-updated`, `onboarding:ready`, `install-update`, `popover:replace`, `popover:clear-prompt-and-send`, `popover:copy`, `popover:retry`, `popover:start`, `popover:switch-profile`, `popover:enhance-action`, `popover:close`, `popover:action`, `popover:content-size`, `set-enhance-popover`, `set-auto-enhance-on-shortcut`, and `set-action-mode-default`.
- Main-to-renderer event channels: `active-profile-changed`, `profiles-updated`, `panel:shown`, `settings:navigate`, `session-updated`, `auth-event`, `update-available`, `update-downloaded`, `appearance:changed`, and `popover:state`.

There is no local HTTP listener. Network use is outbound to Supabase/auth, the PromptDC enhancement edge function, external web pages, the update service, and Aiola for diagnostics and optional usage analytics.

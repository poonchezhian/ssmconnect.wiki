# What's New

The full list with downloads and checksums is on the [Releases page](https://github.com/poonchezhian/ssmconnect/releases).

## 1.0.41
- **Accounts screen:** one collapsed line per sign-in; expand to see its organization accounts. Duplicate entries for the same sign-in or AWS account are merged.
- **Rescan finds new organizations:** a scan now looks for AWS accounts added under your sign-in and scans every organization, not only those with saved servers.
- **New buttons:** rounded, shaded buttons with hover and pressed states and small icons.
- **Hover notes** on Start, Stop, Restart and Add / change servers. A dimmed button explains why on hover.
- **Tighter screens:** full-width status pills, organization chips on the dashboard, local port on each card, and short help cards in the setup wizard.

## 1.0.40
- The build script no longer waits for a key press.
- Optional code-signing step in the build (used once a certificate is available).

## 1.0.39
- **Rename and remove accounts** from **AWS > Manage accounts**.
- A themed account switcher in the header.
- **Server types from AWS tags** (`Environment`, `Env`, `Stage`, `Tier`), with the name used only as a fallback.
- **Tunnel hardening:** local-only listeners, no start on a busy port.
- Organization grouping applies to accounts that were already discovered.

## 1.0.37 and earlier
- Account switcher showing one sign-in at a time.
- Add-account step built into the setup wizard.
- Multiple AWS accounts and organization grouping.

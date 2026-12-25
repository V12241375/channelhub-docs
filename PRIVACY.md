# Privacy Policy — ChannelHub

Last updated: 2026-12-25

ChannelHub is a local-only desktop application. It does not operate any
web servers accessible from the internet apart from the local dashboard
at 127.0.0.1, and it does not transmit user data to external services
beyond the official TikTok Display API calls initiated by the user.

## Data we access

When you connect a TikTok account through OAuth, ChannelHub requests
the following scopes:

- user.info.basic — public profile information (display name, open id).
- user.info.stats — public statistics (followers, likes, video count).

We do not request access to private messages, drafts, or any content
you have not made public on TikTok.

## Data we store

- OAuth access token and refresh token: encrypted with Windows DPAPI
  and stored in a local SQLite database on your computer
  (%APPDATA%\ChannelHub\channelhub.db).
- Channel metadata (id, niche, login, daily plan): plain text, local.
- Metric snapshots (followers, likes over time): plain text, local.

## Data we do NOT collect

- We do not run any analytics, telemetry, or crash reporting.
- We do not send your data to any third party.
- We do not log your activity to any external service.

## How to delete your data

To remove all data associated with a TikTok account, disconnect the
account in the dashboard (delete the connection row) and delete the
local SQLite database file. To revoke the OAuth grant entirely, visit
TikTok's "Apps and websites" settings and remove ChannelHub.

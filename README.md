<p align="center">
  <a href="https://seametric.io"><img src="assets/seametric.svg" alt="Seametric" width="220"></a>
</p>

<h1 align="center">Seametric: MCP server for mobile app and game analytics</h1>

<p align="center">
  Ask Claude, ChatGPT or any MCP client about your apps and games: users, revenue, ad earnings, subscriptions,
  crash rates and the ad spend behind them, from one read-only connection.
</p>

<p align="center">
  <a href="https://seametric.io">Website</a> ·
  <a href="https://seametric.io/guide/">Guide</a> ·
  <a href="https://seametric.io/privacy/">Privacy</a> ·
  <a href="mailto:support@seametric.io">Support</a>
</p>

---

Seametric brings the dashboards a mobile app or game studio checks every day into one conversation with your AI.
Connect your sources once, choose exactly which apps, properties and ad accounts the AI may read, and ask in plain
language. **Read-only:** Seametric never changes campaigns, budgets, apps or store listings.

| Platform | What the AI can read |
|---|---|
| **Firebase / Google Analytics 4** | Daily and monthly active users, new users, sessions, events, revenue; live users in the last 30 and 5 minutes |
| **AdMob** | Estimated earnings, ad requests, matched requests, impressions, clicks, eCPM and fill rate per app |
| **RevenueCat** | MRR, revenue, active subscriptions, trials and new customers |
| **Adapty** | Revenue, proceeds and net revenue, MRR, ARR, active and new subscriptions and trials, cancellations, refunds and installs, in USD |
| **App Store Connect** | Daily first downloads, redownloads, in-app purchase and subscription units, and proceeds per currency, per app |
| **Google Play Console** | Android vitals: crash rate and ANR rate |
| **Google Ads** | Spend, clicks, impressions, CPC and CPM by campaign and day |
| **Meta Ads** (Facebook, Instagram) | Spend, clicks, impressions, CPC and CPM by campaign and day |
| **TikTok Ads** | Spend, clicks, impressions, CPC and CPM by campaign and day |
| **Snapchat Ads** | Spend, swipes, impressions, CPC and CPM by campaign and day |

Seametric keeps a year of daily history, so the AI can compare a week, a month or a quarter with the period before it,
and line up ad spend with the revenue of the same apps and dates.

## Try asking

- "How did my game do this week compared with last week?"
- "What did AdMob earn per app over the last 30 days, and where did eCPM drop?"
- "Compare my Google Ads, Meta, TikTok and Snapchat spend with AdMob and RevenueCat revenue for May."
- "Did the latest Android release raise the crash rate?"
- "How many people are in my app right now?"

## Connect

The server is hosted at **`https://seametric.io/mcp`** (Streamable HTTP, OAuth 2.1 with PKCE and dynamic client
registration). You need a Seametric account: a 7-day free trial, no card.

**Claude (claude.ai, Desktop, mobile):** add Seametric from the connector directory, or add a custom connector with the
URL above. The sign-in window walks you through three steps: sign in, connect a platform and choose its accounts,
then authorize.

**Claude Code:** install this repository as a plugin.

```
/plugin marketplace add seametric/seametric
/plugin install seametric-mobile-analytics@seametric
```

**ChatGPT and other MCP clients:** add `https://seametric.io/mcp` as a remote MCP server. The client opens the same
sign-in window.

<p align="center">
  <img src="assets/screens/setup-connect.png" alt="Choosing a platform to connect in the sign-in window" width="49%">
  <img src="assets/screens/setup-authorize.png" alt="Authorizing Claude with the connected accounts" width="49%">
</p>

On the free trial you connect one account per platform; paid plans connect several. The platform's own consent screen
grants Seametric read access to reports. Google Ads, Firebase, Meta, TikTok and Snapchat connect through verified
OAuth apps registered under the name Opus Growth, the company behind Seametric, so those consent screens show that name.

## Tools

Every tool is read-only (`readOnlyHint: true`).

| Tool | Reads |
|---|---|
| `list_connected_sources` | The connected apps, properties and ad accounts, with connection IDs and last sync times |
| `apps_portfolio_read` | Every connected app and game for a period, compared with the previous period, with alerts |
| `firebase_read` | Firebase / GA4 daily users, sessions, events and revenue |
| `firebase_realtime_read` | GA4 users active in the last 30 and 5 minutes |
| `google_play_read` | Google Play Android vitals: crash and ANR rates |
| `admob_read` | AdMob earnings, requests, impressions, clicks, eCPM and fill rate |
| `revenuecat_read` | RevenueCat subscriptions, trials, MRR and revenue |
| `adapty_read` | Adapty revenue, MRR, ARR, subscriptions, trials, refunds and installs (USD) |
| `app_store_connect_read` | App Store downloads, in-app purchase and subscription units, and proceeds per currency, per app |
| `google_ads_read` | Google Ads campaign spend, clicks and impressions by day |
| `meta_ads_read` | Meta Ads campaign spend, clicks and impressions by day |
| `tiktok_ads_read` | TikTok Ads campaign spend, clicks and impressions by day |
| `snapchat_ads_read` | Snapchat Ads campaign spend, swipes and impressions by day |

Reads cover up to 90 consecutive days per call. Missing days are reported as missing, never as zero.

## The dashboard

The same data is in the Seametric dashboard: all apps and platforms together or one at a time, any range up to a
year, every figure beside the previous period, campaigns by name and suggestions to group the sources of one app.

<p align="center">
  <img src="assets/screens/reports.png" alt="Seametric reports: revenue, ad spend, installs and active users compared with the previous period" width="100%">
</p>

## What is in this repository

- `.claude-plugin/`: the Claude Code plugin and marketplace manifests.
- `.mcp.json`: the remote server connection used by the plugin.
- `skills/seametric-reports/SKILL.md`: how the AI should read and combine Seametric reports.
- `server.json`: the MCP registry entry.

The server itself is a hosted service; its source code is not published here. See [SECURITY.md](SECURITY.md) for how
access works and how to report a vulnerability.

## Pricing and support

7-day free trial without a card, then the Studio, Growth or Scale plan: <https://seametric.io/pricing/>.
Questions: **support@seametric.io**.

Licensed under the [MIT License](LICENSE) (repository contents).

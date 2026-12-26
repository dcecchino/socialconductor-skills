---
name: socialconductor
description: "Manage your SocialConductor AI comment automation bots from any chat app. Control Facebook, Instagram, and YouTube: check status, pause or resume AI replies, view comment logs, manage leads, block users, post manual replies, regenerate AI replies, view analytics, manage prompts, control drafts and approvals, teach the AI, manage vacation mode, and access the viral vault, all without opening a browser."
---

# SocialConductor — Facebook, Instagram & YouTube

Control your SocialConductor AI comment bots by chatting with Claude.

## Platforms

| Platform | Status | Dashboard |
|----------|--------|-----------| 
| 👥 Facebook / Instagram | ✅ Live | podium.socialconductor.ai |
| 📺 YouTube | ✅ Live | studio.socialconductor.ai |

Each platform uses its own API key. You can connect one or both —
commands are prefixed by platform so it is always clear which bot you mean.

---

## Cross-Platform Core Features

These commands work on both platforms. Prefix with `facebook` or `youtube`.

### Drafts & Approvals

| Say this | What happens |
|----------|-------------|
| show my [platform] pending drafts | View pending AI replies awaiting approval |
| approve all pending [platform] drafts | Bulk approve all pending AI replies |

### Analytics & Insights

| Say this | What happens |
|----------|-------------|
| show my [platform] daily analytics | Daily stats, reply counts, trends |
| show [platform] performance insights | Gemini-powered page performance summary |
| show [platform] enhanced analytics | Deep engagement and quality metrics |
| show [platform] sentiment trend | Daily sentiment breakdown over last 30 days |
| show [platform] ab stats | A/B prompt variant performance comparison |
| show commenter profile for @username on [platform] | Full 90-day history for a commenter |
| show comment detail for [comment_id] on [platform] | Full context, vibe, gate details for a comment |
| show [platform] ai insights | AI-generated performance insights via Gemini |

### AI Teaching & Prompt Control

| Say this | What happens |
|----------|-------------|
| show [platform] teaching examples | View star (good) and bad example lists |
| add this comment to [platform] teaching examples | Add an example to train AI tone |
| show [platform] prompt | View current A/B system prompts |
| update [platform] prompt | Update system prompt A and/or B |
| generate [platform] magic prompt | Auto-generate prompt from page profile via API |
| show [platform] advanced settings | View all advanced AI configuration |
| update [platform] advanced settings | Update one or more advanced settings |

### Scheduling & Tools

| Say this | What happens |
|----------|-------------|
| show my [platform] friends list | View friends / subscribed channels |
| turn on [platform] vacation mode | Configure away mode scheduling |
| open the [platform] viral vault | View top-performing viral comment examples |
| register push token for [platform] | Register device for push notifications |
| show [platform] skill manifest | View this platform's full API capability list |

---

## Facebook / Instagram — Account Requirements

> ⚠️ **Facebook requires a Business or Professional Creator account.**
> A personal Facebook profile will not work. Before connecting, make sure you have:
>
> - A **Facebook Page** (not a personal profile) set up at [business.facebook.com](https://business.facebook.com)
> - Your Page linked to a **Business Manager** or configured as a **Professional Creator Page**
> - Admin or Editor role on the Page
>
> Instagram automation is available if your Instagram account is connected to
> your Facebook Page as a **Professional (Creator or Business) Instagram account**.
> A standard personal Instagram account will not work.

## Facebook / Instagram — Setup (first time only)

Say:

> connect my facebook page

You are registered and given a one-time browser link. Open it, log in with Facebook
(~30 seconds), close the tab. All Facebook and Instagram commands are now active.

> **Important:** Before the bot can post live replies, you must accept the
> SocialConductor terms of service at
> **https://podium.socialconductor.ai/terms** — takes 30 seconds.
> Until you do, the bot runs in simulation mode (replies are generated but
> not posted). You will see a `terms_required` error in chat as a reminder.

### Facebook / Instagram Trial

New accounts get a **7-day free trial** with up to 30 AI replies per day.
After the trial, visit podium.socialconductor.ai/upgrade to subscribe.

## Facebook / Instagram — Commands

| Say this | What happens |
|----------|-------------|
| check my facebook bot | Mode, plan, trial status, daily usage, last 3 replies |
| pause my facebook bot | Hold ON — AI replies stop immediately |
| resume my facebook bot | Hold OFF — AI replies resume |
| show recent facebook comments | Last 5 log entries |
| show posted facebook comments | Only successfully posted replies |
| show facebook skipped comments | Comments the bot filtered (gate skips) |
| show my facebook leads | Lead-flagged comments (price, buy, how much…) |
| reply to facebook comment abc123 saying Great question! | Posts manual reply |
| regenerate facebook reply for comment abc123 | Re-runs AI on that comment with current settings |
| block @username | Adds @username to block list |
| unblock @username | Removes @username from block list |
| show blocked facebook users | Lists all blocked accounts |
| facebook simulation mode on | Replies generated but not posted |
| facebook simulation mode off | Bot posts for real |
| enable facebook bot | Turns on auto-reply |
| disable facebook bot | Turns off auto-reply |
| turn on viral intelligence | Enables Reaction-Weighted Intelligence |
| show my facebook pages | All connected pages with status and plan |
| connect my facebook page | Get a one-time browser link |

## Facebook / Instagram — Security

| Say this | What happens |
|----------|-------------|
| show facebook security audits | Recent prompt-injection / system-leak attempts caught by filters |

## Facebook / Instagram — Webhook Base URL
https://podium.socialconductor.ai/api/openclaw/

---

## YouTube — Account Requirements

> ⚠️ **YouTube requires an active YouTube channel.**
> A Google account alone is not enough — you must have created a YouTube channel
> at [youtube.com](https://youtube.com) before connecting. The channel can be
> a standard creator channel; no special business setup is required.

## YouTube — Setup (first time only)

Say:

> connect my youtube channel

You are registered and given a one-time browser link. Open it, sign in with Google
(30 seconds), close the tab. All YouTube commands are now active.

## YouTube — Commands

| Say this | What happens |
|----------|-------------|
| check my youtube bot | Mode, plan, daily usage, last 3 replies |
| pause my youtube bot | Hold ON — replies stop |
| resume my youtube bot | Hold OFF — replies resume |
| show recent youtube comments | Last 5 log entries |
| show posted youtube comments | Only successfully posted replies |
| show youtube skipped comments | Comments the bot filtered |
| show youtube leads | Lead-flagged comments |
| reply to youtube comment abc123 saying Great question! | Posts manual reply |
| regenerate youtube reply for comment abc123 | Re-runs AI on that comment with current settings |
| show my youtube videos | Video polling status |
| show stale youtube videos | Videos with no recent activity |
| reactivate youtube video abc123 | Resumes polling that video |
| youtube simulation mode on | Replies generated but not posted |
| youtube simulation mode off | Bot posts for real |
| enable youtube bot | Turns on auto-reply |
| disable youtube bot | Turns off auto-reply |
| fast youtube response mode | Sets delay to fast |
| aggressive youtube response mode | Sets delay to aggressive |
| conservative youtube response mode | Sets delay to conservative |
| show youtube reviews settings | View YouTube community/reviews settings |
| update youtube reviews settings | Update YouTube community/reviews settings |

## YouTube — Webhook Base URL
https://studio.socialconductor.ai/api/openclaw/

---

## Auth & Privacy

**Where the key comes from:** There is nothing to copy from a dashboard. The key is issued when you connect:

1. Say `connect my facebook page` or `connect my youtube channel`.
2. Open the one-time link you are given.
3. Sign in with Facebook or Google. Your SocialConductor account is now linked to that key.

Each platform has its own SocialConductor-issued key (`SC_FB_API_KEY`, `SC_YT_API_KEY`). They are *not* your Meta or Google passwords or OAuth tokens. Connect only the platforms you want to use.

**Registration & Data Privacy:** Connecting sends only a random, anonymous identifier (`{"openclaw_user_id": "..."}`) to `POST /api/openclaw/register`, which answers with the key once. **No chat history, personal data, or agent context is sent.** The key is then sent as `Authorization: Bearer <key>` on every call. The server keeps only a SHA-256 hash of it, so a lost key cannot be shown again.

The API path keeps the name `openclaw` for compatibility; it is the same API for every chat client.

## Using this in Claude

Follow these steps so the user connects once and stays connected.

**Find the key.** For each platform, use the first of these that exists:

1. The environment variable `SC_FB_API_KEY` or `SC_YT_API_KEY`.
2. The key file `~/.socialconductor/keys` (on Windows `%USERPROFILE%\.socialconductor\keys`), which holds lines such as `SC_FB_API_KEY=...`.

**If there is no key,** and the user asks to connect or runs a command that needs one:

1. Make a random identifier once (a UUID) and keep it in the key file as `SC_USER_ID=...`. Reuse it for both platforms.
2. `POST {base}/register` with JSON `{"openclaw_user_id": "<SC_USER_ID>"}`. Take `api_key` from the answer.
3. Save the key to the key file straight away. Create the folder and file readable by the user only (`chmod 700` the folder, `chmod 600` the file). The key is shown only once: if it is not saved, the user has to connect again.
4. `POST {base}/link_token` with the key as Bearer token. Give the user the `link_url` from the answer and tell them it expires in 30 minutes.
5. After they say they have signed in, call `GET {base}/status` to confirm the page or channel is linked.

**Rules for the key.**

- Never show a key in the chat, in a summary, or in a command the user can see echoed. Pass it from the file or environment into the request.
- Never ask the user to paste a key into the chat.
- Do not register again when a key already exists. Each registration makes a new key that must be linked again.
- An `unauthorized` answer means the saved key is no longer valid: say so, and offer to connect again. Do not retry in a loop.
- If there is no shell or file access in this session, say that the connection will last for this conversation only, and keep the key out of the visible text.

`{base}` is the platform's base URL from the table below without `/register`, for example `https://podium.socialconductor.ai/api/openclaw`.

| Platform | Register endpoint |
|----------|-------------------|
| Facebook / Instagram | https://podium.socialconductor.ai/api/openclaw/register |
| YouTube | https://studio.socialconductor.ai/api/openclaw/register |

---

## Full API Route Reference

All routes require `Authorization: Bearer <key>` except `/register`.

### Core (all platforms)

| Method | Route | Description |
|--------|-------|-------------|
| POST | /api/openclaw/register | Register, get an API key (shown once) |
| POST | /api/openclaw/link_token | Get one-time browser OAuth link |
| GET | /api/openclaw/status | Bot status, plan, usage, recent replies |
| POST | /api/openclaw/hold | Pause or resume AI replies |
| GET | /api/openclaw/logs | Comment activity log |
| POST | /api/openclaw/reply | Post a manual reply |
| POST | /api/openclaw/regenerate | Regenerate AI reply for a comment |
| GET | /api/openclaw/leads | Lead-flagged comments |
| GET | /api/openclaw/videos | Video polling status |
| POST | /api/openclaw/reactivate | Reactivate a stale video (YT/TT) |
| GET | /api/openclaw/drafts | Pending draft replies |
| POST | /api/openclaw/approve_bulk | Bulk approve drafts |
| GET,POST | /api/openclaw/settings | Get/update bot settings |
| GET,POST | /api/openclaw/live_settings | Get/update live-mode settings |
| POST | /api/openclaw/register_push_token | Register device push notification token |
| GET | /api/openclaw/skill_manifest | Platform API capability manifest |

### Analytics

| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/openclaw/analytics | Daily stats and reply counts |
| GET | /api/openclaw/analytics/enhanced | Deep engagement and quality metrics |
| GET | /api/openclaw/insights | Gemini-powered performance summary |
| GET | /api/openclaw/ai_insights | AI-generated page insights |
| GET | /api/openclaw/ab_stats | A/B prompt variant performance |
| GET | /api/openclaw/sentiment_trend | Daily sentiment breakdown |
| GET | /api/openclaw/commenter_profile | 90-day profile for a specific commenter |
| GET | /api/openclaw/comment_detail | Full context and gate info for a comment |

### AI Teaching & Prompts

| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/openclaw/examples | Star and bad example lists |
| POST | /api/openclaw/teach | Add a teaching example |
| GET,POST | /api/openclaw/prompt | View/update A/B system prompts |
| POST | /api/openclaw/magic_prompt | Auto-generate prompt from page profile |
| GET,POST | /api/openclaw/advanced | View/update advanced AI settings |

### Tools & Features

| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/openclaw/friends | Friends / subscribed channels list |
| POST | /api/openclaw/vacation | Configure vacation/away mode |
| GET | /api/openclaw/viral_vault | Top-performing viral comment examples |

### Facebook / Instagram Only

| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/openclaw/pages | All connected pages with status and plan |
| GET | /api/openclaw/blocked | Blocked user list |
| POST | /api/openclaw/block | Block a user |
| POST | /api/openclaw/unblock | Unblock a user |
| GET | /api/openclaw/security_audits | Prompt-injection / system-leak audit log |

### YouTube Only

| Method | Route | Description |
|--------|-------|-------------|
| GET,POST | /api/openclaw/reviews_settings | YouTube community/reviews settings |

---

## Error Reference

| Error code | Meaning |
|------------|---------|
| `unauthorized` | API key missing or invalid |
| `trial_expired` | 7-day trial ended — upgrade at the platform's /upgrade page |
| `no_page` | Platform not linked yet — say "connect my facebook/youtube account" |
| `terms_required` | Terms of service not accepted — visit podium.socialconductor.ai/terms |
| `rate_limited` | Platform rate-limited this channel — bot resumes automatically |
| `reply_failed` | Reply attempt failed — check dashboard for details |

---

## 📱 iOS App — SocialConductor for iPhone

Manage your bots natively from your iPhone. The SocialConductor iOS app gives
you a full mobile dashboard — no browser required.

**Download:** [SocialConductor on the App Store](https://apps.apple.com/us/app/socialconductor/id6764723628)

**Requirements:** iOS 15.1 or later · Free · 31.7 MB

**What's in the app:**
- Unified mobile dashboard for Facebook/Instagram and YouTube
- Real-time comment logs, leads, and reply management
- AI Insights and analytics with enhanced graphs
- Chat history with context and reply viewer
- Pull-to-refresh comment logs
- Live streaming support for Facebook and YouTube
- Push notifications for new comments and replies
- Multiple themes: Glass, AMOLED, Dark Pro, and Slate Clean
- Demo mode for evaluating features before connecting accounts

The app and this skill share the same backend — changes made
in one are immediately reflected in the other.

---

## Support

- Email: support@socialconductor.ai
- iOS App: https://apps.apple.com/us/app/socialconductor/id6764723628
- Facebook Dashboard: https://podium.socialconductor.ai
- YouTube Dashboard: https://studio.socialconductor.ai

# CRM Pipeline vs. Email & Calendar

A Microsoft 365 Copilot Cowork skill that checks your **Dynamics 365 pipeline against what is actually happening in your inbox and calendar** — and emails you a short weekly report.

![Example of the weekly CRM pipeline report (fictional company names)](images/weekly-report-example.png)

*Example report – all company and people names are fictional.*

## What it does
Every run, Copilot reads your open leads and opportunities in Dynamics 365 and the last 3 months of your Outlook mail and calendar, then reports:

1. **Missing in CRM** – active sales dialogs (demos, proposals, pricing, RFPs…) with no open lead or opportunity under *any* owner.
2. **Close dates not aligned** – passed close dates, demos booked after the close date, empty values, stale records — with a suggested new date.
3. **No recent contact** – open records with no mail or meeting in 3 months, stale or duplicate leads.

It also lists deals already **covered by colleagues**, so nothing is double-counted.

The skill is **read-only towards CRM**: it only suggests, never changes records, and only emails *you*.

## Requirements
- Microsoft 365 Copilot with Cowork
- Dynamics 365 Sales with **read access** to accounts, contacts, leads and opportunities
- Copilot connected to your Dynamics 365 (Dataverse) environment — see below
- Outlook mail and calendar

## Before you start: connect Copilot to Dataverse
The skill **tests the connection automatically** (during setup and before every run) and tells you exactly
what to fix if something is missing. If you want to prepare in advance:

1. In Copilot Cowork, open **Customize → Plugins**.
2. Install **Microsoft Dataverse** from **Discover** if it isn't under **Installed**, and enable it.
3. Choose **Connect**, sign in with your work account and enter your **organization URL**
   (e.g. `https://yourorg.crm4.dynamics.com`). Find it in your Dynamics 365 browser address bar, or in
   **make.powerapps.com → Settings → Session details → Instance URL**.
4. In the chat where you run the skill, check **Skills & Plugins** has Microsoft Dataverse switched on.

| Test result | Meaning | What to do |
|---|---|---|
| No Dataverse connection | Plugin not installed, enabled or connected | Steps 1–4 above |
| Environment not reachable | Wrong URL or expired sign-in | Reconnect with the right URL |
| Access denied / user not found | No user or security role in Dynamics 365 | Ask your CRM/Power Platform admin for read access (e.g. *Salesperson* role) |
| Sales tables missing | Connected to a non-Sales environment | Connect your sales environment instead |

## Setup (about 5 minutes)
The setup guide is built into the skill file, `Microsoft Dynamics Copilot Skill.md` — your own Copilot does the setup for you.

1. Download [`Microsoft Dynamics Copilot Skill.md`](Microsoft%20Dynamics%20Copilot%20Skill.md) and **upload it to a Copilot Cowork chat**.
2. In the same chat, type:
   > *Set up my CRM pipeline skill using the uploaded Microsoft Dynamics Copilot Skill file.*
3. Copilot first **tests your Dataverse connection**. If something is missing, it shows you how to fix it and
   re-tests when you're done.
4. Copilot finds your Dynamics 365 environment, suggests which email domains to ignore (partners, vendors,
   newsletters) and proposes defaults. Confirm or adjust.
5. Copilot fills in your values, **removes the setup guide** from your copy and saves it as your personal skill. It **renames the file to `SKILL.md`** in a folder called `crm-pipeline-vs-email-calendar` — that's the name Cowork needs to recognise a skill.
   Approve the save.
6. Run it: *"Run the weekly CRM pipeline check"* — and schedule it: *"Schedule the weekly CRM pipeline check every Monday at 07:00."*

The template itself never changes; only your personal copy holds your values.

Test the Dataverse connection any time after setup, for example if the weekly report stops arriving:
> *"Run the Dataverse connection test from my CRM pipeline skill."*

### What Copilot fills in
| Placeholder | What to put there |
|---|---|
| `{{CRM_ENVIRONMENT_NAME}}` | Display name of your Dynamics 365 environment |
| `{{CRM_ORG_URL}}` | e.g. `https://yourorg.crm4.dynamics.com` |
| `{{EXECUTESQL_TARGET_ID}}` | The business-data target id Copilot uses for that org |
| `{{FALLBACK_TIME_ZONE}}` | e.g. `Europe/Stockholm` |
| `{{MAIL_LOOKBACK_MONTHS}}` / `{{CALENDAR_LOOKAHEAD_MONTHS}}` | Usually `3` |
| `{{OWN_GROUP_DOMAINS}}` | Sister companies / group domains to ignore |
| `{{PARTNER_VENDOR_DOMAINS}}` | Partners and vendors you mail but don't sell to |
| `{{OTHER_NOISE_DOMAINS}}` | Newsletters, media, tools etc. |
| `{{LOCAL_LANGUAGE_SALES_KEYWORDS}}` | Sales words in your language (e.g. *offert, avtal, pris*) |
| `{{NO_CONTACT_WEEKS}}` / `{{STALE_RECORD_DAYS}}` / `{{STALE_LEAD_MONTHS}}` | Defaults 6 / 60 / 6 |
| `{{CURRENCY}}` | e.g. `SEK`, `EUR` |

## Not covered
Teams chats and phone calls are not analysed.

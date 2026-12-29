# Organic Traffic by Porter Metrics

Join what Google shows with what visitors do. Claude puts Search Console and Analytics side by side, explains drops and finds the pages worth improving first.

## What you can ask

- "Which SEO pages bring visitors that convert?"
- "Why did my organic traffic drop?"
- "Which queries are close to the first page?"
- "Which pages have clicks and no conversions?"
- "Create a monthly SEO report."
- "Connect my accounts."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `find-drop` and `page-opportunities`.
- **Skills:** google search console reporting, google search console audit, google search console page check, google analytics 4 reporting, google analytics 4 audit, google analytics 4 property setup and organic traffic analysis, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `page-performance-analyzer`, `seo-internal-links`, `seo-page-prioritization`, `serp-analysis`, `google-serp-scraper`, `seo-brief-writer`, `seo-topic-research`, `seo-copywriting`, `seo-external-links`, `website-scraper`, `website-seo-analyzer`, `ga4-ecommerce-dashboard`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Google Search Console API and the official Google Analytics APIs with the access you grant when you sign in. Google Business Profile works through the same server. Through it, Claude can:

- **Read** in Google Search Console, sites, search performance and the index status of a page; in Google Analytics 4, properties, audiences, settings and reports.
- **Create** in Google Analytics 4, audiences, custom dimensions, custom metrics, data streams, properties and Google Ads links.
- **Change** in Google Analytics 4, key events, data streams and properties.
- **Delete** in Google Search Console, a sitemap from Search Console, when you ask; in Google Analytics 4, key events, properties, Google Ads links and user access. Deleting cannot be undone.
- **Read and change** the other platforms of this server with the actions Porter has for them, such as creating, editing and deleting records.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-organic-traffic --marketplace portermetrics/claude-porter-organic-traffic-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the accounts you want to use.

Support: support@portermetrics.com

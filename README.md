# LYNK ANALYTICS for Claude

LYNK ANALYTICS is the website analytics platform of LYNK GROUP S.R.L. This plugin lets Claude read the data of the websites you see in your LYNK ANALYTICS dashboard and explain it correctly: visits and visitors, pages, traffic sources and campaigns, devices and locations, goals and conversions, funnels, real-time activity, recent visits and click and scroll heatmaps. It is read-only.

It works in Claude (web, desktop and mobile), in Cowork and in Claude Code.

## What it contains

- **Connector**: the LYNK ANALYTICS MCP server, `https://mcp.analytics.lynk.group/mcp`, the same server as the LYNK ANALYTICS connector in the Claude directory.
- **Skill `website-analytics`**: how to choose the website and the period, and how to read the figures (visits without consent, traffic channels, heatmap statuses, recent data).
- **Skill `monthly-summary`**: a summary of one month of a website, compared with the previous month. In Claude Code it is also the command `/lynk-analytics:monthly-summary`.
- **Skill `page-review`**: a review of one page, with its pageviews, entries, exits, clicks and scrolling.

The plugin contains instructions (Markdown), its manifest and the server address (JSON) and an icon (PNG). It runs no scripts and installs no packages.

## Requirements

A LYNK ANALYTICS account, provided by LYNK GROUP to its customers. Each person signs in with their own credentials and sees only the websites assigned to them.

## Use it

Add the plugin from the plugin directory of Claude, then connect LYNK ANALYTICS and sign in with your LYNK ANALYTICS account. Then ask, for example:

- "How many visits did my website have in the last 30 days, and where did they come from?"
- "Write the summary of last month for my website."
- "How is the contact page doing? Where do visitors click on it?"

## Data

When you ask a question, Claude sends the parameters of each request (website, period, page path, breakdown) to `mcp.analytics.lynk.group` with your sign-in, and the results enter your conversation with Claude. The plugin itself sends, fetches and stores nothing else. What LYNK GROUP processes is described in the [privacy policy](https://analytics.lynk.group/legal/mcp/privacy.html); use is subject to the [terms of service](https://analytics.lynk.group/legal/mcp/terms.html).

## Support

[Guide and support](https://analytics.lynk.group/legal/mcp/support.html), or write to help@lynk.group. Security issues: see [SECURITY.md](SECURITY.md).

## Italiano

LYNK ANALYTICS è la piattaforma di analisi dei siti web di LYNK GROUP S.R.L. Questo plugin fa leggere a Claude i dati dei siti che vedi nella tua dashboard di LYNK ANALYTICS e li fa spiegare nel modo giusto: visite, pagine, provenienza e campagne, obiettivi, funnel, tempo reale, visite recenti e heatmap. È di sola lettura e funziona in Claude, in Cowork e in Claude Code. Contiene il connettore di LYNK ANALYTICS e tre skill: analisi dei dati, riepilogo di un mese (in Claude Code anche come comando `/lynk-analytics:monthly-summary`) e analisi di una pagina. Serve un'utenza di LYNK ANALYTICS. Supporto: help@lynk.group.

## License

[MIT](LICENSE). The LYNK ANALYTICS and LYNK GROUP names and logos, including the icon in `.claude-plugin/icon.png`, are trademarks of LYNK GROUP S.R.L.; the license does not grant rights to them.

LYNK GROUP S.R.L. - https://lynk.group/

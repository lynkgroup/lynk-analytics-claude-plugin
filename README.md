# LYNK ANALYTICS for Claude

Read and explain the analytics of the websites in your LYNK ANALYTICS dashboard: visits, pages, traffic sources, goals, funnels, real-time activity and heatmaps. Read-only. Works in Claude, Cowork and Claude Code.

## Contents

- Connector to the LYNK ANALYTICS MCP server, `https://mcp.analytics.lynk.group/mcp`.
- Skills: `website-analytics` (reading the figures correctly), `monthly-summary` (one month compared with the previous one) and `page-review` (one page: views, exits, clicks, scrolling).

No scripts, no packages.

## Use

You need a LYNK ANALYTICS account from LYNK GROUP. Add the plugin from the Claude directory, connect LYNK ANALYTICS and sign in. In Claude Code you can also run:

```
/plugin install lynk-analytics --marketplace lynkgroup/lynk-analytics-claude-plugin
```

Then ask, for example, "Where did my website's visitors come from last month?" or "Write last month's summary for my website".

## Data

Claude sends the parameters of each request (website, period, page) to `mcp.analytics.lynk.group` with your sign-in, and the results enter your conversation. The plugin stores nothing. See the [privacy policy](https://analytics.lynk.group/legal/mcp/privacy.html) and the [terms](https://analytics.lynk.group/legal/mcp/terms.html).

## Support

help@lynk.group, [guide](https://analytics.lynk.group/legal/mcp/support.html), [security](SECURITY.md).

## Italiano

Fa leggere e spiegare a Claude i dati dei siti della tua dashboard di LYNK ANALYTICS, in sola lettura. Serve un'utenza di LYNK ANALYTICS. Supporto: help@lynk.group.

## License

[MIT](LICENSE). The LYNK ANALYTICS and LYNK GROUP names and logos, including the plugin icon, are trademarks of LYNK GROUP S.R.L. and are not licensed.

LYNK GROUP S.R.L. - https://lynk.group/

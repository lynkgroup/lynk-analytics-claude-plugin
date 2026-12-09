---
name: monthly-summary
description: Write a summary of one month of a website in LYNK ANALYTICS, with visits and the change from the previous month, traffic sources by channel, top pages, goals, funnels and the heatmap of the most clicked page. Use when the user asks for a monthly summary or report of a website in LYNK ANALYTICS, or how such a website did in a given month. It takes the website and the month as arguments.
---

# Monthly summary of a website

Before the first call, load the `website-analytics` skill of this plugin and follow it for how to read every figure.

## Website and month

- Call `get_site` first. Read the creation day of the site (`created_at`, in the site's time zone).
- Use the month the user names, from its first day to its last day as `start_date` and `end_date`, never together with `period`. For the month in progress, end on today and say that the summary covers the days up to today. Without a month, use the last complete month.
- If the site was created during the month, say from which date it has data. If it was created during the previous month, say that the comparison is with a partial month.

## Calls

1. `get_analytics`, `view: overview`, `dimension: none`, `compare: previous`: visits, unique visitors, pageviews, bounce rate, average visit duration and conversions, their change in `comparison`, and from `series` the busiest and the quietest day (a day missing from `series` had no visits). If `comparison.status` is `pending`, repeat the call; if it is `unavailable`, give its reason; if `rules_changed` is true, say which counts are not comparable and why.
2. Traffic sources: `view: sources` with `search_engine`, `social_network` and `referrer_host`; the remaining visits are direct or internal. Add `campaign_name` only to name the campaigns, never to add them to the channels.
3. `view: pages`, `dimension: page_path`: the five most viewed pages.
4. `view: goals`: conversions of each goal, with its name from `get_site`.
5. For each enabled funnel in `get_site`: `get_funnel_results` for the month, and the step with the largest drop-off, named from the funnel steps in `get_site`.
6. `get_heatmap` without `path` for the month; for the most clicked page, `get_heatmap` with that `path`: the three most clicked elements and the share of page views that reaches half of the page (band `start` 500).

Make every call, the heatmap included. When a section has no data, keep its heading and say so in one line.

## Output

Use exactly these sections, in this order, and no others. Keep each section short:

1. **In short**: three sentences with the most important changes from the previous month.
2. **Visits**: a table with this month, the previous month and the change, in percent or in points as `change_unit` says.
3. **Sources**: search engines, social networks, other websites, direct or internal, with their share of visits; campaigns apart.
4. **Pages**: the five most viewed pages with pageviews.
5. **Goals and funnels**: conversions per goal; for each funnel, sessions started and completed and the step where most visitors leave.
6. **Heatmap**: the page, the most clicked elements and how far visitors scroll.

Do not guess causes the data does not show. The PDF report of the month, when it exists, is in the LYNK ANALYTICS dashboard (`list_reports` lists the reports).

LYNK GROUP S.R.L. - https://lynk.group/

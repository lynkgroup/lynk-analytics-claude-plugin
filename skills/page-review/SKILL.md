---
name: page-review
description: Review one page of a website in LYNK ANALYTICS, with its pageviews, entries and exits, the elements visitors click and how far they scroll, on phone, tablet and desktop. Use when the user asks how a specific page of a website in LYNK ANALYTICS is doing, where visitors click on it, or why they leave it.
---

# Review of one page

Before the first call, load the `website-analytics` skill of this plugin and follow it for how to read every figure.

## Page and period

- If the user gives a full address, use only its path: no domain, query string or fragment.
- `get_heatmap` without `path` lists the measured pages: use it to find the exact path when the user describes the page in words. If several paths fit, ask.
- Without a period from the user, use the last 30 days.

## Calls

1. `get_analytics`, `view: pages`, `dimension: page_path`, `limit: 100` (then `next_cursor` until the page appears): the row of the page, with pageviews, unique pageviews, entries, exits, exit rate, time on page and bounce rate. Compare its pageviews with the most viewed pages of the site.
2. `get_heatmap` with `path`, first without `layout`, then for `phone` and `desktop` when both have data:
   - the most clicked elements, with their share of the page's clicks and their average height on the page;
   - from the scroll bands, the share of page views that reaches 25%, 50%, 75% and 95% of the page (band `start` 250, 500, 750 and 950), and the median page height.

LYNK ANALYTICS does not split traffic sources by page: do not attribute sources to a single page.

## Output

1. **The page**: path, period, pageviews, entries, exits, time on page.
2. **Clicks**: the most clicked elements, per layout when they differ.
3. **Scrolling**: how far visitors scroll, per layout when it differs.
4. **Observations**: at most three, each tied to a figure above, for example an element placed where few visitors scroll, or many clicks on an element that is not a link.

Do not guess causes the data does not show.

LYNK GROUP S.R.L. - https://lynk.group/

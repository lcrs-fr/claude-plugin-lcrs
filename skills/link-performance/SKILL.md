---
name: link-performance
description: Report how lcrs.fr short links perform, from their click statistics (clicks over a period, top countries, referrers and devices, comparisons between links, tags or campaigns). Use when the user asks about clicks or results, for example "combien de clics sur mon lien", "quels liens marchent le mieux ce mois-ci", "compare les canaux de la campagne", "d'où viennent les visites".
---

# Link performance with lcrs.fr

Answer questions about clicks with `get_link_stats`, the only source of click figures.

## Steps

1. Identify the links. The `links` argument accepts link ids (`lnk_…`), full short URLs or slugs.
   When the user describes links instead ("the newsletter links"), find them first with
   `search_links` (by `query`, `tags` or `destination`). Omit `links` for the whole workspace.
2. Pick the period: `24h`, `7d`, `30d`, `90d` or `12m`, or `from` and `to` (dates in Paris time).
   Default to `30d` when the user gives none.
3. For one overview, call `get_link_stats` without `group_by`: it returns the total, the series by
   day (by hour for `24h`) and the top countries, referrers and devices.
4. To compare, use `group_by`: `link` to rank links, `tag:<key>` to compare tag values (for
   example `tag:channel` for the channels of a campaign), `country`, `device`, `referrer`, or
   `destination` for one link with routing rules.
5. Answer with the figures first, then one or two observations drawn from them. Mention the
   period and that bot clicks are excluded.

## Pitfalls

- Clicks are counted in Paris time; say so when the user is in another time zone.
- Bot clicks are left out of the totals; the result gives their number separately.
- On the Free plan, the result is `plan_limited`: lifetime totals per link, no period, no
  breakdown. Present those totals and say that daily, country, referrer and device statistics
  need the Starter plan.
- A period older than the plan's history fails with `period_out_of_history`: offer the longest
  period the plan allows (Starter: 365 days).
- `sort`, `page` and `per_page` only work with `group_by`.
- Do not compute statistics from `click_count` in `search_links` results when a period is asked:
  `click_count` is a lifetime total.

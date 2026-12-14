---
name: campaign-links
description: Create the short links of a marketing campaign with lcrs.fr, one per channel, with consistent UTM parameters and tags and no duplicates. Use when the user asks for campaign links, tracking links or UTM links, for example "prépare les liens de ma campagne", "crée les liens courts de la newsletter", "un lien par réseau social avec les UTM", "raccourcis ces adresses pour la campagne de printemps".
---

# Campaign links with lcrs.fr

Create one short link per channel of a campaign through the lcrs.fr MCP server.

## Steps

1. Collect the destination URL, the campaign name and the channels (for example Instagram,
   newsletter, LinkedIn). Ask only for what is missing; do not ask for a slug, a domain or tags the
   user did not mention.
2. If the user names a domain, call `list_domains` and use a domain whose status is `active`.
   Without a domain, leave `domain` out: the workspace default applies.
3. Before inventing tag keys, call `list_tags` and reuse the keys already in the workspace (for
   example `campaign`, `channel`). Put the campaign in a tag, such as `{"campaign": "spring-2027"}`.
4. Build the UTM parameters in the `utm` object, never by hand in `destination_url`:
   `source` is the platform (`instagram`, `newsletter`, `linkedin`), `medium` the kind of channel
   (`social`, `email`, `cpc`), `campaign` the same value for every link of the campaign. Use
   lowercase values with hyphens.
5. Create the links in one call to `create_links` (up to 100 items). Use `create_link` for a single
   link.
6. Report the short links in a table: channel, short URL, status. Say which links are `checking`:
   they redirect once the analysis of their destination is done. Stay on the campaign: do not
   list or comment on the workspace's other links.

## Pitfalls

- Repeating the same request within 30 days returns the links already created instead of
  duplicates. To create a second, distinct set on purpose, give each item a new `dedupe_key`.
- In a batch, an invalid item does not stop the others: read `results[]` and report each refused
  item with its error message (for example a slug already taken), then offer a fix.
- A custom `slug` must be 3 to 64 letters, digits, hyphens or underscores. If the API answers
  `slug_taken`, propose the suggestion it returns.
- Never put personal data (names, email addresses) in titles, tags or UTM values.
- The Free plan limits the number of links created per month; on `quota_exceeded`, say so and
  stop.
- With a read-only connection, creation fails with `insufficient_scope`: tell the user to
  reconnect lcrs.fr with read and write access.

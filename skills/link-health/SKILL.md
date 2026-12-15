---
name: link-health
description: Check the health of lcrs.fr short links (destinations that no longer respond, links under review, links still being checked, expired or disabled links). Use when the user asks whether links still work, for example "est-ce que mes liens fonctionnent", "quels liens sont cassés", "vérifie les destinations de la campagne", "pourquoi ce lien ne redirige pas".
---

# Link health with lcrs.fr

Find the links that do not take visitors where they should, and explain why.

## Steps

1. For the whole workspace, call `search_links` with `destination_status: "error"`, then
   `"unstable"`, to list destinations that fail or fail intermittently. Add `status` filters for
   links that do not redirect: `under_review`, `checking`, `disabled`, `expired`.
2. For one link, call `get_link` with its id, short URL or slug: it gives the status, the
   destination health and the routing rules.
3. Report each problem with the short URL, the destination and the reason, in plain words:
   - `checking`: the destination is being analysed; the link redirects once the analysis is done;
   - `under_review`: redirection is suspended while the lcrs.fr team reviews the link;
   - destination `error`: the destination page does not respond or answers with an error;
   - `unverifiable`: the destination cannot be checked (for example it blocks robots); this is not
     a failure;
   - `disabled` or `expired`: the link was turned off or reached its expiry date.
4. Offer the fix that fits: a new destination with `update_link`, or a new expiry date. Change
   nothing without the user's agreement.

## Pitfalls

- Destination health comes from periodic checks; a page fixed a few minutes ago can still show
  `error` until the next check.
- A link `under_review` cannot be re-enabled from the conversation; point the user to the lcrs.fr dashboard.
- Updating a destination resets its health to `pending` until the next check.
- `update_link` and `delete_link` change live links: confirm with the user first, and never
  delete a link to "fix" it.

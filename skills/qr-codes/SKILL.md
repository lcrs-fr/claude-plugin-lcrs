---
name: qr-codes
description: Produce QR codes for lcrs.fr short links, in PNG or SVG, standard or in the workspace's brand style, for posters, flyers or packaging. Use when the user asks for a QR code, for example "fais-moi un QR code pour l'affiche", "QR code du lien du menu en SVG", "un QR code à nos couleurs pour l'impression".
---

# QR codes with lcrs.fr

Generate QR codes with `get_qr_code`. A QR code always points to the short link, so every scan
counts as a click and the destination can change later without reprinting.

## Steps

1. Find the link: `get_qr_code` accepts its id, short URL or slug. When the link does not exist
   yet, create it first (see the campaign-links skill, or `create_link`).
2. Choose the format: `svg` for print (it scales without loss), `png` for screens and documents;
   with PNG, `size` sets the side in pixels (256, 512, 1024 or 2048).
3. Choose the style: `standard`, or `brand` for the workspace's colours and logo.
4. Give the user the QR code and remind them that each scan goes through the short link.

## Pitfalls

- The brand style needs a paid plan and a style set in the lcrs.fr dashboard. When it is not
  available, the result says `brand_unavailable` and returns the standard QR code: say so, and
  point to the dashboard to set up the style.
- For print, recommend SVG or a PNG of at least 1024 pixels, and a test scan before printing.
- A QR code of a link that is disabled, expired or under review leads nowhere useful: check the
  link's status with `get_link` before producing a code meant for print.

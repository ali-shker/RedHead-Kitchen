# Redhead Kitchen — website

Website for **Redhead Kitchen**, a Josper smoked-beef cloud kitchen. Open 24/7.

- Menu with photos and prices (smoked specialties, raw cuts, featured Wagyu)
- Chef's specials: exclusive / limited items, plus a "want something not listed?" request form
- Online ordering: the order is sent on WhatsApp to +961 79 116 134
- Bulk orders for restaurants and caterers, sent on WhatsApp as a quote request
- The owner edits the menu in a Google Sheet, with no code changes needed

## Files

- `index.html` — the whole site (HTML, CSS and JavaScript)
- `assets/` — logo, background textures and food photos
- `menu-template.csv` — starting menu to import into Google Sheets

## Owner guide: edit the menu from a Google Sheet

### One-time setup (10 minutes)

1. Open Google Sheets → **File → Import → Upload** → choose `menu-template.csv` → **Replace spreadsheet**.
2. **File → Share → Publish to web**. Pick the sheet, choose **Comma-separated values (.csv)**, click **Publish**, and copy the link.
3. In `index.html`, find `var SHEET_CSV_URL = '';` near the bottom and paste the link between the quotes.
4. Upload the changed `index.html` to GitHub. Netlify updates the site in about a minute.

From then on, the owner only edits the sheet. The site reads it every time a customer opens the page
(Google can take a few minutes to publish a change).

### The columns

| Column | What to write |
|---|---|
| `id` | Short unique code, no spaces: `brisket`, `tbone-45` |
| `section` | `smoked`, `raw` or `special` (special = Chef's Specials section) |
| `name` | Name shown on the card |
| `order_name` | Full name used in the WhatsApp order (optional) |
| `description` | One short line |
| `price` | Number only: `85` |
| `unit` | `kg` or `piece` |
| `step` | Amount added per tap of +: `0.5` = 500 g, `0.35` = 350 g, `1` = 1 piece |
| `photo` | `assets/brisket.jpg`, or an image link starting with `https://` |
| `tag` | Small orange label on the photo, e.g. `SIGNATURE`, `LIMITED` (optional) |
| `featured` | `yes` makes a big wide card (like the Wagyu) |
| `available` | `yes` = on sale, `sold out` = shown greyed out, `no` = hidden |

**Add an item:** add a row. **Remove an item:** set `available` to `no` or delete the row.
**Change a price:** edit the `price` cell. **Add a chef's special:** add a row with `section` = `special`.

If the sheet can't be read, the site falls back to the menu built into `index.html`
and tells customers that prices are confirmed on WhatsApp.

## Run it

Open `index.html` in any browser. There is no build step.

> Note: some food photos were taken from the web. Replace them with your own
> photos (or licensed ones) before making the site public.

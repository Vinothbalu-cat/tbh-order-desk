# The Bear House Order Desk

| File | Use |
|---|---|
| index.html | The website |
| products.js | Products, MRP and stock |
| images.js | Product photo links from thebearhouse.com |
| rishiab.js | Styles and size-wise units of the Rishiab tab |
| config.js | Your Google Apps Script URL goes here |
| Code.gs | Kept out of this public repository because it holds the Sheet ID |
| refresh.html | Makes a new products.js from the Unicommerce CSV. Works offline too |

## Setup of the Google Sheet

1. Open ORDER_SHEET > Extensions > Apps Script. Delete what is there and paste all of `Code.gs`. Save.
2. Choose `setup` in the function list, press Run and allow access. The tabs ORDERS and ORDER_SUMMARY appear.
3. Deploy > New deployment > Web app. Execute as: Me. Who has access: Anyone. Deploy, then copy the URL ending in `/exec`.
4. Edit `config.js` here and paste the URL between the quotes. Commit.
5. Place a 1-unit test order, then set it to CANCELLED in ORDER_SUMMARY.

If "Anyone" is not offered, your Google Workspace admin has blocked it. Ask the admin to allow it.

## Daily stock refresh
Open `refresh.html` on your PC, choose the new Inventory Snapshot CSV, download `products.js`, and upload it to GitHub over the old one.

## Order status (ORDER_SUMMARY tab)
- **NEW**: units are held, so nobody else can order them.
- **DONE**: set this after the order is in Unicommerce. Units stay held until the next stock refresh.
- **CANCELLED**: units go back on sale.

## Rishiab tab
Direct link: https://vinothbalu-cat.github.io/tbh-order-desk/#rishiab

- The styles come from `rishiab.js`. Every style in that list shows in the tab, even the categories left out of the main shop.
- When you refresh stock, the tab keeps the same styles and takes the new units from the CSV.

## Products left out
`refresh.html` leaves these out each time you make a new products.js:
- Shoes, sandals, sliders, night suits, kurtas, boxers, briefs and trunks
- Accessories with an offer price below Rs 900
- T-shirts with an offer price below Rs 600

To change this, edit `HIDE`, `MIN_ACCESSORY` and `MIN_TSHIRT` near the top of the script in `refresh.html`.

## Changing the discount
Change `OFF=60` in `index.html` and `DISCOUNT = 60` in `Code.gs`. Then Deploy > Manage deployments > Edit > New version.

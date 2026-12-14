# Raees Fragrance admin (no database)

Two files, nothing else:

- `index.html`: the admin app
- `data.json`: all the data (products, stock, orders, customers, wholesale inquiries, settings)

## Deploy on Vercel

1. Put both files in a GitHub repository (or drag the folder onto vercel.com/new).
2. Import it in Vercel with Framework preset **Other** and no build command. Deploy.

## How saving works

There is no database. When the page opens it reads `data.json`. Everything you add, edit or delete
lives in that browser tab until you click **Download data.json** in the sidebar.
To keep the changes, replace `data.json` in the repository with the downloaded file and push
(Vercel redeploys automatically). Use **Open a data.json** to load a file you downloaded earlier.

If you close or refresh the tab without downloading, your changes are lost (the browser warns you first).

## Notes

- Anyone with the link can open the site and read `data.json`. Keep the link private, or turn on
  Vercel's password or deployment protection in the project settings.
- Records with `"sample":1` are made-up examples; edit or delete them freely.
- This app does not change the live Shopify store.

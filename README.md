# StockSense v2

Offline-first store manager for sari-sari stores (PWA). No build step, no backend, no dependencies.
All data stays on the phone in IndexedDB. Works with no signal.

## What it does
- **Stock**: items, alert levels, barcode scan (camera or USB/Bluetooth scanner), expiry dates, quick-sell favorites
- **Tingi / bulk**: buy by box or pack, sell by piece. Cost per piece is computed from the bulk cost. Bundles ("3 for ₱50")
- **Utang**: customers, charge a sale to utang, payments, old-notebook balances, credit limits, SMS reminders
- **E-load / GCash / bills**: load and e-wallet floats, cash-in, cash-out, bills, top-ups with discount, balance adjustments
- **Profit**: daily revenue, cost of goods, gross profit, service profit, expenses, losses, net profit and margins
- **Cash count**: expected cash in the drawer vs the cash you counted (over/short history)
- **Shopping list**: low and out-of-stock items with suggested quantities from recent sales; share or print
- **Losses and own use**: expired, damaged, own use, lost; removed from stock and counted against profit
- **Best sellers, slow movers, low-margin items**, price/cost history with a suggested new price when cost goes up
- **Capital**: stock + cash + wallets + utang owed to you
- **Languages**: English, Tagalog, Bisaya (main screens)
- **PIN lock + helper mode**: the helper can sell and do load/GCash, but cannot see costs, profit, reports or settings
- **Backup**: share a backup file through Messenger/Viber/email/Drive, restore it, export sales CSV

## Run it
Service workers need HTTPS or localhost.

    cd stocksense
    python3 -m http.server 8080
    # open http://localhost:8080

On a phone: host the folder on any static host (GitHub Pages, Netlify, Cloudflare Pages), open it once online,
then "Add to Home Screen". Open it online once after each update so the new version is cached.

## Notes
- Data is per device and browser. Back up weekly (the app reminds you).
- The PIN is a privacy lock, not encryption. Anyone with the phone unlocked in a browser could still reach the data.
- Camera scanning needs the browser's BarcodeDetector (Chrome/Edge on Android and desktop). Not on iPhone Safari; use a hardware scanner or type codes.
- Notifications fire while the app is open or recently used. True background push needs a server.
- Not included: syncing between phones (needs a backend such as Supabase).

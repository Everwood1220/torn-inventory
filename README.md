# Torn Item Seller

A single-file inventory and item market pricing tool for [Torn City](https://www.torn.com). Compare your items against live Item Market listings and Torn City shop payouts, all in one page.

**Open it:** https://everwood1220.github.io/torn-item-seller/

## What it does
- Lists your inventory with Torn market value, live lowest Item Market price, listing count, total value, and price age.
- Compares Torn City shop sell prices (`value.shops`) against your net Item Market payout after Torn's 5% sales fee, highlighting rows in green with a **Shop** badge and linking straight to the exact city shop when the shop pays at least as much.
- Click any weapon (`Primary`, `Secondary`, `Melee`) or armor (`Defensive`) row to expand a submenu showing each individual piece's Damage, Accuracy, Armor, Quality %, rarity badge, and bonuses.
- One-click **Copy** puts the lowest market price minus your undercut setting (default `$1`) on your clipboard, plus quick links to **View market**, **Add listing**, and **Bazaar add**.
- Tracks your active Item Market listings and flags any priced above the current lowest listing.
- Filter by search, category, and equipped/faction/untradable items, with a live summary showing different items, total item quantity, and total value.

## Your API key is safe
- Use a **Limited Access** key (Torn → Settings → API Keys).
- Your key is saved only in **your own browser** (`localStorage`) and sent only to `api.torn.com`. There is no server, no tracking, and no outside scripts.
- Settings has **Delete key** and **Erase everything** to wipe all saved data from your browser.
- All the code is in `index.html` in this repo, so anyone can inspect it.

### Torn API Key Usage

| Data Storage | Data Sharing | Purpose of Use | Key Access Level | Key Storage |
| --- | --- | --- | --- | --- |
| Local browser only (`localStorage`) | None (never shared) | Inventory pricing, city shop comparison, weapon/armor stats, and listing checks | Limited Access | Local browser only (`localStorage`) |

## Feedback
Made by **Everwood [62912]**. Found a problem or have an idea? [Send me a message in Torn](https://www.torn.com/messages.php#/p=compose&XID=62912).

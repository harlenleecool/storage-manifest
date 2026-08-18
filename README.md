# Manifest

A storage inventory for 27-gallon bins. Single HTML file, no build step, no server.

**Live:** https://harlenleecool.github.io/manifest/

## What it does

- Bins with a number, name, location, fill level, and sealed/open state
- Items with category, quantity, notes, and cross-cutting flags (fragile, heavy, climate-sensitive, need soon)
- Move an item between bins, take an item out of storage, or put it back — all logged with a date
- Search across item names, notes, categories, and bin numbers
- Printable bin labels (2 per page) with the number, categories, and contents list
- Syncs to a JSON file in a private GitHub repo, so the inventory follows you between devices
- Export a `.json` backup or a `.csv` spreadsheet; import a backup to restore

## How the data works

The browser is the working copy — every change saves instantly to `localStorage`, so the app
works with no signal in a storage unit. When it can reach the network, it commits the whole
inventory to a JSON file in a repo. Every commit is a restore point.

### Setting up sync

1. Make a **private** repo for the data, e.g. `manifest-data`. Leave it empty.
   Keep it private: a public one publishes a list of everything you own and where it's stored.
2. GitHub → Settings → Developer settings → **Personal access tokens → Fine-grained tokens** → Generate new.
   - Repository access: **only** `manifest-data`
   - Permissions → Repository permissions → **Contents: Read and write**
   - Set an expiry date, and diarise renewing it
3. In the app, open **Sync & backup**, fill in username, repo, branch (`main`),
   path (`inventory.json`), and paste the token. Press **Connect**.
4. On a second device, do the same. It pulls the existing file instead of overwriting it.

The token is stored in that browser only. It is never written into the inventory file or the
exported backup. Never paste it into the page source — that commits it publicly and GitHub
will revoke it.

### If two devices disagree

The app compares timestamps. If both changed since the last sync it stops and says so rather
than picking a winner — resolve it with **Load from GitHub** or **Save to GitHub now**.

## Running it locally

Open `index.html` in a browser. That's it.

## Notes

- Bins are numbered, not categorized — one bin usually holds more than one category, and
  numbering means you never have to renumber when the contents change.
- Fragile / heavy / climate-sensitive / need-soon are flags rather than categories, because
  they cut across every category.
- "Take out of storage" keeps the record and logs where the item went. Delete is separate.

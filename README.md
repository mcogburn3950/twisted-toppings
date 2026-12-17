# Twisted Toppings website

One page that works on phones and computers. Everything a customer reads on it (menu, prices, hours, specials, photos, closures, links, headings) comes from a Google Sheet, so the owner never has to touch this code. Changes in the sheet show up on the site within a few seconds.

## What's in this folder

```
index.html             the whole site (design and code; no menu or business info is typed into it)
images/                photos, logo and icons the site uses
manifest.webmanifest   tells phones which icon to use when the site is saved to the home screen
README.md              this guide
```

## How it fits together

```
Google Sheet  ──(read by the page each time someone visits)──>  index.html  ──>  visitor's browser
```

The sheet has one tab per part of the site: **Info, Hours, Menu, Specials, Gallery, Closed Days**, plus a **How to Edit** tab that explains each one for the owner. The site finds the tabs by name and reads the columns by their header names, so those names must not change (the header rows are soft-locked to warn about this).

If Google can't be reached, visitors who have been to the site before see the last version their browser loaded. A first-time visitor during an outage sees "We couldn't load our menu just now. Please refresh the page in a moment."

---

## 1. Connect a Google Sheet

1. Open the sheet in Google Sheets (not an uploaded Excel file: if the title ends in `.xlsx`, use **File > Save as Google Sheets** first).
2. **Share > General access > Anyone with the link > Viewer > Done.** Everything in the sheet is shown on the public site anyway, so keep anything private out of it.
3. Copy the address from the browser's address bar. It looks like `https://docs.google.com/spreadsheets/d/LONG-ID/edit...`
4. Open `index.html` in a text editor and paste it near the top:
   ```js
   const SHEET_URL = "https://docs.google.com/spreadsheets/d/LONG-ID/edit?usp=sharing";
   ```
5. Save. That's all: tab numbers are not needed.

### Moving the sheet to the owner's Google account

1. Signed in to the owner's account, open the current sheet and choose **File > Make a copy**.
2. In the copy, check that the dropdowns (Hours, Menu Category and Tag, Closed Days Holiday) and the date calendars still work.
3. Share the copy as in step 2 above, paste its address into `SHEET_URL`, and upload the new `index.html`.
4. Delete the old copies so nobody edits the wrong one.

---

## 2. Test it on your computer

The page has to be opened through a small local web server (double-clicking `index.html` may not load the sheet). In PowerShell:

```powershell
cd "C:\path\to\Twisted-Toppings-Website"
python -m http.server 8000
```

Open **http://localhost:8000**. Press **Ctrl+C** in PowerShell to stop. If `python` isn't found, try `py -m http.server 8000`.

To see the phone layout on a computer: press **F12**, then **Ctrl+Shift+M**, and pick a phone from the list at the top.

---

## 3. Put it online with GitHub Pages (free)

1. Create a new **public** repository on GitHub, for example `twisted-toppings`.
2. Upload everything in this folder (**Add file > Upload files**, then **Commit changes**). Keep the `images` folder as a folder.
3. In the repository, go to **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/twisted-toppings/`.

To update the site later, upload the changed file to the repository again. Menu, hours and everything else in the sheet never need this.

### Using a .com address

1. Buy the domain from any domain registrar.
2. In the repository: **Settings > Pages > Custom domain**, type the domain (for example `www.yourdomain.com`), **Save**.
3. At the registrar, add these DNS records:
   - four **A** records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - one **CNAME** record for `www` pointing to `YOUR-USERNAME.github.io`
4. Wait for the DNS change to spread (minutes to a few hours), then tick **Enforce HTTPS** in Settings > Pages.

GitHub's guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

### After the site has its final address

- **Link preview photo:** in `index.html`, find the comment about `og:image` near the top and add the line it shows, with the real address. Then links shared on Facebook and in texts show the oven photo.
- **QR code:** make it from the final .com address, so printed codes keep working even if the hosting changes.
- **Google listing and Facebook page:** add the website address to both.

---

## Photos

A photo in the sheet can be either:

- a file in this folder's `images/` folder, written like `images/pepperoni-pizza.jpg` (adding one means uploading it to GitHub), or
- a **Google Drive** link, which the owner can do from his phone: upload the photo to Drive, **Share > Anyone with the link**, **Copy link**, and paste it into the sheet. The site tries Google's different photo addresses in turn, so the link format doesn't matter.

Large photos slow the site down. Around 1200 pixels wide is plenty.

---

## When something looks wrong

| What you see | Likely cause |
|---|---|
| A change in the sheet doesn't show | Editing a different copy of the sheet (check its address against `SHEET_URL`), or the page wasn't refreshed. Press **Ctrl+F5**. |
| "We couldn't load our menu just now" | The sheet isn't shared as **Anyone with the link**, or `SHEET_URL` is wrong. |
| A whole section is missing | Every row in that tab has Show set to No, the tab was renamed, or (for specials) today is outside its Start/End dates. |
| A menu item lands in its own new section | Its Category is spelled differently from the others. Pick it from the dropdown. |
| A photo doesn't show | The Drive photo isn't shared as **Anyone with the link**, or the file name doesn't match the one in `images/` exactly (including capital letters). |

For more detail, press **F12** and open the **Console** tab: the site writes a short message there when it can't load the sheet or a photo.

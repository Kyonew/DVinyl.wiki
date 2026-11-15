# Import your existing collection

Already track your shelf somewhere else? You do not have to re-add everything by hand. DVinyl can
pull a whole collection in from a few external services, from any spreadsheet, or even from photos
of your shelf.

Imports live in the **admin page of a collection**, in the **Imports** tab. They always add into the
**collection you are currently in**, so switch to the right one first.

> [!NOTE]
> Bulk imports are reserved for collection **admins** (Discogs is available to editors too). They can
> add a lot of items at once, so DVinyl keeps them behind the admin panel.

## Music: Discogs

Bring in your Discogs collection or wantlist.

1. Open the collection's **admin page** and find the **Discogs import** card.
2. Paste your **public** Discogs profile URL (your collection or wantlist page, like
   `https://www.discogs.com/user/yourname/collection`).
3. Choose the **target**: import into your **collection** or your **wantlist** (wishlist).
4. Choose the **mode**:
   - **Fast**: covers and metadata only. Quicker.
   - **Full**: also fetches tracklists for every release. Slower, but complete.
5. Start the import.

Your own data on Discogs comes along too: the **custom fields** of your Discogs collection
(conditions, notes, anything you added) become DVinyl fields, created automatically, along with your
**rating** and the **date added**. An import never replaces what you already filled in, and never
brings back what you emptied.

> [!TIP]
> Your Discogs collection has to be **public** for DVinyl to read it. You can flip it back to private
> afterwards.

## Music: Musik-Sammler

Coming from [musik-sammler.de](https://www.musik-sammler.de/)? Import its CSV export.

1. On musik-sammler.de, go to **Profile → Export**, tick all the data boxes, pick the **CSV** format,
   and download the file.
2. In DVinyl's collection admin, open **Musik-Sammler** and drop the CSV in.
3. Pick whether it lands in your collection or your wishlist, and start.

## Books: Goodreads

Import your Goodreads library through its RSS feed.

1. On Goodreads, open your library and copy the **RSS feed URL** of your books (Goodreads profile →
   RSS feed of your library).
2. In DVinyl's collection admin, open the **GoodReads** import, paste the RSS URL.
3. Set a **default format** (paperback, hardcover, manga, comic...) used when a book's shelf does not
   make the format obvious, and optionally a **default language** (like `fr`, `en`, `ja`) for when it
   cannot be detected automatically.
4. Start the import.

> [!NOTE]
> Large libraries take a while: roughly 1 to 2 minutes for 200 books, up to about 10 minutes for
> 2000. The import runs in the background, so you can keep using DVinyl while it works.

## Libib

Coming from [Libib](https://www.libib.com/)? One export covers everything.

1. Sign in on libib.com, open your library, go to **Manage → Export** and download the CSV file.
2. In DVinyl's collection admin, you will find one Libib card per type: **Books**, **Music**,
   **Movies** and **Video games**. Drop that same file into each card you need: each one only reads
   the rows of its own type.
3. Libib exports no format, so pick a **default format** applied to every imported item (and, for
   games, a **default platform** used when the title does not give it away).
4. Choose the **mode**:
   - **Fast (CSV only)**: just what the file holds.
   - **Enriched**: also looks every item up to fill in the covers and metadata Libib does not export.
     Slower, but complete.

## Any CSV file

Your data lives in a spreadsheet, or in a service DVinyl does not know? The **Generic CSV import**
reads any CSV file and lets you decide which column goes where.

1. Open **Set up an import** and choose the **target module** (music, books, a custom type...) and
   whether the rows go to your **collection** or your **wishlist**.
2. Drop the CSV file. DVinyl detects the delimiter (comma, semicolon, tab or pipe) on its own; change
   it only if the columns look wrong.
3. Press **Analyse the file**. For every field (title, year, barcode, location, the type's own fields,
   your custom fields...), pick the matching column, leave it on **(ignore)**, or give it a **fixed
   value** applied to every row.
4. Optionally tick **Complete from the API**: every row is then looked up in the source you choose
   to fill in the cover and the missing details.
5. Press **Import**.

> [!TIP]
> Spreadsheet exported from LibreOffice or Excel with semicolons? Auto-detect handles it. And a column
> you did not map is listed, so you can see at a glance if you forgot one.

> [!NOTE]
> For games, looking items up on ScreenScraper is slow: a few seconds per game when its platform is
> known, up to a minute otherwise. Give every row a platform (a Platform column, or a fixed value) for
> faster and more accurate results.

## From a list or photos, with AI

If your instance has the [AI assist](AI-assist) turned on, the **Import with AI** card turns a pasted
list ("Dune, Frank Herbert, Pocket 1980"), or up to 4 photos of your shelf, into items. You check
everything in a review table before anything is saved. See [AI assist](AI-assist#import-from-text-or-photos).

## After an import

- Items land in the collection that was active when you started.
- The import runs on the server: you can leave the page and come back, it still shows how it went.
  One import runs at a time per collection.
- Re-running an import does not create duplicates of releases DVinyl can already match; it updates
  them instead.
- Anything that could not be matched is simply skipped, so your existing items are safe.
- Going the other way? A collection can be exported as a **CSV** file too, from the **Collection**
  tab of its admin page. See [Backups and restore](Backups-and-restore#csv-export).

Missing a service you would love to import from? Open a
[feature request](https://github.com/Kyonew/DVinyl/issues/new/choose) and tell me which one.

---

Back to the [Wiki home](Home).

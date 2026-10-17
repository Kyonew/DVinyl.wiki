# Getting around DVinyl

Welcome aboard! This page walks you through the everyday things you will do in DVinyl: adding items,
scanning barcodes, browsing your shelf and keeping a wishlist. Nothing here needs any technical
knowledge.

## The dashboard

When you open DVinyl, you land on your **dashboard**. It is your home base:

- A set of **stat widgets** (how many items you own, top artist, total value, and so on).
- Your **latest additions** and your **wishlist**.
- Quick shortcuts to your collections and your [lists](Lists-and-playlists).
- An **add** button to drop in a new item fast.

You decide which widgets appear and in what order, and you can even make DVinyl open straight on a
collection instead. See [Customizing your instance](Customizing-your-instance) for that.

## Adding an item

Press **Add** (on a phone, the **+** in the bottom bar). A sheet asks two things:

1. **What** you are adding: music, books, movies, games, LEGO, board games, or one of your own
   [custom types](Create-a-custom-plugin-no-code).
2. **How** you want to add it.

The sheet opens on the type of the page you are on, or on the last one you picked, so adding several
items of the same kind is quick.

### Scan a barcode

Have the physical item in hand? Point your camera (or a barcode reader) at the barcode, and DVinyl
finds the matching release for you. Great for adding a stack of items quickly. See
[DVinyl on your phone](DVinyl-on-your-phone) for the camera tips.

### Search a database

Most media types can look themselves up online, so you barely type anything:

1. Type a title (or an artist, an author, a set number, an ISBN...).
2. Pick the right result from the list. DVinyl pulls in the cover, the year, the tracklist and the
   rest for you.
3. Check the details on the confirmation screen, adjust anything you like, and save it to your
   **collection** or your **wishlist**.

A few types have extra tricks:

- **Music:** the **advanced filters** narrow a Discogs search by year, country, genre, label or
  **format** (vinyl, CD, cassette...).
- **Books:** the confirmation screen lists the other **editions** of the title. Picking one fills in
  its publisher, year, ISBN, page count, language and cover.
- **Games:** DVinyl searches **IGDB** and, if your instance has it set up, **ScreenScraper**, which
  is great for retro games. Picking a **platform** makes ScreenScraper searches much faster. Game
  pages also show an **estimated time to beat**, from a quick run to 100%.
- **Movies and TV shows:** for a show, tick the **seasons** you own. Each season becomes its own item
  with its episode list, and you can mark episodes as seen and add notes to them.
- **Board games:** looked up on **BoardGameGeek**, with players, play time and minimum age.

### Search with a photo

If your instance has the [AI assist](AI-assist) turned on, **Search with a photo** lets you snap a
cover or a spine instead of typing. Handy for old items without a barcode.

### Add it by hand

No internet match, or a rare item? Use **manual entry** and fill in the fields yourself. Custom
collection types made with the [plugin editor](Create-a-custom-plugin-no-code) always use manual
entry.

> [!TIP]
> On the confirmation screen, DVinyl warns you if it looks like you already own the item, so you do
> not add the same record twice by accident. By default, adding an item you already have simply
> bumps its **quantity**. Admins can turn that off (**Merge duplicates**) to always create a separate
> entry.

### Adding a big pile: scan mode

Cataloguing a whole box of books? Turn on **Scan mode** in the personalization page. When a scanned
code names one exact item (like an ISBN) and the search finds a single match, DVinyl adds it right
away, skips the confirmation page, and brings you back to the add page, ready for the next one.

## Browsing your collection

Open a collection to see all your items. Next to the item count, DVinyl also shows how many
**unique titles** you have: the same album on vinyl and on CD counts once.

### Three ways to look at it

- **Grid**: covers as cards.
- **Table**: a compact list, one row per item.
- **Shelf**: your real furniture, with every item on its spine. See
  [Virtual shelves](Virtual-shelves).

### Search, filter, sort

- **Search** as you type, no need to press Enter. The matching text is highlighted. The search looks
  at titles and creators, but also at barcodes, book series and the **fields your collection added
  itself**. It even understands a dropdown field by the label you see, not just its stored value.
- **Scan** from the search bar: scan an item's barcode and, if exactly one item matches, it opens.
- **Filter** by type, then by format (vinyl, CD, cassette, **digital**, hardcover, Blu-ray, 4K,
  sealed...). Pick a type and more filters appear: artist, decade, genres and styles for music,
  **console** for games, and so on. Admins choose which filters each type shows (see
  [Customizing your instance](Customizing-your-instance)).
- **Sort** your items. Books can be sorted by **series, then volume**.
- **Jump to any page** of a long collection.

When you open an item and come back, DVinyl puts you back where you were in the list.

### Search everywhere

The **search** icon in the header looks through **all the collections** you have access to at once.
Type at least two characters.

### Working on many items at once

Press **Select** to tick items. Hold **Shift** while clicking to tick everything in between, and
**Select all** takes the whole page. The selection bar then lets you:

- **File** them on a shelf ([Virtual shelves](Virtual-shelves)).
- **Add** them **to a list** ([Lists and playlists](Lists-and-playlists)).
- **Print** QR or barcode **labels** ([Printing labels](Printing-labels)).
- **Delete** them.

The bar folds down into a small tab when it is in the way.

## The item detail page

The detail page shows everything about one item: its images, metadata, your notes, its location on
your shelf, and a link back to the original source (Discogs, Hardcover, Open Library, TMDB, IGDB,
ScreenScraper, Rebrickable, BoardGameGeek).

A few handy things you can do here:

- **Edit** any field.
- **Refresh** the metadata to pull the latest info from the source.
- Browse the item's **image gallery**: an item can hold several pictures (front, back, inner
  sleeve...). In the edit form, drag them to reorder them; the first one is the main image.
- See **variants**, other copies of the same item you own in a different edition or condition.
- **Copy to a new entry**: start a new item from this one, handy when you own another edition.
- **Print a label** ([Printing labels](Printing-labels)) or **add it to a list**.
- For music, see a **value estimate** based on the Discogs market.

### Track-by-track details (music)

Music releases show their **tracklist** on the detail page, and every track can hold your own notes:

- A **rating** out of 5, so you can mark your favorites.
- **Tags** and a free-text **note**.
- The **BPM** and musical **key**, handy for DJs and producers.
- The **lyrics**: DVinyl can fetch them automatically (via lyrics.ovh) with one click, and you can
  always paste or edit them by hand. Fetched lyrics are saved with the track, so they load instantly
  next time.

Refreshing a release's metadata keeps everything you typed per track, it only updates the source
data around it. Tracks can also go into [playlists](Lists-and-playlists).

## What is my music worth?

The **Estimate** button on the dashboard asks the Discogs market what your music collection is
worth: an average, a minimum and a maximum. Each estimate is kept, and once you have run it at least
twice, a **value history** chart shows how your collection's value moves over time. Values are kept
in your preferred currency (set in your account settings) and are never converted.

## The wishlist

Not everything is on your shelf yet. Add items to your **wishlist** to keep track of what you are
still hunting for. It works just like your collection, with the same filters, but it is kept
separate. When you finally find an item, you can move it from the wishlist into your collection.

## Multiple collections

You can keep more than one collection, for example your personal library, a shared family one, or a
themed one. Switch between them at any time. Each device keeps its own active collection, so
switching on your phone does not change what your computer shows. Managing collections and who can
see them is covered in [Users and sharing](Users-and-sharing).

---

Next up: make it look and feel like yours in
[Customizing your instance](Customizing-your-instance).

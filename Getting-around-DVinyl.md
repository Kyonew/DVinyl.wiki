# Getting around DVinyl

Welcome aboard! This page walks you through the everyday things you will do in DVinyl: adding items,
scanning barcodes, browsing your shelf and keeping a wishlist. Nothing here needs any technical
knowledge.

## The dashboard

When you open DVinyl, you land on your **home page**. It is a grid of **widgets** the collection's
admin arranges: a greeting with search, stats (how many items you own, top artist, total value...),
your latest additions, your wishlist, your [lists](Lists-and-playlists), shortcuts and more.

Collection admins arrange it with **Arrange the home page**, at the bottom, and each member can make
DVinyl open straight on a collection instead. See
[Customizing your instance](Customizing-your-instance) for both.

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
   rest for you. A heart on a result means a member of your collections
   [wishes for it](Users-and-sharing#wishes-between-members).
3. Check the details on the confirmation screen, adjust anything you like, and save it to your
   **collection** or your **wishlist**.

A few types have extra tricks:

- **Music:** the **advanced filters** narrow a Discogs search by year, country, genre, label or
  **format** (vinyl, CD, cassette...). Discogs also fills in the record's **size, speed, release
  type and disc count**, its **pressing details** (plant, mastering studio and engineer, cutting
  method, rights society) and its **runouts** side by side.
- **Books:** searched on **Hardcover** and **Open Library**. The confirmation screen lists the other
  **editions** of the title. Picking one fills in its publisher, year, ISBN, page count, language
  and cover. An ISBN one source does not know is asked of the other.
- **Games:** DVinyl searches **IGDB** and, if your instance has it set up, **ScreenScraper**, which
  is great for retro games. Picking a **platform** makes ScreenScraper searches much faster. Game
  pages also show an **estimated time to beat**, from a quick run to 100%. **Consoles and
  accessories** can sit beside your games too, with their manufacturer and serial number, and
  consoles are found model by model on IGDB.
- **Movies and TV shows:** for a show, tick the **seasons** you own. Each season becomes its own item
  with its episode list, and you can mark episodes as seen and add notes to them. Films keep their
  **cast** (shown with photos and the part each actor plays) and their **original title**, both
  searchable.
- **Trading cards:** Pokémon, Magic: The Gathering, Yu-Gi-Oh!, One Piece, Lorcana, Star Wars:
  Unlimited, Digimon and Flesh and Blood each search their own card database, with rarities and
  price estimates. With the [AI assist](AI-assist), **Scan card** recognises a photographed card.
- **Board games:** looked up on **BoardGameGeek**, with players, play time and minimum age.

### Search with a photo

If your instance has the [AI assist](AI-assist) turned on, **Search with a photo** lets you snap a
cover or a spine instead of typing. Handy for old items without a barcode.

### Add it by hand

No internet match, or a rare item? Use **manual entry** and fill in the fields yourself. Custom
collection types made with the [plugin editor](Create-a-custom-plugin-no-code) always use manual
entry, and their fields can start on a default value.

An edition holding **several formats** (a 4K UHD with its Blu-ray, a vinyl with its CD) can say so:
tick the other formats in the form. It is then found under each format by the filter and counted in
each.

> [!TIP]
> On the confirmation screen, DVinyl warns you if it looks like you already own the item, so you do
> not add the same record twice by accident. By default, adding an item you already have simply
> bumps its **quantity**. Admins can turn that off (**Merge duplicates**) to always create a separate
> entry.

### Adding a big pile: scan mode

Cataloguing a whole box of books? Turn on **Scan mode** in the studio
([Customizing your instance](Customizing-your-instance#more)). When a scanned
code names one exact item (like an ISBN) and the search finds a single match, DVinyl adds it right
away, skips the confirmation page, and brings you back to the add page, ready for the next one.

## Browsing your collection

Open a collection to see all your items. Next to the item count, DVinyl also shows how many
**unique titles** you have: the same album on vinyl and on CD counts once.

### Three ways to look at it

- **Grid**: covers as cards.
- **Table**: a compact list, one row per item. Once a type is selected,
  each field the admin picked for it gets a column of its own.
- **Shelf**: your real furniture, with every item on its spine. See
  [Virtual shelves](Virtual-shelves).

### Search, filter, sort

- **Search** as you type, no need to press Enter. The matching text is highlighted. The search looks
  at titles and creators, but also at barcodes, book series and the **fields your collection added
  itself**. It even understands a dropdown field by the label you see, not just its stored value.
- **Scan** from the search bar: scan an item's barcode and, if exactly one item matches, it opens.
- **Filter** by type, then by format (vinyl, CD, cassette, **digital**, hardcover, Blu-ray, 4K,
  sealed...). Pick a type and more filters appear: artist, decade, genres and styles for music,
  **console** for games, record **size**, **speed**, **release type**, **label** and **country**,
  and so on. Admins choose which filters each type shows (see
  [Customizing your instance](Customizing-your-instance)).
- **Saved views**: once filters are set the way you like ("7-inch singles", "45 RPM"), save them
  under a name and get back to them in one click.
- **Sort** your items. Sorting by title or by artist skips the articles your collection ignores, so
  "The Beatles" files under B. Books can be sorted by **series, then volume**.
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
- **Edit a field**: set one field to the same value on every selected item. For tags, choose to add,
  remove or replace them.
- **Delete** them.

The bar folds down into a small tab when it is in the way.

## The item detail page

The detail page shows everything about one item: its images, metadata, your notes, its location on
your shelf, and a link back to the original source (Discogs, Hardcover, Open Library, TMDB, IGDB,
ScreenScraper, Rebrickable, BoardGameGeek).

A few handy things you can do here:

- **Edit** any field. **Save and next** goes straight on to the edit form of the following item in
  the list you came from, handy to go through a whole shelf.
- **Refresh** the metadata to pull the latest info from the source. What you changed by hand (a
  summary in your language, a corrected title) is **kept**, and the edit form lets you hand a field
  back to its source if you change your mind.
- Browse the item's **image gallery**: an item can hold several pictures (front, back, inner
  sleeve...). In the edit form, drag them to reorder them; the first one is the main image.
- See **variants**, other copies of the same item you own in a different edition or condition.
- **Copy to a new entry**: start a new item from this one, handy when you own another edition.
- **Print a label** ([Printing labels](Printing-labels)) or **add it to a list**.
- For music, see a **value estimate** based on the Discogs market.
- Record its **purchase price**, in the currency you entered it in. It stays private: share links
  never show it.
- **Put inside another item**: for a boxset, one card on the shelf, and each thing it holds keeps
  its own page. The box lists its **Contents**, each item says where it is **Kept in**, a search
  still finds what is inside, and deleting the box puts everything back on the shelf.

Some details sit folded under **More details** at the bottom of the page; admins choose which, per
type ([Customizing your instance](Customizing-your-instance#per-collection-look-for-a-media-type)).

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
in your preferred currency (set in your account settings) and are never converted. When you recorded
what you paid, the item page and the estimate set it against the value, as long as both are in the
same currency.

## The wishlist

Not everything is on your shelf yet. Add items to your **wishlist** to keep track of what you are
still hunting for. It works just like your collection, with the same filters, but it is kept
separate. When you finally find an item, you can move it from the wishlist into your collection. The other
members of the collection see your wishes too, right in their search results.

## Multiple collections

You can keep more than one collection, for example your personal library, a shared family one, or a
themed one. Switch between them at any time. Each device keeps its own active collection, so
switching on your phone does not change what your computer shows. Managing collections and who can
see them is covered in [Users and sharing](Users-and-sharing).

---

Next up: make it look and feel like yours in
[Customizing your instance](Customizing-your-instance).

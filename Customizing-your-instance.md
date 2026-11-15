# Customizing your instance

DVinyl is meant to feel like yours. Each collection can have its own look, from where the
navigation sits to the colours, the home page and the background, all from the app, no coding
needed. What a collection admin sets is what every member of that collection sees.

## The studio

Everything about a collection's look is gathered in one place, the **studio**. Collection admins
open it with **Arrange the home page**, at the bottom of the home page.

The studio shows the live app in a preview frame (any page, as a desktop, a tablet or a phone,
light or dark) with every choice beside it. Changes show in the preview straight away and reach
the members once you press **Save**; **Discard** goes back to what is saved. On a phone, the
settings sit in a sheet you drag between three heights.

### Style

A whole look in one tap: **Classic**, **Record shop**, **Neon**, **Gallery**, **Soft**,
**Editorial**, **Retro** or **Archive**. A style sets the colours, fonts, cards and background,
never the navigation, and everything can still be tuned afterwards.

### Colours

Pick one of the ready-made colour themes, each with a light and a dark variant, or make a palette
of your own: it is worked out from a single colour (neutral, tinted or vivid) and can be adjusted
colour by colour, with a warning when text would be hard to read. A collection can keep up to
twelve named palettes. Turn on **A different colour per item type** to give your music, books and
films each their own colours.

### Navigation

Where the menu sits on large screens (phones always keep their tab bar at the bottom):

- **Top**: a full-width or floating bar, optionally always visible while scrolling.
- **Left** or **Right**: a sidebar, expanded or as an icon rail. Each member can fold or unfold it
  for themselves.
- **Bottom dock**: icons at the bottom of the screen, with or without their labels.

The **Shortcuts** of the navigation also live here: up to 6 links straight to a filtered view, for
example "Vinyls only", "Mangas", "Sealed LEGO" or "4K movies". On a phone, they show up as chips
on the home page.

### Cards and text

- **Cards**: the cover shape, the frame (filled, outline or none), where the title and details go
  (below, on the cover or hidden), what happens on hover, and the format badge.
- **Text**: the fonts, alone or as ready-made pairings.

### Ambience

- **Logo**: your own, shown in the navigation and as the browser tab icon.
- **Background**: plain, a gradient, a pattern (grain, grooves, dots, lines) or your own picture,
  with blur and a veil so text stays readable.
- **Frosted glass** panels, and an accent taken from each item's cover on its page.

### Details

Density, corners, interface size, content width: small touches applied to the preview at once.

### Home

The home page is a grid of **widgets** you arrange right in the preview: drag one by its grip (or
with the arrow keys), resize it (quarter, half, three quarters or full width), set its options, or
show it only on large screens or only on phones. Removing one can be undone. The home page saves as
you go.

Widgets include the welcome greeting with search, a summary, statistics (total items, top artist,
top console and many more depending on your types), the latest additions, the wishlist, your
lists, shortcuts, the info page link, section titles, the creators found most, the collection's
value and how it moved, a breakdown by type or format, additions per month, a random pick to bring
back what gets forgotten, and a free text note in Markdown (lending rules, goals...).

### More

- **Fast add**: make the **Add an item** button jump straight to the form of one media type.
- **Scan mode**: when a scanned code names one exact item (an ISBN) and the search returns a single
  match, DVinyl adds it right away and brings you back for the next one.
- **Look packs**: save the collection's look (layout, colours, cards, home page) as a file, and
  apply it to another collection or another instance.

## Where DVinyl opens

In your account **Settings**, the **Startup** section decides where opening the app takes you:

- **Default collection**: a given collection, or the last one you visited.
- **Landing page**: the home page, the collection, or the wishlist.
- **Default view**: grid, table or [shelf](Virtual-shelves), or the last one you used.

These are personal: every member sets their own.

## A page about your collection

Every collection can have an **info page**: a free page telling how it started, what is in it, or
where to look things up. Collection admins write it from the **Collection** tab of the admin page,
in Markdown (headings, bold, lists, links), with a live preview and a few images shown above the
text.

Turn on **Show the page** and a link appears on the home page, on the collection and in the
navigation. Turn on **Visible from share links** if visitors of your
[public share links](Users-and-sharing#share-links-showing-your-shelf-without-an-account) should read
it too. Until it is shown, only you can see it.

## Enabling and disabling media types

Not every collector wants every type. From the **admin panel** you can turn media types on or off
**per collection**. Only collect music and movies? Enable just those two and keep the interface
tidy. A type whose API key is missing simply stays disabled until you add the key (see
[API keys](https://github.com/Kyonew/DVinyl/blob/main/docs/api-keys.md)).

## Per-collection look for a media type

Each media type can also be tuned for a collection. Open the plugin editor from your profile menu
and use **Customize** next to a plugin (built-in or your own). It opens a workshop with a live card
preview, one subject at a time:

- **Appearance**: its icon and its label colours.
- **Cards**: the details shown under each cover, and a short field in a free corner of the cover.
- **Table**: the columns of the [table view](Getting-around-DVinyl#three-ways-to-look-at-it) for this type.
- **Filters**: which filters the collection page offers once this type is selected. Any field
  holding a word or a fixed list of values can be one.
- **Fields**: where each field sits on the item page (shown, folded into **More details**, or
  hidden), and the fields you added to the type.

## Where a type looks things up

Some types can search more than one database: games use IGDB and ScreenScraper, books Hardcover and
Open Library. In the collection's admin page (**Settings** tab, module settings), each type lists its
sources in the order they are tried, with a note when one is missing its API key. Move them up or
down to choose which one answers your searches first. When the first source does not know an exact
code (an ISBN), DVinyl asks the next one.

## Sorting and fetched information

Also in the **Settings** tab of the collection's admin page:

- **Articles ignored when sorting by title or artist**: the words a title or a name may start with
  that the sort skips ("The Wall" files under W, "The Beatles" under B). English ones by default,
  separated by commas, so add `le, la, les, l'` or `der, die, das` for your language.
- **Language of fetched information**: the language titles, synopses and genres come in from
  sources like TMDB, whatever language each member reads the app in. Handy to keep Polish film
  titles with an English interface.

## Language

DVinyl speaks **English, French, German, Spanish, Italian and Russian**. Each member sets their own
in the settings. A visitor whose browser asks for a language DVinyl does not have gets English, and
share links and the sign-in page have a language picker.

---

Want to share your collection with others, or lock it down? See
[Users and sharing](Users-and-sharing).

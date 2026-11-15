# Virtual shelves

A grid of covers is great for browsing, but it does not tell you where a record actually sits in
your living room. The **shelf view** draws your collection the way it stands at home: pieces of
furniture, their shelves, and every item standing on its spine.

## The three views of a collection

Every collection can be shown in three ways. Switch between them with the view buttons next to the
search and sort controls:

- **Grid**: covers as cards, the classic view.
- **Table**: a compact list with alternating rows, handy for long collections.
- **Shelf**: your furniture, with the items on it.

You can pick the view DVinyl opens on (or let it remember the last one you used) in your account
**Settings**, under **Startup**.

## How shelves work

The idea is simple: **a shelf is a Location**. Every item already has a **Location** field, and a
shelf named `Billy 2` holds every item whose location is `Billy 2`. That means:

- Filing an item on a shelf just fills in its location, and editing the location moves it.
- If you were already using the Location field before the shelf view existed, DVinyl built your
  first furniture from it automatically, so your items were already in place on day one.
- Items with no location (or a location no shelf uses) wait in an **Unsorted** area.

> [!TIP]
> Shelf names are matched loosely, so `billy 2` and `Billy 2` count as the same shelf. A shelf name
> can only exist once per collection, so an item can never stand in two places at once.

## Building your furniture

Collection **editors** and **admins** can build the furniture. Open the shelf view and use
**New furniture**, or **Arrange** on an existing one:

- **Name** the piece (for example "Living room Kallax").
- Pick its **layout**: **Cubes** draws a grid of square compartments (like a Kallax), **Rows** draws
  full-width planks stacked on top of each other (like a bookcase).
- Set the number of **columns** and **rows**, and name each shelf.
- Optionally give a shelf an **indicative capacity**. It shows a fill counter like "52 / 40" and
  shapes the drawing (see below), but it never stops you from filing more.

Deleting a shelf or a whole piece of furniture never deletes items. By default they keep the place
they name, so building a shelf with that name again puts them back on it. Tick **Also take the items
off the shelves I remove** to send them back to **Unsorted** instead.

Items that still name a place no furniture holds are listed under **Places no furniture holds**:
add a shelf with that name, or **Forget** the place (the items lose their location, nothing is
deleted).

The **Manage locations** link beside the location field of any item form opens this furniture
editor directly.

## Filing items away

There are a few ways to put items on a shelf:

- **One item:** tap a spine and choose **Move elsewhere**, or simply change its **Location** when
  editing it.
- **Many at once:** in the collection, use **Select**, tick the items, and use the **File** action in
  the selection bar. You can even create a new shelf from there.
- **Drag and drop (with a mouse):** in the shelf view, drag a spine from one shelf to another.

## What the shelf looks like

The spines are not all identical rectangles. They are drawn to scale and shaped after the kind of
object they are: a thin CD case, a tall vinyl sleeve, a chunky game box. The furniture also behaves
a bit like a real one:

- On a shelf that still has room, the last item **leans** on its neighbour.
- Past a shelf's capacity, the extra items are **laid flat in a pile** at the end of the board.
- Unsorted items wait in small piles on the floor, one kind of object per pile.

Hover a spine to peek at it. On a touch screen, tapping a spine opens a sheet from which you can open
the item or file it elsewhere.

Filters work on the shelf too, with a twist: instead of taking items off the furniture, DVinyl keeps
the furniture whole and **dims the spines that do not match**, so you can still see where the
matching ones are. A short note tells you how many match.

## On a phone

Furniture is wide, phones are not. On a small screen, DVinyl shows a **furniture map** to jump
between pieces and shelves, and opens a sheet when you tap a spine, with the cover and the actions.

## Who sees the shelf view

- It appears once the collection has at least one piece of furniture. Before that, only the people
  who can build furniture (editors and admins) see it, so they can create the first one.
- The **wishlist** has no shelf view: nothing in it is on a shelf yet.
- Visitors coming through a
  [public share link](Users-and-sharing#share-links-showing-your-shelf-without-an-account) never get
  it. Shelf names are locations, and a share link never says where your things are kept, so
  visitors keep the grid.

## Backups

Your furniture is part of both the **collection backup** and the **instance backup**, so a restore
brings your shelves back exactly as they were. See [Backups and restore](Backups-and-restore).

---

Back to the [Wiki home](Home).

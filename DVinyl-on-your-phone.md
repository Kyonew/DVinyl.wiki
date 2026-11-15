# DVinyl on your phone

DVinyl is built to feel like a real app on a phone, and you can install it like one straight from your
browser. Handy for checking your shelf in a shop, or adding something the moment it arrives.

## Install it as an app (PWA)

DVinyl is a **Progressive Web App**, so no app store is involved. You install it from the browser:

- **Android (Chrome):** open your DVinyl address, tap the **⋮** menu, then **Add to Home screen** (or
  **Install app**).
- **iPhone/iPad (Safari):** open DVinyl, tap the **Share** button, then **Add to Home Screen**.

You get an icon on your home screen and a full-screen, app-like experience. It still talks to your
own server, so your data never leaves it. Once installed, DVinyl keeps its content clear of the notch
and the home indicator, tints the status bar with your current theme, and works in portrait and
landscape alike.

Once installed, DVinyl can also send **notifications** to your phone (a request from a member, a due
date, a new sign-in): turn them on per device. See
[Requests and notifications](Requests-and-notifications).

## Finding your way around

On a phone, DVinyl swaps the desktop menu for a **tab bar** at the bottom of the screen:

| Tab | What it opens |
| :--- | :--- |
| **Home** | Your dashboard |
| **Collection** | The active collection |
| **+** | The add sheet (see below) |
| **Lists** | Your [lists and playlists](Lists-and-playlists) |
| **Account** | Your account page |

The tab bar shrinks down to its icons while you scroll down a long page, and comes back as soon as
you scroll up. Deeper pages (an item, a list, a settings page) get a **back** button at the top.

### The home page

The home page shows the widgets the collection's admin placed, laid out for a phone: some can be
set to show only on phones, others only on large screens. The navigation
[shortcuts](Customizing-your-instance#navigation) show up as **chips** you can tap.

### The collection

- The collection's name sits at the top as a large title. Tap it to **switch collection**.
- Search, sort and the view switcher (grid, table, [shelf](Virtual-shelves)) always stay in sight.
  The other filters fold away behind a **Filters** button, and the type filters scroll sideways.
- A **wishlist** shortcut sits right there too.

### An item

Item pages are laid out for a collector, not a media player:

- Swipe through **every image** of the item, with dots showing where you are.
- A chip tells you at a glance whether the item is in your **collection** or your **wishlist**.
- The main actions sit in a row, and **More** opens a sheet with the rest (print a label, copy to a
  new entry, add to a list, delete...).
- **Your copy** (format, condition, location, notes) comes before the edition details.

### The account page

The **Account** tab (or a tap on the collection's title) opens a page of grouped cards: your
**collections**, **administration**, **appearance**, your **settings**, and **log out**. The admin
and instance pages open on a menu of their sections, each one on its own screen, and **back** brings
you to the menu. The [studio](Customizing-your-instance#the-studio) keeps its settings in a sheet
you drag between three heights, with the preview above.

## Adding items on the go

Tap the **+** in the tab bar. A sheet shows your types as a grid of tiles: pick one, then pick how to
add the item:

1. **Scan a barcode** with your camera.
2. **Search** by title, name or reference.
3. **Search with a photo**, if your instance has the [AI assist](AI-assist) turned on.
4. **Manual entry**, filling in the details yourself.

### Scan a barcode with your camera

This is where a phone shines. Choose **Scan a barcode**, allow camera access, and point your **rear
camera** at the barcode on the packaging. DVinyl reads it and looks up the matching release for you,
so you barely type anything. It recognizes the usual retail barcodes (EAN-13, EAN-8, UPC-A and UPC-E).

The same scanner sits in the collection's search bar: scan something you already own, and DVinyl
opens it straight away if exactly one item matches.

> [!IMPORTANT]
> Browsers only allow camera access over a **secure connection**. The scanner works on `localhost`
> and over **HTTPS**, but a browser will block the camera if you open DVinyl on a plain `http://`
> address (like `http://192.168.x.x:3099`). To scan from your phone, serve DVinyl over HTTPS, for
> example behind a reverse proxy (see the
> [installation guide](https://github.com/Kyonew/DVinyl/blob/main/docs/getting-started.md#-behind-a-reverse-proxy-https)).

## Tips

- Unpacking a whole box? Turn on **Scan mode** in the studio: a scanned ISBN with a
  single match is added straight away, and you land back on the scanner for the next one.
- Add **navigation shortcuts** for the filtered views you check most (for example "Vinyls" or "4K
  movies"): they become one-tap chips on the phone dashboard. See
  [Customizing your instance](Customizing-your-instance).

---

Back to the [Wiki home](Home).

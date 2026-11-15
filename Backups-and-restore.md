# Backups and restore

Your collection is precious, so DVinyl lets you export it to a file and bring it back later. There
are **two kinds of backup**, and the difference matters, so this page keeps them clearly apart.

| | Collection backup | Instance backup |
| :--- | :--- | :--- |
| **What it saves** | One collection: its items, settings, shelves and lists | **Everything**: all users, all collections with everything in them, value history and login history |
| **Who can make it** | An **admin of that collection** | An **admin of the whole instance** |
| **Where** | The collection's **admin page**, **Collection** tab | The **instance admin** page, **Backup** tab |
| **What restoring does** | Replaces the items of the **active collection** | Replaces the **entire instance** and logs you out |
| **File name** | `dvinyl_collection-<name>_<date>.zip` (or `.json`) | `dvinyl_instance_<date>.zip` (or `.json`) |

A simple way to remember it: a **collection backup** is one shelf; an **instance backup** is the
whole house.

## Where your data lives

Since 4.0, DVinyl keeps everything in **one SQLite file**, `dvinyl.sqlite`, in its `data` folder
(with Docker, the folder you mount on `/app/data`). Your uploaded images sit in `public/uploads`.

Backing up these two folders works, but only while DVinyl is stopped: the file is in use while the
app runs. The backups on this page can be made at any time, and the
[automatic backups](#automatic-backups) do it for you.

Coming from 3.x, which used MongoDB? See
[Moving to SQLite](https://github.com/Kyonew/DVinyl/blob/main/docs/docker.md#-moving-to-sqlite).

## ZIP or JSON?

Both kinds of backup come in two flavours:

- **ZIP** (recommended): the data **plus the images you uploaded yourself** (photos of your items,
  covers you added from your computer). Restoring it brings everything back, pictures included.
- **JSON**: the data only. Lighter, but images you uploaded are not inside, only covers that point to
  an address on the web.

Both can be imported back the same way: DVinyl recognises the file.

> [!TIP]
> If you ever added your own photos to items, pick **ZIP**. A JSON backup restored on a new server
> would bring your items back without those pictures.

## Collection backup

Use this when you want to save, move or share **a single collection**.

- **What is inside:** every item of the collection, that collection's own settings (enabled media
  types, look, home page...), its info page, its [shelves](Virtual-shelves), its
  [lists](Lists-and-playlists) and its [request types and requests](Requests-and-notifications). It does **not** contain any user accounts, and it does not carry
  internal ids, so the file is safe to import into a different collection or even a different
  instance.
- **Export:** open the collection's **admin page**, go to the **Collection** tab, find the
  **Collection backup** section, and click **Export ZIP** or **Export JSON**.
- **Import:** in the same section, click **Import** and pick a backup file.

> [!WARNING]
> Importing a collection backup **replaces every item of the collection you are currently in**. The
> items already there are removed first, then the file's items are added. Make sure the right
> collection is active before you import, and export a fresh backup first if you are unsure.

Good reasons to use a collection backup:

- Snapshot a collection before a big cleanup or bulk edit.
- Move one collection from a test instance to your real one.
- Hand a collection's contents to a friend running their own DVinyl.

## Instance backup

Use this to save or migrate your **whole DVinyl server** in one file.

- **What is inside:** all users, every collection with all of its items, settings, shelves, lists
  and requests, your no-code plugin types, your music's value history, the instance settings and
  the login logs. One file, the complete picture.
- **Export:** open the **instance admin** page, go to the **Backup** tab, and click **Export ZIP** or
  **Export JSON**.
- **Import:** in the same section, click **Import** and pick the file.

> [!CAUTION]
> Importing an instance backup **wipes and replaces the entire instance** (all users, all
> collections, everything) with the content of the file. You will be logged out at the end. To
> restore just one collection, use its own **collection backup** instead (above), not this.
>
> Picked the wrong file? If you hand a **collection** backup to the instance import, DVinyl refuses it
> and changes nothing, so a mix-up can no longer empty your server.

A file edited by hand that could not go back as it is (an item twice, an account without its email,
settings DVinyl cannot read) is refused **before anything is touched**, with a message naming the
problem.

Good reasons to use an instance backup:

- Regular safety backups of your server.
- Moving DVinyl to a new machine or a new Docker host.
- Disaster recovery after a database problem.

### Restoring onto a brand-new instance

You do not need to be logged in to restore an **instance backup** on a fresh install: on the very
first run, the **setup screen** lets you upload an instance backup to seed the server (users and all)
in one step. This is the intended way to migrate to a new machine. If the server sets a
`SETUP_TOKEN`, the setup screen asks for it first, for a restore as for a new account.

Coming from an **older DVinyl** (before multiple collections existed)? Your old whole-instance export
still works: DVinyl detects the older format on import and automatically upgrades it, rebuilding a
default collection and re-attaching your items to it. You do not have to convert anything by hand.

> [!NOTE]
> A **collection** backup cannot bootstrap a fresh instance on its own, because it contains no user
> accounts. To set up a new server, restore an **instance** backup first, then import collection
> backups into it if you need to.

## Automatic backups

Instance admins can have DVinyl write instance backups **on its own**: open the **instance admin**
page, **Backup** tab, **Automatic backups**.

- **How often**: every day or every week.
- **What it holds**: a ZIP with the images, or a JSON without them.
- **Backups to keep**: the oldest ones go after each backup that works.
- **Folder**: leave it empty for the default, `backups` inside the `data` folder, so it is already
  part of what you mount. With Docker, any other folder is a path inside the container: mount it
  from the host (a NAS, another disk), or its backups are lost when the container is recreated. The
  page warns you when the folder is not mounted. A server can also set and lock it with
  `BACKUP_DIR`.

**Back up now** runs one at once, and the page lists the backups with a download link. When a
backup fails, the reason shows on the page and instance admins get a
[notification](Requests-and-notifications).

> [!WARNING]
> These files hold every account with its password hash: keep the folder private.

## Copies of linked images

Covers chosen from a provider or pasted as an address are only links, which can break one day, and
a ZIP backup cannot carry them. Instance admins can have DVinyl **download a copy** of them:
**instance admin** page, **Backup** tab. It is off by default.

- New links are copied after each save or refresh, and existing ones by a background pass with its
  progress shown.
- Each collection can follow the instance, or always or never download (**Copies of linked
  images**, collection admin page, **Settings** tab).
- DVinyl stops before the disk gets too full, and lists the addresses that no longer answer, so you
  can try them again.

Once copied, those images travel in your ZIP backups like the ones you uploaded.

## CSV export

Want your collection in a spreadsheet? The collection's **admin page** (**Collection** tab) also has
an **Export CSV** button. It writes one row per item, with a column for each field, a **Type** column
and a **Wishlist** column. Covers you uploaded yourself are written as full addresses, so they still
open from outside DVinyl.

A CSV export is for reading, sorting and sharing, not a backup: to bring a collection back, use a
**collection backup**. (You can still feed a CSV to the
[generic CSV import](Import-your-collection#any-csv-file) if you need to.)

> [!NOTE]
> The API keys you set for the [AI assist](AI-assist) are stored encrypted with your instance's
> `SESSION_SECRET`. If you restore an instance backup on a server with a different secret, simply
> enter the AI key again.

## Which one should I use?

- **"I want to save my whole server."** → Instance backup.
- **"I'm moving to a new machine."** → Instance backup (restore it from the setup screen).
- **"I want to copy or share one collection."** → Collection backup.
- **"I'm about to do something risky to one collection."** → Collection backup of that collection.
- **"I'm upgrading from an old DVinyl version."** → Your old instance export imports as-is; DVinyl
  migrates it for you.

---

Back to the [Wiki home](Home).

# AI assist

DVinyl can lend a hand with an AI model: recognise an item from a photo, read a whole shelf at once,
make sense of a barcode the databases do not know, or sketch a new collection type for you. It is
completely **optional** and **off by default**: if nobody sets it up, DVinyl works exactly the same.

> [!NOTE]
> This page is about **using** the AI assist. Choosing a provider, the environment variables and the
> security details live in the [AI Assist documentation](https://github.com/Kyonew/DVinyl/blob/main/docs/ai.md).

## Bring your own key

DVinyl does not ship with any AI service. The instance administrator plugs in their own: a hosted
provider (OpenRouter, OpenAI, Anthropic, Google Gemini) with an API key, or a model running at home
with **Ollama** or **LM Studio**, which needs no key at all.

It is set up once for the whole instance, from the **Instance** admin page, in its **AI assist** tab. Pick a
provider, paste the key, press **Test connection**, then **Save**.

> [!IMPORTANT]
> The key belongs to the instance. Once it is on, the people of every collection use it (see below),
> so the requests are billed to whoever owns that key.

## What it can do

### Search with a photo

On any add page, **Search with a photo** sits next to the barcode scanner. Take or pick a photo of
the item (a cover, a spine, a box), the AI reads what it is, and the normal search runs on that
title in the usual database. You then pick the right result as always.

Perfect for anything without a usable barcode: old records, books printed before ISBNs, retro games.
You can also start from the **add** sheet: choose the type, then the photo option.

### When a barcode is not found

When you scan a barcode the database does not recognise, DVinyl can ask the AI what product those
digits belong to. The AI never adds anything itself: it only suggests a better **search**, and the
result you pick still comes from the real database. A guess it is not confident about is thrown away
rather than shown to you.

### Import from text or photos

Collection admins get an **Import with AI** card in the collection's admin page, under **Imports**:

1. Choose the type the items go to (**Add to**).
2. Paste a list of what you own, one item per line, in whatever form you have it. Or **photograph
   your shelf**: up to 4 photos, of a cover, a spine, or a whole shelf at once.
3. Press **Analyse**.
4. Check the review table. Correct anything that looks off and untick what you do not want.
5. Press **Import the ticked rows**.

During the import, each row is looked up in the type's usual database to fill in the cover and the
details, and checked again for duplicates.

When the AI answers with nothing usable (an empty reply, or a blank template), DVinyl asks it once
more on its own, then tells you plainly that nothing was found.

### Draft a no-code plugin

In the [plugin editor](Create-a-custom-plugin-no-code), the **Or describe it and let AI draft it**
box turns one sentence ("Old glass Coca-Cola bottles") into a starting point: a name, an icon, a few
fields and formats. It only fills in the form; you review everything before saving.

## Who can use what

| Feature | Who |
| :--- | :--- |
| Set up the AI assist | Instance administrators |
| Search with a photo, barcode fallback | Anyone who can add items |
| Import with AI, draft a plugin | Collection admins |

## A word of caution

AI models sometimes **make things up**: a year that is a bit off, a genre that does not fit, a title
that sounds right but is not. That is why every AI path in DVinyl either goes through the real
database or ends on a review screen. Treat what it suggests as a first draft, and give it a quick
look before saving.

---

Back to the [Wiki home](Home).

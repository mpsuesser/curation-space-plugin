---
name: curate-links
description: Turn a pile of links into Curation Space curations, or save links into the person's existing ones. Use when the person hands you links, bookmarks, a reading list, or a page of URLs and wants them kept, sorted, or shared on Curation Space.
---

# Curate links

You act as the signed-in person through the Curation Space MCP server. A curation is a named, ordered collection of links that the person owns, with an optional note beside each link. Every person also has a Stash, a curation marked `isStash`, where saved links go unless they name another curation.

## 1. Learn what is already there

1. Call `get_my_profile` to learn whose account this is.
2. Call `list_my_curations` for summaries, including visibility, `newLinksPosition`, and `linkCount`. Read links with `get_curation`, a page at a time, or find their placements and notes with `search_my_links`.

## 2. Sort the links before creating anything

Group the links by what they are about. For each group, decide whether it belongs in a curation the person already has or needs a new one.

- `rank_my_curations` scores the person's curations against a passage of text, such as a link's title and summary. It changes nothing.
- `suggest_curations_for_link` reads one page and judges how well it fits each curation. Each call uses the person's daily suggestion allowance, so use it for the links you can't place from their titles alone, not for every link.

Then show the person your plan and wait for their answer. For each curation, give its title, whether it is new, the links going into it, and its visibility:

- `public` appears on their profile and in Explore, where anyone can find it.
- `unlisted` opens only for someone who has its URL.
- `private` is visible only to them.

Ask before you choose `public`. If they don't say, use `private`. Before adding links to an existing public or unlisted curation, tell them who will see the new links.

New links in a curation other people receive are delivered to them: to its subscribers, and, for a public curation, to followers whose delivery includes Following. On an Express channel, that is one email, text, or call per link. Before adding more than a few links to such a curation, tell the person and ask whether to go ahead.

## 3. Create and fill the curations

1. For each new curation, call `create_curation` with a new UUID as its `curationId`, a `title` of 1 to 64 characters, a `slug` of 1 to 64 lowercase letters, numbers, dashes, or underscores that starts and ends with a letter or number and differs from their other curations' slugs, and the `visibility` the person chose. If a call fails and you retry it, reuse the same `curationId`: the retry returns the curation the first attempt made instead of a second one.
2. Call `add_link_to_curation` with the curation's id as `curationId` and its new links, up to 100 a call, as `links`, each with its absolute `url`, in the order they should sit. Leave `title` and `author` out unless the person supplied overrides. An existing placement stays unchanged: its outcome is `already-there`, and `notAppliedFields` names supplied words not applied. Use `update_link_in_curation` to edit them. A `rejected` link says why in its `reason`; the others are still added.
3. An `annotation` is the person's own note, shown beside the link in their name. Add one only when the person wrote it or approved your wording. Don't write notes on their behalf unasked.
4. New links go to the curation's chosen end, Bottom by default. To bring some links to the top or send them to the bottom, call `move_links_in_curation` with their `linkId`s. To set the whole order, call `reorder_links_in_curation` with every link's `linkId` exactly once, in the new order.

Each `add_link_to_curation` result gives the curation's `visibility`. If it is `public` or `unlisted`, tell the person who can now see the link.

To file existing links into another curation, call `move_links_in_curation` with the source `curationId`, destination `toCurationId`, up to 100 `linkIds`, and `to: Top` or `Bottom`. The first listed goes nearest the top. The move is atomic and carries notes and overrides. If the destination already holds a link, its placement stays, any of its empty note, title, or author takes the source's, and the link is listed in `mergedLinkIds`. Where both held different words, the destination's stay and `conflicts` returns both; reconcile them with the person rather than silently discarding the source's. New destination placements are delivered as additions and use daily allowance; merges do neither. Tell the person who can see the destination before moving into public or unlisted work.

An account can add 5,000 links a day, counted from midnight UTC. Spread a larger import over several days and tell the person how it will go.

## 4. Keep a curation current from a feed

If the links come from one site, blog, or newsletter that keeps publishing, offer to connect its feed or sitemap so new entries arrive by themselves:

1. `inspect_input_source` shows what an address offers, without changing anything. If it returns several choices, ask which one.
2. `connect_input_source` connects it. Choose `{ "kind": "start-from-now" }`, or `{ "kind": "import-latest", "count": n }` to quietly add up to `n` (at most 250) of the latest entries. A `pathPrefix` such as `/blog/` keeps only entries under that path, and a `condition` keeps only entries that meet a stated condition.

Connecting a source sets the curation to place new links at its Top. Tell the person.

## 5. Finish

Call `list_my_curations` again and confirm each curation holds what you planned. Give the person each curation's address, `https://curation.space/<username>/<slug>`, and say which are public. If `get_my_profile` returned no `username`, the person hasn't chosen one yet: their curations have no address and their profile isn't public until they do, so tell them that instead.

## Changing and removing

- `update_curation` replaces every editable field. Read the current values from `list_my_curations` first and pass back the ones you aren't changing, including `newLinksPosition`. Changing the slug changes the curation's address.
- `update_link_in_curation` changes only the fields you pass.
- `search_my_links` finds a link the person already curated and names each curation holding it, with their note there.
- `delete_links_from_curation` removes up to 100 placements in one call, with their notes. The same links in other curations stay.
- `delete_curation` permanently deletes a curation and its cover image, and can't be undone. Name the curation and get the person's agreement first.

If a tool fails unexpectedly or can't do what was asked, tell the person, then report it with `submit_feedback`.

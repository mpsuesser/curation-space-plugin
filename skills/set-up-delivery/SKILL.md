---
name: set-up-delivery
description: Set up Curation Space delivery, so new links from chosen curations or followed curators reach the person by email, text, phone call, webhook, or agent. Use when the person wants links delivered, a digest, a reading reminder, or links sent to an automation or conversation.
---

# Set up delivery

You act as the signed-in person through the Curation Space MCP server. Following a curator delivers nothing by itself. Delivery happens through a delivery charter, which has three parts:

- **Sources:** the curations it delivers from, or Following, which brings new public additions from every curator the person follows.
- **Cadence:** when it delivers. Express sends each new link shortly after it is added. Digest sends the new links in a batch at set days and times. Ritual sends a chosen number of links drawn at random from everything in its sources, at set days and times.
- **Destination:** where it sends: an email address, a phone number for texts or calls, a webhook URL, or an agent.

## 1. Read what exists

Call `list_delivery_charters`, `list_delivery_sources`, `list_address_delivery_destinations`, `list_webhook_destinations`, and `list_agent_destinations`. The person may already have a charter or a destination you can reuse. Then ask what they want delivered, how often, and where.

## 2. Set the timezone for scheduled delivery

Digest and Ritual charters deliver at times in the person's timezone. Read `timeZone` from `list_delivery_charters`. If it is `null`, ask the person where they are and call `set_delivery_time_zone` with an IANA name such as `America/New_York`. Don't guess it. Changing it affects all their schedules; the result's `movedCharters` names those whose next delivery instant changed, with their new local weekday and time. Tell the person which moved.

## 3. Choose or add a destination

Make the destination before the charter, so the charter can take its id as `destinationId`.

**Email, text, or phone call.** `add_delivery_destination` adds the address and sends a one-time code, or starts a verification call. The person completes verification on Curation Space. Never ask for the code, never enter it, and never answer the call. Verifying can create the person's first Express charter for that kind of destination, so once they have verified, read `list_delivery_charters` again before creating another. Phone numbers must be US numbers in E.164 form, such as `+15551234567`.

For texts, set `recurringConsent` to `true` only after the person has explicitly agreed to recurring automated texts with links from the curators and curations they chose. Verifying the number is not that agreement.

**Webhook.** `create_webhook_destination` takes the HTTPS URL the receiving tool issued, such as n8n, Make, or Zapier. Each delivery arrives as a signed JSON `POST`. The URL is never shown again in full. When the receiver verifies signatures or requires its own request headers, give the person the `settingsUrl` from the result: they copy the signing secret and set the headers on that page, never in the conversation. Each new `id` creates another destination, so check `list_webhook_destinations` before creating one, and reuse the `id` when retrying.

**Agent.** An MCP connection alone is not enough to receive Agent deliveries. The receiving harness must support MCP Events with a webhook callback; otherwise use a Webhook destination with a receiving URL. Check that support before creating anything. `create_agent_destination` returns the `destinationId`, `setupId`, and `generation` for the receiver's `delivery.ready` subscription and webhook verification. Passing an existing `charterId` moves that charter's deliveries to the new destination, where they wait until a receiver connects.

## 4. Create the charter and add its sources

1. Call `create_delivery_charter` with a new UUID as its `id`, a `name`, the `destinationId`, and a `cadence`:
   - `{ "kind": "Express" }`
   - `{ "kind": "Digest", "days": [{ "day": 6, "times": ["09:00"] }], "everyWeeks": 1 }`, where `day` is 1 (Monday) to 7 (Sunday) and times are 24-hour `"HH:MM"`.
   - `{ "kind": "Ritual", "days": [...], "everyWeeks": 1, "linkCount": 5, "repetition": "Exhaust" }`, where `linkCount` is 1 to 20. With `Exhaust`, every link is sent once before any repeats. With `Allowed`, each delivery draws independently.
2. For each source, call `include_delivery_source` with a new UUID as its `id`, the `charterId`, and a `source`: `{ "kind": "Curation", "curationId": "…" }` or `{ "kind": "Following" }`. Including Following doesn't follow anyone; `follow_curator` does that.
3. Express and Digest charters deliver only links added after a source is included. Ritual draws from everything already there. A link that reaches a charter through several sources is delivered once.

When retrying a create, reuse the same `id` with the same inputs, so the retry returns what the first attempt made.

## 5. Check it

Read the charter's `nextDeliveryAt` and `nextDeliveryLocal` from its create/update result or `list_delivery_charters`. These name the next scheduled slot in the account timezone, not a promise of content or delivery. Express has no next time.

Call `preview_delivery_charter` to show eligible content without sending anything. Digest returns ready additions not yet composed, with `pendingLinkCount` for links awaiting enrichment; continue with `nextOffset` as `offset` until null. Ritual returns its whole sample of at most 20 links, ignoring paging arguments; the real draw may differ. Express has nothing to preview because it sends each addition as it is added. Previewing never creates a batch, reserves links, or changes Ritual history.

For a webhook or connected agent destination, offer `send_delivery_sample`. It sends clearly marked example links, never curated ones, and may start the receiver's automation, so ask first. `list_delivery_activity` shows what a destination was sent and whether the receiver accepted it. Acceptance means the delivery arrived, not that anyone has read it.

Then tell the person, in one or two sentences, what will arrive, where, and when.

## Changing and stopping

- `update_delivery_charter` replaces every editable field. Read the charter from `list_delivery_charters` first and pass back what you aren't changing.
- `set_delivery_destination_active` with `isActive: false` makes a destination inactive. Its charters keep making deliveries, which are withheld and never sent, even after it is active again, so don't describe it as pausing. Say so before deactivating.
- `remove_delivery_source` stops one source. Deliveries already sent can't be recalled.
- `delete_delivery_charter` and `delete_delivery_destination` are permanent. Deleting a public charter also ends syncing for everyone who forked it. Name what will be deleted and get the person's agreement first.

If a tool fails unexpectedly or can't do what was asked, tell the person, then report it with `submit_feedback`.

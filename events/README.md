# Event contracts

How services tell each other what happened. One schema file per event and version.

## Delivery
- RabbitMQ, durable **topic** exchange `events`, routing key = event type. Messages are persistent JSON; `message_id` is the event id.
- A consumer declares its own durable queue, bound to the types it needs, with its own retry and dead-letter queue.
- The producer declares the exchange. A consumer that declares it too must match exactly (topic, durable, not auto-deleted, argument `alternate-exchange: events.unrouted`), or the broker refuses one of the two.
- Events no queue asks for are kept in the queue `events.unrouted`.
- A new consumer receives what is published after its queue is bound. Older events are resent from the producer's outbox (clear `sent_at`); every bound consumer then gets them again.
- **At least once.** The same event can arrive twice: ignore an `event_id` already handled.
- **No ordering.** Do not rely on the order of arrival; read the current state by API when it matters.
- A broker outage delays events and loses none: the producer keeps each one in its outbox until the broker confirms it.

## Envelope
| Field | |
|---|---|
| `event_id` | UUID, unique per event |
| `type` | `area.what_happened`, past tense |
| `version` | Integer, per type |
| `tenant_id` | UUID of the company. Every consumer works inside this company only |
| `occurred_at` | UTC, `YYYY-MM-DDTHH:MM:SS.ffffffZ` |
| `data` | As the type's schema says |

## Rules
- `data` carries IDs and states, never names, contact details, pay or other personal data. A consumer asks the owning service by API.
- Money is a decimal string plus a currency code.
- Adding an optional field keeps the version; consumers ignore fields they do not know.
- Removing, renaming or changing the meaning of a field is a new version. Both are published until every consumer has moved.

## Events
| Type | Version | Producer | When | Schema |
|---|---|---|---|---|
| `approval.decided` | 1 | core-api | An approval request is approved, rejected, returned or cancelled | [approval.decided.v1.schema.json](approval.decided.v1.schema.json) |
| `approval.assigned` | 1 | core-api | People are asked at a step, or a request is escalated to them | [approval.assigned.v1.schema.json](approval.assigned.v1.schema.json) |

## Delivery messages
Not events: instructions from the notification service to the consumer that delivers.
- Durable **direct** exchange `deliveries`, routing key = channel; the producer declares it and the durable queues
  `deliveries.email`, `deliveries.sms`, `deliveries.push`. Schema: [delivery.v1.schema.json](delivery.v1.schema.json).
- **At least once:** ignore a `notification_id` already handled.
- They carry names, addresses and message text, so only the consumer may read these queues, and nothing logs their content.
- `push` has no address: the consumer finds the person's devices.
- The consumer keeps what became of each message in schema `consumer` of the database the message names.

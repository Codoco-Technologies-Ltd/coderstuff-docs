# T029: notification service

`coderstuff-notification` (NestJS) decides who hears about an event, on which channel and in what words.
`coderstuff-consumer` (T030) delivers.

## Flow
1. core-api publishes `approval.assigned` or `approval.decided` to exchange `events`.
2. The service reads it from its queue `notification.events` and asks core-api who the people are.
3. It applies the matrix, each person's preferences and quiet hours, and the template in their language.
4. It stores one row per person and channel, then publishes a delivery message per row (not for in-app).

## Choices
- **Data:** its own schema `notification` in each company's database, so a company is restored as one. The service
  creates and migrates the schema the first time it handles that company's event.
- **Core data:** never read from core's tables. `POST /internal/v1/recipients` returns people, company and request title.
- **Service sign-in:** a 60 second Ed25519 token signed by the service (`iss` notification, `aud` core-api, `tid` the
  company). core-api holds only the public key. The company comes from the signed claim.
- **Once only:** rows are unique per event, person and channel. A delivery not yet confirmed by the broker is sent
  again when the event is redelivered, so consumers ignore a `notification_id` already handled.
- **Failure:** retried every 30 seconds, ten times, then kept in `notification.events.dead`.

## Defaults
| Event | Who | Channels |
|---|---|---|
| `approval.assigned` | those asked | in-app, email, push |
| `approval.decided` (approved, rejected, returned) | requester | in-app, email, push |
| `approval.decided` (cancelled) | nobody | |

A company can override the matrix and templates, and a person can switch email, SMS or push off and set quiet hours
(tables exist; in-app cannot be switched off). Quiet hours delay everything but urgent messages.

## Not in T029
- No HTTP API or screens to edit preferences, matrix or templates, or to read in-app notifications.
- Delegates of an approver are not told.
- The service uses the same database user as core-api until separate users are added (T075).

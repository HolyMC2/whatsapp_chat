# Changelog

Newest entry first. An entry says what changed and why, the lane, and any migration or rollback step.

## 2026-12-13 — the guest chat settings call answers without a token (lane `audit-whatsapp-chat`)

**Why.** `whatsapp_chat.api.config.settings` is open to guests and required a `token` argument. A
request that sends none failed before the function ran: HTTP 500 with `{"exc_type":"TypeError"}`,
on every site that has the app, whether or not crm is installed. Seen on the lab on 2026-12-13:
`GET /api/method/whatsapp_chat.api.config.settings` answered 500, the same call with `?token=`
answered 200. The shipped widget always sends the argument, so only a direct call reached it.

**Change.** `token` is optional. A request without one is the first visit of a guest: not verified,
no room, no log line.

**Tests.** `test_guest_token.test_a_request_without_a_token_answers_like_an_empty_one`, seen failing
on the old signature with the production `TypeError`. `uvx --python 3.14 pytest -q whatsapp_chat/tests`.

**Migration and rollback.** None; revert the commit.

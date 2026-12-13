# Changelog

Newest entry first. An entry says what changed and why, the lane, and any migration or rollback step.

## 2026-12-13 — the legacy chat reads check the record permission (lane `audit-whatsapp-chat`)

**Why.** On a site without crm (the legacy widget's mode) three whitelisted methods read or wrote
with no permission check, so any signed-in user, a website user included, could call them
directly: `message.get_all` returned every WhatsApp message of any phone number,
`contacts.get` returned every WhatsApp Contact, and `message.mark_as_read` set the read flag and
sent read receipts to the customer. Sending and creating a contact already went through
`doc.save()`, which checks the role. Found by reading the code; no site in the estate runs this
mode today (every bundle that ships the app also ships crm, where these methods refuse first).

**Change.** `get_all` needs read on WhatsApp Message, `contacts.get` read on WhatsApp Contact and
`mark_as_read` write on WhatsApp Contact, checked after the native-workspace gate and before any
query. A user who reads the legacy widget without those permissions now gets a permission error;
grant the role read in Role Permission Manager, the same place that already decides who sends.

**Review.** Left as they were, each for its own lane: `mark_as_read` still swallows every error of
its body; `contacts.get` still takes the assignee e-mail from the caller.

**Tests.** `test_native_workspace.test_absent_crm_checks_the_record_permission_of_each_legacy_branch`,
seen failing on all three branches without the checks (the query ran).
`uvx --python 3.14 pytest -q whatsapp_chat/tests`.

**Migration and rollback.** None; revert the commit.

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

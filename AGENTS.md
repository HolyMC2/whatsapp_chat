# whatsapp_chat

Muelle's fork of `shridarpatil/whatsapp_chat` (branch `doco-customizations`): a WhatsApp chat bubble for Desk. `README.md` is upstream's.

**It is being retired.** Where crm has native Conversations, this widget is off and customers are answered there. Do not add features here; fix
only what a site without crm needs. Lanes, landing and production rules: `~/muelle-host/AGENTS.md`. This repository is public: no hostnames, phone
numbers or customer data.

## Commands

```sh
uvx --python 3.14 pytest -q whatsapp_chat/tests
node whatsapp_chat/tests/test_native_workspace_bundle.js
uvx ruff@0.14.14 check --isolated --select E9,F63,F7,F82,F821 whatsapp_chat   # `land` runs this and compileall
```

## Rules

- **`api/native_workspace.py` decides** and answers `legacy`, `native` or `unavailable`. With native Conversations, the customer APIs refuse («Use native
  Conversations.»), the message hooks do nothing and `enable_chat` is false. A partial or broken crm is `unavailable`: it **never** opens the old APIs
  again.
- Put that guard before any query or effect, and outside a broad `except` that would swallow the refusal.
- **Without crm, check permission before reading or writing:** `get_all` needs read on WhatsApp Message; `contacts.get` read and `mark_as_read` write on
  WhatsApp Contact.
- **`config.settings` is open to guests** and its `token` is optional. Return nothing a guest should not see.
- **A phone is digits only** and Mexican numbers take one form (`_normalize_mx_phone`); names match on the last 10 digits. Voice uses `+E.164`: do
  not unify the two.
- `WhatsApp Contact.email` is who receives the realtime events; without it they are dropped.
- WhatsApp Settings is a Single: ask `meta.has_field`, not `has_column`.
- Do not rename the DOM classes (`chat-profile-*`, `message-time`, `msg-status-tag`): upstream's code targets them. The typing listener hides
  `.chat-profile-status`, so lasting text goes in `.chat-profile-phone`.
- Keep patches small enough to send upstream.

Commits: `feat:`, `fix:`, `chore:`, `docs:`. Each lane adds its entry at the top of `CHANGELOG.md`.

Keep this file under 3 KB: a rule in one or two sentences.

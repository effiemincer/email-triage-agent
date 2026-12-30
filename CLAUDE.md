# AI Email Triage Agent

A Python tool that reads unread mail from Gmail or Outlook, sorts it with fixed rules and Claude, and sends one HTML digest through Resend. A small showcase project, and the repo is **public**: no real mail, addresses or keys in it.

It runs only by hand: `python main.py`, or the GitHub Actions workflow "Email Triage Agent". The daily schedule was removed in March 2026, although `README.md` still describes it.

## Must stay true
- The inbox is read-only. Nothing is sent from it, moved or marked as read, so the next run sees the same unread mail.
- Nothing is stored. Mail stays in memory, and the only file is `digest.html`, written when there is no `RESEND_API_KEY`.
- If reading, composing or sending fails, the run stops and no digest goes out.
- Rules run before Claude, to save calls. At most 50 mails, 500 words of each.

## Gotchas
- There is no `.env.example`. The variables are in `config.py` and in the README's table.
- Without `ANTHROPIC_API_KEY`, or when one Claude answer fails, every mail that no rule matched gets the action "Archive" with "Not triaged (AI unavailable)", and the digest still goes out.
- There are no tests.

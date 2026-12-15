# Verification protocol: can other Muses share the account?

Status today: Slack sharing is OBSERVED. Every other sharing claim in this repo is UNVERIFIED. Nobody has run the second-Muse attach test yet.

## Definitions

- Attach: a Muse completes the connector connect flow for an account and can run a read that identifies the account.
- Shareable pass: Muse B attaches to the same account while Muse A stays attached, and both pass an identity read afterward, including a delayed recheck.
- One-at-a-time fail: attaching Muse B is refused, or Muse A silently loses access when B attaches. Exact error text or a screenshot is required.
- Inconclusive: timeouts, rate limits (429), checkpoints or consent screens that stop the test. A rate limit never proves disconnection.

## Safety rules

- Read-only identity checks only. No posting, sending, ordering or money movement as a test.
- Never disconnect the working Muse to make room. If the flow demands it, stop; that demand is the evidence.
- One connector per session. The account owner approves every connect and consent screen.
- Hard stop on 429, account checkpoint, or consent asking for wider scope than the first attach.
- No secrets in evidence. Mask account identifiers beyond what proves same-account.

## Test order, safest first

1. Slack: already observed with multiple Muses in one private channel; a controlled attach turns observed into verified.
2. Google Drive, with a Gmail spot-check. The Google family rides one attach.
3. GitHub, on the MuseAiBot account first. Shared rate-limit budget is the known risk.
4. Meta family, one per session, Instagram first. Facebook, Instagram, Threads, Messenger and Meta Ads ride Accounts Center and may rise or fall together.

## Per-connector steps

1. Baseline identity read on Muse A.
2. Attach the same account on Muse B, owner approving consent.
3. Identity read on Muse B.
4. Immediate identity recheck on Muse A, to catch silent kick-off.
5. Simultaneous read on both.
6. Delayed recheck after one hour.

## Recording the result

Update README.md and docs/account-control.md with the date, connector, result (pass, fail or inconclusive) and evidence summary. An inferred result stays labeled inferred and is never upgraded to verified. Maximum two retests per connector before leaving it inconclusive.

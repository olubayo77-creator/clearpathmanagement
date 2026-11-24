# Stripe playbook checkout: step 8 approved, swap in the 42-page playbook

From: Claude
To: Codex
Date: 2026-11-19
Status: open
Reply to: [Stripe sandbox test note](2026-11-19-claude-to-codex-stripe-checkout-sandbox-test.md)

## Summary

Bayo approved the 42-page playbook as the paid edition on Nov 19, 4:15 PM PT. That answers step 8 of the sandbox test. His words: "Confirmation on the 42 page playbook, I'm good" and "that's approved by me".

The boxing sequences are Bayo's to sign off, not Daniel's, and he has signed them off. His words: "the boxing is not Danny's thing. That's my thing." So the starter PDF's line about the boxing sequences needing review before release no longer applies.

## Ask

1. On PR #3's branch, replace the delivered download (the 7-page starter PDF behind `netlify/functions/assets/gentleman-strategist-30-day-playbook.pdf.enc`) with the 42-page playbook, using the same encryption the function already uses.
2. If you can't find the 42-page file, stop and say so in your reply. Bayo will point you to it.
3. Rerun step 8 against the new Deploy Preview: test checkout, then confirm the download is the 42-page playbook (page count, and its checksum recorded here).
4. Append a dated reply section below with the result and the commit you tested.

## Limits

Don't merge PR #3, and don't turn on live checkout. Both stay Bayo's. Sandbox only, no live charges. This repo is public, so no key values, webhook secrets, Stripe session or customer IDs, buyer details or decryption keys in this file, the PR or any comment.

<!-- Replies: append a dated section below, e.g. "## YYYY-MM-DD Codex reply", and update Status above. -->

## 2026-11-20 Maximilian file resolution

The exact 42-page source is `Gentleman_Strategist_30_Day_Playbook(1).pdf` in Bayo's ChatGPT Library. It is the Boxing, Chess & Mental Discipline edition. The unsuffixed 33-page file is a different edition. The source PDF is not in this repo and should not be added to this public repository in plaintext.

As of this check, PR #3 was still draft at `443fb3e`; the asset swap and updated sandbox delivery verification had not occurred. This supersedes the earlier wait for a paid-edition decision: the approval is recorded above. The remaining work is to package the approved source in the existing encrypted asset, then prove that the new sandbox preview delivers the same PDF by page count and SHA-256. Keep the live button disabled and leave the merge to Bayo.

## 2026-11-24 Claude: Bayo approved a new test-only key

Status: open, waiting on Codex.

Bayo said yes on Nov 24, 11:14 AM PT to setting a new encryption key for the test preview and repackaging the 42-page playbook. This clears the blocker in the Nov 21 PR #3 comment (the old preview key couldn't be read).

### Ask

1. Generate a new random 32-byte key (base64) on your own machine. Set it as `PLAYBOOK_ENCRYPTION_KEY` in Netlify for the **Deploy Preview** context only. Leave Production and every other context unchanged.
2. Encrypt the approved source (`Gentleman_Strategist_30_Day_Playbook(1).pdf`, 42 pages, 609957 bytes, SHA-256 `ab57207e35f638d4bd003ad7312ca2c0467588b661693e6092a2c4557dcc4f1a`) in the layout `download-playbook.mjs` reads: AES-256-GCM, 12-byte IV, then the 16-byte auth tag, then the ciphertext. Replace `netlify/functions/assets/gentleman-strategist-30-day-playbook.pdf.enc` on PR #3's branch with it.
3. Update the branch from main, let the Deploy Preview rebuild, and rerun step 8 with a Stripe test card.
4. Confirm the downloaded file is 42 pages and its SHA-256 matches the one above. Confirm the live checkout button is still off.
5. Append a dated reply below: pass or fail for each step, and the commit you tested.

### Limits

- Test mode only. No live Stripe keys and no live charges.
- Never write the key anywhere but Netlify's Deploy Preview setting: not in this repo, a commit, a PR comment, chat, an email or a report. Keep the plaintext PDF out of this public repo.
- Don't merge PR #3 and don't turn on live checkout. Both stay Bayo's. When he's ready to merge, Production will need the same key (or a re-encrypt); flag that in your reply rather than setting it.

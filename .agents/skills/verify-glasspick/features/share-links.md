# Share links

Share links encode different proof surfaces: a `#gpp1=` live link while the
reveal is pending, plus a privacy-safe `#gp1=` stub (metadata only; the JSON
record is still required) and a full `#gp1=` record link after the draw - each
copy action confirms with a `Copied` state.

## Sub-features

- `share-live` copies the `#gpp1=` pending-reveal link (disclosure-gated: the
  entrant list travels inside the link); the button is
  `Copy entrant-revealing live link`.
- `share-stub` copies the minimal `#gp1=` proof stub; the button is
  `Copy privacy-safe link` and is not gated.
- `share-full` copies the full `#gp1=` record link; the button is
  `Copy full record link` and is disclosure-gated by its own checkbox.
- `share-feedback` shows `Copied` for ~2s on success and a clean error on
  clipboard failure; the label also reverts early if the disclosure
  checkbox is unticked mid-window, and the shared `copied` state moves to
  whichever link was copied last.

## How to get to it (user POV)

- On the commitment view, tick the live-link disclosure checkbox, then choose
  `Copy entrant-revealing live link`.
- On the completed record view, choose `Copy privacy-safe link`, or tick the
  full-link disclosure checkbox and choose `Copy full record link`.

## Driving it with gp-verify

Preconditions:

- A committed draw exists for the live link (run the draw recipe first, or
  seed `glasspick-pending-v2` via the app UI - not by writing storage
  directly).
  For stub and full links, also wait for `Run draw` and complete the draw so
  `glasspick-record-v1` exists.
- For real-copy success proofs, use the exact button label and expected envelope prefix with `copy-link`:

  ```bash
  node .agents/skills/verify-glasspick/gp-verify.mjs copy-link "Copy entrant-revealing live link" "#gpp1="
  ```

  Use `#gpp1=` only for `Copy entrant-revealing live link`.
  Use `#gp1=` for both `Copy privacy-safe link` and `Copy full record link`.
  The command grants clipboard access inside its own CDP session, commits a unique clipboard sentinel, clicks the button, waits for `Copied`, polls until the clipboard changes away from the sentinel, validates the link shape and expected envelope, and prints JSON.
  Do not split a real copy and its clipboard read across separate `eval` invocations.
  Chromium drops the permission overrides when the helper process exits.

- **Disclosure.** `eval` the live-link control: it must stay unavailable until
  the disclosure checkbox is checked; check it, then assert the button's
  `disabled` attribute clears.
- **Copy + feedback.** Run `copy-link` with the exact button label and envelope prefix.
  The command fails if the `Copied` feedback does not appear, so its JSON output is the feedback proof.
  Capture promptly if a screenshot is needed because the `Copied` label reverts after ~2s.
- **Link shape.** The produced link is never rendered in the DOM - clipboard only.
  Parse `text` from the `copy-link` JSON stdout.
  A live link must start `http://localhost:4173/#gpp1=`.
  Stub and full links must start `http://localhost:4173/#gp1=`.
  The whole URL must be at most 16000 chars
  (the app rejects only a full URL over 16000; the envelope layer bounds the
  payload the same way).
  Capture the full URL for downstream recipes - a truncated value is a damaged
  link by definition.
  The command requires the clipboard to move from its unique sentinel to a non-empty same-origin URL with the expected envelope before exiting zero, so stale success data cannot satisfy the proof.
- **Negative copy.** After a successful copy, first wait for the original enabled button label to return:

  ```bash
  node .agents/skills/verify-glasspick/gp-verify.mjs wait "[...document.querySelectorAll('button')].some(b => b.textContent.trim() === 'Copy entrant-revealing live link' && !b.disabled)" --timeout 5000
  ```

  Then click that exact label in an ordinary `eval`, without the `copy-link` clipboard grant:

  ```bash
  node .agents/skills/verify-glasspick/gp-verify.mjs eval "[...document.querySelectorAll('button')].find(b => b.textContent.trim() === 'Copy entrant-revealing live link')?.click()"
  ```

  Wait for `[role=alert]` to include `Could not copy the link to the clipboard`.
  Finally assert zero buttons read `Copied`.
  Use the corresponding original label when proving the stub or full-link failure path.

## Gotchas

- An ordinary `eval` click outside `copy-link` does not carry the clipboard
  grant, even in the same browser.
  The helper's focus emulation makes the real write fail with `Write permission denied`.
  The app normalizes that to `Could not copy the link to the clipboard`.
  Use `copy-link` for success proofs and the sequenced ordinary `eval` click above for the
  normalized failure proof - do not mix the two.
- Within the pending/record share surfaces there is one `[role=alert]` notice
  driven by one error state; a failed copy overwrites its text.
  The app shell can independently show a malformed-link route alert, and
  X-import-enabled builds have their own entry-form alert, so scope
  alert-count assertions to the surface under test.

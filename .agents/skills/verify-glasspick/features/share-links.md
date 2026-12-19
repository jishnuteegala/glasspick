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
- For real clipboard reads, launch Chrome with clipboard permissions; the
  feedback assertion needs only the label change, not the OS clipboard.

- **Disclosure.** `eval` the live-link control: it must stay unavailable until
  the disclosure checkbox is checked; check it, then assert the button's
  `disabled` attribute clears.
- **Copy + feedback.** Click the copy button, `wait` for a button whose text is
  `Copied`, `shot` the state. The `Copied` label reverts after ~2s - capture
  promptly.
- **Link shape.** The produced link is never rendered in the DOM - clipboard
  only. Inject a stub before clicking:
  `eval "navigator.clipboard.writeText = t => (window.__copied = t, Promise.resolve())"`,
  then `eval "window.__copied"` and assert it starts `http://localhost:4173/#gpp1=`
  or `http://localhost:4173/#gp1=` and the whole URL is at most 16000 chars
  (the app rejects only a full URL over 16000; the envelope layer bounds the
  payload the same way). Capture the full
  `window.__copied` string for downstream recipes - a truncated value is a
  damaged link by definition.
  Hash-only `nav` calls are same-document navigations, so re-injection is only
  required after a full load or reload; re-injecting before every copy is
  still safe.
  Reset `window.__copied` before each click so stale success data cannot pass
  a failed write.

## Gotchas

- The clipboard write itself can throw in headless Chrome (`Document is not
  focused`); the app normalizes that to `Could not copy the link to the
  clipboard`. Either grant clipboard/focus to prove success, or assert the
  normalized error to prove the failure path - do not mix the two.
- Within the pending/record share surfaces there is one `[role=alert]` notice
  driven by one error state; a failed copy overwrites its text.
  The app shell can independently show a malformed-link route alert, and
  X-import-enabled builds have their own entry-form alert, so scope
  alert-count assertions to the surface under test.

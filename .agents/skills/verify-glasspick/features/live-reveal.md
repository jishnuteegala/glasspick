# Live reveal

Live reveal shows a pending draw's countdown to its committed drand round, then
the winner announcement; its skip link moves focus without destroying the
`#gpp1=` payload fragment.

## Sub-features

- `reveal-countdown` renders the round countdown on a `#gpp1=` link.
- `reveal-winners` announces winners when the round resolves.
- `reveal-skiplink` keeps `location.hash` intact and moves focus to
  `#live-reveal`.

## How to get to it (user POV)

- Follow a `#gpp1=<envelope>` live link (from the share flow) - the envelope is
  the only way onto this route. Reloading `/` with `glasspick-pending-v2`
  stored restores the Draw tab's `Commitment locked` panel, not the reveal.

## Driving it with gp-verify

Preconditions:

- A real `#gpp1=` URL from the share recipe (the envelope is the only way in).

- **Countdown.** `nav` to the `#gpp1=` URL, then
  `wait "!!document.querySelector('.countdown-readout')"` before evaluating
  `.countdown-number` (monospace digits matching
  `/^\d{1,2}(:\d{2}){0,2}$/` - the regex caps at 99h, which covers any
  app-minted link's ~15s window; hand-built far-future envelopes can exceed
  it) and `h1.reveal-round` (`Quicknet round <n>`),
  `shot` it.
- **Skip link.** `eval` a `.click()` on `a.skip-link` (`Skip to live reveal`),
  then assert `eval "location.hash"` still equals the `#gpp1=...` payload and
  `eval "document.activeElement.id"` is `live-reveal`; `shot` focus on the
  reveal.
- **Winners.** Just wait: the committed round sits ~5 quicknet rounds (~15s)
  out and the page polls every 2s.
  `wait "!!document.querySelector('.winner-reveal,.notice-warn,.notice-fail')" --timeout 60000`;
  the combined predicate has three mutually exclusive terminal meanings.
  If `.winner-reveal` appears, `eval` the `.winner-list` names and the
  `Winner: @name` live-region text (`Winners: @a, @b` when the draw has more
  than one winner - assert the `Winners?: ` form, not a literal `Winner: `
  prefix), then `shot` it.
  If `.notice-warn` or `.notice-fail` appears instead, `eval` the notice text,
  capture the terminal relay state with `shot`, and do not evaluate
  `.winner-list`.

## Gotchas

- The stale service-worker profile is the classic false failure here: an old
  bundle loses the fragment on skip. Fresh profile, or `sw-clear` first.
- The reveal target is `tabIndex={-1}`; `document.activeElement.id` is the
  proof - a `location.hash` assertion alone misses the old anchor-nav bug.
- Countdown asserts should compare text shape (digits/round), not exact
  seconds remaining, which races the capture.
- The countdown phase only lasts until the round is due - approximately 15s
  after commitment when the link is copied and opened immediately.
  Every delay shortens it.
  `main#live-reveal` mounts in every phase, so wait on `.countdown-readout`
  for countdown evidence and be ready to land straight on winners; mint a
  fresh link and nav immediately to catch the countdown.
- Winners need exact-round consensus from both live drand relays.
  If either relay stays unreachable through a ~30s grace period, or neither
  the chain-info nor latest-round synchronization succeeds inside ~10s, the
  page lands on an `unavailable` phase showing `.notice-warn`, a
  `#manual-beacon` textarea, and `Retry relays` - a real terminal state, not a
  hang.
  A wrong round lands on the `mismatch` phase with a `.notice-fail` alert when
  every relay failure is a mismatch.
  Disagreement between two answering relays is always a mismatch.
  An outage mixed with a wrong-round response is classified as unavailable instead.
  Do not sit in a winner-only wait through an offline run; wait for the winner
  or a terminal notice with `--timeout 60000` to cover the countdown, grace
  window, poll interval, and relay timeout.

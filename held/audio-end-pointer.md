# HELD: not a PR. Open after #1421 lands (same protocol file).

# Held: input.audio.end carries the pointer the app sends (#protocol)

Open after #1421 lands (same spec file). Patch: `/downloads/held-protocol-audio-end-pointer.patch`
(2 files, +35/-2: `protocol/freefall-protocol.v1.json` +16/-2, `tests/test_protocol_spec.py` +21).
Prepared on upstream main `9f629e4`, uncommitted, ruff 0.17.6 clean.

## What is wrong

`protocol/freefall-protocol.v1.json` routes `input.audio.end` to `$defs/Empty`, which is
`additionalProperties: false` with no properties. But every push-to-talk release from the Mac app
carries a pointer:

- the app sends it (`app/Sources/FreefallClient/ClientSession.swift`, `endAudio()`:
  `send(EventType.inputAudioEnd, ["pointer": ClientState.Point(...)])`);
- the brain reads it (`src/freefall/server/session.py`, the `input.audio.end` branch:
  `self.request_pointer = _point(d.get("pointer"))`) and uses it for instant commands, so a spoken
  "click" or "scroll" lands where the user pointed;
- our own tests send it (`tests/test_instant.py:470`, `tests/test_issue264_ptt.py:17`).

So the published contract cannot express what both ends of it do. A client written against the spec
(the Rust clients being built in #558, or any third party) sends `{}` and loses the target: the
spoken click lands at the pointer from the popover instead of the one the user was pointing at. A
strict validator would reject the app's own event.

The protocol file is the repo's source of truth ("change it first, then the brain and the clients"),
so this is the spec that is wrong, not the app.

## Reproduction on main (9f629e4)

```python
>>> errors({"type": "input.audio.end", "data": {"pointer": {"x": 132.0, "y": 74.0}}})
["data: Additional properties are not allowed ('pointer' was unexpected)"]
```

## The change

- New `$defs/AudioEnd`: `x-events: ["input.audio.end"]`, `x-direction: client-to-brain`,
  `additionalProperties: false`, one optional `pointer` object (`x`, `y` numbers, both required,
  no extra fields), examples `{}` and `{"pointer": {"x": 132, "y": 74}}`.
- `$defs/Empty` keeps `live.stop` only.
- The envelope rule for `input.audio.end` points at `AudioEnd`.
- No `x-swift`: the app sends the payload as a dictionary, so no Swift struct is needed and the
  Codable-agreement test is untouched.

## The test

`test_push_to_talk_release_carries_the_pointer_the_app_sends`, in `tests/test_protocol_spec.py`:

- reads `ClientSession.swift`, finds `endAudio()`'s payload and asserts it names `"pointer"` (so the
  test breaks, loudly, if the app stops sending one);
- reads `session.py` and asserts the brain's `input.audio.end` branch reads `_point(d.get("pointer"))`;
- validates the app's exact shape, accepts `{}` from a client with no pointer, and rejects a
  non-numeric point and an unknown field.

It fails on main with `Additional properties are not allowed ('pointer' was unexpected)` and passes
with the spec change.

## What I ran

- `.venv/bin/python -m pytest tests/test_protocol_spec.py -q`: 11 passed (10 before the change; the
  new one fails on main, checked with the spec reverted and the test kept).
- `.venv/bin/python -m ruff check tests/test_protocol_spec.py`: clean; `ruff format --check`: clean.

## Notes for whoever opens it

- Body should say the brain and the app already do this; the PR changes the contract and its test,
  nothing else, and needs no client change.
- Nothing in `clients/` or `app/` is edited, so it does not collide with the Rust client work.
- `input.text.append` also has its `pointer` read by the brain (`session.py:699`) but no client sends
  one; that read is dead today and is deliberately left out of this patch.

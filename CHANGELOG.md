# Changelog

## 0.4.1 (2026-11-30)

- A tag lifted near the end of an episode counts it as heard when it comes back: a series goes to the next album or
  episode from its beginning, instead of playing the last minutes (found in a house test: a TKKG episode resumed
  only its outro). Near the end: the last track of an album or playlist, or less than the set time left of an
  audiobook, podcast episode or song. With one album chosen it starts again; anything that is not a series starts
  again from the beginning.
- New box setting "Count as heard in the last" (default 3 minutes).
- A saved place now records the track number, the number of tracks and the track's length. Places saved by
  earlier versions never count as near the end.

## 0.4.0 (2026-11-27)

- Tags instead of cards everywhere (page, notifications, settings, guides, firmware 0.2.0); older boxes keep working.
- A music account per box: with two accounts of a service in Music Assistant, two boxes play at the same time.

## 0.3.6

- Tag ID on every tag and on the box rows, the name of the tag on a box; the Spotify rate limit in the setup guides.

## 0.3.5 (2026-11-22)

- A tag put back only resumes the speaker if it still holds the tag's music; otherwise the tag starts its own again.

## 0.3.4 (2026-11-22)

- The Speldosa mark as the integration icon (`brand/` folder, Home Assistant 2026.3 or later).

## 0.3.3 (2026-11-22)

- Album titles without the artist prefix, so episode numbers and the suggested album choice work.

## 0.3.2 (2026-11-22)

- The Speldosa mark as the sidebar icon.

## 0.3.1 (2026-11-22)

- Manifest category; CI actions on Node 24.

## 0.3.0 (2026-11-22)

- First public beta: the Speldosa page in the sidebar, search Music Assistant, album and episode modes, heard to the
  end, start volume, leave a speaker group, English and Swedish, setup guides.

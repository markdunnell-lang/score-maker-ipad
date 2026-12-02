# Score Maker on the iPad

Plays the songs that Score Maker (on telstar) has made, straight from Dropbox, with no computer on.

- Open **https://markdunnell-lang.github.io/score-maker-ipad/** in Chrome or Safari on the iPad.
- Sign in to Dropbox once (the iPad remembers), then Share → Add to Home Screen.
- Song list (search, newest first, A–Z, by artist) → a song: the score as Score Maker drew it, the bar being
  played lit in orange; play along with the original, the piano only, the backing or bass + drums; speed
  40–125% with the pitch kept; loops (tap two bars, or type them), sections and loops saved on telstar.
- Songs you have opened are kept on the iPad, so they open quickly and play without a connection.

## How it works

Score Maker v9.47 writes, inside Dropbox:

- `MUSIC LEARN/Score Maker/iPad/index.json` — the song list;
- `<song folder>/ipad/song.json` — bar times, markers, saved loops, key, tempo;
- `<song folder>/ipad/*.mp3` — the sounds;
- `<song folder>/pages/pageN.svg` — the score pages (as on the PC).

This page signs in with Dropbox OAuth 2 (PKCE: there is no secret in it) and only reads those files.
It needs a Dropbox app (scoped, Full Dropbox, `files.metadata.read` + `files.content.read`) whose redirect
URI is this page's address; its app key is in `index.html` (`APP_KEY_BUILTIN`).

Nothing from the songs is stored in this repository.

# Dedications...

**A late-night café for the songs that hold your people.**

Every song is tied to a person and a moment. Dedications turns those songs into a place you can walk through: a warm café where you tune an old radio back to a year, watch that year's memories roll past on a film reel, and open one to hear the song, see the photos and read the letter that goes with it.

**Live demo:** https://claude.ai/artifact/1R9aqsAJ7DDC3C3NyabHCX

---

## The story, start to finish

1. **Walk into the café.** Drag, scroll or use the arrow keys to move between three rooms. Lamps flicker, steam rises from the cups, rain runs down the window.
2. **Tune the radio.** Spin the dial to a year. The amber display behind the speaker grille shows the station. Press play, or tap the dial.
3. **The film reel.** The radio dives into its speaker and a film strip unrolls with every memory from that year. A **+** frame adds a new one.
4. **The memory.** It opens like a short film: *"a song, dedicated to Nate · with love, from me · grade 11, 2021"*. The camera pulls back onto a film frame on a café table, the photo develops from white, the song starts, and a handwritten letter and voice note drift in.
5. **Blind Sides.** When you send a dedication, your friend can't read your side until they write what *they* remember. Then both sides appear on a cassette.

## Things to find in the café

| Spot | What it does |
| --- | --- |
| The mailbox | Write a new dedication |
| The radio | Tune back in time · **Catch a song** lives on its brass plate |
| The bookshelf | The memory shelf: every song you sent and every song sent to you, tucked between real books, filtered by sent/received and laid out by year |
| The cake domes | Jump to this year's film reel |
| The record wall | Café music, or paste any Spotify playlist |
| Free tables | Order a coffee and a croissant |
| Lamps and windows | Switch lights on and off, make it rain, let the night in |

## Features

- **Catch a song:** grab what's playing on your Spotify, or recognise a song playing around you with the mic
- **Dedications to friends or to future you:** air it now, on a birthday, or in a year
- **Photos, videos and voice notes:** from your phone gallery or Google Photos
- **Edit anything you wrote:** your dedications and your replies
- **Private links:** friends can open a dedication without an account

## Built with

- One self-contained `index.html`: vanilla JavaScript, HTML and CSS, no framework or build step
- **Spotify Web API** (PKCE, in the browser) for recently played, search and now playing; Spotify embeds for the café playlist
- **Apple Music (MusicKit JS)** as an alternative music source
- **Google Photos Picker API** for attaching photos and videos
- **AudD** for recognising songs playing nearby
- **Firebase Auth + Firestore** for accounts, sending dedications and Blind Sides replies
- **Web Audio API** for dial clicks, radio static and the café ambience
- CSS 3D transforms, masks and keyframes for the walk-through, the radio dive, the film reel and the memory sequence

## Run it

Open `index.html` in a browser. Keep the `.jpg` files in the same folder.

It runs in **demo mode** with sample memories until it's hosted on a real web address (e.g. GitHub Pages) with keys added to the `CONFIG` block at the top of the script. The in-app **Connections** page explains each key and includes the Firestore security rules.

## Team

- **Shreeya** · [@ShreeyaV1](https://github.com/ShreeyaV1)
- **Prathiksha** · [@prathikshab05](https://github.com/prathikshab05)

# ⚽ Ronaldo road to 1000

A fan website that follows Cristiano Ronaldo's road to 1,000 official career goals.

**991 goals. 9 to go.** (16 December 2026)

![The website: a 3D glass trophy filled with footballs](preview.jpg)

## Features

- **3D glass trophy:** filled with footballs, one for every goal. Click it and the balls jump.
- **Goal counter:** the number counts up as you scroll.
- **He scored! +1:** drops a gold ball into the trophy, with confetti.
- **SUIIIII marquee:** moving text and a photo reel you can drag.
- **1,000 dots:** every goal, coloured by team. Tap a team to light up its goals.
- **Stadium:** take the shot and watch the crowd celebrate.
- **Music:** an original stadium beat, or a song you choose from your device.
- **Works on phones and computers.**

## Run it

Download the files and open `index.html` in your browser. There is nothing to install. You need internet for the 3D library and the fonts.

Browsers block sound until you touch the page, so the music starts on your first click.

## Your photos, songs and goals

Everything you add on the page (photos, songs and +1 goals) is saved only in your own browser. Nothing is uploaded, and other visitors can't see it.

## Update the goal count

When he scores, open `index.html` and change:

| What | Where |
| --- | --- |
| Total goals | `BASE` |
| Goals for each team (must add up to `BASE`) | `TEAMS` |
| His last six goals | `RECENT` |
| Total and date in the footer | search for `16 December 2026` |

The trophy, the dots and the "goals to go" text update by themselves.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website |
| `favicon.svg` | The trophy icon in the browser tab |
| `preview.jpg` | The picture at the top of this page |
| SUIIIII folder | The SUIIIII sound clip |
| Song folder | The song used with the page, "Till I Collapse" by Eminem |

## Sounds

The page does not play the files in these folders by itself. To hear a sound on the page, go to **Your song** and choose it:

- **Choose SUIIIII sound:** pick the clip from the SUIIIII folder. It plays when you press **SUIIIII!**, add a goal or score in the stadium.
- **Choose song:** pick your own copy of any song. It replaces the stadium beat.

Your browser remembers both. "Till I Collapse" belongs to its owners and is not part of this project.

## Built with

- HTML, CSS and JavaScript
- [Three.js](https://threejs.org) for the 3D trophy
- [Lenis](https://github.com/darkroomengineering/lenis) for smooth scrolling
- Google Fonts: Bagel Fat One and Outfit
- Help from Claude AI

## Credits

Goal numbers come from [The Road to 1000 Goals](https://theroadto1000goals.com/) and [The Sports Cast](https://thesportscast.net/2026/12/16/how-many-goals-does-ronaldo-have/). Some outlets count one goal fewer.

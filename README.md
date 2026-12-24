# ⚽ Ronaldo road to 1000

A fan website that follows Cristiano Ronaldo's road to 1,000 official career goals.

**992 goals. 8 to go.** (23 December 2026)

**[Open the live website](https://menna9191.github.io/CR7-road-to-1000-goooal/)**

![The website: a 3D glass trophy filled with footballs](preview.jpg)

## Features

- **3D glass trophy:** filled with footballs, one for every goal. Click it and the balls jump.
- **Goal counter:** the number counts up as you scroll.
- **Updates by itself:** new goals appear a few hours after he scores.
- **He scored! +1:** drops a gold ball into the trophy right away, with confetti.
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

## Automatic goal updates

Every 3 hours, a GitHub Action reads the full list of Ronaldo's goals from [The Road to 1000 Goals](https://theroadto1000goals.com/). When he has scored, it updates `goals.json`, and the website shows the new count, the new dots, his last goals and a gold ball in the trophy. Visitors who come back see a SUIIIII celebration.

To check for goals right now, open the **Actions** tab, choose **Update goals and publish**, and press **Run workflow**.

If the goal list can't be read, the website keeps the last count.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website |
| `goals.json` | The latest goal count, updated by GitHub |
| `.github/workflows/update-goals.yml` | Checks for new goals and publishes the website |
| `CR7/favicon/` | The icon in the browser tab |
| `preview.jpg` | The picture at the top of this page |
| `pics/` | Photos to add to the reel |
| `suiii sound/` | The SUIIIII sound clip |

## Sounds

The page does not load these folders by itself. Use **Add photos** for the pictures. For sounds, go to **Your song**:

- **Choose SUIIIII sound:** pick the clip from `suiii sound/`. It plays when you press **SUIIIII!**, add a goal or score in the stadium.
- **Choose song:** pick your own copy of any song. It replaces the stadium beat.

Your browser remembers both.

## Built with

- HTML, CSS and JavaScript
- [Three.js](https://threejs.org) for the 3D trophy
- [Lenis](https://github.com/darkroomengineering/lenis) for smooth scrolling
- Google Fonts: Bagel Fat One and Outfit
- Help from Claude AI

## Credits

Goal numbers come from [The Road to 1000 Goals](https://theroadto1000goals.com/) and [The Sports Cast](https://thesportscast.net/2026/12/16/how-many-goals-does-ronaldo-have/). Some outlets count one goal fewer.

This is an unofficial page made by a fan. It is not connected to Cristiano Ronaldo, his clubs or his sponsors.

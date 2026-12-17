# 🎂 Happy Birthday, Pookie! 💖

A birthday surprise website made with love, with a swipeable slide show of photos and videos, a love letter, a playlist, and a live countdown to **December 21st**.

## ✨ What's inside

| File | What it is |
| --- | --- |
| `index.html` | The main birthday slide show (39 slides) with a video background |
| `countdown.html` | A countdown page with a round photo and progress ring |
| `countdown-video.html` | The countdown with one video playing in the background |
| `countdown-videos.html` | The countdown with several videos playing one after another |
| `README.md` | This file |

## 🎁 Features

- Opening screen ("A surprise for Pookie") with an **Open** button
- Silent videos looping behind every slide, with a soft pink tint
- Photo slides as tilted polaroids with handwritten-style captions
- Video slides she can tap to play with sound
- Love letter, coupons, promises, gift boxes, and a playlist with links to Spotify
- Live countdown to December 21st, and a confetti finale
- Progress bar at the top, and a "Watch again" button at the end
- Works on phones and computers (swipe, tap the arrows, or use the arrow keys)

## 🚀 How to view it

**On your computer or phone:** download the files and open `index.html` in a browser. No install or setup is needed.

**Online with GitHub Pages:**

1. Upload all the files to a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Pick the **main** branch and the **/ (root)** folder, then **Save**.
5. After a minute or two, your site is live at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

The countdown pages are at the same address with the file name added, for example `.../countdown-videos.html`.

## ✏️ How to customize

Everything is plain HTML, so you can open a file in any text editor and use search to find the text you want to change.

- **Captions and messages:** search for the words on the slide (for example `Mom's love`) and replace them.
- **The love letter:** search for `My dearest Pookie`.
- **The signature:** search for `Forever yours`.
- **Birthday date:** search for `getMonth()===11&&n.getDate()===21` and `new Date(n.getFullYear(),11,21)`. The month counts from 0, so `11` is December and `21` is the day.
- **Playlist songs:** search for `open.spotify.com/search`, then change the song and artist in the link and on the card.

## 🔒 Privacy note

The photos and videos are stored **inside** the HTML files. If you put this project in a **public** repository, anyone with the link can see them. Keep the repository **private**, or remove the personal photos, if you only want her to see it.

## 🛠️ Built with

Plain HTML, CSS and JavaScript. Fonts are Dancing Script and Poppins from Google Fonts, and they fall back to system fonts if they can't load. There are no other libraries.

## 💌 Made for

Pookie, on her birthday. Happy Birthday! 🎉

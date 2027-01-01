# SparkyTube fixes (Dec 31, 2026)

Fixed file: `sparkytube.html`. Your pasted page is saved unchanged as `original.html`.
The design, colors, layout, tabs, player, posts, radio, live, saved videos, search and footer are the same. The footer still links to https://www.joshthesparky.com and ask@joshthesparky.com.

## What was wrong and what it is now

1. **Every series and chip showed the wrong playlist.** This was the main mix-up. Without an API key, the page reads playlists with one hidden YouTube player that it reuses. That player keeps reporting the videos of the playlist it loaded *before*, so each chip showed the previous chip's videos:
   - Latest stream replays showed the Radio Podcast playlist (22 episodes).
   - Deep NEC Web Browsing showed the one stream replay, "I'm Back."
   - Binge Study showed Deep NEC.
   - NEC Definitions showed Binge Study.
   - Breaks Down the NEC showed NEC Definitions.
   - Shorts showed Breaks Down the NEC.

   Now each playlist is read with a fresh hidden player, so every chip and series shows its own videos.

2. **Deep NEC Web Browsing was set to `reverse: true`.** Your playlist already starts with the newest episode (Ep. 17), so reversing it put Ep. 1 first. It now uses the playlist's own order, newest first. The series setting is now called `order`, with three choices: `"playlist"`, `"reverse"` and `"episode"`.

3. **NEC Definitions A-Z had Ep. 4 at the very bottom,** after Ep. 1, because that's where it sits in the playlist. This series now sorts by episode number, newest first, so it runs Ep. 24 down to Ep. 1 with Ep. 4 in its place. The chip is renamed from "NEC Definitions" to "NEC Definitions A-Z" to match the playlist title.

4. **Binge Study listed one video twice** (Brain Busters Part 5, UG-YmJCzGNs). Repeated videos are now shown once, so it has 70 cards instead of 71.

5. **Home "All" showed many episodes twice,** once as the video and once as the audio copy from your Radio Podcast playlist. It now hides a podcast copy when the video version with the same title is also there. That takes it from 93 to 81 cards. Podcast episodes that have no video version stay.

6. **Two of your series were missing.** Added:
   - Brain Busters: playlist PLP3PFt3hLn9U, "JoshTheSparky LIVE: 10 NEC 2026 Brain Busters | 5-Part Breakdown", 6 videos, Part 5 down to Part 1.
   - Sparky Reviews: playlist PLOz-zFNk0sVI, "Honest Apprentice Reviews (www.JoshTheSparky.com)", 5 videos.

7. **Shorts couldn't load.** YouTube refuses to play the Shorts playlist (UUSH...) inside an embedded player (error 150), and a browser can't read YouTube's feed directly. Before, the Shorts tab only showed something because of bug 1. Now, if the Shorts playlist won't load, the tab uses a list of your 100 newest Shorts saved from your channel on Dec 31, 2026. If you add an API key later, it loads Shorts live instead.

8. **Small fixes:**
   - The schedule's "Nothing scheduled" text used a style named `meta` that doesn't exist. It now uses `m`, so it shows in the dim color.
   - The "Today" card on the schedule used a style named `pin` that didn't exist. It now gets a thin gold border.
   - Search results no longer list the same video twice.

## Checked and left as is

- The playlist IDs in your file are real. Your channel uses short IDs like PLOie-_divhWg, and each one matches its series on your Playlists tab.
- LISTS are correct: UULF… is your long videos (93), UUSH… is Shorts, and UULV… is past streams (1 video, "I'm Back.").
- Twitch is `joshthesparky4` and Kick is `joshthesparky`. Both match the links on https://www.joshthesparky.com/live.
- The Schedule tab reads your schedule sheet correctly.
- Posts (22) and Radio (22 episodes) load and are sorted newest first.

## Not included or not verified

- Your Playlists tab also has playlists made of other creators' videos: Theory, Calculations, Starter Videos, and 680 Pools - Master The NEC. I didn't add them as series. There are also small playlists: Sparky Monthly Newsletter, Sparky's Journal, Weekly Reports, [JTS-TV] Study Programming, Question Of The Week, JoshTheSparky.com: Demonstration, and JoshTheSparky LIVE. Tell me if you want any of these as series chips.
- The Radio Podcast playlist (PLXtytvQM2Nfo) isn't a series chip, because the Radio tab already covers the podcast.
- The Shorts fallback is a snapshot of the 100 newest Shorts. Newer Shorts won't appear there until the Shorts playlist loads in the player or you add an API key.
- The GitHub repo joshthesparky/joshthesparky-embeds and joshthesparky.github.io/joshthesparky-embeds both return 404, so I couldn't compare against earlier embed code there. I compared against the SparkyTV and SparkyTube code on your Google Site instead.
- Live players and chat were checked only for the right addresses, not for playback while you're live.

## Google Sites embed hardening (Dec 31, 2026)

All of the series and sorting fixes above are still in this file.

- **Twitch:** The player now lists joshthesparky.github.io, sites.google.com, www.joshthesparky.com and joshthesparky.com, plus the page's own address and every page that embeds it, including Google's googleusercontent.com frames. Kick's player and the Restream chat don't use this setting, so their addresses are unchanged.
- **Links:** Every link opens in a new tab with target="_blank" and rel="noopener". The page doesn't navigate the Google Site around it.
- **Saved videos:** Browser storage was already protected with try/catch. If the browser blocks storage, the page still works and saved videos last until the page is closed.
- **Copy link:** If the embedded page can't copy to the clipboard, it now shows the link on the page so you can copy it yourself.
- **Layout:** The page itself now scrolls inside an embed of any height, including 600–1000px. The side menu stays visible on desktop, and the bottom menu stays at the bottom on phones.
- **Schedule:** Fixed an error that happened if you left the Schedule tab before the schedule finished loading.

## How to embed in Google Sites

1. In the GitHub repo **joshthesparky/joshthesparky-embeds**, upload this file as **embeds/sparkytube/index.html**. GitHub Pages serves index.html automatically when someone opens that folder. Make sure GitHub Pages is turned on for the repo.
2. In Google Sites, open the page where you want it and choose **Insert → Embed → By URL**. Paste:
   https://joshthesparky.github.io/joshthesparky-embeds/embeds/sparkytube/
3. Make the box full width and drag it to about **800px tall**. Anything from 600 to 1000px works. Publish the site and check it on a phone and a computer.
4. To open SparkyTube directly on the Live tab, use the same URL followed by **?view=live**.
5. **Keep the old /sparkytube pages on your site**, such as /sparkytube/deep-nec-web-browsing-series, /sparkytube/feed and /sparkytube/timeline. Existing posts and weeklies link to them. You can hide those pages from the menu instead of deleting them.

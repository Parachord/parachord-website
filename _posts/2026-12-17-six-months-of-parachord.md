---
layout: post
title: "Six months of Parachord, in one post"
date: 2026-12-17
author: "J Herskowitz"
category: "Update"
---

The last time I wrote here was June, about [playlist sync nearly sinking me]({% post_url 2026-06-25-keeping-playlists-in-sync %}). I meant to keep posting. Instead I kept shipping (and traveling, and visiting family & friends, and [making music](https://quarantineangst.com)), so the blog went quiet for six months while the desktop app went through eleven releases and the mobile apps went out to anyone who wants them.

So this is the catch-up post. It is long, because a lot happened, but you can skim the headings and stop wherever you like.

## TL;DR

- **Parachord is on your phone and in your car.** The iOS beta is on TestFlight, the Android beta is on Google Play, and both work with CarPlay and Android Auto(motive).
- **A new Home** that is built to get you playing in one click, including picking up whatever you didn't finish.
- **Many more places to play from**: Amazon Music in HD and Dolby Atmos, full Apple Music tracks on Windows and Linux, Bandcamp and SoundCloud inside the app, and your own Plex or Subsonic server.
- **Your music files and your server's library are part of your Collection**, next to everything you've saved from your services.
- **Plug-ins do a lot more.** They used to search and play. Now they bring in playlists, recommendations, mixes, charts, bios and loves, and you choose what each one is used for.
- **Parachord and Achordion work together more closely.** Achordion links play in Parachord, Parachord's share links go to Achordion pages, and Critical Darlings comes from Achordion now.
- **Discovery grew up**: recommendations grouped by why they were picked, listeners who share your taste, pick-your-chart Pop of the Tops, and Shuffleupagus with any AI model you like.
- **It's so much faster.** Search answers in under a second, and the freezes are gone.
- **Other people are building it with me now**, which is both exciting and stressful tbh.

## On your phone, and in your car

In June I had the iOS app working on my iPad and was nervous about shipping it. It's out now. The [iOS beta is on TestFlight](https://testflight.apple.com/join/zXvg5zxK) for iOS 17 and up, and the [Android beta is on Google Play](https://play.google.com/store/apps/details?id=com.parachord.android) (join the [Parachord-Testers group](https://groups.google.com/g/parachord-testers) first, which is a Google Play requirement for betas). Both have CarPlay and Android Auto built in, so your whole library, every source, comes along in the car.

![Parachord's Now Playing screen in Android Auto, with the album cover, track title and playback controls on a car display.](/assets/screenshots/car/android-auto-now-playing.png){:style="display: block; max-width: 100%; margin: 1.5rem auto; border-radius: 8px;"}

*Now Playing in Android Auto.*
{:style="display: block; max-width: 100%; margin: 0 auto 1.5rem; text-align: center; font-size: 0.875rem; color: #6b7280;"}

The mobile apps now share one engine under the hood (that's what [the re-architecture]({% post_url 2026-04-12-why-were-re-architecting-before-shipping-android %}) was for), and a lot of the desktop work below started as "mobile does this, desktop should too," or the other way round. Keeping the three platforms in step is a big part of how I spend my time now.

## A new Home

Home used to be a page of things to browse. Now it's built around one question: what do you want to play right now?

- **Jump back in** puts your freshest playlist, your recent loves, the album behind your latest love and a mix made from your listening one click away. As of this week it also offers the playlist, album or mix you started and didn't finish, with how far you got ("12 of 40 played"), and Play picks up where you stopped. That includes playlists you never saved, like a weekly mix.
- **Made from your listening** puts your services' play-history mixes in one row: Apple Music's Heavy Rotation, ListenBrainz's Daily and Weekly Jams, and the like.
- **Your playlists, freshest first**, ordered by when their tracks last changed, so a playlist that refreshes itself stays up front.
- **A new first run.** On a new install, Home walks you through three steps (connect your services, bring in your music, start listening), then gets out of the way.

## Many more places to play from

Parachord's whole idea is that you shouldn't have to care which service a song lives on. That only works if Parachord can actually play from the services you use, so a lot of this year went into that.

- **Amazon Music** plays in Parachord's own player now, rather than inside a hidden Amazon web page. You can pick its stream quality, up to lossless HD, and turn on Dolby Atmos. It also works if you don't have Music Unlimited - those old MP3s you bought from Amazon will now stream directly in Parachord.
- **Apple Music** plays full tracks on Windows and Linux, not just on the Mac.
- **Bandcamp and SoundCloud** play inside the app, with seek, volume and the queue moving on, instead of in a little floating window or your browser. Bandcamp's Buy button is still there, and Parachord now only offers the Bandcamp tracks you can actually stream.
- **Your own music server.** Plex and Subsonic (Navidrome, Jellyfin and friends) are plug-ins now. They play your server's library, show it in your Collection, import its playlists, and can report your plays back to the server.
- **When a source fails, the next one plays.** If Amazon can't start a track, Apple Music can only offer a 30-second preview, or your server has dropped a song since you saved it, Parachord moves on to your next available source instead of stopping with an error.

## Your music, in one Collection

The files in your music folders are part of your Collection now, next to the albums and artists you've saved from your services. Something you have both as a file and on Spotify shows up once, with every place it can play from. The same goes for your Plex or Subsonic library.

Your local files appear in your Collection, but Parachord never pushes them to your Spotify library or marks them as loved somewhere just because they're on your disk.

Network shares work as music folders. The tag editor saves to FLAC, M4A, Ogg and WAV files, not just MP3. And you can now pick which edition of an album to show, the deluxe or the original, or the one Apple Music or Bandcamp has.

## Discovery

- **Recommendations come in sections**: Songs, Albums, Artists, Playlists and Listeners, each one mixing what every service you use suggests, Shuffleupagus included, grouped by why it was picked. Apple Music and Amazon Music picks are in there too once you sign in.
- **Find listeners who share your taste.** The Listeners section suggests people whose recent listening is close to yours, from ListenBrainz and your Last.fm friends' friends.
- **Pop of the Tops lets you pick the chart**: Apple Music by country, Last.fm worldwide or by country, or what everyone on ListenBrainz played this week.
- **Artist pages pull from more places**: top tracks and related artists from every plug-in that has them, and a choice of whose bio to read (Wikipedia, Discogs or Last.fm).
- **Shuffleupagus works with any AI model**: besides the named providers, it can talk to any OpenAI- or Anthropic-compatible endpoint, including one you run yourself with LM Studio, llama.cpp or Ollama. You can also ask it for a fresh batch of suggestions from the Recommendations page.

![Parachord's desktop Home showing "Albums you might love", with picks from Apple Music, Amazon Music and Shuffleupagus mixed in one row and a filter for each.](/assets/home.png){:style="display: block; max-width: 100%; margin: 1.5rem auto; border-radius: 8px;"}

*Albums you might love, on Home: picks from Apple Music, Amazon Music and Shuffleupagus in one row.*
{:style="display: block; max-width: 100%; margin: 0 auto 1.5rem; text-align: center; font-size: 0.875rem; color: #6b7280;"}

## Playlists and sync

The sync engine from June shipped in July as an opt-in preview, and almost every release since then has fixed something it got wrong in the real world, which is exactly what I asked for in that post. Thank you to everyone who reported the weird ones.

The visible parts:

- **Each playlist shows where it syncs**: its source, its mirrors, and arrows for which way changes flow, with a menu to start or stop syncing to each service.
- **Duplicate playlists can be merged**, and no new ones appear. If you ended up with the same playlist from Spotify and from Apple Music, Parachord shows you the pair and tells you which songs are only in one copy before anything is removed.
- **Loves are part of sync.** A track you love can reach every service that has loves, and you can bring in your loves from Last.fm, ListenBrainz, Amazon, Plex and Subsonic. Parachord never removes a love anywhere.
- **A deleted playlist stays deleted**, and "keep local only" sticks.

I'm not going to lie, there is still more work to do here - but it is getting better. Don't hesitate to file bugs if/when you see them.

## Plug-ins do a lot more

When I [first wrote about plug-ins]({% post_url 2026-01-22-deep-dive-plugin-system %}), they mostly did one job... find a song on a service and play it. This year they turned into the way almost everything gets into Parachord.

- **Playlists.** A plug-in can bring in playlists. Your Plex or Subsonic server's playlists show in its settings with an Import button, and you can keep one updated or save it as it is.
- **Recommendations.** Apple Music and Amazon Music now feed the Recommendations page with their mixes, albums and playlists picked for you, next to Last.fm, ListenBrainz and Shuffleupagus. A plug-in can also fill Home's "Made from your listening" row and suggest listeners who share your taste.
- **More of the artist page.** Top tracks, related artists, Spinoff and bios ask every plug-in that has an answer, so one service being down or not knowing an artist doesn't leave a page empty.
- **Charts and loves.** Pop of the Tops takes its charts from plug-ins, and loves can be imported from and sent to any service whose plug-in supports them.
- **You choose what each one is for.** Under each plug-in's switch you can turn off Play from it, Use metadata from it and Use recommendations from it separately. Keep Amazon for its recommendations and stop it playing, say, or the other way round.

The part I care most about is that none of this is written for one service. Each plug-in says what it can do, and the app asks every plug-in that can. A new service is a new plug-in, not a change to the app, and plug-in updates install themselves, so fixes reach you without waiting for a Parachord release.

## Parachord and Achordion, closer together

[Achordion]({% post_url 2026-05-04-introducing-achordion %}) is the website that goes with Parachord, built on ListenBrainz. In May I wrote about [how the two fit together]({% post_url 2026-05-18-achordion-the-community-layer %}). Most of what follows is new since June, and the rest gives the full picture:

- **Achordion links play in Parachord.** Drag a song, album or playlist link from Achordion onto the player or the queue and it plays from your own services.
- **Parachord's links go to Achordion.** Share a track, an album or a playlist and the link opens its Achordion page, which anyone can open in a browser, whatever service they use. ListenBrainz playlists and profiles and a friend's track link there too.
- **Achordion embeddable players let artists promote their music everywhere.** A single link or embed provides listeners with options to play from a multitude of services - no need for them to have Parachord or have an Achordion account.
- **Shared playlists show every copy.** When a playlist you sync through ListenBrainz changes, Parachord tells Achordion where its Spotify and Apple Music copies are. Its Achordion page then lists all of them, so a friend on another service can open it in theirs.
- **Critical Darlings comes from Achordion.** The feed behind the page of critically acclaimed albums was being shut down, so Achordion now builds it, and Parachord reads it from there.
- **Every play helps the next person.** When a song plays, Parachord tells Achordion which services it was found on, with no personal data attached. That builds a shared, open table of "this recording is here on Spotify, here on Apple Music," so the next person finds it faster. In July I opened that table as a public, read-only API, so MusicBrainz and anyone else can use it too.

Achordion also has something new of its own this month: Rewound, a year in review of your listening (available at any time of the year) that you can share. Here's [my 2026 Rewound](https://achordion.xyz/user/jherskowitz/rewound/2026).

## The open music world had a bumpy year

Parachord is built on open music data. MusicBrainz is where it learns what an album is, which songs are on it and which recording is which, and ListenBrainz is where your listening history and shared playlists live. I believe in both projects, and I want Parachord to make them stronger, not just lean on them.

It has been a rough few months for them, though. MetaBrainz, the small nonprofit that runs both, has been open about why in [Growing pains](https://blog.metabrainz.org/2026/08/19/growing-pains-an-update-on-the-listenbrainz-service-status/). ListenBrainz grew faster than its infrastructure, and the team is rebuilding the core of it while keeping it running (and fighting off bots). That's a good problem to have, but a hard one.

Meanwhile Last.fm went the other way. [From December 1](https://support.last.fm/t/api-keys-will-require-pro-from-1st-december/121030), creating a Last.fm API key needs a paid Last.fm Pro account, and so does nearly everything a key can do except scrobbling. After a lot of pushback, Last.fm [kept scrobbling free](https://support.last.fm/t/api-update-pro-will-not-be-required-to-use-scrobbling-methods/121188) for existing keys, but reading anything back, such as your history, your charts or an artist's details, now costs money. That closes a door that has been open to hobby projects like mine for a very long time.

Here's what I did about all of that:

- **Parachord keeps working when MusicBrainz doesn't.** An album page gets its track list from Apple Music's public catalog, your other services, your files or your server. An artist page fills in from your plug-ins. Bios come from Wikidata directly. When MusicBrainz is down, Parachord says so instead of blaming your internet connection.
- **It's a polite guest.** Parachord sends MusicBrainz at most about one request a second, as MusicBrainz asks. What you clicked goes first, and covers and background lookups wait their turn. When the mapper is down, sync paces its lookups and remembers what it couldn't find instead of asking again every time.
- **It gives back.** Scrobbles reach ListenBrainz as the exact MusicBrainz recording, so they aren't filed under another version. Parachord reads the ISRC, the industry code for a recording, from Spotify, Apple Music and your files to make those matches. The table of where each recording can be streamed, built from Parachord plays, is the open Achordion API I mentioned above, which MusicBrainz can use.
- **ListenBrainz on its own is enough.** History, charts, an artist's top tracks and finding listeners who share your taste all work with ListenBrainz alone, no Last.fm needed.
- **Last.fm keeps working.** If Last.fm turns down your own key, Parachord switches to its own paid key and holds on to your scrobbles until they can be sent.

If you use Parachord and care about open music data, the best thing you can do is support [MetaBrainz](https://metabrainz.org/donate), the nonprofit behind MusicBrainz and ListenBrainz, and fix or add an entry on MusicBrainz when Parachord can't find something. Every edit there makes Parachord better for everyone.

## Faster

The release I'm proudest of this autumn had no new features at all. It fixed the pinwheel. The app used to rewrite one big file every time it saved anything, and every page redrew whenever anything changed. Neither happens now. Big local libraries on slow disks no longer lock the window, and search answers in under a second.

## Small things I like

- **The whole app looks like a whole app**, and it works for the keyboard too. I spent a few weeks on a design audit that found, among other things, 23 different layouts for plug-in settings. There is one now.
- **Discord Rich Presence** shows what you're playing on your Discord profile.
- **Now Playing on macOS and Windows** and media keys that stay in step with the app.
- **Your queue picks up where you left off** after a restart.

## Not just me any more

For most of Parachord's year of life, it was just me. That changed this year, and it's the best thing that happened to the project.

[@theli-ua](https://github.com/theli-ua) has done an enormous amount: moving Amazon Music support into its plug-in and then building its native player, Atmos, Amazon's top tracks and search, the Subsonic work (including the fix for songs that vanish after a server rescan), recommendations sections, picking the right version of a song, and much more. [@jphastings](https://github.com/jphastings) wrote the Plex plug-in. [@Borewit](https://github.com/Borewit) made the tag editor work beyond MP3. And kiarie00, [@amarruedo](https://github.com/amarruedo), [@prcutler](https://github.com/prcutler), [@ennqueue](https://github.com/ennqueue) and others found bugs, chased down causes and asked for the right things.

I'm still the only maintainer, and there are plenty of areas where I'd love help, especially from people who know a service or a platform better than I do. If you want to dig in, the code is at [github.com/Parachord/parachord](https://github.com/Parachord/parachord), and plug-ins are the easiest way in: each one is a single file, and as above, they can now do far more than play music.

## What's next

More of the same, honestly. The releases that went out today, 0.9.16 (desktop), 0.9.15 (Android) and 0.3.2 (iOS), are mostly about playing music reliably from more places, and that will stay the job for a while. Sync keeps getting tested by real playlists. And I've started looking at Spotify's new tools for personal apps, which could make Spotify playback a lot less fiddly. More on that when I know whether it works.

I'll try not to leave it six months next time.

J
_(I'm @jherskowitz pretty much everywhere - except X)_

---

*Parachord is an open-source, multi-source music player. [Download the desktop app](https://github.com/Parachord/parachord/releases) for macOS, Windows, or Linux, or get the [iOS](https://testflight.apple.com/join/zXvg5zxK) and [Android](https://play.google.com/store/apps/details?id=com.parachord.android) betas.*

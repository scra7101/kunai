# Kunai 0.7.0

iMovies is a new source for films and series, up to 4K when its own server has the title.

KOIanime is a new anime source: 1080p, Japanese and English sound in one stream, and styled subtitles.

Kunai marks filler and recap episodes of anime: in the episode lists, on the title's page, while you watch and on the phone page. Turn on "Skip filler episodes" or "Skip recap episodes" in the settings and Next, playing the next episode by itself and Continue watching go past them. `B` still plays a skipped one. On the phone page, the next episode now also starts by itself after one ends.

Watch together. Press `t` while something plays, or type `/together`, and send the link to your friends. Everyone plays their own copy, and play, pause, jumps and the next episode are shared. It uses the public Syncplay servers, so a friend with Syncplay can join too. `kunai --join` opens a link or a room from the terminal.

A title you watched before from another source keeps its name on the playing screen.

A shared link to an episode plays that episode, instead of asking where to start.

New sources now arrive on their own, without updating Kunai. They join the list the next time you start it, and `kunai providers rollback` goes back to the sources you had before that update.

The phone page and Kunai for iPhone start more titles, and sooner. Kunai asks several sources at once and prefers a stream the phone's own player can open by itself.

YouTube does more, and says why when it can't:

- A video's own chapters show in mpv.
- The sponsor segments you choose in settings are skipped while you watch, in mpv and VLC.
- New settings: Audio only, for music and podcasts, and DeArrow titles, which swap clickbait titles for ones the community wrote.
- Videos dubbed into several languages start in the language they were made in.
- Searching for channels finds channels. Pasted links to channels, playlists and a moment in a video open where they should.
- HDR qualities are marked HDR, and a live stream that ended, a premiere that hasn't started or a protected video says so.

The phone page shows what is happening. It opens on the list from last time, draws a title as soon as you tap it, searches while you type, and lists the sources it is asking. When nothing plays, it says why and lets you copy a report. Films still in cinemas come last.

The phone page and Kunai for iPhone have tabs for Home, Search, My list and Settings. You can save titles, mark episodes as watched, browse by genre, watch trailers, and see the cast and similar titles. While something plays you can go to the next or previous episode, skip the intro, and change the subtitles, the audio, the source and the speed.

Films hold up better when a source fails:

- A film that stops partway continues on another source from the same second, and Kunai tries more than one source before it gives up.
- Kunai tries sources that work today first. It uses what played on your computer, then its own daily check.
- A source that only offers links that already failed is skipped at once.

AnimeGG starts sooner, and finds episodes of series that go by another name on its site, such as Attack on Titan.

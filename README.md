# brat summer 4ever
### Data & methodology for [brat summer 4ever](https://meahug.github.io/charli/), my Charli XCX data story
**brat summer 4ever** is an exploratory data story analyzing Charli XCX's 2024 *BRAT* remix album, *Brat and it's completely different but also still brat* and how it adds depth and lore to the original *BRAT*.

## Data collection, findings and analysis
I explored 3 different datasets relating to *Brat and it's completely different but also still brat*: 
1. A mapping of the samples used within the BRAT remix album and the original BRAT album, and how they connect
   * I used yt-dlp to download audio files of official lyric music videos and then ffmpeg to convert into spectrograms. I then layered in data from whosampled.com, a peer-moderated sample website (in Figma on top of spectrograms).
   * From whosampled.com, I found some easter eggs of additional samples that added to the complexity of the BRAT / Brat remix sample ecosystem.
   * I then used Figma prototype animation to create an animated progression of these samples.
   * I screen-recorded this animation and used Soma's video scrollytelling JS webpage template to build the sample map with scrollytelling text overlaid.
3. A comparison of the remix album’s popularity/lasting power vs the original BRAT album
   * I struggled with gauging lasting power / popularity over time for remix vs BRAT because the lastFM "evergreen" data was not available via the LastFM API (ex: plays over 30 days, 60 days, 90 days, 180 days, 365 days)
   * Spotify had all-time play data that was a bit cleaner than LastFM, but it was not available in Spotify's API, just the app itself
   * I ended up manually entering spotify all-time play data into a CSV and analyzing in Pandas
   * Most remix songs had much less plays than the original BRAT album, but a few tracks far outshone the original BRAT album's counterparts, demonstrating a core lasting power and added depth to BRAT lore.
5. An analysis of guest features & remix lyrics
   * I had an initial hypothesis about possible remix guest feature groupings based on lyric motifs. I grouped, synthesized and classified these feature lyrics by hand and created some high-level stats.
   * I messed around with CSS to create a sort of "Word cloud" of lyric examples overlaid with the overarching guest feature lyric stat (ex: "10 tracks on the remix album give a shout out to Charli")


## What new skills and approaches were used for this project?
* yt-dlp > ffmpeg > figma animate/prototype > screen recording > scrollyvideo.js was a new workflow for me but I really enjoyed how it turned out! ffmpeg is awesome
* video scrollytelling template (scrollyvideo.js) is pretty cool but it seems a bit brittle. It was tough to tweak and customize it exactly how I wanted. I want to get better at AI2HTML scrollytelling instead
* CSV > datawrapper > illustrator worked pretty well
* customizing CSS layouts to create a "word cloud" was new for me

## Where could we go in the future for this project?
* AI2HTML scrollytelling
* Parallax scrolling for the lyric "word clouds"
* Access data for BRAT vs remix plays over different periods of time to explore the "lasting power" of the remix album vs original (past 30 days, 90 days, past year, etc)


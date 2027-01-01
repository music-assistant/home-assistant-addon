# [2.12.0.dev2027010103] - 01.01.2027

## 📦 Nightly Release

_Changes since [2.12.0.dev2026123103](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026123103) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026123103...2.12.0.dev2027010103)_

### 🚀 Features and enhancements

- Connect to Plex servers from the account's list, through Plex Relay i… (by @Breezyslasher in [#9058](https://github.com/music-assistant/server/pull/9058))
- Add listening time statistics for audiobooks and podcasts (by @fmunkes in [#9337](https://github.com/music-assistant/server/pull/9337))
- Scan the library for audio analysis faster when nothing plays (by @marcelveldt in [#9621](https://github.com/music-assistant/server/pull/9621))
- Play Dolby Atmos music from Tidal (by @marcelveldt in [#9624](https://github.com/music-assistant/server/pull/9624))
- Add Podcast feed login feature (by @OzGav in [#8894](https://github.com/music-assistant/server/pull/8894))
- Group Audible books by series across library accounts (by @ProjectProcrastinator in [#8922](https://github.com/music-assistant/server/pull/8922))
- Fill in missing descriptions and running times of Audible audiobooks (by @ProjectProcrastinator in [#8926](https://github.com/music-assistant/server/pull/8926))
- Upload a picture for an AI Radio station (by @OzGav in [#9249](https://github.com/music-assistant/server/pull/9249))
- Add listening time by weekday and hour, including radio (by @fmunkes in [#9338](https://github.com/music-assistant/server/pull/9338))
- Send scrobbler reports on track start and on stop, for now-playing updates (by @jnware in [#9577](https://github.com/music-assistant/server/pull/9577))
- Get artist biographies from Wikipedia through the provider proxy (by @marcelveldt in [#9620](https://github.com/music-assistant/server/pull/9620))
- Find LIFX lights on every local network (by @marcelveldt in [#9630](https://github.com/music-assistant/server/pull/9630))
- Let MilkDrop move along with radio, and share its data with plugins and apps (by @marcelveldt in [#9648](https://github.com/music-assistant/server/pull/9648))
- Update community providers automatically by default (by @marcelveldt in [#9649](https://github.com/music-assistant/server/pull/9649))
- Follow the real ending of a song when Smart Fades has no analysis of it yet (by @marcelveldt in [#9650](https://github.com/music-assistant/server/pull/9650))
- Let smart crossfade be chosen on every server (by @marcelveldt in [#9656](https://github.com/music-assistant/server/pull/9656))

### 🐛 Bugfixes

- Show a clear error when the Nugs.net subscription has lapsed (by @teancom in [#9564](https://github.com/music-assistant/server/pull/9564))
- Fix HLS radio playback when the primary playlist returns 404 (by @mikkelke in [#9567](https://github.com/music-assistant/server/pull/9567))
- Fix Yandex Music Connect staying silent after Yandex refuses a track (by @luismanuel001 in [#9628](https://github.com/music-assistant/server/pull/9628))
- Play long Deezer tracks to the end when the download is dropped (by @MarvinSchenkel in [#9629](https://github.com/music-assistant/server/pull/9629))
- Fix Plex audiobook resume after a chapter has played (by @luismanuel001 in [#9643](https://github.com/music-assistant/server/pull/9643))
- Fix hi-res tracks not starting on Bluesound players (by @marcelveldt in [#9644](https://github.com/music-assistant/server/pull/9644))
- Tell the apps when the grouping of a player is locked (by @marcelveldt in [#9646](https://github.com/music-assistant/server/pull/9646))

### 🎨 Frontend Changes

- Show audiobook and podcast listening time in the statistics (by @fmunkes in [#3753](https://github.com/music-assistant/frontend/pull/3753))
- Let the page of a community plugin draw along with the music (by @marcelveldt in [#3890](https://github.com/music-assistant/frontend/pull/3890))
- Show the top radio stations on the statistics page (by @fmunkes in [#3763](https://github.com/music-assistant/frontend/pull/3763))
- Show listening time instead of plays in the listening hour cards (by @fmunkes in [#3754](https://github.com/music-assistant/frontend/pull/3754))
- Upload a picture for an AI Radio show (by @OzGav in [#3726](https://github.com/music-assistant/frontend/pull/3726))
- Leave players with locked grouping out of the new group dialog (by @marcelveldt in [#3889](https://github.com/music-assistant/frontend/pull/3889))
- Say in the moved notice that updates install automatically (by @marcelveldt in [#3891](https://github.com/music-assistant/frontend/pull/3891))

### 🧰 Maintenance and dependency bumps

<details>
<summary>13 changes</summary>

- Prepare the audio for analysis in one place (by @marcelveldt in [#9618](https://github.com/music-assistant/server/pull/9618))
- Community providers get the audio of a track through the server (by @marcelveldt in [#9622](https://github.com/music-assistant/server/pull/9622))
- Let a provider choose the audio format of an item, and copy the user's own files (by @marcelveldt in [#9639](https://github.com/music-assistant/server/pull/9639))
- Play quiet multi-channel albums at their own level on the first listen (by @marcelveldt in [#9640](https://github.com/music-assistant/server/pull/9640))
- Use the new sound fingerprints for Similar Tracks after tracks are analysed again (by @marcelveldt in [#9641](https://github.com/music-assistant/server/pull/9641))
- Prepare the server for audio analysis on a second machine (by @marcelveldt in [#9642](https://github.com/music-assistant/server/pull/9642))
- Fix a stream pacing test that failed now and then (by @marcelveldt in [#9647](https://github.com/music-assistant/server/pull/9647))
- Let the server pair with an analysis worker (by @marcelveldt in [#9651](https://github.com/music-assistant/server/pull/9651))
- Show at most 100 tracks of a Tidal artist so big catalogues stay quick (by @marcelveldt in [#9652](https://github.com/music-assistant/server/pull/9652))
- Give a crossfade test more time on a busy test runner (by @marcelveldt in [#9655](https://github.com/music-assistant/server/pull/9655))
- Show the right time in the next song after seeking with crossfade on (by @marcelveldt in [#9657](https://github.com/music-assistant/server/pull/9657))
- Name the 100-track limit of an artist's track listing in the usage policy (by @marcelveldt in [#9658](https://github.com/music-assistant/server/pull/9658))
- Keep garbage collection short in long test runs (by @marcelveldt in [#9664](https://github.com/music-assistant/server/pull/9664))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Breezyslasher, @MarvinSchenkel, @OzGav, @ProjectProcrastinator, @fmunkes, @jnware, @luismanuel001, @marcelveldt, @mikkelke, @teancom


# [2.12.0.dev2026123103] - 31.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026123003](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026123003) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026123003...2.12.0.dev2026123103)_

### 🚀 Features and enhancements

- Let AI assistants sign in to the MCP server with OAuth (by @marcelveldt in [#9591](https://github.com/music-assistant/server/pull/9591))
- Add FIP Latines webradio to FIP provider (by @p0lycarpio in [#9444](https://github.com/music-assistant/server/pull/9444))
- Let an admin try pre-releases of a community provider (by @marcelveldt in [#9602](https://github.com/music-assistant/server/pull/9602))
- Let AI assistants that register themselves sign in to the MCP server (by @marcelveldt in [#9607](https://github.com/music-assistant/server/pull/9607))
- Find DLNA, Roku and Samsung speakers on every local network (by @marcelveldt in [#9608](https://github.com/music-assistant/server/pull/9608))
- One setting for the network of your players (by @marcelveldt in [#9612](https://github.com/music-assistant/server/pull/9612))
- Find Plex apps, Raumfeld and Sonos S1 on the right network (by @marcelveldt in [#9613](https://github.com/music-assistant/server/pull/9613))
- Load your own Spotify playlists faster (by @marcelveldt in [#9615](https://github.com/music-assistant/server/pull/9615))
- Fetch artwork and lyrics faster for what you open (by @marcelveldt in [#9616](https://github.com/music-assistant/server/pull/9616))
- Find missing artwork every hour in small batches (by @marcelveldt in [#9617](https://github.com/music-assistant/server/pull/9617))

### 🐛 Bugfixes

- Bandcamp: update bandcamp API library dependency to 0.4.1 (by @ALERTua in [#9511](https://github.com/music-assistant/server/pull/9511))
- Clear stale external media details on Home Assistant players (by @luismanuel001 in [#9520](https://github.com/music-assistant/server/pull/9520))
- Keep SiriusXM Xtra tracks playable after a queue refill (by @apophisnow in [#9522](https://github.com/music-assistant/server/pull/9522))
- Show genre names in the user's language in the statistics (by @stvncode in [#9532](https://github.com/music-assistant/server/pull/9532))
- Fix HiFi Rose streamers staying silent over DLNA (by @marcelveldt in [#9585](https://github.com/music-assistant/server/pull/9585))
- Replay Plex mixes from Recently Played after Plex drops them (by @bboe in [#9589](https://github.com/music-assistant/server/pull/9589))
- Exclude grouping-locked players from Universal Group member options and creation (by @klim-hh in [#9592](https://github.com/music-assistant/server/pull/9592))
- Fix missing speakers when moving music to another Sync Group (by @marcelveldt in [#9597](https://github.com/music-assistant/server/pull/9597))
- Fix the volume dropping on Samsung speakers when playback starts over AirPlay (by @marcelveldt in [#9598](https://github.com/music-assistant/server/pull/9598))
- Show the cover of a track that is played by its web address (by @marcelveldt in [#9600](https://github.com/music-assistant/server/pull/9600))
- Fix Sync Group falling apart when paused with an AirPlay speaker as leader (by @marcelveldt in [#9609](https://github.com/music-assistant/server/pull/9609))

### 🎨 Frontend Changes

- Show the Dolby Atmos mark in lists and on cards (by @marcelveldt in [#3880](https://github.com/music-assistant/frontend/pull/3880))
- Let an admin try pre-releases of a community provider (by @marcelveldt in [#3877](https://github.com/music-assistant/frontend/pull/3877))
- Show the Dolby Atmos logo in the quality details and track sources (by @marcelveldt in [#3876](https://github.com/music-assistant/frontend/pull/3876))
- Switch off Vuetify's utility classes (by @pierosavi in [#3875](https://github.com/music-assistant/frontend/pull/3875))

### 🧰 Maintenance and dependency bumps

<details>
<summary>16 changes</summary>

- Show the first track's artwork on SoundCloud playlists without their own (by @Rustam751 in [#9527](https://github.com/music-assistant/server/pull/9527))
- Stop giving Emby tracks without an album an album called "None" (by @Rustam751 in [#9528](https://github.com/music-assistant/server/pull/9528))
- Bring a speaker back into its Sync Group after it lost its connection (by @marcelveldt in [#9573](https://github.com/music-assistant/server/pull/9573))
- Announce Dolby Atmos in the stream of a passthrough track (by @marcelveldt in [#9582](https://github.com/music-assistant/server/pull/9582))
- Play a sync group over the output its leader prefers (by @marcelveldt in [#9587](https://github.com/music-assistant/server/pull/9587))
- Recognise Dolby Atmos in local files (by @marcelveldt in [#9595](https://github.com/music-assistant/server/pull/9595))
- Keep a return address as sent when the sign-in result is added to it (by @marcelveldt in [#9596](https://github.com/music-assistant/server/pull/9596))
- Correct the Sendspin README on a sync group opening its first surround item twice (by @marcelveldt in [#9599](https://github.com/music-assistant/server/pull/9599))
- Open playlists from plugins without fetching them twice (by @marcelveldt in [#9601](https://github.com/music-assistant/server/pull/9601))
- Keep a group's speakers together when a new speaker moves it to another output (by @marcelveldt in [#9604](https://github.com/music-assistant/server/pull/9604))
- Follow the Playback quality setting for Squeezelite speakers in a group (by @marcelveldt in [#9605](https://github.com/music-assistant/server/pull/9605))
- Let a provider pause and stop a player that its own player plays through (by @marcelveldt in [#9606](https://github.com/music-assistant/server/pull/9606))
- Handle an unreadable request body in the MCP sign-in like every other route (by @marcelveldt in [#9611](https://github.com/music-assistant/server/pull/9611))
- Stop unpacking compressed request bodies (by @marcelveldt in [#9614](https://github.com/music-assistant/server/pull/9614))
- Keep the stream take-over tests from failing on a busy machine (by @marcelveldt in [#9619](https://github.com/music-assistant/server/pull/9619))
- Let the mobile app sign in with a passkey over Remote Access (by @marcelveldt in [#9623](https://github.com/music-assistant/server/pull/9623))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@ALERTua, @Rustam751, @apophisnow, @bboe, @klim-hh, @luismanuel001, @marcelveldt, @p0lycarpio, @pierosavi, @stvncode


# [2.12.0.dev2026123003] - 30.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122903](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122903) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026122903...2.12.0.dev2026123003)_

### 🚀 Features and enhancements

- Sign in on a TV by approving it on another device (by @marcelveldt in [#9563](https://github.com/music-assistant/server/pull/9563))
- Let the volume glide to a new level on Squeezelite players (by @marcelveldt in [#9547](https://github.com/music-assistant/server/pull/9547))
- Let the volume glide to a new level on AirPlay players (by @marcelveldt in [#9552](https://github.com/music-assistant/server/pull/9552))
- Deezer: get the ARL token without developer tools (by @marcohald in [#9521](https://github.com/music-assistant/server/pull/9521))
- Add audio passthrough of local Dolby Atmos files to Sonos soundbars (by @marcelveldt in [#9545](https://github.com/music-assistant/server/pull/9545))
- Play the surround version of a track on surround players (by @marcelveldt in [#9557](https://github.com/music-assistant/server/pull/9557))
- Play the best copy of an album track when a source has more than one (by @marcelveldt in [#9558](https://github.com/music-assistant/server/pull/9558))

### 🐛 Bugfixes

- Ask Tidal for genres in the album and track library sync (by @jozefKruszynski in [#9530](https://github.com/music-assistant/server/pull/9530))
- Keep Party requests in the right place on long queues (by @luismanuel001 in [#9566](https://github.com/music-assistant/server/pull/9566))
- Fix devices being unavailable in the Spotify app after playing from Music Assistant (by @marcelveldt in [#9569](https://github.com/music-assistant/server/pull/9569))
- Fix artists not being added to your Qobuz favorites (by @marcelveldt in [#9578](https://github.com/music-assistant/server/pull/9578))
- Fix "&copy" showing instead of © in Qobuz reviews and biographies (by @marcelveldt in [#9579](https://github.com/music-assistant/server/pull/9579))
- Fix stereo pairs and home theater sets missing from speaker sync (by @marcelveldt in [#9580](https://github.com/music-assistant/server/pull/9580))
- Fix refreshing an item not picking up new data from TheAudioDB and Wikipedia (by @marcelveldt in [#9584](https://github.com/music-assistant/server/pull/9584))
- Fix the Home Assistant profile picture not loading on the local network (by @marcelveldt in [#9586](https://github.com/music-assistant/server/pull/9586))

### 🎨 Frontend Changes

- Sign in a TV or another device from the web app (by @marcelveldt in [#3857](https://github.com/music-assistant/frontend/pull/3857))
- Fix sticky listing headers on landscape phones and when dragging tracks up (by @pierosavi in [#3840](https://github.com/music-assistant/frontend/pull/3840))
- Fix the blank screen on older Cast receivers (by @stvncode in [#3863](https://github.com/music-assistant/frontend/pull/3863))
- Fix the back button disappearing after a small scroll on phones (by @marcelveldt in [#3859](https://github.com/music-assistant/frontend/pull/3859))
- Don't focus the username field by itself on a touch screen (by @marcelveldt in [#3864](https://github.com/music-assistant/frontend/pull/3864))
- Replace Vuetify scrolling in item listings (by @pierosavi in [#3867](https://github.com/music-assistant/frontend/pull/3867))
- Clearer audio details for a stream that goes to the speaker untouched (by @marcelveldt in [#3872](https://github.com/music-assistant/frontend/pull/3872))
- Open the fullscreen player without Vuetify (by @pierosavi in [#3871](https://github.com/music-assistant/frontend/pull/3871))
- Refactor media thumbnails to use a shared image component (by @dmoo500 in [#3796](https://github.com/music-assistant/frontend/pull/3796))
- Remove Vuetify from the title bar (by @OzGav in [#3791](https://github.com/music-assistant/frontend/pull/3791))
- Replace remaining Vuetify in ListviewItem (by @dmoo500 in [#3832](https://github.com/music-assistant/frontend/pull/3832))
- Build the title bar and text of the fullscreen player without Vuetify (by @stvncode in [#3870](https://github.com/music-assistant/frontend/pull/3870))
- Show the cover of the fullscreen player without Vuetify (by @stvncode in [#3869](https://github.com/music-assistant/frontend/pull/3869))
- Set the size of rounded corners without Vuetify (by @pierosavi in [#3865](https://github.com/music-assistant/frontend/pull/3865))
- Ask for your passkey right away on the login page (by @marcelveldt in [#3862](https://github.com/music-assistant/frontend/pull/3862))
- Build the page frame and the player bar without Vuetify (by @stvncode in [#3861](https://github.com/music-assistant/frontend/pull/3861))
- Lay out the library cards without Vuetify (by @stvncode in [#3860](https://github.com/music-assistant/frontend/pull/3860))
- Give lines and text our own default colour (by @stvncode in [#3851](https://github.com/music-assistant/frontend/pull/3851))
- Remove leftover Vuetify code nothing uses (by @stvncode in [#3850](https://github.com/music-assistant/frontend/pull/3850))
- Hide actions on a music source that belongs to another user (by @marcelveldt in [#3853](https://github.com/music-assistant/frontend/pull/3853))

### 🧰 Maintenance and dependency bumps

<details>
<summary>13 changes</summary>

- Only let the owner change the playlists and library of their music source (by @marcelveldt in [#9548](https://github.com/music-assistant/server/pull/9548))
- Remember which speakers joined or left a Universal Group (by @marcelveldt in [#9550](https://github.com/music-assistant/server/pull/9550))
- Fix a Yandex Music test that could hang and crossfade tests that time out on a busy runner (by @marcelveldt in [#9555](https://github.com/music-assistant/server/pull/9555))
- Stop smart shuffle from playing the same song in every new mix (by @marcelveldt in [#9556](https://github.com/music-assistant/server/pull/9556))
- Clearer help text for the output channel mode of a player (by @marcelveldt in [#9565](https://github.com/music-assistant/server/pull/9565))
- Play announcements in full on a slower speaker in a Universal Group (by @marcelveldt in [#9570](https://github.com/music-assistant/server/pull/9570))
- Let a provider stream the audio overlay of a queue live (by @marcelveldt in [#9571](https://github.com/music-assistant/server/pull/9571))
- Share the Soloist setup steps between Spotify and Spotify Connect (by @marcelveldt in [#9572](https://github.com/music-assistant/server/pull/9572))
- Identify Music Assistant to Spotify when using Soloist (by @marcelveldt in [#9574](https://github.com/music-assistant/server/pull/9574))
- Remove two unused Last.fm texts (by @marcelveldt in [#9581](https://github.com/music-assistant/server/pull/9581))
- Keep the cache inside the data folder the server is started with (by @marcelveldt in [#9583](https://github.com/music-assistant/server/pull/9583))
- Resume the right song when a speaker group switches to Sendspin (by @marcelveldt in [#9588](https://github.com/music-assistant/server/pull/9588))
- Let the sign-in page hand a client a one-time code instead of a token (by @marcelveldt in [#9590](https://github.com/music-assistant/server/pull/9590))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @dmoo500, @jozefKruszynski, @luismanuel001, @marcelveldt, @marcohald, @pierosavi, @stvncode

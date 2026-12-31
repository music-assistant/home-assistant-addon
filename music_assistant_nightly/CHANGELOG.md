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


# [2.12.0.dev2026122903] - 29.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122803](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122803) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026122803...2.12.0.dev2026122903)_

### 🚀 Features and enhancements

- Sign in with a passkey (by @marcelveldt in [#9490](https://github.com/music-assistant/server/pull/9490))
- Crossfade into the next track when you skip on a Sendspin player (by @marcelveldt in [#9506](https://github.com/music-assistant/server/pull/9506))
- Mark Spotify, Tidal and Qobuz library tracks as favorites (by @marcelveldt in [#9535](https://github.com/music-assistant/server/pull/9535))
- Let the volume glide to a new level on Sendspin players (by @marcelveldt in [#9536](https://github.com/music-assistant/server/pull/9536))
- Play 5.1 music in surround on a Sonos Beam (Gen 2) (by @marcelveldt in [#9498](https://github.com/music-assistant/server/pull/9498))
- Play 5.1 music in surround on a Sonos Arc, Arc SL, Arc Ultra and Beam Ultra (by @marcelveldt in [#9538](https://github.com/music-assistant/server/pull/9538))
- Suggest Sonos S1 in the Marketplace when S1 speakers are found (by @marcelveldt in [#9540](https://github.com/music-assistant/server/pull/9540))

### 🐛 Bugfixes

- Play 24-bit lossless on Chromecast Audio, Nest Hub and Samsung Cast speakers (by @marcelveldt in [#9519](https://github.com/music-assistant/server/pull/9519))

### 🎨 Frontend Changes

- Add the seasonal wrap dialog and banner (by @stvncode in [#3678](https://github.com/music-assistant/frontend/pull/3678))
- Measure a room for room correction in the desktop app (by @maximmaxim345 in [#3712](https://github.com/music-assistant/frontend/pull/3712))
- Show the MilkDrop visualizer over remote access (by @MarvinSchenkel in [#3682](https://github.com/music-assistant/frontend/pull/3682))
- Keep listing controls visible while scrolling (by @pierosavi in [#3702](https://github.com/music-assistant/frontend/pull/3702))
- Search with AI in the search window (by @marcelveldt in [#3786](https://github.com/music-assistant/frontend/pull/3786))
- Add DSP settings per speaker for 5.1 and 7.1 players (by @howels in [#3744](https://github.com/music-assistant/frontend/pull/3744))
- Show provider pages inside the app (by @marcelveldt in [#3764](https://github.com/music-assistant/frontend/pull/3764))
- Sign in with a passkey on the login page (by @marcelveldt in [#3815](https://github.com/music-assistant/frontend/pull/3815))
- Manage sign-in methods in the settings (by @marcelveldt in [#3773](https://github.com/music-assistant/frontend/pull/3773))
- Add a virtual bass switch to the room correction sound settings (by @maximmaxim345 in [#3745](https://github.com/music-assistant/frontend/pull/3745))
- Compare room correction versions blind (by @maximmaxim345 in [#3721](https://github.com/music-assistant/frontend/pull/3721))
- Explain the measured room in About your room (by @maximmaxim345 in [#3720](https://github.com/music-assistant/frontend/pull/3720))
- Keep the recordings of a room correction measurement (by @maximmaxim345 in [#3719](https://github.com/music-assistant/frontend/pull/3719))
- Measure a room with a microphone calibration file (by @maximmaxim345 in [#3718](https://github.com/music-assistant/frontend/pull/3718))
- Change a saved room correction (by @maximmaxim345 in [#3717](https://github.com/music-assistant/frontend/pull/3717))
- Follow a room correction measurement from another device (by @maximmaxim345 in [#3716](https://github.com/music-assistant/frontend/pull/3716))
- Add advanced settings to a room correction result (by @maximmaxim345 in [#3715](https://github.com/music-assistant/frontend/pull/3715))
- Keep comparing a room correction while you browse (by @maximmaxim345 in [#3714](https://github.com/music-assistant/frontend/pull/3714))
- Hear a room correction before saving it (by @maximmaxim345 in [#3713](https://github.com/music-assistant/frontend/pull/3713))
- Show room correction in the playback details (by @maximmaxim345 in [#3711](https://github.com/music-assistant/frontend/pull/3711))
- Add a room correction page to the player settings (by @maximmaxim345 in [#3710](https://github.com/music-assistant/frontend/pull/3710))
- Hide alias, merge and restore defaults while genres are kept exactly as tagged (by @jozefKruszynski in [#3708](https://github.com/music-assistant/frontend/pull/3708))
- Add a loudness filter to the DSP settings (by @maximmaxim345 in [#3670](https://github.com/music-assistant/frontend/pull/3670))
- Show MilkDrop on cast dashboards and configure dashboards in your profile (by @jozefKruszynski in [#2617](https://github.com/music-assistant/frontend/pull/2617))
- Show on phones that you can tap the player that is playing elsewhere (by @marcelveldt in [#3855](https://github.com/music-assistant/frontend/pull/3855))
- Let the companion app play a playlist on the selected player (by @drsound in [#3771](https://github.com/music-assistant/frontend/pull/3771))
- Let the Discover players row follow the player list sort options (by @OzGav in [#3694](https://github.com/music-assistant/frontend/pull/3694))
- Make the search window calmer and offer the AI search below the results (by @marcelveldt in [#3822](https://github.com/music-assistant/frontend/pull/3822))
- Name the music setting of a Trivia game after what it does (by @marcelveldt in [#3808](https://github.com/music-assistant/frontend/pull/3808))
- Let a speaker of a multi-channel player play as many channels as it can (by @marcelveldt in [#3787](https://github.com/music-assistant/frontend/pull/3787))
- Guide you through the setup of a provider step by step (by @marcelveldt in [#3784](https://github.com/music-assistant/frontend/pull/3784))
- Make multi-channel players of up to 7.1 from your speakers (by @marcelveldt in [#3777](https://github.com/music-assistant/frontend/pull/3777))
- Show every sign-in method of your server on the login page (by @marcelveldt in [#3774](https://github.com/music-assistant/frontend/pull/3774))
- Let a provider page ask the user to pick music (by @marcelveldt in [#3767](https://github.com/music-assistant/frontend/pull/3767))
- Open a provider's own page from its menu actions (by @marcelveldt in [#3762](https://github.com/music-assistant/frontend/pull/3762))
- Let a cast dashboard try a direct connection before Remote Access (by @marcelveldt in [#3752](https://github.com/music-assistant/frontend/pull/3752))
- Tell when greyed-out songs are left out of a playlist (by @marcelveldt in [#3748](https://github.com/music-assistant/frontend/pull/3748))
- Open the seasonal wrap by itself once per season (by @stvncode in [#3691](https://github.com/music-assistant/frontend/pull/3691))
- Add the wrap-up slide with the season mix to the seasonal wrap (by @stvncode in [#3688](https://github.com/music-assistant/frontend/pull/3688))
- Add the listening and taste slides to the seasonal wrap (by @stvncode in [#3687](https://github.com/music-assistant/frontend/pull/3687))
- Add the top artists and top tracks slides to the seasonal wrap (by @stvncode in [#3680](https://github.com/music-assistant/frontend/pull/3680))
- Add the album artists only filter to genre pages (by @OzGav in [#3724](https://github.com/music-assistant/frontend/pull/3724))
- Send DSP changes while a slider moves and show when they apply (by @maximmaxim345 in [#3669](https://github.com/music-assistant/frontend/pull/3669))
- Remove the DSP input and output gain stages (by @maximmaxim345 in [#3668](https://github.com/music-assistant/frontend/pull/3668))
- Skip a redundant account lookup at sign-in (by @MarvinSchenkel in [#3706](https://github.com/music-assistant/frontend/pull/3706))
- Start remote connections while the web app loads (by @MarvinSchenkel in [#3704](https://github.com/music-assistant/frontend/pull/3704))
- Show Discover rows without waiting for listening history (by @MarvinSchenkel in [#3705](https://github.com/music-assistant/frontend/pull/3705))
- Switch to the speaker that got the queue when you take the leader out of a stopped group (by @marcelveldt in [#3696](https://github.com/music-assistant/frontend/pull/3696))
- Keep your place in a list after using a row's menu (by @marcelveldt in [#3686](https://github.com/music-assistant/frontend/pull/3686))
- Make the player, track and artist in the move or join offer clickable (by @MarvinSchenkel in [#3679](https://github.com/music-assistant/frontend/pull/3679))
- Mark hidden players in the Players settings and hide or show them from the menu (by @marcelveldt in [#3672](https://github.com/music-assistant/frontend/pull/3672))
- Keep the music playing without asking when a playing speaker leaves its group (by @marcelveldt in [#3666](https://github.com/music-assistant/frontend/pull/3666))
- Fix a leftover genre in the top genre card of the statistics (by @stvncode in [#3837](https://github.com/music-assistant/frontend/pull/3837))
- Fix unreadable text on the now playing screen in the light theme (by @stvncode in [#3833](https://github.com/music-assistant/frontend/pull/3833))
- Keep your theme on the party and now playing screens (by @stvncode in [#3831](https://github.com/music-assistant/frontend/pull/3831))
- Let toasts be used while a dialog is open (by @stvncode in [#3825](https://github.com/music-assistant/frontend/pull/3825))
- Show an error when music fails to start from a menu or shuffle button (by @stvncode in [#3824](https://github.com/music-assistant/frontend/pull/3824))
- Don't offer an admin players outside their player filter in the group controls (by @chriguschneider in [#3799](https://github.com/music-assistant/frontend/pull/3799))
- Make the title on detail pages selectable again (by @marcelveldt in [#3807](https://github.com/music-assistant/frontend/pull/3807))
- Show dialogs at their right size in Safari and the macOS app (by @marcelveldt in [#3798](https://github.com/music-assistant/frontend/pull/3798))
- Show the group icon for bands and orchestras on the Discover timeline (by @OzGav in [#3778](https://github.com/music-assistant/frontend/pull/3778))
- Fix locked group volume when the leading player has no volume control (by @marcelveldt in [#3776](https://github.com/music-assistant/frontend/pull/3776))
- Show album art on a cast dashboard with a direct connection (by @marcelveldt in [#3775](https://github.com/music-assistant/frontend/pull/3775))
- Fix Home Assistant sign-in inside a Webpage dashboard (by @1activegeek in [#3662](https://github.com/music-assistant/frontend/pull/3662))
- Space out the party guest page and drop empty token chip frames on phones (by @velisiska in [#3709](https://github.com/music-assistant/frontend/pull/3709))
- Keep dialog text sharp in the Linux desktop app (by @MarvinSchenkel in [#3733](https://github.com/music-assistant/frontend/pull/3733))
- Stop the Autoplay and Crossfade icon animations while playback is paused (by @MarvinSchenkel in [#3732](https://github.com/music-assistant/frontend/pull/3732))
- Keep the now playing artwork steady during AI Radio host breaks (by @OzGav in [#3727](https://github.com/music-assistant/frontend/pull/3727))
- Open Music Assistant faster from Home Assistant (by @MarvinSchenkel in [#3703](https://github.com/music-assistant/frontend/pull/3703))
- Show the player a live source belongs to in Browse (by @MarvinSchenkel in [#3700](https://github.com/music-assistant/frontend/pull/3700))
- Fix squeezed DSP sliders on phones and in narrow windows (by @maximmaxim345 in [#3683](https://github.com/music-assistant/frontend/pull/3683))
- Fix AI Radio "every N minutes" falling back to 60 after a save (by @MarvinSchenkel in [#3701](https://github.com/music-assistant/frontend/pull/3701))
- Properly categorize wma lossless codec and source quality priority (by @afeldman1 in [#3692](https://github.com/music-assistant/frontend/pull/3692))
- Show every editable playlist in the Add to playlist dialog (by @MarvinSchenkel in [#3684](https://github.com/music-assistant/frontend/pull/3684))
- Stop logging a remote mode timeout after the service worker answered (by @MarvinSchenkel in [#3674](https://github.com/music-assistant/frontend/pull/3674))
- Stop showing Reconnecting on a normal load from the Home Assistant sidebar (by @MarvinSchenkel in [#3673](https://github.com/music-assistant/frontend/pull/3673))
- Centre the playing icon in the audiobook chapter list (by @stvncode in [#3675](https://github.com/music-assistant/frontend/pull/3675))
- Use shared item rows for chapters and bookmarks (by @dmoo500 in [#3800](https://github.com/music-assistant/frontend/pull/3800))
- Move advanced options in setup dialogs behind an Advanced link (by @marcelveldt in [#3854](https://github.com/music-assistant/frontend/pull/3854))
- Fix an error message after removing a provider (by @marcelveldt in [#3852](https://github.com/music-assistant/frontend/pull/3852))
- Offer to add a passkey after you sign in with a password (by @marcelveldt in [#3848](https://github.com/music-assistant/frontend/pull/3848))
- Show "Create users" with the Home Assistant sign-in method (by @marcelveldt in [#3846](https://github.com/music-assistant/frontend/pull/3846))
- Offer your passkey at the username field of the login page (by @marcelveldt in [#3847](https://github.com/music-assistant/frontend/pull/3847))
- Make clear when Search with AI is busy and what it found (by @marcelveldt in [#3830](https://github.com/music-assistant/frontend/pull/3830))
- Rebuild the breadcrumbs in Browse and Settings without Vuetify (by @stvncode in [#3843](https://github.com/music-assistant/frontend/pull/3843))
- Show the track in the player bar without Vuetify (by @stvncode in [#3844](https://github.com/music-assistant/frontend/pull/3844))
- Use our own base styles instead of Vuetify's (by @stvncode in [#3841](https://github.com/music-assistant/frontend/pull/3841))
- Show the Music Assistant account in the list of sign-in methods (by @marcelveldt in [#3816](https://github.com/music-assistant/frontend/pull/3816))
- Remove an icon font nothing uses (by @stvncode in [#3842](https://github.com/music-assistant/frontend/pull/3842))
- Add and manage passkeys on your profile (by @marcelveldt in [#3810](https://github.com/music-assistant/frontend/pull/3810))
- Share the listing search field and toolbar menu (by @OzGav in [#3766](https://github.com/music-assistant/frontend/pull/3766))
- Remove Vuetify's colours from the player and search (by @stvncode in [#3839](https://github.com/music-assistant/frontend/pull/3839))
- Remove Vuetify's colours from party, Discover and AI radio (by @stvncode in [#3836](https://github.com/music-assistant/frontend/pull/3836))
- Replace Vuetify's utility classes with Tailwind (by @stvncode in [#3838](https://github.com/music-assistant/frontend/pull/3838))
- Remove Vuetify's colours from the Discover and artist rows (by @stvncode in [#3835](https://github.com/music-assistant/frontend/pull/3835))
- Remove Vuetify's colours from the settings pages (by @stvncode in [#3834](https://github.com/music-assistant/frontend/pull/3834))
- Use a lucide icon for the select mark on cards (by @stvncode in [#3826](https://github.com/music-assistant/frontend/pull/3826))
- Read the screen size without Vuetify (by @stvncode in [#3827](https://github.com/music-assistant/frontend/pull/3827))
- Split the provider settings page into smaller components (by @stvncode in [#3828](https://github.com/music-assistant/frontend/pull/3828))
- Let the dev server skip the server selection (by @pierosavi in [#3829](https://github.com/music-assistant/frontend/pull/3829))
- Ask before signing in to a server that is new on this device (by @marcelveldt in [#3819](https://github.com/music-assistant/frontend/pull/3819))
- Use a saved sign-in only for the server it belongs to (by @marcelveldt in [#3817](https://github.com/music-assistant/frontend/pull/3817))
- Hide the "Known issues" button for community providers (by @marcelveldt in [#3818](https://github.com/music-assistant/frontend/pull/3818))
- Sign in through the system browser in the desktop app (by @marcelveldt in [#3806](https://github.com/music-assistant/frontend/pull/3806))
- Make the login page follow the sign-in policy (by @marcelveldt in [#3803](https://github.com/music-assistant/frontend/pull/3803))
- Add the sign-in policy to the Sign-in methods settings (by @marcelveldt in [#3802](https://github.com/music-assistant/frontend/pull/3802))
- Allow copying the version number and server details on the About page (by @marcelveldt in [#3809](https://github.com/music-assistant/frontend/pull/3809))
- Return to the page you were on after signing in with Home Assistant (by @marcelveldt in [#3781](https://github.com/music-assistant/frontend/pull/3781))
- Rebuild the login page with shadcn-vue components (by @marcelveldt in [#3801](https://github.com/music-assistant/frontend/pull/3801))
- Create users who sign in without a password and manage their linked sign-ins (by @marcelveldt in [#3793](https://github.com/music-assistant/frontend/pull/3793))
- Move the connection logic of the login page into composables (by @marcelveldt in [#3797](https://github.com/music-assistant/frontend/pull/3797))
- Sign in and link with an identity provider on a plain http address (by @marcelveldt in [#3795](https://github.com/music-assistant/frontend/pull/3795))
- Sign in with an identity provider in the remote app (by @marcelveldt in [#3794](https://github.com/music-assistant/frontend/pull/3794))
- Ask for your current password when you change it on your profile (by @marcelveldt in [#3792](https://github.com/music-assistant/frontend/pull/3792))
- Show why a sign-in with an identity provider failed, next to its button (by @marcelveldt in [#3788](https://github.com/music-assistant/frontend/pull/3788))
- Remove Vuetify from thumbnail cards (by @dmoo500 in [#3742](https://github.com/music-assistant/frontend/pull/3742))
- Replace the player settings loading overlay (by @dmoo500 in [#3695](https://github.com/music-assistant/frontend/pull/3695))
- Remove Vuetify from the menu icons and detail page colours (by @OzGav in [#3790](https://github.com/music-assistant/frontend/pull/3790))
- Migrate MediaItemImages away from Vuetify (by @dmoo500 in [#3743](https://github.com/music-assistant/frontend/pull/3743))
- Explain why room correction does not play on a home theater set (by @marcelveldt in [#3789](https://github.com/music-assistant/frontend/pull/3789))
- Pick the layout of a multi-channel player from a dropdown (by @marcelveldt in [#3785](https://github.com/music-assistant/frontend/pull/3785))
- Link and unlink the accounts you sign in with on your profile (by @marcelveldt in [#3782](https://github.com/music-assistant/frontend/pull/3782))
- Hide the stereo impulse response on multi-channel players made of speakers (by @marcelveldt in [#3783](https://github.com/music-assistant/frontend/pull/3783))
- Return to the page you were on after signing in with your identity provider (by @marcelveldt in [#3780](https://github.com/music-assistant/frontend/pull/3780))
- Show when room correction does not play on a 5.1 or 7.1 output (by @marcelveldt in [#3770](https://github.com/music-assistant/frontend/pull/3770))
- Prepare the login page for more sign-in methods (by @marcelveldt in [#3772](https://github.com/music-assistant/frontend/pull/3772))
- Offer the speaker distance filter on 5.1 and 7.1 players only (by @marcelveldt in [#3769](https://github.com/music-assistant/frontend/pull/3769))
- Leave personal details out of the server log you download (by @marcelveldt in [#3768](https://github.com/music-assistant/frontend/pull/3768))
- Keep the progress bar on the party screen moving and make it lighter (by @marcelveldt in [#3765](https://github.com/music-assistant/frontend/pull/3765))
- Say what the diagnostics report leaves out next to its download button (by @marcelveldt in [#3761](https://github.com/music-assistant/frontend/pull/3761))
- Only move the now playing bars in the player list (by @marcelveldt in [#3758](https://github.com/music-assistant/frontend/pull/3758))
- Open the app faster by sending its files compressed (by @marcelveldt in [#3760](https://github.com/music-assistant/frontend/pull/3760))
- Start faster by loading only the language you use (by @marcelveldt in [#3757](https://github.com/music-assistant/frontend/pull/3757))
- Load a much smaller background image on Discover (by @marcelveldt in [#3759](https://github.com/music-assistant/frontend/pull/3759))
- Make the progress bar of the player lighter on older devices (by @marcelveldt in [#3756](https://github.com/music-assistant/frontend/pull/3756))
- Use still icons for Autoplay, Crossfade, Shuffle and Lyrics in the player (by @marcelveldt in [#3751](https://github.com/music-assistant/frontend/pull/3751))
- Show on the DSP page which filters are skipped on 5.1 and 7.1 (by @marcelveldt in [#3750](https://github.com/music-assistant/frontend/pull/3750))
- Drop the library note from the listening time card on the Statistics page (by @marcelveldt in [#3749](https://github.com/music-assistant/frontend/pull/3749))
- Let the web player announce itself as a Music Assistant player (by @marcelveldt in [#3747](https://github.com/music-assistant/frontend/pull/3747))
- Show a saved network fix in the troubleshooter as fixed (by @marcelveldt in [#3736](https://github.com/music-assistant/frontend/pull/3736))
- Add test ids to the move or join offer and the player bar's player button (by @marcelveldt in [#3740](https://github.com/music-assistant/frontend/pull/3740))
- Replace provider settings warning and loading controls (by @dmoo500 in [#3698](https://github.com/music-assistant/frontend/pull/3698))
- Ask in the pull request form for the issue or request a change is for (by @chrisuthe in [#3738](https://github.com/music-assistant/frontend/pull/3738))
- Replace Vuetify components in genre management (by @dmoo500 in [#3699](https://github.com/music-assistant/frontend/pull/3699))
- Show "Speaker" instead of "Center" when combining a speaker with a subwoofer (by @marcelveldt in [#3737](https://github.com/music-assistant/frontend/pull/3737))
- Update Release Drafter to 8.0.0 (by @marcelveldt in [#3707](https://github.com/music-assistant/frontend/pull/3707))
- Fit the settings of a multi-channel player to a stereo speaker with a subwoofer (by @marcelveldt in [#3734](https://github.com/music-assistant/frontend/pull/3734))
- Follow Bot-MArley's repo to its new name (by @chrisuthe in [#3735](https://github.com/music-assistant/frontend/pull/3735))
- Migrate Remote Access settings to shadcn-vue (by @dmoo500 in [#3690](https://github.com/music-assistant/frontend/pull/3690))
- Retire the ListItem and Button wrappers (by @dmoo500 in [#3665](https://github.com/music-assistant/frontend/pull/3665))
- Update the setup wizard hints now that Spotify Connect and AirPlay Receiver ask for speakers (by @marcelveldt in [#3681](https://github.com/music-assistant/frontend/pull/3681))
- Use lucide icons in player and queue menus (by @dmoo500 in [#3667](https://github.com/music-assistant/frontend/pull/3667))
- Share the slide dots of the catalog top pick (by @stvncode in [#3676](https://github.com/music-assistant/frontend/pull/3676))
- Switch to the remaining speaker at once when you take the selected one out of its group (by @marcelveldt in [#3663](https://github.com/music-assistant/frontend/pull/3663))

### 🧰 Maintenance and dependency bumps

<details>
<summary>12 changes</summary>

- Start the Spotify setup with Spotify Soloist and move the deprecated librespot under Advanced (by @marcelveldt in [#9541](https://github.com/music-assistant/server/pull/9541))
- Let users add passkeys to their account (by @marcelveldt in [#9489](https://github.com/music-assistant/server/pull/9489))
- Support 5.1 in Dolby Digital Plus for players that take it in no other codec (by @marcelveldt in [#9497](https://github.com/music-assistant/server/pull/9497))
- Sign in with a passkey from any address (by @marcelveldt in [#9502](https://github.com/music-assistant/server/pull/9502))
- Keep password sign-in off while a sign-in method is temporarily unavailable (by @marcelveldt in [#9504](https://github.com/music-assistant/server/pull/9504))
- Play surround music as loud as stereo music (by @marcelveldt in [#9507](https://github.com/music-assistant/server/pull/9507))
- Play surround music as loud as stereo music on Sendspin players too (by @marcelveldt in [#9529](https://github.com/music-assistant/server/pull/9529))
- Fix flaky surround volume tests of a crossfade (by @marcelveldt in [#9539](https://github.com/music-assistant/server/pull/9539))
- Update base image binaries (by @renovate[bot] in [#9542](https://github.com/music-assistant/server/pull/9542))
- Play local Dolby Atmos files untouched on players that decode them (by @marcelveldt in [#9544](https://github.com/music-assistant/server/pull/9544))
- Move "Create users" to the Home Assistant sign-in method (by @marcelveldt in [#9546](https://github.com/music-assistant/server/pull/9546))
- Call the setting for local Dolby Atmos files "Audio passthrough" (by @marcelveldt in [#9549](https://github.com/music-assistant/server/pull/9549))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@1activegeek, @MarvinSchenkel, @OzGav, @afeldman1, @chriguschneider, @chrisuthe, @dmoo500, @drsound, @howels, @jozefKruszynski, @marcelveldt, @maximmaxim345, @pierosavi, @renovate[bot], @stvncode, @velisiska

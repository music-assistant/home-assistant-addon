# [2.12.0.dev2026122103] - 21.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122003](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122003)_

### 🚀 Features and enhancements

- Keep syncing Spotify playlists when the shared app is rate limited (by @OzGav in [#9182](https://github.com/music-assistant/server/pull/9182))
- Keep a group together when its leader is unchecked in the member list (by @marcelveldt in [#9186](https://github.com/music-assistant/server/pull/9186))
- Mark DRM protected SoundCloud tracks unavailable (by @robsonke in [#9192](https://github.com/music-assistant/server/pull/9192))

### 🐛 Bugfixes

- Fix the fanart.tv personal API key being ignored (by @OzGav in [#9184](https://github.com/music-assistant/server/pull/9184))
- Offer the tuner as the input a MusicCast zone switches to (by @fmunkes in [#9189](https://github.com/music-assistant/server/pull/9189))
- Free AmpliPi sources held by idle rooms when another room needs one (by @mcaulifn in [#9198](https://github.com/music-assistant/server/pull/9198))

### 🎨 Frontend Changes

- Properly categorize wma lossless codec and source quality priority (by @afeldman1 in [#3692](https://github.com/music-assistant/frontend/pull/3692))
- Migrate Remote Access settings to shadcn-vue (by @dmoo500 in [#3690](https://github.com/music-assistant/frontend/pull/3690))

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- Moving music to another speaker moves the queue itself (by @marcelveldt in [#9180](https://github.com/music-assistant/server/pull/9180))
- Selecting another speaker's queue as a source moves the music over (by @marcelveldt in [#9185](https://github.com/music-assistant/server/pull/9185))
- Add tests for the MusicCast player provider (by @fmunkes in [#9190](https://github.com/music-assistant/server/pull/9190))
- ⬆️ Update base image to 1.7.5 (by @musicassistant-bot[bot] in [#9200](https://github.com/music-assistant/server/pull/9200))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @afeldman1, @dmoo500, @fmunkes, @marcelveldt, @mcaulifn, @robsonke


# [2.12.0.dev2026122003] - 20.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026121903](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026121903)_

### 🚀 Features and enhancements

- BookOrbit: support optional API key authentication (by @justinwoodland in [#9082](https://github.com/music-assistant/server/pull/9082))
- Show Speaker A/B and other receiver settings for MusicCast receivers (by @fmunkes in [#9166](https://github.com/music-assistant/server/pull/9166))
- Show the audio input format and Surround AI of MusicCast receivers (by @fmunkes in [#9167](https://github.com/music-assistant/server/pull/9167))

### 🐛 Bugfixes

- Deezer: create playlists as private (by @jdaberkow in [#9168](https://github.com/music-assistant/server/pull/9168))
- Fix some Sounds episode numbering bugs (by @kieranhogg in [#9171](https://github.com/music-assistant/server/pull/9171))
- Play the playlists of a MusicMe library account (by @JulienDeveaux in [#9183](https://github.com/music-assistant/server/pull/9183))

### 🧰 Maintenance and dependency bumps

<details>
<summary>6 changes</summary>

- Rebuild the base images every week when Python or Debian has updates (by @marcelveldt in [#8973](https://github.com/music-assistant/server/pull/8973))
- Give every queue an id of its own (by @marcelveldt in [#9159](https://github.com/music-assistant/server/pull/9159))
- Start a track added to a cleared queue from its beginning (by @marcelveldt in [#9173](https://github.com/music-assistant/server/pull/9173))
- Music Quiz: restore the venue's own music on the venue's player (by @marcelveldt in [#9174](https://github.com/music-assistant/server/pull/9174))
- Snapcast: play a queue with the settings of the speaker that plays it (by @marcelveldt in [#9175](https://github.com/music-assistant/server/pull/9175))
- Play commands stay on the speaker they were sent to (by @marcelveldt in [#9176](https://github.com/music-assistant/server/pull/9176))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JulienDeveaux, @fmunkes, @jdaberkow, @justinwoodland, @kieranhogg, @marcelveldt


# [2.12.0.dev2026121903] - 19.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026121803](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026121803)_

### 🚀 Features and enhancements

- Add the 24-bit setting to HomePod stereo pairs and home theater sets (by @marcelveldt in [#9129](https://github.com/music-assistant/server/pull/9129))
- Let MilkDrop register its relay for remote access (by @MarvinSchenkel in [#9131](https://github.com/music-assistant/server/pull/9131))
- Add a troubleshooter card for players that play nothing or only noise (by @marcelveldt in [#9151](https://github.com/music-assistant/server/pull/9151))

### 🐛 Bugfixes

- Clear the Sendspin cover when the next image can't be decoded (by @MarvinSchenkel in [#9035](https://github.com/music-assistant/server/pull/9035))
- TeddyCloud: sign in when the web login is turned on (by @meiser79 in [#9069](https://github.com/music-assistant/server/pull/9069))
- Raumfeld: absorb a room's renderer that returned under a new id (by @Simanias in [#9085](https://github.com/music-assistant/server/pull/9085))
- Fix iHeartRadio station title showing the raw now playing cart (by @MarvinSchenkel in [#9092](https://github.com/music-assistant/server/pull/9092))
- Migrate SiriusXM favorites saved before the aiosxm swap (by @MizterB in [#9096](https://github.com/music-assistant/server/pull/9096))
- Fix tracks playing twice on some DLNA renderers (by @marcelveldt in [#9113](https://github.com/music-assistant/server/pull/9113))
- Fix AI Radio clips restarting on grouped Sonos speakers (by @marcelveldt in [#9116](https://github.com/music-assistant/server/pull/9116))
- Ask which players to use when adding Spotify Connect or AirPlay Receiver (by @marcelveldt in [#9117](https://github.com/music-assistant/server/pull/9117))
- Keep the position of a repeating track after a seek or resume (by @marcelveldt in [#9118](https://github.com/music-assistant/server/pull/9118))
- Fix repeat and tracks without artwork when controlling from a Snapcast client (by @marcelveldt in [#9121](https://github.com/music-assistant/server/pull/9121))
- Fix Plex login for an owned server that plex.tv lists as a sync device (by @MarvinSchenkel in [#9128](https://github.com/music-assistant/server/pull/9128))
- Start the repeat of a resumed track from its beginning on Sonos (by @marcelveldt in [#9132](https://github.com/music-assistant/server/pull/9132))
- Fix DLNA players refusing to play uncompressed audio (by @marcelveldt in [#9135](https://github.com/music-assistant/server/pull/9135))
- Treat station logos Pillow can't decode as missing artwork (by @MarvinSchenkel in [#9137](https://github.com/music-assistant/server/pull/9137))
- Fix dropouts on HLS radio stations that deliver their audio slowly (by @marcelveldt in [#9138](https://github.com/music-assistant/server/pull/9138))
- Fix slow album pages for users with many favorites (by @marcelveldt in [#9139](https://github.com/music-assistant/server/pull/9139))
- Fix Music Quiz games that can't start with music not shared with guests (by @marcelveldt in [#9143](https://github.com/music-assistant/server/pull/9143))
- Play ambient sounds endlessly instead of repeating a 30 second clip (by @marcelveldt in [#9144](https://github.com/music-assistant/server/pull/9144))
- Fix MusicMe sign-in (by @JulienDeveaux in [#9145](https://github.com/music-assistant/server/pull/9145))
- Stop listing screen-only Sendspin devices as audio outputs (by @marcelveldt in [#9148](https://github.com/music-assistant/server/pull/9148))
- Let the Pocket Casts Up Next and other special folders be played from the UI (by @MarvinSchenkel in [#9149](https://github.com/music-assistant/server/pull/9149))
- Fix radio stopping after about 10 minutes on Fully Kiosk (by @marcelveldt in [#9150](https://github.com/music-assistant/server/pull/9150))
- Keep playback responsive while scanning large local music libraries (by @MarvinSchenkel in [#9152](https://github.com/music-assistant/server/pull/9152))

### 🎨 Frontend Changes

- Keep your place in a list after using a row's menu (by @marcelveldt in [#3686](https://github.com/music-assistant/frontend/pull/3686))
- Show the MilkDrop visualizer over remote access (by @MarvinSchenkel in [#3682](https://github.com/music-assistant/frontend/pull/3682))
- Make the player, track and artist in the move or join offer clickable (by @MarvinSchenkel in [#3679](https://github.com/music-assistant/frontend/pull/3679))
- Show MilkDrop on cast dashboards and configure dashboards in your profile (by @jozefKruszynski in [#2617](https://github.com/music-assistant/frontend/pull/2617))
- Mark hidden players in the Players settings and hide or show them from the menu (by @marcelveldt in [#3672](https://github.com/music-assistant/frontend/pull/3672))
- Keep the music playing without asking when a playing speaker leaves its group (by @marcelveldt in [#3666](https://github.com/music-assistant/frontend/pull/3666))
- Show every editable playlist in the Add to playlist dialog (by @MarvinSchenkel in [#3684](https://github.com/music-assistant/frontend/pull/3684))
- Stop logging a remote mode timeout after the service worker answered (by @MarvinSchenkel in [#3674](https://github.com/music-assistant/frontend/pull/3674))
- Stop showing Reconnecting on a normal load from the Home Assistant sidebar (by @MarvinSchenkel in [#3673](https://github.com/music-assistant/frontend/pull/3673))
- Centre the playing icon in the audiobook chapter list (by @stvncode in [#3675](https://github.com/music-assistant/frontend/pull/3675))
- Retire the ListItem and Button wrappers (by @dmoo500 in [#3665](https://github.com/music-assistant/frontend/pull/3665))
- Update the setup wizard hints now that Spotify Connect and AirPlay Receiver ask for speakers (by @marcelveldt in [#3681](https://github.com/music-assistant/frontend/pull/3681))
- Use lucide icons in player and queue menus (by @dmoo500 in [#3667](https://github.com/music-assistant/frontend/pull/3667))
- Share the slide dots of the catalog top pick (by @stvncode in [#3676](https://github.com/music-assistant/frontend/pull/3676))
- Switch to the remaining speaker at once when you take the selected one out of its group (by @marcelveldt in [#3663](https://github.com/music-assistant/frontend/pull/3663))

### 🧰 Maintenance and dependency bumps

<details>
<summary>12 changes</summary>

- Keep a player's own queue as its active source under the queue's id (by @marcelveldt in [#9091](https://github.com/music-assistant/server/pull/9091))
- Bump peter-evans/create-pull-request from 8.1.3 to 8.1.4 (by @dependabot[bot] in [#9095](https://github.com/music-assistant/server/pull/9095))
- Name the player in the stream links of a sync group led by a Sonos speaker (by @marcelveldt in [#9099](https://github.com/music-assistant/server/pull/9099))
- AcoustID: name a local file also when the match comes back without title and artist (by @marcelveldt in [#9127](https://github.com/music-assistant/server/pull/9127))
- Speed up Smart Fades beat analysis by running Beat This in FP32 (by @MarvinSchenkel in [#9130](https://github.com/music-assistant/server/pull/9130))
- Stop streaming when the last speaker leaves a playing group (by @marcelveldt in [#9133](https://github.com/music-assistant/server/pull/9133))
- Update the Spotify Soloist engine right away when it is still on version 1 (by @marcelveldt in [#9134](https://github.com/music-assistant/server/pull/9134))
- Ignore album playlists in top-level album folders (by @marcelveldt in [#9147](https://github.com/music-assistant/server/pull/9147))
- Document how to check library query performance (by @MarvinSchenkel in [#9153](https://github.com/music-assistant/server/pull/9153))
- Make the tests ready for queues with an id of their own (by @marcelveldt in [#9155](https://github.com/music-assistant/server/pull/9155))
- Keep the same recording on two discs as two tracks during a library scan (by @marcelveldt in [#9156](https://github.com/music-assistant/server/pull/9156))
- Keep the MusicBrainz linking tests off the network (by @marcelveldt in [#9158](https://github.com/music-assistant/server/pull/9158))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JulienDeveaux, @MarvinSchenkel, @MizterB, @Simanias, @dmoo500, @jozefKruszynski, @marcelveldt, @meiser79, @stvncode

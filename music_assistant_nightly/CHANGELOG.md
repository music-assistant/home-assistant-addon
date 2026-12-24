# [2.12.0.dev2026122403] - 24.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122303](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122303) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026122303...2.12.0.dev2026122403)_

### 🚀 Features and enhancements

- Add designing, previewing and saving a room correction result (by @maximmaxim345 in [#8361](https://github.com/music-assistant/server/pull/8361))
- Play virtual bass with a room correction on small speakers (by @maximmaxim345 in [#9304](https://github.com/music-assistant/server/pull/9304))
- Add room correction profiles that play ahead of a player's DSP (by @maximmaxim345 in [#8356](https://github.com/music-assistant/server/pull/8356))
- Add the analysis of room correction recordings (by @maximmaxim345 in [#8357](https://github.com/music-assistant/server/pull/8357))
- Compute room correction filters from measured spots (by @maximmaxim345 in [#8358](https://github.com/music-assistant/server/pull/8358))
- Add room correction sessions and the microphone capture route (by @maximmaxim345 in [#8359](https://github.com/music-assistant/server/pull/8359))
- Add the measuring steps to room correction sessions (by @maximmaxim345 in [#8360](https://github.com/music-assistant/server/pull/8360))
- Allow changing a saved room correction profile (by @maximmaxim345 in [#8362](https://github.com/music-assistant/server/pull/8362))
- Add microphone calibration files to room correction (by @maximmaxim345 in [#8363](https://github.com/music-assistant/server/pull/8363))
- Add an option to keep the recordings of a room correction measurement (by @maximmaxim345 in [#8364](https://github.com/music-assistant/server/pull/8364))
- Add a blind comparison of two room correction versions (by @maximmaxim345 in [#8365](https://github.com/music-assistant/server/pull/8365))
- Add the seasonal wrap command to statistics (by @stvncode in [#9093](https://github.com/music-assistant/server/pull/9093))
- Support Matroska audio files and read WMA tags in full (by @marcelveldt in [#8902](https://github.com/music-assistant/server/pull/8902))
- Pick up new and changed .lrc lyrics files in Local files (by @marcelveldt in [#8903](https://github.com/music-assistant/server/pull/8903))
- Use fewer requests when finding a song on another service (by @OzGav in [#9258](https://github.com/music-assistant/server/pull/9258))
- Suggest another AirPlay streaming mode for a speaker that does not follow the clock (by @marcelveldt in [#9266](https://github.com/music-assistant/server/pull/9266))
- Let the troubleshooter switch a player to another output protocol (by @marcelveldt in [#9267](https://github.com/music-assistant/server/pull/9267))
- Let the troubleshooter fix the address players use to reach Music Assistant (by @marcelveldt in [#9268](https://github.com/music-assistant/server/pull/9268))
- Let the troubleshooter help with Wi-Fi and firewall problems (by @marcelveldt in [#9270](https://github.com/music-assistant/server/pull/9270))
- Allow impersonation on the favorite commands (by @fmunkes in [#9276](https://github.com/music-assistant/server/pull/9276))
- Allow impersonation on the refresh item command (by @fmunkes in [#9277](https://github.com/music-assistant/server/pull/9277))

### 🐛 Bugfixes

- Fix Ingress sign-in for HA accounts without username (by @Shioku1337 in [#9162](https://github.com/music-assistant/server/pull/9162))
- Fix squeezelite players with a large audio buffer dropping out of their group (by @howels in [#9172](https://github.com/music-assistant/server/pull/9172))
- Keep HEOS on Spotify after a stream disconnect (by @realholgi in [#9226](https://github.com/music-assistant/server/pull/9226))
- Fix server hanging on shutdown when Plex Connect started a player twice (by @MarvinSchenkel in [#9250](https://github.com/music-assistant/server/pull/9250))
- Fix a short audio gap after a Spotify Mix transition on Spotify Connect (by @MarvinSchenkel in [#9251](https://github.com/music-assistant/server/pull/9251))
- Keep both copies of an album in Local files when a file changes (by @MarvinSchenkel in [#9252](https://github.com/music-assistant/server/pull/9252))
- Stop counting local files with ReplayGain tags as pending loudness analysis (by @MarvinSchenkel in [#9253](https://github.com/music-assistant/server/pull/9253))
- Mount a network share again when a Local files track can't be found (by @MarvinSchenkel in [#9254](https://github.com/music-assistant/server/pull/9254))
- Fix playlists on SMB shares disappearing when adding a track (by @MarvinSchenkel in [#9255](https://github.com/music-assistant/server/pull/9255))
- Keep playing past a run of unplayable tracks (by @OzGav in [#9259](https://github.com/music-assistant/server/pull/9259))
- Find iHeartRadio songs that have a version in their title (by @OzGav in [#9265](https://github.com/music-assistant/server/pull/9265))
- Fix players and queues getting stuck after a speaker loses its connection (by @sacredserengeti in [#9275](https://github.com/music-assistant/server/pull/9275))
- Fix Linn players showing as idle and stopping after one track over DLNA (by @MarvinSchenkel in [#9286](https://github.com/music-assistant/server/pull/9286))
- Return a sync group to its speaker's input after an announcement (by @MarvinSchenkel in [#9287](https://github.com/music-assistant/server/pull/9287))
- Fix stuttering on lossless radio stations with a high bitrate (by @marcelveldt in [#9291](https://github.com/music-assistant/server/pull/9291))
- Fix a WiiM going silent or pausing its group after a short network loss (by @marcelveldt in [#9293](https://github.com/music-assistant/server/pull/9293))
- Select an input like Line In on a sync group that isn't playing (by @marcelveldt in [#9294](https://github.com/music-assistant/server/pull/9294))
- Bring back greyed-out Local files tracks once their file is found again (by @marcelveldt in [#9298](https://github.com/music-assistant/server/pull/9298))
- Fix WLED Audio Sync setup asking for the port with a slider (by @marcelveldt in [#9299](https://github.com/music-assistant/server/pull/9299))
- Fix "DSP active" showing while the DSP is off (by @maximmaxim345 in [#9301](https://github.com/music-assistant/server/pull/9301))
- Fix missing bass correction when a phone reads the treble too loud (by @maximmaxim345 in [#9302](https://github.com/music-assistant/server/pull/9302))
- Keep the next track playing when the speaker leading a group leaves (by @marcelveldt in [#9303](https://github.com/music-assistant/server/pull/9303))
- Fix songs that could not be removed from a Spotify playlist (by @marcelveldt in [#9305](https://github.com/music-assistant/server/pull/9305))
- Fix the favorite button for a radio song found by song recognition (by @marcelveldt in [#9306](https://github.com/music-assistant/server/pull/9306))
- Fix recommended music that would not play when each user has their own streaming account (by @marcelveldt in [#9307](https://github.com/music-assistant/server/pull/9307))

### 🎨 Frontend Changes

- Measure a room for room correction in the desktop app (by @maximmaxim345 in [#3712](https://github.com/music-assistant/frontend/pull/3712))
- Show the MilkDrop visualizer over remote access (by @MarvinSchenkel in [#3682](https://github.com/music-assistant/frontend/pull/3682))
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
<summary>13 changes</summary>

- Send lookups to music and metadata services through the Music Assistant proxy (by @marcelveldt in [#9238](https://github.com/music-assistant/server/pull/9238))
- Read AcoustID and every ISRC from local file tags (by @marcelveldt in [#8900](https://github.com/music-assistant/server/pull/8900))
- Show the embedded cover of LibriVox and other Chapter and Verse audiobooks (by @marcelveldt in [#8901](https://github.com/music-assistant/server/pull/8901))
- Report dependency security checks on pull requests from forks (by @marcelveldt in [#9241](https://github.com/music-assistant/server/pull/9241))
- Fix loudness analysis failing on a good track when the ffmpeg log is read too early (by @MarvinSchenkel in [#9257](https://github.com/music-assistant/server/pull/9257))
- Start Snapcast playback sooner after a stop or a move (by @marcelveldt in [#9278](https://github.com/music-assistant/server/pull/9278))
- Write release announcements with Claude Opus 5.6 (by @chrisuthe in [#9279](https://github.com/music-assistant/server/pull/9279))
- Prepare Sonos speakers for queues that move between players (by @marcelveldt in [#9283](https://github.com/music-assistant/server/pull/9283))
- Use fewer Spotify requests for podcast episodes (by @OzGav in [#9289](https://github.com/music-assistant/server/pull/9289))
- Bump aioslimproto to 3.7.1 (by @marcelveldt in [#9292](https://github.com/music-assistant/server/pull/9292))
- Put stable base image updates in the backport pull request (by @marcelveldt in [#9295](https://github.com/music-assistant/server/pull/9295))
- Mix multi-channel audio down to stereo at the same level in every format (by @marcelveldt in [#9308](https://github.com/music-assistant/server/pull/9308))
- Keep noteworthy and frontend changes in the release notes of a big release (by @marcelveldt in [#9310](https://github.com/music-assistant/server/pull/9310))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @Shioku1337, @afeldman1, @chrisuthe, @dmoo500, @fmunkes, @howels, @jozefKruszynski, @marcelveldt, @maximmaxim345, @realholgi, @sacredserengeti, @stvncode, @velisiska


# [2.12.0.dev2026122303] - 23.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122203](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122203)_

### ⚠ Breaking Changes

- Alexa provider is deprecated. Switch to Alexa Devices from the Community Catalog (by @OzGav in [#9181](https://github.com/music-assistant/server/pull/9181))

### 🚀 Features and enhancements

- Avoid track fade-outs when sampling CLAP windows (by @chrisuthe in [#9120](https://github.com/music-assistant/server/pull/9120))
- Spotify: Expose browse folders as Discover rows (by @ryanmac8 in [#9124](https://github.com/music-assistant/server/pull/9124))
- Normalize CLAP input windows to −26 LUFS for consistent sonic similarity (by @chrisuthe in [#9142](https://github.com/music-assistant/server/pull/9142))
- Keep the last three log files instead of one (by @PeterPablo in [#9163](https://github.com/music-assistant/server/pull/9163))
- Keep the music playing without a gap when the leading speaker leaves a group (by @marcelveldt in [#9234](https://github.com/music-assistant/server/pull/9234))
- Add an option to keep genres exactly as tagged (by @jozefKruszynski in [#9235](https://github.com/music-assistant/server/pull/9235))
- Press play on a Sonos speaker to resume a stopped queue (by @marcelveldt in [#9237](https://github.com/music-assistant/server/pull/9237))
- Improve strict matching (by @OzGav in [#9256](https://github.com/music-assistant/server/pull/9256))
- Play a stereo Sendspin speaker in stereo when it is combined with a subwoofer (by @marcelveldt in [#9262](https://github.com/music-assistant/server/pull/9262))
- Choose per player whether radio and live sources send track info too (by @marcelveldt in [#9271](https://github.com/music-assistant/server/pull/9271))
- Keep one volume level for a whole album the first time you play it (by @marcelveldt in [#9280](https://github.com/music-assistant/server/pull/9280))

### 🐛 Bugfixes

- Update Yandex Station to v1.9.2 and bump ya-passport-auth to 2.3.0 for inline Yandex providers (by @trudenboy in [#9141](https://github.com/music-assistant/server/pull/9141))
- Fix gaps between tracks on DLNA players (by @marcelveldt in [#9177](https://github.com/music-assistant/server/pull/9177))
- Play a Home Assistant TTS message once instead of as a radio station (by @marcelveldt in [#9178](https://github.com/music-assistant/server/pull/9178))
- Don't replay a radio stream that ended on Sonos speakers (by @marcelveldt in [#9179](https://github.com/music-assistant/server/pull/9179))
- TeddyCloud: option to skip the check of the SSL certificate (by @meiser79 in [#9187](https://github.com/music-assistant/server/pull/9187))
- Fix white noise on MPD players playing 24-bit uncompressed audio (by @MarvinSchenkel in [#9222](https://github.com/music-assistant/server/pull/9222))
- Resume Spotify Connect after announcements (by @MarvinSchenkel in [#9232](https://github.com/music-assistant/server/pull/9232))

### 🎨 Frontend Changes

- Hide alias, merge and restore defaults while genres are kept exactly as tagged (by @jozefKruszynski in [#3708](https://github.com/music-assistant/frontend/pull/3708))
- Add the album artists only filter to genre pages (by @OzGav in [#3724](https://github.com/music-assistant/frontend/pull/3724))
- Keep the now playing artwork steady during AI Radio host breaks (by @OzGav in [#3727](https://github.com/music-assistant/frontend/pull/3727))
- Add test ids to the move or join offer and the player bar's player button (by @marcelveldt in [#3740](https://github.com/music-assistant/frontend/pull/3740))
- Replace provider settings warning and loading controls (by @dmoo500 in [#3698](https://github.com/music-assistant/frontend/pull/3698))
- Ask in the pull request form for the issue or request a change is for (by @chrisuthe in [#3738](https://github.com/music-assistant/frontend/pull/3738))
- Replace Vuetify components in genre management (by @dmoo500 in [#3699](https://github.com/music-assistant/frontend/pull/3699))
- Show "Speaker" instead of "Center" when combining a speaker with a subwoofer (by @marcelveldt in [#3737](https://github.com/music-assistant/frontend/pull/3737))
- Update Release Drafter to 8.0.0 (by @marcelveldt in [#3707](https://github.com/music-assistant/frontend/pull/3707))
- Fit the settings of a multi-channel player to a stereo speaker with a subwoofer (by @marcelveldt in [#3734](https://github.com/music-assistant/frontend/pull/3734))
- Follow Bot-MArley's repo to its new name (by @chrisuthe in [#3735](https://github.com/music-assistant/frontend/pull/3735))
- Bump peter-evans/create-pull-request from 8.1.3 to 8.1.4 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3729](https://github.com/music-assistant/frontend/pull/3729))
- Bump actions/create-github-app-token from 3.4.0 to 3.5.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3728](https://github.com/music-assistant/frontend/pull/3728))

### 🧰 Maintenance and dependency bumps

<details>
<summary>12 changes</summary>

- Keep radio song info updating on an AirPlay group after its leading speaker leaves (by @marcelveldt in [#9227](https://github.com/music-assistant/server/pull/9227))
- Keep a Snapcast group's stream for the speakers that stay when their leader leaves (by @marcelveldt in [#9228](https://github.com/music-assistant/server/pull/9228))
- Show the right position at once when the leading speaker of a Sendspin group changes (by @marcelveldt in [#9229](https://github.com/music-assistant/server/pull/9229))
- Restore CodSpeed benchmarks on GitHub runners (by @MarvinSchenkel in [#9233](https://github.com/music-assistant/server/pull/9233))
- Bump actions/create-github-app-token from 3.4.0 to 3.5.0 (by @dependabot[bot] in [#9236](https://github.com/music-assistant/server/pull/9236))
- Hand a group over in one place when its AirPlay leader loses its stream (by @marcelveldt in [#9243](https://github.com/music-assistant/server/pull/9243))
- Pass enums as-is to config entries (by @marcelveldt in [#9246](https://github.com/music-assistant/server/pull/9246))
- Point to the Apple Home speaker access setting when an AirPlay speaker refuses to connect (by @marcelveldt in [#9264](https://github.com/music-assistant/server/pull/9264))
- Follow Bot-MArley's repo to its new name (by @chrisuthe in [#9269](https://github.com/music-assistant/server/pull/9269))
- Ask in the pull request form for the issue or request a change is for (by @chrisuthe in [#9272](https://github.com/music-assistant/server/pull/9272))
- Test the Sendspin leader hand-over with every kind of follower (by @marcelveldt in [#9274](https://github.com/music-assistant/server/pull/9274))
- Update airplay-cli to v0.5.32 (by @musicassistant-bot[bot] in [#9282](https://github.com/music-assistant/server/pull/9282))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @PeterPablo, @chrisuthe, @dmoo500, @jozefKruszynski, @marcelveldt, @meiser79, @ryanmac8, @trudenboy


# [2.12.0.dev2026122203] - 22.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122112](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122112)_

### 🚀 Features and enhancements

- Turn the DSP input and output gains into Gain filters (by @maximmaxim345 in [#8349](https://github.com/music-assistant/server/pull/8349))
- Add a Safety Limiter to every DSP config by default (by @maximmaxim345 in [#8350](https://github.com/music-assistant/server/pull/8350))
- Restart playback once for DSP changes made during a restart (by @maximmaxim345 in [#8351](https://github.com/music-assistant/server/pull/8351))
- Play DSP changes without restarting the stream (by @maximmaxim345 in [#8352](https://github.com/music-assistant/server/pull/8352))
- Play DSP changes on Sendspin without restarting the group (by @maximmaxim345 in [#8353](https://github.com/music-assistant/server/pull/8353))
- Tell clients when a DSP change is heard (by @maximmaxim345 in [#8354](https://github.com/music-assistant/server/pull/8354))
- Add a DSP Loudness filter that follows the player's volume (by @maximmaxim345 in [#8355](https://github.com/music-assistant/server/pull/8355))
- Sync Hue lamps on Zigbee2MQTT without a Hue bridge (by @arno0392 in [#8555](https://github.com/music-assistant/server/pull/8555))
- Add an API command that returns the DSP configs of all players (by @fmunkes in [#9202](https://github.com/music-assistant/server/pull/9202))
- Reduce setup time for remote connections (by @MarvinSchenkel in [#9225](https://github.com/music-assistant/server/pull/9225))

### 🐛 Bugfixes

- Fix DSP Convolution filter level changing with the stream's sample rate (by @maximmaxim345 in [#8348](https://github.com/music-assistant/server/pull/8348))
- Show SiriusXM live song titles when the song actually plays (by @MarvinSchenkel in [#9073](https://github.com/music-assistant/server/pull/9073))
- Give each Pandora instance its own HTTP session (by @Rustam751 in [#9206](https://github.com/music-assistant/server/pull/9206))
- Fix YouTube Music Fast stream profile not starting tracks (by @MarvinSchenkel in [#9208](https://github.com/music-assistant/server/pull/9208))
- Show the newest Nugs.net shows first on an artist page (by @MarvinSchenkel in [#9209](https://github.com/music-assistant/server/pull/9209))
- Keep a speaker group playing when the AirPlay speaker leading it fails (by @marcelveldt in [#9216](https://github.com/music-assistant/server/pull/9216))
- Only follow stream URLs from radio playlists and keep URL inputs off local protocols (by @MarvinSchenkel in [#9218](https://github.com/music-assistant/server/pull/9218))
- Play from another source when the Plex server is offline (by @marcelveldt in [#9219](https://github.com/music-assistant/server/pull/9219))
- Open Home Assistant on a public URL for a sign-in from the External URL (by @Vivswan in [#9221](https://github.com/music-assistant/server/pull/9221))

### 🎨 Frontend Changes

- Add a loudness filter to the DSP settings (by @maximmaxim345 in [#3670](https://github.com/music-assistant/frontend/pull/3670))
- Send DSP changes while a slider moves and show when they apply (by @maximmaxim345 in [#3669](https://github.com/music-assistant/frontend/pull/3669))
- Remove the DSP input and output gain stages (by @maximmaxim345 in [#3668](https://github.com/music-assistant/frontend/pull/3668))
- Skip a redundant account lookup at sign-in (by @MarvinSchenkel in [#3706](https://github.com/music-assistant/frontend/pull/3706))
- Start remote connections while the web app loads (by @MarvinSchenkel in [#3704](https://github.com/music-assistant/frontend/pull/3704))
- Show Discover rows without waiting for listening history (by @MarvinSchenkel in [#3705](https://github.com/music-assistant/frontend/pull/3705))
- Switch to the speaker that got the queue when you take the leader out of a stopped group (by @marcelveldt in [#3696](https://github.com/music-assistant/frontend/pull/3696))
- Open Music Assistant faster from Home Assistant (by @MarvinSchenkel in [#3703](https://github.com/music-assistant/frontend/pull/3703))
- Show the player a live source belongs to in Browse (by @MarvinSchenkel in [#3700](https://github.com/music-assistant/frontend/pull/3700))
- Fix squeezed DSP sliders on phones and in narrow windows (by @maximmaxim345 in [#3683](https://github.com/music-assistant/frontend/pull/3683))
- Fix AI Radio "every N minutes" falling back to 60 after a save (by @MarvinSchenkel in [#3701](https://github.com/music-assistant/frontend/pull/3701))

### 🧰 Maintenance and dependency bumps

<details>
<summary>6 changes</summary>

- Bump aioslimproto from 3.6.14 to 3.7.0 in the music-assistant-libs group across 1 directory (by @dependabot[bot] in [#9193](https://github.com/music-assistant/server/pull/9193))
- Pace only the live sources that can run ahead of playback (by @marcelveldt in [#9217](https://github.com/music-assistant/server/pull/9217))
- Update airplay-cli to v0.5.31 (by @musicassistant-bot[bot] in [#9223](https://github.com/music-assistant/server/pull/9223))
- Fix flaky Soloist diagnostics test (by @MarvinSchenkel in [#9224](https://github.com/music-assistant/server/pull/9224))
- Credit Lokalise in the README (by @MarvinSchenkel in [#9231](https://github.com/music-assistant/server/pull/9231))
- Keep enum config defaults as enums in the streams settings (by @marcelveldt in [#9245](https://github.com/music-assistant/server/pull/9245))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @Rustam751, @Vivswan, @arno0392, @fmunkes, @marcelveldt, @maximmaxim345

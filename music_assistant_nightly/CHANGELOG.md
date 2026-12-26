# [2.12.0.dev2026122603] - 26.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122503](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122503) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026122503...2.12.0.dev2026122603)_

### 🚀 New Providers

- Add sign-in with an OpenID Connect provider (by @ashtonian in [#9157](https://github.com/music-assistant/server/pull/9157))

### 🚀 Features and enhancements

- Library search forgives typos and numbers written differently (by @WeZyBugFix in [#8874](https://github.com/music-assistant/server/pull/8874))
- Add a compressed playback quality for AirPlay speakers on weak Wi-Fi (by @marcelveldt in [#9401](https://github.com/music-assistant/server/pull/9401))
- Make home theater sets of up to 7.1 from Sendspin speakers (by @marcelveldt in [#9410](https://github.com/music-assistant/server/pull/9410))
- Hear Spotify Connect, line-in and other live sources sooner on AirPlay speakers (by @marcelveldt in [#9420](https://github.com/music-assistant/server/pull/9420))
- Search with AI: turn a description into the right search (by @marcelveldt in [#9421](https://github.com/music-assistant/server/pull/9421))
- Let an OpenID Connect sign-in find, link or create its user (by @ashtonian in [#9366](https://github.com/music-assistant/server/pull/9366))
- Show title, artist and album on one line on DLNA players (by @realholgi in [#9351](https://github.com/music-assistant/server/pull/9351))
- Let the AirPlay Receiver receive AirPlay 2 (by @marcelveldt in [#9371](https://github.com/music-assistant/server/pull/9371))
- Keep the quality and play times of AirPlay audio in the AirPlay Receiver (by @marcelveldt in [#9373](https://github.com/music-assistant/server/pull/9373))
- Play AirPlay Receiver audio exactly in time on Sendspin players (by @marcelveldt in [#9374](https://github.com/music-assistant/server/pull/9374))
- Try other ways to send music to a player in the troubleshooter (by @marcelveldt in [#9414](https://github.com/music-assistant/server/pull/9414))
- Play the AirPlay Receiver in sync on AirPlay speakers (by @marcelveldt in [#9415](https://github.com/music-assistant/server/pull/9415))
- Explain every step when you set up a provider (by @marcelveldt in [#9417](https://github.com/music-assistant/server/pull/9417))
- Ask how you sign in first when you set up OpenSubsonic or Audiobookshelf (by @marcelveldt in [#9418](https://github.com/music-assistant/server/pull/9418))
- Say what to check when your server can't be reached during setup (by @marcelveldt in [#9426](https://github.com/music-assistant/server/pull/9426))

### 🐛 Bugfixes

- Fix HEOS failing on 2GB of continuous WAV data  (by @Tommatheussen in [#9367](https://github.com/music-assistant/server/pull/9367))
- Keep AirPlay speakers in their group when they briefly drop off the network (by @marcelveldt in [#9393](https://github.com/music-assistant/server/pull/9393))
- Keep a skip when music is added to the queue right after it (by @marcelveldt in [#9394](https://github.com/music-assistant/server/pull/9394))
- Fix clearing a like on a track or radio station played from a URL (by @marcelveldt in [#9423](https://github.com/music-assistant/server/pull/9423))

### 🎨 Frontend Changes

- Manage sign-in methods in the settings (by @marcelveldt in [#3773](https://github.com/music-assistant/frontend/pull/3773))
- Make multi-channel players of up to 7.1 from your speakers (by @marcelveldt in [#3777](https://github.com/music-assistant/frontend/pull/3777))
- Show every sign-in method of your server on the login page (by @marcelveldt in [#3774](https://github.com/music-assistant/frontend/pull/3774))
- Let a speaker of a multi-channel player play as many channels as it can (by @marcelveldt in [#3787](https://github.com/music-assistant/frontend/pull/3787))
- Guide you through the setup of a provider step by step (by @marcelveldt in [#3784](https://github.com/music-assistant/frontend/pull/3784))
- Show the group icon for bands and orchestras on the Discover timeline (by @OzGav in [#3778](https://github.com/music-assistant/frontend/pull/3778))
- Fix locked group volume when the leading player has no volume control (by @marcelveldt in [#3776](https://github.com/music-assistant/frontend/pull/3776))
- Show album art on a cast dashboard with a direct connection (by @marcelveldt in [#3775](https://github.com/music-assistant/frontend/pull/3775))
- Prepare the login page for more sign-in methods (by @marcelveldt in [#3772](https://github.com/music-assistant/frontend/pull/3772))
- Explain why room correction does not play on a home theater set (by @marcelveldt in [#3789](https://github.com/music-assistant/frontend/pull/3789))
- Pick the layout of a multi-channel player from a dropdown (by @marcelveldt in [#3785](https://github.com/music-assistant/frontend/pull/3785))
- Link and unlink the accounts you sign in with on your profile (by @marcelveldt in [#3782](https://github.com/music-assistant/frontend/pull/3782))
- Hide the stereo impulse response on multi-channel players made of speakers (by @marcelveldt in [#3783](https://github.com/music-assistant/frontend/pull/3783))
- Return to the page you were on after signing in with your identity provider (by @marcelveldt in [#3780](https://github.com/music-assistant/frontend/pull/3780))
- Show when room correction does not play on a 5.1 or 7.1 output (by @marcelveldt in [#3770](https://github.com/music-assistant/frontend/pull/3770))

### 🧰 Maintenance and dependency bumps

<details>
<summary>24 changes</summary>

- Add the auth provider base class and its wiring (by @apophisnow in [#7826](https://github.com/music-assistant/server/pull/7826))
- Move the Home Assistant sign-in into the hass_auth provider (by @apophisnow in [#7872](https://github.com/music-assistant/server/pull/7872))
- Use one callback address for all sign-in methods (by @apophisnow in [#7873](https://github.com/music-assistant/server/pull/7873))
- Add an OpenID Connect client for the authorization code flow (by @ashtonian in [#8863](https://github.com/music-assistant/server/pull/8863))
- Share the AirPlay clock daemon between providers (by @marcelveldt in [#9370](https://github.com/music-assistant/server/pull/9370))
- Bump `aiosendspin` to 14.0.1 (by @marcelveldt in [#9372](https://github.com/music-assistant/server/pull/9372))
- Refuse room correction on a 5.1 or 7.1 output with a clear message (by @marcelveldt in [#9380](https://github.com/music-assistant/server/pull/9380))
- Prepare adding and removing two speakers of a multi-channel player at once (by @marcelveldt in [#9388](https://github.com/music-assistant/server/pull/9388))
- Keep the loudness and bass of stereo music the same with every Stereo upmix choice (by @marcelveldt in [#9395](https://github.com/music-assistant/server/pull/9395))
- Move Zvuk Music to the community catalog (by @marcelveldt in [#9396](https://github.com/music-assistant/server/pull/9396))
- Pick up a multi-channel player from its speakers without writing it back to them (by @marcelveldt in [#9398](https://github.com/music-assistant/server/pull/9398))
- Don't show an AirPlay Receiver as paused right after it starts (by @marcelveldt in [#9399](https://github.com/music-assistant/server/pull/9399))
- Fix a random failure of the blind comparison test (by @marcelveldt in [#9400](https://github.com/music-assistant/server/pull/9400))
- Update the base image to 1.8.0 (by @marcelveldt in [#9402](https://github.com/music-assistant/server/pull/9402))
- Prepare the sound of home theater sets with more than two speakers (by @marcelveldt in [#9403](https://github.com/music-assistant/server/pull/9403))
- Fix two AirPlay tests that sometimes failed for no reason (by @marcelveldt in [#9406](https://github.com/music-assistant/server/pull/9406))
- Prepare continuous playback for sets with a centre or surround speakers (by @marcelveldt in [#9407](https://github.com/music-assistant/server/pull/9407))
- Update airplay-cli to v0.5.34 (by @musicassistant-bot[bot] in [#9408](https://github.com/music-assistant/server/pull/9408))
- Gather the delivery quirks of a player in one list (by @marcelveldt in [#9409](https://github.com/music-assistant/server/pull/9409))
- Let an app finish a redirect sign-in with a one-time code (by @marcelveldt in [#9411](https://github.com/music-assistant/server/pull/9411))
- Add API commands to see and remove the sign-ins linked to a user (by @marcelveldt in [#9416](https://github.com/music-assistant/server/pull/9416))
- Tell the app how many channels each speaker of a multi-channel player can play (by @marcelveldt in [#9422](https://github.com/music-assistant/server/pull/9422))
- Show how each player gets its audio in the diagnostics report (by @marcelveldt in [#9424](https://github.com/music-assistant/server/pull/9424))
- Keep the speaker group lock tests from failing when the test run pauses (by @marcelveldt in [#9434](https://github.com/music-assistant/server/pull/9434))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @Tommatheussen, @WeZyBugFix, @apophisnow, @ashtonian, @marcelveldt, @realholgi


# [2.12.0.dev2026122503] - 25.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122403](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122403) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026122403...2.12.0.dev2026122503)_

### 🚀 New Providers

- Add ListenBrainz as a provider for the top tracks of an artist (by @marcelveldt in [#9379](https://github.com/music-assistant/server/pull/9379))

### 🚀 Features and enhancements

- Play 5.1 and 7.1 audio on players that support it (by @howels in [#9300](https://github.com/music-assistant/server/pull/9300))
- Add OpenSubsonic music folder scoping (by @jdou in [#9244](https://github.com/music-assistant/server/pull/9244))
- Let Sonos music play on without a restart when the leading speaker leaves its group in the Sonos app (by @marcelveldt in [#9290](https://github.com/music-assistant/server/pull/9290))
- Let Sonos music play on without a restart when the leading speaker is removed from its group (by @marcelveldt in [#9296](https://github.com/music-assistant/server/pull/9296))
- Copy long playlists to Music Assistant without looking up every song (by @marcelveldt in [#9314](https://github.com/music-assistant/server/pull/9314))
- Save a long queue as a playlist without looking up every song (by @marcelveldt in [#9324](https://github.com/music-assistant/server/pull/9324))
- Choose how stereo music plays on a 5.1 or 7.1 player (by @marcelveldt in [#9325](https://github.com/music-assistant/server/pull/9325))
- Correct the lip sync when you AirPlay a video to a player (by @marcelveldt in [#9326](https://github.com/music-assistant/server/pull/9326))
- Let a dashboard on a Cast display try a direct connection to the server (by @marcelveldt in [#9331](https://github.com/music-assistant/server/pull/9331))
- Let a menu action open the provider's own page (by @marcelveldt in [#9348](https://github.com/music-assistant/server/pull/9348))
- Play 5.1 and 7.1 on Sendspin players (by @marcelveldt in [#9365](https://github.com/music-assistant/server/pull/9365))
- Add MCP tools to list and remove playlist items (by @jlpouffier in [#9377](https://github.com/music-assistant/server/pull/9377))
- Add bass management for 5.1 and 7.1 players (by @marcelveldt in [#9387](https://github.com/music-assistant/server/pull/9387))

### 🐛 Bugfixes

- Fix liked Spotify songs that could not be removed from the library (by @marcelveldt in [#9311](https://github.com/music-assistant/server/pull/9311))
- Keep HEOS speakers playing over HEOS after a short connection loss (by @marcelveldt in [#9319](https://github.com/music-assistant/server/pull/9319))
- Fix Plex songs not being matched with the same song from other sources (by @marcelveldt in [#9321](https://github.com/music-assistant/server/pull/9321))
- Don't play the clean version of an explicit album from another service (by @marcelveldt in [#9330](https://github.com/music-assistant/server/pull/9330))
- Repair explicit albums that play the clean version with Refresh item (by @marcelveldt in [#9335](https://github.com/music-assistant/server/pull/9335))
- Fix audiobooks of several files keeping the length and chapters of one part (by @marcelveldt in [#9336](https://github.com/music-assistant/server/pull/9336))
- Keep a device with AirPlay and its own Sendspin client as one player (by @marcelveldt in [#9340](https://github.com/music-assistant/server/pull/9340))
- Fix playback stutter while Plex loads search results, albums and artists (by @marcelveldt in [#9342](https://github.com/music-assistant/server/pull/9342))
- Fix Jellyfin songs not being matched with the same song from other sources (by @marcelveldt in [#9364](https://github.com/music-assistant/server/pull/9364))
- Log a short warning when an artist's top tracks or albums can't be fetched (by @marcelveldt in [#9375](https://github.com/music-assistant/server/pull/9375))
- Show an external source when another app plays to a Sonos speaker (by @jbergler in [#9385](https://github.com/music-assistant/server/pull/9385))

### 🎨 Frontend Changes

- Show provider pages inside the app (by @marcelveldt in [#3764](https://github.com/music-assistant/frontend/pull/3764))
- Add DSP settings per speaker for 5.1 and 7.1 players (by @howels in [#3744](https://github.com/music-assistant/frontend/pull/3744))
- Add the seasonal wrap dialog and banner (by @stvncode in [#3678](https://github.com/music-assistant/frontend/pull/3678))
- Let a cast dashboard try a direct connection before Remote Access (by @marcelveldt in [#3752](https://github.com/music-assistant/frontend/pull/3752))
- Tell when greyed-out songs are left out of a playlist (by @marcelveldt in [#3748](https://github.com/music-assistant/frontend/pull/3748))
- Open the seasonal wrap by itself once per season (by @stvncode in [#3691](https://github.com/music-assistant/frontend/pull/3691))
- Add the wrap-up slide with the season mix to the seasonal wrap (by @stvncode in [#3688](https://github.com/music-assistant/frontend/pull/3688))
- Add the listening and taste slides to the seasonal wrap (by @stvncode in [#3687](https://github.com/music-assistant/frontend/pull/3687))
- Add the top artists and top tracks slides to the seasonal wrap (by @stvncode in [#3680](https://github.com/music-assistant/frontend/pull/3680))
- Open a provider's own page from its menu actions (by @marcelveldt in [#3762](https://github.com/music-assistant/frontend/pull/3762))
- Let a provider page ask the user to pick music (by @marcelveldt in [#3767](https://github.com/music-assistant/frontend/pull/3767))
- Fix Home Assistant sign-in inside a Webpage dashboard (by @1activegeek in [#3662](https://github.com/music-assistant/frontend/pull/3662))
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
- Offer the speaker distance filter on 5.1 and 7.1 players only (by @marcelveldt in [#3769](https://github.com/music-assistant/frontend/pull/3769))
- Leave personal details out of the server log you download (by @marcelveldt in [#3768](https://github.com/music-assistant/frontend/pull/3768))

### 🧰 Maintenance and dependency bumps

<details>
<summary>34 changes</summary>

- Sync the library of streaming services once a day instead of twice (by @marcelveldt in [#9346](https://github.com/music-assistant/server/pull/9346))
- Recognize Music Assistant's own Sendspin players by a role they announce (by @marcelveldt in [#9313](https://github.com/music-assistant/server/pull/9313))
- Play a song from another service when the first one that has it can't play it (by @marcelveldt in [#9317](https://github.com/music-assistant/server/pull/9317))
- Reuse cached search results when a term is typed with other capitals or spaces (by @marcelveldt in [#9320](https://github.com/music-assistant/server/pull/9320))
- Switch off a playing group leader without a five second wait (by @marcelveldt in [#9322](https://github.com/music-assistant/server/pull/9322))
- Send fewer requests to ARD Audiothek for podcast episodes (by @marcelveldt in [#9327](https://github.com/music-assistant/server/pull/9327))
- Create the notes of a big release in a minute instead of 18 (by @marcelveldt in [#9328](https://github.com/music-assistant/server/pull/9328))
- Send fewer requests to Storytel (by @marcelveldt in [#9329](https://github.com/music-assistant/server/pull/9329))
- Fix two playback tests that fail now and then (by @marcelveldt in [#9332](https://github.com/music-assistant/server/pull/9332))
- Leave more personal details out of the diagnostics report (by @marcelveldt in [#9333](https://github.com/music-assistant/server/pull/9333))
- Let any player that plays alone get 5.1 or 7.1, and add a demo player for it (by @marcelveldt in [#9334](https://github.com/music-assistant/server/pull/9334))
- Let every music provider skip a library sync when nothing changed (by @marcelveldt in [#9343](https://github.com/music-assistant/server/pull/9343))
- Open the app faster on a next visit by letting the browser keep its files (by @marcelveldt in [#9344](https://github.com/music-assistant/server/pull/9344))
- Read only what is new from a Spotify library after a change (by @marcelveldt in [#9345](https://github.com/music-assistant/server/pull/9345))
- Carry request bodies over Remote Access (by @marcelveldt in [#9347](https://github.com/music-assistant/server/pull/9347))
- Don't keep restarting a Sonos speaker that can't reach Music Assistant (by @marcelveldt in [#9349](https://github.com/music-assistant/server/pull/9349))
- Show the in-app page features in the demo plugin (by @marcelveldt in [#9352](https://github.com/music-assistant/server/pull/9352))
- Skip the Qobuz library sync when the favourites did not change (by @marcelveldt in [#9353](https://github.com/music-assistant/server/pull/9353))
- Skip the Tidal library sync when the collection did not change (by @marcelveldt in [#9354](https://github.com/music-assistant/server/pull/9354))
- Skip the Spotify library sync when the library did not change (by @marcelveldt in [#9356](https://github.com/music-assistant/server/pull/9356))
- Let a player protocol that pulls its audio choose the channel count (by @marcelveldt in [#9358](https://github.com/music-assistant/server/pull/9358))
- Keep a Tidal track in the library after Tidal replaced its id (by @marcelveldt in [#9359](https://github.com/music-assistant/server/pull/9359))
- Set DSP per speaker on 5.1 and 7.1 players (by @marcelveldt in [#9363](https://github.com/music-assistant/server/pull/9363))
- Leave personal details out of the server log you download (by @marcelveldt in [#9368](https://github.com/music-assistant/server/pull/9368))
- Play speaker distances on 5.1 and 7.1 players only (by @marcelveldt in [#9376](https://github.com/music-assistant/server/pull/9376))
- Background lookups can no longer use up the proxy budget of user actions (by @marcelveldt in [#9381](https://github.com/music-assistant/server/pull/9381))
- Let an empty group take a speaker that is playing its own input (by @marcelveldt in [#9382](https://github.com/music-assistant/server/pull/9382))
- Play the surround channels of 5.1 music on the side speakers of a 7.1 player (by @marcelveldt in [#9383](https://github.com/music-assistant/server/pull/9383))
- Prepare Sendspin sessions for speakers that share a 5.1 or 7.1 layout (by @marcelveldt in [#9384](https://github.com/music-assistant/server/pull/9384))
- Update airplay-cli to v0.5.33 (by @musicassistant-bot[bot] in [#9386](https://github.com/music-assistant/server/pull/9386))
- Skip an unchanged library sync again when the same item keeps failing (by @marcelveldt in [#9389](https://github.com/music-assistant/server/pull/9389))
- Rename the Stereo sources setting to Stereo upmix (by @marcelveldt in [#9390](https://github.com/music-assistant/server/pull/9390))
- Keep a new server's background lookups within its proxy budget (by @marcelveldt in [#9391](https://github.com/music-assistant/server/pull/9391))
- YouTube Music: pace every request of a library sync (by @marcelveldt in [#9392](https://github.com/music-assistant/server/pull/9392))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@1activegeek, @howels, @jbergler, @jdou, @jlpouffier, @marcelveldt, @stvncode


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

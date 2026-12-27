# [2.12.0.dev2026122703] - 27.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122603](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122603) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026122603...2.12.0.dev2026122703)_

### 🚀 Features and enhancements

- Import star ratings from local files, with optional likes and dislikes (by @kiwipaulrob in [#6805](https://github.com/music-assistant/server/pull/6805))
- Play the next track right away when you press Next (by @marcelveldt in [#9431](https://github.com/music-assistant/server/pull/9431))
- Remove songs from a playlist one after another without waiting (by @marcelveldt in [#9454](https://github.com/music-assistant/server/pull/9454))
- Add more variety to an Endless Mix from a track with few similar tracks (by @marcelveldt in [#9460](https://github.com/music-assistant/server/pull/9460))
- Import star ratings from Plex and OpenSubsonic (by @marcelveldt in [#9463](https://github.com/music-assistant/server/pull/9463))
- Play music under the questions of a Trivia game (by @marcelveldt in [#9469](https://github.com/music-assistant/server/pull/9469))

### 🐛 Bugfixes

- Give a retagged file its own track when its recording id changed (by @pcc0x in [#8991](https://github.com/music-assistant/server/pull/8991))
- Fix QQ Music recommendation rows failing once they are cached (by @Rustam751 in [#9404](https://github.com/music-assistant/server/pull/9404))
- Stop WLED Audio Sync repeating the last frame when frames stop coming (by @Rustam751 in [#9405](https://github.com/music-assistant/server/pull/9405))
- Show accented and non-Latin characters correctly on UPnP/DLNA players (by @marcelveldt in [#9427](https://github.com/music-assistant/server/pull/9427))
- Continue music after an announcement to a group that isn't playing (by @marcelveldt in [#9429](https://github.com/music-assistant/server/pull/9429))
- Keep the queue on the playing track when Home Assistant restarts (by @marcelveldt in [#9430](https://github.com/music-assistant/server/pull/9430))
- Fix Plexamp draining the phone battery while it controls a Plex Connect player (by @marcelveldt in [#9432](https://github.com/music-assistant/server/pull/9432))
- Keep the Spotify app's volume in step when you change one speaker of a group (by @marcelveldt in [#9433](https://github.com/music-assistant/server/pull/9433))
- Bring a Sonos Port back into its AirPlay group after a network outage (by @marcelveldt in [#9438](https://github.com/music-assistant/server/pull/9438))
- Avoid unnecessary lookups after a restart or when a music service was down (by @OzGav in [#9442](https://github.com/music-assistant/server/pull/9442))
- Let a track play to its end when Home Assistant restarts (by @marcelveldt in [#9445](https://github.com/music-assistant/server/pull/9445))
- Bring WiiM speakers back as their own players after the main speaker of their set is removed (by @marcelveldt in [#9452](https://github.com/music-assistant/server/pull/9452))
- Send 24-bit audio to a player that only accepts 24-bit (by @marcelveldt in [#9453](https://github.com/music-assistant/server/pull/9453))
- Keep an Endless Mix from one track going when its similar tracks were played recently (by @marcelveldt in [#9456](https://github.com/music-assistant/server/pull/9456))
- Show embedded covers from a WebDAV share when Verify SSL is off (by @marcelveldt in [#9471](https://github.com/music-assistant/server/pull/9471))

### 🎨 Frontend Changes

- Keep listing controls visible while scrolling (by @pierosavi in [#3702](https://github.com/music-assistant/frontend/pull/3702))
- Search with AI in the search window (by @marcelveldt in [#3786](https://github.com/music-assistant/frontend/pull/3786))
- Name the music setting of a Trivia game after what it does (by @marcelveldt in [#3808](https://github.com/music-assistant/frontend/pull/3808))
- Don't offer an admin players outside their player filter in the group controls (by @chriguschneider in [#3799](https://github.com/music-assistant/frontend/pull/3799))
- Make the title on detail pages selectable again (by @marcelveldt in [#3807](https://github.com/music-assistant/frontend/pull/3807))
- Show dialogs at their right size in Safari and the macOS app (by @marcelveldt in [#3798](https://github.com/music-assistant/frontend/pull/3798))
- Sign in and link with an identity provider on a plain http address (by @marcelveldt in [#3795](https://github.com/music-assistant/frontend/pull/3795))
- Sign in with an identity provider in the remote app (by @marcelveldt in [#3794](https://github.com/music-assistant/frontend/pull/3794))
- Ask for your current password when you change it on your profile (by @marcelveldt in [#3792](https://github.com/music-assistant/frontend/pull/3792))
- Show why a sign-in with an identity provider failed, next to its button (by @marcelveldt in [#3788](https://github.com/music-assistant/frontend/pull/3788))
- Remove Vuetify from thumbnail cards (by @dmoo500 in [#3742](https://github.com/music-assistant/frontend/pull/3742))
- Replace the player settings loading overlay (by @dmoo500 in [#3695](https://github.com/music-assistant/frontend/pull/3695))
- Remove Vuetify from the menu icons and detail page colours (by @OzGav in [#3790](https://github.com/music-assistant/frontend/pull/3790))
- Migrate MediaItemImages away from Vuetify (by @dmoo500 in [#3743](https://github.com/music-assistant/frontend/pull/3743))
- Allow copying the version number and server details on the About page (by @marcelveldt in [#3809](https://github.com/music-assistant/frontend/pull/3809))
- Return to the page you were on after signing in with Home Assistant (by @marcelveldt in [#3781](https://github.com/music-assistant/frontend/pull/3781))
- Rebuild the login page with shadcn-vue components (by @marcelveldt in [#3801](https://github.com/music-assistant/frontend/pull/3801))
- Create users who sign in without a password and manage their linked sign-ins (by @marcelveldt in [#3793](https://github.com/music-assistant/frontend/pull/3793))
- Move the connection logic of the login page into composables (by @marcelveldt in [#3797](https://github.com/music-assistant/frontend/pull/3797))

### 🧰 Maintenance and dependency bumps

<details>
<summary>15 changes</summary>

- Ask before a sign-in returns to another address on the local network (by @marcelveldt in [#9425](https://github.com/music-assistant/server/pull/9425))
- Tidy up the pages and texts of signing in with an identity provider (by @marcelveldt in [#9428](https://github.com/music-assistant/server/pull/9428))
- Fix the speaker playing on when you quickly pause a new song in the Spotify app (by @marcelveldt in [#9435](https://github.com/music-assistant/server/pull/9435))
- Bump aioslimproto to 3.7.2 (by @marcelveldt in [#9439](https://github.com/music-assistant/server/pull/9439))
- Keep a DLNA speaker shown as playing when you start another track (by @marcelveldt in [#9440](https://github.com/music-assistant/server/pull/9440))
- Say why the Tidal provider asks for stereo (by @marcelveldt in [#9443](https://github.com/music-assistant/server/pull/9443))
- Allow accounts without a password and ask for the current password on a change (by @marcelveldt in [#9447](https://github.com/music-assistant/server/pull/9447))
- Call the AI engine in one shared way from every AI feature (by @marcelveldt in [#9449](https://github.com/music-assistant/server/pull/9449))
- Describe signing in from the remote app for every sign-in method (by @marcelveldt in [#9450](https://github.com/music-assistant/server/pull/9450))
- Fix silence after a long pause when receiving AirPlay 2 (by @marcelveldt in [#9451](https://github.com/music-assistant/server/pull/9451))
- Explain how the AirPlay Receiver works in a README (by @marcelveldt in [#9457](https://github.com/music-assistant/server/pull/9457))
- Hide the song to guess in the Music Quiz on speaker displays (by @marcelveldt in [#9462](https://github.com/music-assistant/server/pull/9462))
- Open the web app when the server's sign-in page is opened without a return address (by @marcelveldt in [#9470](https://github.com/music-assistant/server/pull/9470))
- Run MCP calls as the Home Assistant user who asked, also outside the add-on (by @marcelveldt in [#9473](https://github.com/music-assistant/server/pull/9473))
- Stop logging an error when an MCP client drops its connection (by @marcelveldt in [#9474](https://github.com/music-assistant/server/pull/9474))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @Rustam751, @chriguschneider, @dmoo500, @kiwipaulrob, @marcelveldt, @pcc0x, @pierosavi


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

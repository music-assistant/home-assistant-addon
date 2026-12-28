# [2.12.0.dev2026122803] - 28.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122703](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122703) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026122703...2.12.0.dev2026122803)_

### 🚀 Features and enhancements

- Let an account that plays on one player at a time take over from another player (by @marcelveldt in [#9458](https://github.com/music-assistant/server/pull/9458))
- Fade the music out when you pause a Sendspin player (by @marcelveldt in [#9459](https://github.com/music-assistant/server/pull/9459))
- Shorten the delay of a line-in on Sendspin groups and let you choose it (by @marcelveldt in [#9476](https://github.com/music-assistant/server/pull/9476))

### 🐛 Bugfixes

- Keep the DLNA renderer of a Sonos headphone zone off the speaker (by @jrhubott in [#7901](https://github.com/music-assistant/server/pull/7901))
- Keep live stream now-playing info up to date on players without a position (by @ryanmac8 in [#8908](https://github.com/music-assistant/server/pull/8908))
- Play radio and live sources on the Cambridge Audio NP30 (by @marcelveldt in [#9361](https://github.com/music-assistant/server/pull/9361))
- Fix a short dropout at the start of Spotify tracks on a Raspberry Pi 5 (by @marcelveldt in [#9480](https://github.com/music-assistant/server/pull/9480))
- Round volume reported by Home Assistant and DLNA players (by @luismanuel001 in [#9485](https://github.com/music-assistant/server/pull/9485))
- Fix lossless playback staying silent on some Google Cast speakers (by @marcelveldt in [#9488](https://github.com/music-assistant/server/pull/9488))
- Count a password sign-in attempt from the moment it starts (by @marcelveldt in [#9499](https://github.com/music-assistant/server/pull/9499))
- Fix Spotify podcast episodes sometimes starting partway through (by @joepadmiraal in [#9503](https://github.com/music-assistant/server/pull/9503))
- Fix radio stations that are slow to answer not starting (by @marcelveldt in [#9510](https://github.com/music-assistant/server/pull/9510))

### 🎨 Frontend Changes

- Measure a room for room correction in the desktop app (by @maximmaxim345 in [#3712](https://github.com/music-assistant/frontend/pull/3712))
- Show the MilkDrop visualizer over remote access (by @MarvinSchenkel in [#3682](https://github.com/music-assistant/frontend/pull/3682))
- Keep listing controls visible while scrolling (by @pierosavi in [#3702](https://github.com/music-assistant/frontend/pull/3702))
- Search with AI in the search window (by @marcelveldt in [#3786](https://github.com/music-assistant/frontend/pull/3786))
- Add DSP settings per speaker for 5.1 and 7.1 players (by @howels in [#3744](https://github.com/music-assistant/frontend/pull/3744))
- Show provider pages inside the app (by @marcelveldt in [#3764](https://github.com/music-assistant/frontend/pull/3764))
- Manage sign-in methods in the settings (by @marcelveldt in [#3773](https://github.com/music-assistant/frontend/pull/3773))
- Add the seasonal wrap dialog and banner (by @stvncode in [#3678](https://github.com/music-assistant/frontend/pull/3678))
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
<summary>15 changes</summary>

- Let an administrator switch off password sign-in and open a sign-in method automatically (by @marcelveldt in [#9461](https://github.com/music-assistant/server/pull/9461))
- Bump `aiosendspin` to 14.0.2 (by @marcelveldt in [#9472](https://github.com/music-assistant/server/pull/9472))
- Play line-in and other live PCM sources a little sooner on Sendspin and AirPlay speakers (by @marcelveldt in [#9475](https://github.com/music-assistant/server/pull/9475))
- Fix flaky Soloist stop and process close tests (by @marcelveldt in [#9477](https://github.com/music-assistant/server/pull/9477))
- Fix a Sonos on AirPlay staying silent when you unmute it right after a mute (by @marcelveldt in [#9482](https://github.com/music-assistant/server/pull/9482))
- Tidy up how the Sonos provider reads whether a source can be played or paused (by @marcelveldt in [#9483](https://github.com/music-assistant/server/pull/9483))
- Read the format a Sendspin player asks for through the library's public property (by @marcelveldt in [#9484](https://github.com/music-assistant/server/pull/9484))
- Keep a line-in on Sendspin groups without gaps while the server is briefly busy (by @marcelveldt in [#9486](https://github.com/music-assistant/server/pull/9486))
- Make the Spotify Soloist tests independent of runner speed (by @marcelveldt in [#9487](https://github.com/music-assistant/server/pull/9487))
- Ask before a sign-in returns to homeassistant.local (by @marcelveldt in [#9500](https://github.com/music-assistant/server/pull/9500))
- Reconnect a browser or app player when its user's access changes (by @marcelveldt in [#9501](https://github.com/music-assistant/server/pull/9501))
- Keep the in-place announcement tests from timing out on a busy runner (by @marcelveldt in [#9505](https://github.com/music-assistant/server/pull/9505))
- Give the AI engine more time to answer Search with AI (by @marcelveldt in [#9508](https://github.com/music-assistant/server/pull/9508))
- Search with AI: ask something new without waiting for the last answer (by @marcelveldt in [#9517](https://github.com/music-assistant/server/pull/9517))
- Update airplay-cli to v0.5.35 (by @musicassistant-bot[bot] in [#9518](https://github.com/music-assistant/server/pull/9518))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@1activegeek, @MarvinSchenkel, @OzGav, @afeldman1, @chriguschneider, @chrisuthe, @dmoo500, @howels, @joepadmiraal, @jozefKruszynski, @jrhubott, @luismanuel001, @marcelveldt, @maximmaxim345, @pierosavi, @ryanmac8, @stvncode, @velisiska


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

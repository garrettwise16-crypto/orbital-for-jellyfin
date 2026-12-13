# Orbital Phone and TV previews

Download [TV305](https://github.com/garrettwise16-crypto/orbital-for-jellyfin/releases/tag/native-v2026.12.12-preview.1) or [Phone80](https://github.com/garrettwise16-crypto/orbital-for-jellyfin/releases/tag/native-v2026.10.27-preview.5). Install the signed APK, then enter your Jellyfin server address and sign in. These apps have their own public package identity and update channel.

Use Orbital Setup on the server to add the web interface, Sports and optional integrations. The Phone app uses your server's web interface alongside its native player. TV has its own native interface. Episode and season selection, start from beginning, short seeking, channels, Sports and free estimated trackers are included. Only the services/data you connect are available. Paid picture alignment and feed-trust implementations are excluded.

Every APK is accompanied by its complete corresponding source archive, including build instructions and original license notices. Phone is GPL-2.0; TV is GPL-2.0. The source archive is the source for that exact APK, not an unrelated upstream snapshot. Updates verify the public signer and downloaded file hash.

## Validation limits

Larger text and remote navigation during setup. Check for updates before sign-in and discover new releases while browsing or after playback.

Install over the public TV preview to keep your account and settings. Android may ask for permission or confirmation. On older versions, use the manual update check or install the signed APK from the TV305 release. Connect your own Jellyfin server and data sources.

1,525 automated tests passed in 193 suites. This preview includes the corresponding GPL source and checksums. The APK and source passed the public distribution checks. Tested on an Android TV emulator. Physical TV and projector behavior remains unverified. Phone80 continues on its own update channel.

Phone80 passed 549 tests in 50 suites. Both apps keep the public signing identity. The TV build retains the TV304 baseball layout and pitch captions. Long-label and full-game timing acceptance remain open.

The 5–8-second live-switching target has not been established. Fold layouts and complete live-game tracker acceptance remain separate work. This is a preview, not a claim of completed cross-client acceptance. Paid picture alignment and feed-trust implementations are intentionally excluded.

Phone79 also accepts connected-provider headshots and hides playback controls under the episode/channel drawer. S24 checks covered ten-second seek in both directions, restart, quality/audio menus, season selection and the portrait drawer.

Phone79 requests one completed HLS segment, matching the web profile. Ten consecutive S24 switches between paced local test channels rendered successfully: median 8.96 seconds, maximum 9.76 seconds. This does not measure external providers. Phone80 additionally joins the existing exact-session close acknowledgement before admitting another native play. Normal Back/Play and reopening after a naturally ended test stream were checked on S24; the latter rendered in 7.38 seconds after browsing was ready. An early tap during the closing transition was ignored. This does not establish recovery from every provider failure.

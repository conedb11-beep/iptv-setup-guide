# IPTV Setup Guide

A practical guide to getting IPTV working on the devices most people already own. It covers player apps, the TV guide (EPG), buffering and a few country-specific notes. Corrections are welcome, apps change all the time.

## Contents

- [What IPTV is](#what-iptv-is)
- [What you need](#what-you-need)
- [Choosing a device](#choosing-a-device)
- [Player apps](#player-apps)
- [Getting the TV guide working](#getting-the-tv-guide-working)
- [Fixing buffering](#fixing-buffering)
- [Country guides](#country-guides)

## What IPTV is

IPTV means watching live TV over an internet connection instead of cable, satellite or an antenna. A provider gives you a playlist (an M3U link) or an Xtream Codes login, and a player app on your device turns that into a channel list with a guide.

The technology itself is legal and used by mainstream TV companies. Whether a particular service is legal depends on whether it holds the rights to the channels it carries.

## What you need

| | Minimum | Better |
|---|---|---|
| Internet | 15 Mbps per HD stream | 25+ Mbps per 4K stream |
| Connection | 5 GHz Wi-Fi | Ethernet |
| Device | Any recent streaming stick or smart TV | Android TV / Google TV box or Nvidia Shield |

## Choosing a device

- **Fire TV Stick**: cheap and easy. Check the model first, some newer sticks run Vega OS, which does not allow installing apps from outside the store.
- **Android TV / Google TV**: the widest choice of apps, including TiviMate.
- **Apple TV**: very smooth, but fewer player apps and no sideloading.
- **Samsung / LG smart TVs**: work with apps like IBO Player or Smart IPTV, usually with a one-off activation fee after a trial.
- **Roku**: the hardest platform for IPTV. Player apps come and go from the store.

## Player apps

| App | Platforms | Notes |
|---|---|---|
| TiviMate | Android TV, Google TV, Fire TV | Best TV guide, recording, paid premium tier |
| IPTV Smarters | Android, iOS, Fire TV, some TVs | Same app on almost every device |
| IBO Player | Samsung, LG, Android | Playlist added via a website and a device code |
| iPlayTV / IPTVX | Apple TV, iPhone, iPad, Mac | Clean interface, paid |
| VLC | Everything | Good for testing a playlist, no real guide |

## Getting the TV guide working

1. Add the EPG URL in the app if your provider gives one separately.
2. Refresh the guide manually the first time and give it a few minutes.
3. If times are off by an hour or two, set the device clock to automatic and adjust the time offset in the app.
4. Clear the app cache if the guide stops updating.
5. For single channels with no guide data, fix the EPG mapping manually in the app.

## Fixing buffering

1. Restart the router and the device, router first.
2. Run a speed test on the device itself, not on your phone.
3. Move from 2.4 GHz to 5 GHz Wi-Fi, or use Ethernet.
4. Clear the player app cache.
5. Update the app and the device firmware.
6. Try a backup feed of the same channel.
7. Test on mobile data for a few minutes to rule out your internet provider.

## Country guides

Channel line-ups, sports rights and typical setups differ a lot between countries. Each of these short guides covers one market:

- **USA and Canada**: [Cord-cutting checklist](guides/cord-cutting-checklist-us-canada.md)
- **United Kingdom**: [IPTV on Samsung and LG TVs](guides/iptv-samsung-lg-tv-uk.md)
- **Netherlands**: [Wi-Fi tips for Dutch apartments](guides/wifi-tips-iptv-dutch-apartments.md) and [Arabic and Moroccan TV](guides/arabic-moroccan-tv-netherlands.md)
- **Germany**: [Choosing TV after the Nebenkostenprivileg](guides/tv-after-nebenkostenprivileg-germany.md) and [IPTV on Apple TV](guides/iptv-apple-tv-germany.md)
- **Sweden**: [Following Allsvenskan and SHL](guides/allsvenskan-shl-streaming-sweden.md) and [IPTV on a Samsung TV](guides/iptv-samsung-tv-sweden.md)
- **Norway**: [IPTV on Android TV](guides/iptv-android-tv-norway.md)

## Contributing

Spotted something outdated? Open an issue or a pull request.

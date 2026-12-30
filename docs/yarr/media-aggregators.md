---
sidebar_position: 8
title: "Media Aggregators"
---
import useBaseUrl from '@docusaurus/useBaseUrl';

# Media Aggregators
Streaming site aggregators

## Quick Comparison to Apps
|    Attribute     | [Cloudstream](#cloudstream-)                 | [Nuvio](#nuvio-)                                      | [StreamIO](#streamio)                               |
| :--------------: | :------------------------------------------- | :---------------------------------------------------- | :-------------------------------------------------- |
|   Ease of Use    | Very Easy                                    | Easy                                                  | Easy                                                |
| Platform Support | Android Ecosystem Only                       | Android, iOS, Android TV, PC, Samsung Tizen, LG webOS | Yes                                                 |
|      Setup       | Easy                                         | Very Easy when using an account                       | Easy when using an account                          |
|    Extensions    | Expansive, but very hit or miss              | Expansive, but difficult to configure                 | Expansive, but difficult to configure               |
|   Multi-Device   | Scuffed                                      | Full Support (Need Sign-In)                           | Full Support (Need Sign-In)                         |
|     Profiles     | Supported, split watch history               | Supported, split watch history                        | Supported, paid                                     |
|  TV Experience   | Difficult to add extensions, hard to install | *Very easy, especially in Android TV                   | *Need "sideloading" in some cases |

\*Setup rating assumes account is being used

## [Cloudstream](https://github.com/recloudstream/cloudstream) ⭐
- Support Direct Streaming and P2P(Torrenting) sources
- Sometimes slow, sometimes fast load times
- Only supports android ecosystem (Phones, Tablets, and TVs)
- Wikis: [Official Wiki Page](https://recloudstream.github.io/csdocs/) and [Unofficial Wiki Page (Contains Extensions and Repos instructions)](https://cloudstream.miraheze.org/wiki/Main_Page)

:::tip[Extensions quick setup guide]

    - In settings (bottom right), choose extensions
    - Tap add repository (in bottom right)
    - In URL, put megarepo
    - A "Mega repository" will appear in the list of extensions, tap it
    - Download "Mega"
    - Go back to list to see every extension available
    - Recommended Extensions: CineStream (in Megix repo), Ultima (in Phisher repo)
        - idk if these repos still exist (been too long since i setuped cloudstream lol), look in [wiki page](https://cloudstream.miraheze.org/wiki/List_of_extensions) for up to date info

:::
<details>
    <summary>Click here to for more details and extra setup instructions</summary>
    - StreamIO plugin support (Experimental): https://recloudstream.github.io/csdocs/integrations/stemiorelated/
        - Haven't personally tested this
    - Installing in Android TV, if unable to download using browser you can make use of local send to share the APK file
        - or [Other Methods mentioned in Wiki](https://recloudstream.github.io/csdocs/other-devices/tv/)
</details>

## [Nuvio](https://nuvio.tv) ⭐
- "A free, open-source media app for your phone, your desktop, and the TV you already own. Bring your own sources. Nuvio turns them into a library with artwork, ratings, subtitles, and your place saved on every screen."
- Supports StreamIO extensions
- Has account system for cross device sync
- Also supports LG WebOS and Samsung Tizen
    - Install instructions for [WebOS](https://nuvio.wiki/installation/webos) or [Tizen](https://nuvio.wiki/installation/tizen)
- Nuvio Wiki: https://nuvio.wiki
    - [Addons](https://nuvio.wiki/integrations/addons#stream-scraper-addons)
    - [Plugins](https://nuvio-plugin-library.vercel.app/)

:::tip[TLDR Setup Guide]
1. Download Nuvio Client from https://nuvio.tv/#get
    - Installing from Google Play will disable "Plugins" feature (less sources)
    - [For Obtainium <img src={useBaseUrl('/img/iconObtainium.png')} alt="Obtainium" style={{ height: '1em', width: 'auto', verticalAlign: '-0.125em' }} /> users tap here](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/NuvioMedia/NuvioMobile)
2. ***Optionally*** sign in/sign up (Recommended)
    - Allows cross device sync
    - Addon, Profile, and Plugin setup via web at https://nuvio.tv/account?tab=overview
3. Add https://torrentio.strem.fun/ as a addon source.
    - If signed in, able to add at https://nuvio.tv/account?tab=addons
    - If on TV, go to Settings>General>Content & Discovery>Addons then show QR to manage addons using phone
4. ***Optionally*** add [plugins](https://nuvio-plugin-library.vercel.app/) for even more sources:
    - Phisher: https://raw.githubusercontent.com/phisher98/phisher-nuvio-providers/refs/heads/main/manifest.json
    - D3adlyRocket: https://raw.githubusercontent.com/D3adlyRocket/All-in-One-Nuvio/refs/heads/main/manifest.json
5. Search for show or movie
6. ???
7. Profit

:::

:::tip[More Sources]

- See here: https://nuviohub.pages.dev/addons
<details>
    <summary>My recommended sources to explore</summary>
    - Discount "AIOStreams": [Meteor](https://meteorfortheweebs.midnightignite.me/stremio/configure)
    - Cloudstream extension based: [CNCVerse Bridge](https://cncverse.dpdns.org/configure)
    - Quick Direct stream (no torrent): [Penguplay](https://pengu.uk/)
        - Need google sign in, or discord
</details>


:::

:::tip[AIOStreams]

- This offers better plug and play experience as it ranks the best sources to be the first one to appear
- For full yapping read this: https://numb3rs.stream/guide/3-AIOStreams/ the following will be a quick TLDR setup guide
<details>
    <summary>Quick AIOStreams TLDR setup guide</summary>
    1. Visit: https://aiostreamsfortheweebsstable.midnightignite.me/
    2. Click on configure
    3. Select use a ready-made setup (should be the default)
    4. Click the use this setup in the bottom right of screen
    5. In the "Which services do you use?" section click the "I don't use any of these" in the bottom right of the popup.
    6. In "Options" section just press continue
    7. Get a TMDB API [here](https://www.themoviedb.org/settings/api), create an account if need.
    8. Paste your TMDB API in the form then continue
    9. In StreamIO login ask just skip it
    10. Then a page like this should appear press the copy button the paste the link in [Addons in Nuvio](https://nuvio.tv/account?tab=addons) (put it to the top)
        ![](../../static/img/AIOStreams.png)

        In [Nuvio Addons Web Page](https://nuvio.tv/account?tab=addons)
        ![](../../static/img/NuvioAddonsAIOStream.png)

        <details>
            <summary>Click here for more info to fine tune experience</summary>
            - Change filter to have more seeders and file size to be reasonable (depends on your internet): https://aiostreamsfortheweebsstable.midnightignite.me/stremio/configure?page=filters
                - I recommend at least 20 seeders at 2GiB
            - For resolution I recommend 1080p or 720p, higher bitrate is more important than the amount of pixels being viewed
                - 4k at low bitrate will look blurray af, 1080p high bitrate will be a better viewing experience
        </details>
</details>
:::
### Alternative Nuvio Clients
:::note[See upsteam list here]

https://nuviohub.pages.dev/core-apps

:::
#### Mobile
- [Nuvio Enhanced](https://github.com/luqmanfadlli/NuvioMobile-Enhanced)
    - Add AniList scrobbling
#### Android TV
- [Nuvio Arc](https://github.com/ysosrs123/NuvioTV-Fork)
    - Enhanced Nuvio Experience
    - Has source ranking, AIOStreams still better but requires more setup than this
- [Nuvio Legacy](https://github.com/iqui27/nuvio-native-legacy)
    - Good UI
    - Need server for torrenting

## [StreamIO](https://www.stremio.com/)
- "Stremio is a modern media center that gives you the freedom to watch everything you want."
- Has account system for cross device sync
- Viren070's Guide: https://guides.viren070.me/stremio/setup
    - [Addons](https://guides.viren070.me/stremio/setup#general-addons)

:::tip[TLDR Setup Guide]

1. Download StreamIO client to device from https://www.stremio.com/downloads
    - Direct [Obtainium <img src={useBaseUrl('/img/iconObtainium.png')} alt="Obtainium" style={{ height: '1em', width: 'auto', verticalAlign: '-0.125em' }} /> link](obtainium://app/%7B%22id%22%3A%22com.stremio.one%22%2C%22url%22%3A%22https%3A%2F%2Fwww.stremio.com%2Fdownloads%22%2C%22author%22%3A%22Stremio%22%2C%22name%22%3A%22Stremio%22%2C%22additionalSettings%22%3A%22%7B%5C%22intermediateLink%5C%22%3A%5B%5D%2C%5C%22customLinkFilterRegex%5C%22%3A%5C%22%5C%22%2C%5C%22filterByLinkText%5C%22%3Afalse%2C%5C%22skipSort%5C%22%3Afalse%2C%5C%22reverseSort%5C%22%3Afalse%2C%5C%22sortByLastLinkSegment%5C%22%3Afalse%2C%5C%22versionExtractWholePage%5C%22%3Afalse%2C%5C%22requestHeader%5C%22%3A%5B%7B%5C%22requestHeader%5C%22%3A%5C%22User-Agent%3A%20Mozilla%2F5.0%20(Linux%3B%20Android%2010%3B%20K)%20AppleWebKit%2F537.36%20(KHTML%2C%20like%20Gecko)%20Chrome%2F114.0.0.0%20Mobile%20Safari%2F537.36%5C%22%7D%5D%2C%5C%22defaultPseudoVersioningMethod%5C%22%3A%5C%22partialAPKHash%5C%22%2C%5C%22trackOnly%5C%22%3Afalse%2C%5C%22versionExtractionRegEx%5C%22%3A%5C%22%5B0-9%5D%2B%5C%5C%5C%5C.%5B0-9%5D%2B%5C%5C%5C%5C.%5B0-9%5D%2B%5C%22%2C%5C%22matchGroupToUse%5C%22%3A%5C%22%5C%22%2C%5C%22versionDetection%5C%22%3Atrue%2C%5C%22useVersionCodeAsOSVersion%5C%22%3Afalse%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22-%5C%5C%5C%5Cd%7B7%7D-arm64%5C%22%2C%5C%22invertAPKFilter%5C%22%3Afalse%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%2C%5C%22appName%5C%22%3A%5C%22Stremio%5C%22%2C%5C%22shizukuPretendToBeGooglePlay%5C%22%3Afalse%2C%5C%22allowInsecure%5C%22%3Afalse%2C%5C%22exemptFromBackgroundUpdates%5C%22%3Afalse%2C%5C%22skipUpdateNotifications%5C%22%3Afalse%2C%5C%22about%5C%22%3A%5C%22A%20video%20streaming%20application%20that%20allows%20you%20to%20watch%20and%20organize%20video%20content%20from%20different%20services%2C%20including%20movies%2C%20series%2C%20live%20TV%20and%20video%20channels.%5C%22%2C%5C%22refreshBeforeDownload%5C%22%3Afalse%2C%5C%22appAuthor%5C%22%3A%5C%22Stremio%5C%22%7D%22%7D) for android users.
2. ***Optionally*** sign in/up to StreamIO account. (Recommended)
    - Needed for cross device sync
    - Also syncs addons
3. Go to [Viren070's Guide Addons section](https://guides.viren070.me/stremio/setup#general-addons)
4. Go to Torrentio drop down and hit the big green install button
5. Search for Movie/Show
6. ???
7. Profit

:::


:::tip[AIOStreams]

See in [Nuvio section](#nuvio-)

:::

## Additional Stuff
### [FMHY's Streaming Apps section](https://fmhy.net/video#streaming-apps)
- List of additional Apps
### [VyseTV](https://vysetv.cc/)
- Similar to cloudstream source wise
- Auto picks best sources for viewing

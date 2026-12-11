# GoonTV releases

An open source and free IPTV player for Android TV and Google TV.

This repo holds the installable app (APK) for GoonTV. GoonTV plays live TV, a TV guide,
catch-up, movies and series from an Xtream Codes service. You need your own subscription with
a provider; GoonTV doesn't come with any channels.

## Download

On a TV, the quickest way is the Downloader code **4380085**. It always gets the latest version.

You can also get the latest `GoonTV.apk` from the **Releases** section of this page (on the
right, or under the repo's **Releases** link).

## What's new in 1.56

- Subscription reminder: from a week before your subscription ends (and once it has ended), a box says so. OK or Back closes it until the next day
- 4K channels start with a few more seconds of video ready, so they don't freeze in the first minute
- A channel that stops reconnects after 5 seconds instead of 12
- Live TV: categories added in the last week have a small "New" tag
- "Who's watching?" now also asks when the app starts afresh after 4 hours
- Fixed: the app could close on a remote press in My List or Search

Notes for every version are on the **Releases** page.

## Install on a Google TV or Android TV

1. On the TV, install the free **Downloader** app from the Play Store.
2. Turn on developer options: go to **Settings > System > About**, highlight **Android TV OS
   build** and press OK seven times.
3. Allow Downloader to install apps: go to **Settings > Apps > Security & restrictions >
   Unknown sources** and switch on **Downloader**. (The menu names vary a little between TVs.)
4. Open Downloader, type **4380085** in the box and press Go, then choose **Install**.
5. Open GoonTV and sign in with the server address, username and password your provider gave you.

To update, install the new APK the same way. It installs over the old version and keeps your
favourites, lists and settings.

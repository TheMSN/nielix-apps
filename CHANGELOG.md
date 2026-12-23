# Nielix changelog

Release notes for the Nielix server image `ghcr.io/themsn/nielix`. The same notes are shown in the server's administration under Updates.

## 0.4.4 (23 December 2026)

**Fixed**

- **Setup on a NAS:** when films, series and music are in separate folders under one media folder (as Unraid and CasaOS do it: Movies, TV Shows, Music), the setup guide now suggests one library per folder, also when there are only a few titles in them. Before, everything was suggested as one film library, so series showed up as films.
- **The setup guide in English, Swedish, Norwegian and German:** the reasons and names in the library suggestion are now in the chosen language, and table headings on phones are translated everywhere in the administration.

**New**

- **The statistics say where the server was installed from** (`install_source`: unraid, casaos, truenas, synology and so on, or none). It is only sent if you have said yes to statistics, and it says nothing about you.

## 0.4.3

**New**

- **Popups with picture, video and live:** a message from the house (`POST /api/v1/announce`) can be text, a picture, a video clip or a live stream, in any combination, shown as a card or a small window in the corner while the film keeps playing.

## 0.4.2

**Fixed**

- **Series in collection folders:** a folder holding several series was shown as one series. Nielix now finds each series on its own, and the next scan moves episodes that sat under the wrong series. The files stay where they are.

## 0.4.1

**Improved**

- **Scanning large libraries:** a rescan no longer reads audio tracks, subtitles and chapters for every file, only for the changed ones.
- **Intro and credits detection** is about 1.45 times faster with the same result.

**Fixed**

- **Synology package:** the first start after installation could fail.

# Tagr on TOS privacy policy

The NAS administrator operates Tagr. It stores music file paths, embedded audio tags and images, account identifiers and password hashes for app-created users, library settings, listening history, and edits. It uses the data to catalogue and stream music, authenticate users and record tag changes. Updates to metadata are written into the audio files. Tagr's database and secret files remain in the app's TOS data directory.

The package disables automatic Tagr Insights reports and Next.js telemetry. Optional metadata lookups send album, track or artist queries to MusicBrainz and related artwork services. Users who enable ListenBrainz scrobbling can send listening times, artist and title information using their configured access tokens. Requests to GitHub for release information or container image downloads send ordinary connection metadata.

Use Tagr or your NAS file manager to review, export, edit or remove applicable library information. Data remains until deleted, subject to NAS backup retention. Contact the NAS administrator about account removal, backups or access. Packaging issues go to the [package repository](https://github.com/LuYifei-TOS-Apps/tos-tagr/issues).

The package generates a unique administrator password and authentication key, and restricts the data and music directory permissions. Use HTTPS for remote access and keep backups private.

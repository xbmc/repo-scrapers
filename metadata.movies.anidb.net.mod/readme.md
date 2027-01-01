# AniDB.net scrapers for Kodi

Two independent XML scrapers built from one source tree. Install only the
ZIPs you need. Kodi does not need Python packages or a separate AniDB common
library to run these scrapers.

| Source content | Provider | Add-on ID |
| --- | --- | --- |
| TV shows | AniDB.net – TV Shows | metadata.tvshows.anidb.net.mod |
| Movies | AniDB.net – Movies | metadata.movies.anidb.net.mod |

## Installation

1. In Kodi, choose **Add-ons → Install from zip file** and select a built ZIP
   from `dist/`. The source archive is for development only.
2. Open **Videos → Files**. For each anime source choose **Change content**
   from its context menu. Set its content type and choose the matching
   information provider. Use separate paths for films and series.
3. Review **Settings** for that source. Provider settings can differ between
   paths. The two add-ons do not share credentials. When testing an upgrade,
   decline a whole-source refresh and try **Information → Refresh** on one
   title first. Existing NFO files or local images can take precedence.
4. To see landscape images, enable them in Kodi's artwork settings and
   check **Information → Choose art**. Availability depends on your skin.

### Upgrading

The TV ID is unchanged from 2.7.0. Leave **TheTVDB → Legacy TheTVDB API key**
empty to use scudlee's original application key. A personal legacy key
overrides it. Clear the override to restore the built-in key. Invalid
non-empty values do not silently fall back. The two modes use separate
authentication caches. Turn off both TheTVDB artwork and extra episode
details to skip TheTVDB. Mapping IDs can still be used with TMDB.

The shared legacy key is visible in the TV source and TV ZIP. It is not
a private user credential. Its continued acceptance and permission for
redistribution have not been verified. This integration does not use a
v4 key or subscriber PIN. The Movies add-on has no TheTVDB login.

The movie ID is the original scudlee ID. If upgrading an older scraper,
check the saved URLs in the source settings. In particular use the maintained
Anime-Lists movie set URL below. Keep the old packages for rollback.

### Data sources

- New installations search https://anidb.net/api/anime-titles.xml.gz .
  Non-Google searches can try the Anime-Lists mirror once if Kodi passes
  invalid title data. Transport failures before parsing cannot trigger this.
- Mapping uses https://raw.githubusercontent.com/Anime-Lists/anime-lists/master/anime-list.xml .
  Personal mappings take precedence. Existing URLs are configurable.
- The AniDB application ID and version under **Advanced** identify a client,
  not a user account. Keep the inherited defaults unless using a registered
  client. The legacy delay loop is CPU work, not a timed rate limiter.
  Stop scanning on a ban. An error on one lookup cannot pause the whole queue.
  The inherited AniDB HTTP API requests use plain HTTP on port 9001.
- TMDB is optional. Configure a personal 32-character v3 API key in
  **TMDB** on each source that needs it. Empty or malformed keys skip
  requests. The key is visible in settings and may appear in logs.
  Never publish your settings, database, unredacted logs or keys.
- The TV scraper requests TMDB backdrops when fanart is absent, or whenever
  the additional artwork option is enabled. A dead image URL may still
  count as an existing image. Season-specific AniDB titles may share art.
- Settings follow Kodi's language. Preferred metadata language is separate.
  A translation of a plot or title is only available if supplied upstream.

### Movies

AniDB supplies core metadata and the primary poster. With TMDB enabled and
a valid key, the scraper requests movie posters, backdrops, a regional
certification and optional collection and trailer metadata. It uses the
first mapped movie ID or resolves an IMDb ID when no movie ID is present.
A TV mapping is never used as a movie ID. Choose a two-letter certification
country such as `pl`, `de` or `us` (default). The first nonempty matching
certification is used. Trailers are off by default. Playback requires the
Kodi YouTube add-on and a matching YouTube trailer.

Default collection precedence is personal override, Anime-Lists, then TMDB.
The preference switch swaps the last two. The public list is
https://raw.githubusercontent.com/Anime-Lists/anime-lists/master/anime-movieset-list.xml .
For personal overrides, enable the option and supply an accessible XML URL.
Use AniDB IDs, for example:

```xml
<anime-set-list>
  <set>
    <anime anidbid="61">Koukaku Kidoutai</anime>
    <anime anidbid="890">Innocence</anime>
    <titles><title>My Ghost in the Shell collection</title></titles>
  </set>
</anime-set-list>
```

The optional movie-only and TV exclude-movies controls act on the AniDB
detail response. A search can still list both types. Both switches default
to off, allowing a standalone OVA in the movie library. Enabling movie-only
also excludes OVAs, specials and entries without a Movie type.

## Build from a checkout

Use Python 3.10+ and lxml. No network is needed after dependency installation.

Linux/macOS:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python build.py
.venv/bin/python tests/check.py
```

Windows PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe build.py
.\.venv\Scripts\python.exe tests\check.py
```

Both ZIPs go to `dist/` with SHA-256 hashes printed to the terminal.
Use `--target movies` or `--target tvshows` for one package, `--output DIR`
for another directory, or `--source https://github.com/OWNER/REPOSITORY`
to insert the real project URL into both manifests. No remote is contacted.
Run tests without Python's -O flag. The fixture interpreter only implements
the XML features needed by these tests. It cannot certify Kodi compatibility,
live provider availability, timing or the behaviour of all JSON variants.

## Editing the project

- Change the shared release number in `VERSION` and update `CHANGELOG.md`.
- `common/` contains the manifest, settings and scraper fragments.
  XML elements marked with a target are kept only for that package. A build
  include copies the nested rules of a named function into the caller.
- `tvshows/` and `movies/` contain the target-specific functions, settings, 512×512 icons and 3840×2160 fanart.
  MovieExtras reserves buffers 13–15 for set candidates. Buffer 16 holds
  fanart. The mapping reader uses buffer 14 for movie IDs before that stage.
- `locales/` contains the shared catalogues. Movie overrides start with
  `movie.`. Each build generates Kodi PO files with English msgids,
  localised manifest summaries and descriptions, and only the active labels.
- Commit source files. Attach generated ZIPs to releases separately.
  No GitHub Pages site, Kodi update repository or CI credentials are required.

## Credits and licence

Maintained by EbonyBirch. Based on scudlee's [original scrapers](https://github.com/ScudLee/scudlee-xbmc-addons)
and the supplied TV 2.7.0 build. Thanks to [ormanli](https://github.com/ormanli/scudlee-xbmc-addons)
for the AniDB client and title feed ideas. See LICENSE.txt for GPL v3.

Metadata by [AniDB](https://anidb.net/) and [TheTVDB](https://www.thetvdb.com/).
Mappings by [Anime-Lists](https://github.com/Anime-Lists/anime-lists).
This product uses the [TMDB API](https://www.themoviedb.org/) but is not
endorsed or certified by TMDB.

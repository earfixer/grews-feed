# Blarpo podcast feeds

Two private (unlisted, `itunes:block`) podcast feeds for Dr. Eric, served by GitHub Pages. Landing page: https://earfixer.github.io/grews-feed/

| Podcast | Feed | Files | Prefix |
|---|---|---|---|
| History According to Blarpo (formerly Gristory) | https://earfixer.github.io/grews-feed/feed.xml | `feed.xml`, `episodes.json`, `transcripts/` | `gristory-` (never deleted) |
| Blarpo News (formerly The GREWS) | https://earfixer.github.io/grews-feed/news/feed.xml | `news/feed.xml`, `news/episodes.json`, `news/transcripts/` | `GREWS-` (kept 7 days) |

Audio lives in this repo's Releases (one release per tag). Tools are in /workspace/grews-feed-tools (publish_episode.py --feed news|history, prune_news.py).

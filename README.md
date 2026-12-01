# tesing-now-just-bypass-sony-live-link-

This repository is a small Flask proxy server for SonyLiv HLS streams. `app.py` serves a `/proxy` endpoint that fetches a given .m3u8 playlist or media segment with SonyLiv referer headers, rewrites playlist URLs to pass through the proxy, and filters master playlists down to the 1280x720 rendition; the home page reports the service as a "SonyLIV 720p Optimized Proxy Server". It runs on Flask with requests and gunicorn (`requirements.txt`) and has no front-end player of its own.

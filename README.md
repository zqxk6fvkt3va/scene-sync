# sp-sync

Scheduled watcher for one scene site. Pulls the JSON feed and posts each new
scene as an info message plus its full photo album, delivered as documents so
Telegram never recompresses them.

Separate from the torrent repo on purpose: the torrent job can run long, and
sharing one workflow meant this one occasionally got killed before it started.

- `scripts/sp_monitor.py` - feed -> scene detail -> images
- `scripts/_tg.py` - paced delivery, 10 per group, resumable
- `scripts/_gh_state.py` - seen-set in `state/`, hashed ids only

<!-- 2026-12-11T23:49:37Z -->

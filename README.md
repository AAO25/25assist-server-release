# 25Assist server release

Release assets only. The [25Assist Server Manager](https://github.com/AAO25/25assist-server-manager) installs and
repairs America's Army 2.5 dedicated servers from here (or from the AAO25.com mirror below), with no 7-Zip.

| Asset | What it is |
|---|---|
| `server-files.json` | Every file of a complete server, per platform (`win`, `lin`), with its size and SHA-256 |
| `<sha256>.br` | One file, Brotli-compressed, named after the SHA-256 of its uncompressed content |
| `AAFiles.txt` | The wrapper's own game file list (the manager reads map names from it) |
| `mapvote-1.4.zip` | Optional: MapVote 1.4 (`mapvote.u`, `mapvote.ini`) |

The files are the AA 2.5 game data from [AAO25/25Assist-Releases](https://github.com/AAO25/25Assist-Releases),
the stock game server renamed to `serverx.exe` / `serverx`, the unchanged 8.23 server wrapper (`server.exe` /
`server-bin`), the `System/server` mod bundle (`server821.7z`) and `libstdc++.so.5` for Linux.

The manager reads `releases/latest/download/server-files.json`. A release with more than 900 assets is split:
the extra `files-<date>-N` releases hold assets only, and the main `files-<date>` release is marked latest.

## AAO25.com mirror: upload every release there too

Admins can pick **GitHub** or **AAO25.com** as the download source in the manager. The AAO25.com mirror is
**`https://aao25.com/assistdl/server-files/`**: one flat folder holding the same files as the release here.

**Every time a release is published here, upload the same files to that folder.** Otherwise admins who picked
AAO25.com stay on the old files.

1. Download the release (and any `files-<date>-N` extra packs) into one folder:
   `gh release download files-<date> --repo AAO25/25assist-server-release --dir <folder> --clobber`
2. Upload everything to `assistdl/server-files/` in binary mode, names unchanged and no subfolders:
   **the `.br` files first, then `AAFiles.txt`, then `server-files.json` last.**
3. Check that `https://aao25.com/assistdl/server-files/server-files.json` is the new one.

Old `.br` files can stay. Full steps: README of the manager repository, "The AAO25.com mirror".

Built with `tools/Publish-ServerFiles.ps1` in the manager repository.

# cad-hand-mcp

**An MCP server that lets an AI create and edit DXF drawings, and keeps every version.**

> **In development, with no release yet.** The design is being extended before the first
> release. What follows describes the code as it is now; it can be cloned and run as described
> under [Development](#development).

cad-hand runs CADCraft's 400+ AutoCAD-style commands on a drawing. Nothing reaches the file until
the AI commits. A commit writes only what the edit changed, keeps every other byte of the file,
and is written only after three checks pass. Every version is kept next to the drawing.

Its companion, [cad-eye](https://github.com/trajis-tech/cad-eye-mcp), is a CAD viewer the AI
operates itself: it zooms, pans, clicks, measures and compares revisions of DXF, DWG and Gerber
files. Each is a download of its own and works without the other. When an AI client runs both,
they find each other and shake hands by themselves, with nothing to set up
([how they work together](#cad-hand-and-cad-eye-together)).

Keeping writing and reading in two servers is deliberate:

- **Write access only where you add it.** cad-eye writes nothing but its own cache, so a client can
  let it work without confirming each step. cad-hand is the one that writes, and only if you add
  it.
- **Edits checked by a tool that did not make them.** Once cad-hand has changed a drawing, cad-eye
  compares the result with the revision before (`compare(revision=n)`) and reports anything it
  cannot show (`check`).
- **Fewer tools when only reading.** Reviewing, measuring and comparing need no editing tools, so
  a model that only has to read a drawing is not handed any.

[繁體中文說明](README.zh-TW.md)

## What the AI does

An edit goes like this:

1. `open_drawing` opens a DXF or DWG, or `new_drawing` starts an empty one.
2. `run_command` runs CADCraft commands with JSON parameters, for example
   `move {handles:["1F"], delta:[5,0]}` or `layer.new {name:"Walls", color:"red"}`.
   `find_commands` gives the ids and their parameters. `undo` and `redo` are commands too.
3. `look` shows the drawing with the pending edits, and `preview` lists what a commit would
   write.
4. `commit` writes the edit with a message, or `discard` drops it.

| Tool | What it does |
|---|---|
| `open_drawing` / `new_drawing` | Open a DXF or DWG to edit, or start a new drawing at a path that does not exist yet |
| `drawing_info` | Counts, extents, layers, blocks, layouts and styles of the drawing as edited, plus the session: file, revision, pending commands |
| `find_commands` | Find CADCraft commands by part of their id, label or alias, with their JSON parameters |
| `run_command` | Run a command on the drawing; the edit stays pending until commit. Commands that open, read or write files are refused |
| `entities` / `find_text` | Entities with handles and geometry (by type, layer, window or selection), and texts with their handles |
| `look` | A picture of the drawing as edited, whole or a window |
| `preview` | What a commit would add, remove and change, without writing |
| `commit` | Write the pending edits if every check passes, and record a revision |
| `discard` | Drop the pending edits |
| `history` / `restore` | List the revisions; write an earlier one back, as a new revision |

### What a commit writes

CADCraft can save a drawing itself, but it writes the whole file again from what it read: records
it does not read are left out, and the rest come out in its own form. cad-hand writes the edit
into the original file instead. It works out which records the edit added, removed or changed,
puts exactly those into the file, and leaves every other record as it was, byte for byte. A
change of draw order goes into the file's draw-order table, so other readers draw the new order
too.

Nothing is written unless three checks pass:

1. Every record the edit left alone is in the written file with the same bytes, in the same
   order.
2. CADCraft reads the written file back as the drawing it edited.
3. [ezdxf](https://github.com/mozman/ezdxf), which shares no code with CADCraft, compares the
   written file with the original and finds no change beyond the ones the edit declared, and no
   new structural errors.

If a check fails, nothing is written, the edits stay pending and the reason is given.
[docs/write-benchmark.md](docs/write-benchmark.md) runs the same edits on 13 files both ways,
through CADCraft's own save and through cad-hand, and counts what each keeps.

Some drawings can only be written whole, as CADCraft saves them:

- **A DWG** is written as the DXF of the same name next to it. The DWG itself is never changed.
  What CADCraft says it left out reading the DWG (objects of types it does not keep, records it
  could not read) is shown on opening as `left_out_of_dwg` and kept with the first revision.
  A DWG of AutoCAD R12 or earlier is refused, since CADCraft would read it as empty.
- **A new drawing** has no original to keep.
- **A file CADCraft saves in another version** (R12, R14, some exports such as I-DEAS) is written
  whole only when the commit says `upgrade=true`. Revision 0 keeps the file as it was, and the
  revision lists the kinds of records the whole write left out.

### Every version is kept

Each drawing cad-hand writes gets a `.cad-hand/<file name>/` folder next to it. Revision 0 is the
file as cad-hand first found it, and each commit adds one. A revision records:

- the message;
- the commands that made it;
- what changed;
- the checks;
- the CADCraft and cad-hand versions.

If another program saved the drawing since cad-hand last wrote it, the next commit first records
the file as it found it, so nothing is lost. A drawing changed on disk while an edit is pending is
never overwritten. `restore` writes an earlier revision back as a new one; nothing is ever removed
from the history. The format is plain files (a JSON-lines log and gzipped DXF), described in
[docs/history-format.md](docs/history-format.md).

### cad-hand and cad-eye together

Each server works alone: cad-hand needs no viewer, and cad-eye reads the revisions cad-hand keeps
with its own copy of the reader. When both run in the same AI client, they find each other as
they start, whichever starts first, and check that they speak the same handshake version and
history format. The AI then sees the other server in their answers:

- cad-hand's `open_drawing` says whether cad-eye is showing that drawing.
- After each commit or restore, cad-hand tells cad-eye. Its answer comes back in the commit's
  reply under `cad_eye`: whether cad-eye is showing the drawing, and how to look at the change
  there.
- cad-eye's `open_drawing` says `paired`: cad-hand's version, which drawing it is editing, and,
  when that is the drawing on screen, how many of its commands are not committed yet (the file
  on screen does not have them).

With that, the AI can check its own edits with the viewer: `compare(revision=n)` compares the file
with a revision entity by entity, and `open_drawing(path, revision=n)` shows an old revision.

When the two disagree, they say what to update: a server that speaks no handshake version of the
other's, or reads an older history format than the other writes, is named in `paired`. Running
alone is no news: without the other server the answers say nothing about it. Each self-check
(`--check`) says whether the other is running and whether the handshake succeeded.

## Install

Take `cad-hand-<version>.zip` from the [Releases](https://github.com/trajis-tech/cad-hand-mcp/releases)
page, unzip it into a folder of its own and run the installer in it (below). `SHA256SUMS` on the
same page lists the zip's checksum. Or clone the repository:

```sh
git clone https://github.com/trajis-tech/cad-hand-mcp.git
cd cad-hand-mcp
```

The installer puts everything into `runtime/` inside the folder: a portable Python, the Python
packages, the CADCraft engine and CJK fonts. It does not touch your system Python, PATH, registry
or system fonts. Every download is pinned and checked against a SHA-256 in
[`runtime.lock.json`](runtime.lock.json). To uninstall, delete the folder.

**Windows** (PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1
```

**Linux / macOS**:

```sh
./install.sh
```

The download is about 150 MB. The installer ends with a self-check, which makes one edit in
cad-hand's own work folder and runs it through all three checks, and prints the lines to register
the server.

## Connect your MCP client

cad-hand speaks MCP over stdio. Its command is `cad-hand-mcp.cmd` on Windows and `cad-hand-mcp`
on Linux/macOS, in the folder you installed it in.

**Claude Code**

```sh
claude mcp add cad-hand -- "/path/to/cad-hand-2.0.0/cad-hand-mcp"    # Windows: ...\cad-hand-mcp.cmd
```

**Claude Desktop, Cursor, VS Code and other clients** (JSON config):

```json
{
  "mcpServers": {
    "cad-hand": { "command": "C:\\path\\to\\cad-hand-2.0.0\\cad-hand-mcp.cmd" }
  }
}
```

Add [cad-eye](https://github.com/trajis-tech/cad-eye-mcp) the same way to let the AI look at what
it edits; the two pair up by themselves.

Then ask, for example: *"In D:\\plans\\floor2.dxf, move the door on the north wall 600 mm east,
commit it, then compare with the revision before to check that nothing else changed."*

## How it works

```
AI client ──MCP──▶ cad-hand (Python) ──MCP──▶ cadcraft-cli mcp (headless CADCraft)
                     │  splices the edit into the file,       runs the commands, saves the
                     │  keeps the history                     drawing before and after the edit
                     └─ ezdxf: checks the written file independently
```

cad-hand and cad-eye share `src/cad_core` (the CADCraft client, ezdxf reading, comparing, the
history reader and the pairing below). Each repository and each download carries its own copy.

### How the two servers find each other

- Each running server holds a slot in a folder of the user's: `%LOCALAPPDATA%\cad-mcp\peers` on
  Windows, `~/Library/Caches/cad-mcp/peers` on macOS, `~/.cache/cad-mcp/peers` on Linux (only
  what every MCP client passes on to a server, so a self-check in a terminal looks in the same
  place). The slot is a file the operating system keeps locked while the server runs, so a
  server that ends, even by a crash, frees it; nothing is ever deleted. Next to it is the
  server's card: name, version, the handshake versions it speaks, the history format it reads,
  its process and AI client, and the port and token of its listener.
- The listener takes connections on `127.0.0.1` only, and answers only messages that carry the
  token from its card, which only the same user can read. On Linux and macOS the folder is
  `0700`. Cards name their computer, so a home folder shared over the network does not pair
  servers on different computers.
- A server that starts greets the live servers of the other kind (`hello`); they answer
  `welcome`, with the newest handshake version both speak, or `incompatible`, with what to
  update. Both know each other from then on. A server whose slot is freed is forgotten at the
  next answer.
- Servers started by the same AI client say `same_client`; that client's server comes first when
  several are running (two clients open at once each start their own pair).
- `CAD_MCP_PEERS` sets another folder, or `off` keeps a server out of it.

### Settings

The variable names are shared with cad-eye, which reads the same ones.

| Environment variable | Meaning |
|---|---|
| `CAD_EYE_CADCRAFT` | Use this `cadcraft-cli` binary instead of the bundled one |
| `CAD_EYE_RUNTIME` | Use a runtime folder other than `./runtime` |
| `CAD_EYE_CACHE` | Folder for cad-hand's work files (default: system temp) |
| `CAD_MCP_PEERS` | Folder where cad-hand and cad-eye find each other (both must use the same one), or `off` to keep a server out of it |

## Limitations

- cad-hand writes DXF only: the edits of a DWG go to the DXF of the same name.
- It edits through CADCraft's commands, so it can do what CADCraft can. When CADCraft itself gets
  an edit wrong, the checks refuse to write it. Two known cases are purging a table's block that
  is still in use and copying multi-column MTEXT.
- CADCraft does not move, rotate or scale 3D solids, regions, bodies and proxy entities (objects
  another application made, such as AutoCAD Mechanical parts), though it answers as if it had. A
  commit after such a command is refused and names the entities it left as they were.
- A commit reads the file several times: CADCraft and ezdxf each read the result, and ezdxf also
  reads the original. On a 200,000-entity drawing (48 MB) a commit takes 70 to 85 s; on ordinary
  drawings, under a second.
- Tested on Windows x64 and Linux x64; the test suite and the download's install also pass on
  macOS (Apple Silicon) in CI. Windows ARM, Linux ARM and Intel Mac builds are pinned but
  untested.

## Development

```sh
runtime/python/python -I scripts/fetch_samples.py           # sample drawings into samples/
runtime/python/python -I -m unittest discover -s tests      # tests (Linux/macOS: runtime/python/bin/python3)
runtime/python/python -I scripts/bench_write.py             # regenerate docs/write-benchmark.md
```

`scripts/bench_write.py` runs its edits on the fetched samples and the test fixtures; `--large`
adds a generated 200,000-entity drawing. One editor test also uses a fetched DWG and is skipped
without the samples.

`scripts/build_release.py` builds the download into `dist/`: `cad-hand-<version>.zip` and
`SHA256SUMS`. `tests/test_release.py` unpacks it into a folder of its own and runs it from there,
with cad-eye's packages blocked: it must import whole and check itself.
`tests/test_two_servers.py` runs cad-hand and cad-eye over stdio, each from its own repository
with its own runtime, and checks that they pair up whichever starts first. It needs cad-eye-mcp
cloned and installed next to this repository (or `CAD_EYE_REPO` set to it); otherwise it is
skipped. CI checks out and installs cad-eye-mcp for it, and installs the zip alone on Windows,
Linux and macOS.

`src/cad_core`, the installers, `runtime.lock.json`, `scripts/build_release.py`,
`scripts/install_runtime.py`, `scripts/fetch_samples.py`, `tests/fixtures` and the tests
`test_peers.py`, `test_release.py` and `test_two_servers.py` are the same in cad-eye-mcp. A change
to them goes into both repositories; CI warns when they differ.

## License

MIT. Third-party components and their licenses are listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

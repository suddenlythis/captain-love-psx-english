# Installing Captain Love, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Captain Love (Japan)** (SLPM-86216), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Captain Love (Japan).bin` | 620,584,608 bytes | `092bb0915f0ad4745fb8c94a5ca73c052ae4659f` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images. Put Captain Love (English).cue from the zip next to the patched file and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `CaptainLove-EN-v1.0.xdelta` | The patch |
| `Captain Love (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Captain Love (Japan).bin`
2. XDelta patch = `CaptainLove-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Captain Love (English).bin`.

### With the command line

```
xdelta3 -d -s "Captain Love (Japan).bin" "CaptainLove-EN-v1.0.xdelta" "Captain Love (English).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Captain Love (English).bin` | 646,063,824 bytes | `180995b2b3185a1f64f63c716ab80c592ddf9fe2` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.

<p align="center"><img src="assets/logo.svg" width="120" alt="Synapse logo"></p>

# Synapse

**One key. Your voice, your screen or whatever you copied, straight into an agent's inbox. Written in Blood.**

`Blood 0.0.30` · `pre-alpha` · `Omarchy` · `Hyprland`

Press the key and start talking. While you talk, drag over the part of the screen you mean, or hit Ctrl+V to send whatever's on your clipboard. Press Enter, or just go quiet for ten seconds. Your agent now has the words and the picture, and you never left what you were doing.

Synapse is the sending end. [Vein](https://github.com/jamesthelivingplanet/vein) carries the message to whichever agent is listening.

## Why Blood

One small native binary does the lot: starts the recording, drives the screen picker, watches the keys, speaks HTTPS and never drops a message. Blood makes every function say what it may touch, refuses to compile a child process you forgot to clean up, and lets the tests swap the network for a stub in one line.

Fair warning: Blood is pre-alpha and its TLS hasn't been audited. Synapse pins Blood 0.0.30 and is meant for a private network, not the open internet.

## Use it

```sh
synapse capture            # talk, pick an area, check it in the box
synapse capture --direct   # same thing, sent without the box
echo "ship it" | synapse send
synapse send --to ops --file shot.png --text "look at the red bit"
synapse resend             # everything still in the outbox
synapse popup              # just the box
synapse paste              # the copied file, or the clipboard's image or data as a file: prints its path
```

During a capture:

| Key | While picking | While recording |
|---|---|---|
| Click | the whole monitor | |
| Drag | that area | |
| Enter | no image, stop recording and go on | stop recording and go on |
| Ctrl+V | whatever is on the clipboard | whatever is on the clipboard |
| Escape | cancel everything | cancel everything |

Ctrl+V takes anything you've copied: a screenshot, a file from your file manager, a chunk of text, whatever. It works right up until your speech is transcribed. Synapse only looks at your clipboard when you press Ctrl+V, never on its own.

- Files and images go as the attachment, in place of the screenshot. One file per message: if you copied several, the first one goes and the box says how many were left out.
- Text lands in the message itself, under a `Clipboard:` line, so you can still pick an area too. If it doesn't fit, it's attached as `clipboard.txt` in place of the screenshot.

If anything looks off (no speech heard, the screenshot failed, a pasted file is too big, something was left out), even `--direct` opens the box instead of sending something half right.

Every command prints JSON, one object per line. Exit codes: `0` done, `1` refused, `2` not sent, `3` config or shell problem.

## Nothing gets lost

If Vein is down, the message waits in `~/.local/share/synapse/outbox/`, and the next message you send takes it along, oldest first. An entry is only deleted once Vein answers with a message id.

- A refused token (401, 403) is saved too, but waits for `synapse resend`, because retrying a bad token helps nobody.
- Too large (413) isn't saved. Limits: 16 KiB of text and one 15 MiB file per message. Any file type, as long as it isn't empty.
- One honest gap: if Vein stores a message but its answer gets lost on the way back, the retry delivers it twice. Better twice than never.

## Set it up

You need a running [Vein](https://github.com/jamesthelivingplanet/vein), and Omarchy with [Voxtype](https://voxtype.io), slurp, grim and wl-clipboard. To build it: Blood 0.0.30 and Clang.

```sh
tests/run
BLOOD_CC=$PWD/tools/clang blood build -o synapse   # tools/clang explains why
install -m 755 synapse ~/.local/bin/synapse
mkdir -p ~/.config/synapse
install -m 600 config/config.example.toml ~/.config/synapse/config.toml   # then fill it in
synapse check              # reads the config, sends nothing
```

Then the keys and the box:

1. Link the plugin: `ln -s "$PWD/plugin" ~/.config/omarchy/plugins/local.synapse`, then `omarchy plugin enable local.synapse`.
2. Paste [`config/hypr-bindings.lua`](config/hypr-bindings.lua) into `~/.config/hypr/bindings.lua`, then `hyprctl reload`. This takes over Super+M and Super+Shift+M. If a capture ever gets stuck, Super+Shift+Escape gives your keys back.
3. In Voxtype's `[audio]` section, set `max_duration_secs = 300` and `external_trigger_silence_timeout_secs = 10.0`, then restart Voxtype.

## Config

| Key | Default | Rule |
|---|---|---|
| `vein_url` | required | https, or plain http to this machine or to `plain_http_host` |
| `plain_http_host` | off | the one Tailscale host allowed over plain http: its exact `.ts.net` name, without the port |
| `default_inbox` | `agent` | letters, digits, `-` and `_`, up to 64 |
| `token` | required | never printed |

Synapse refuses to start if other users can read the config file.

## Tests

```sh
tests/run
```

91 tests. It builds the real binary and plays whole captures against stand-ins for the microphone, the screen, the clipboard and Vein. Your desktop, your mic and your agents are left alone.

## License

MIT

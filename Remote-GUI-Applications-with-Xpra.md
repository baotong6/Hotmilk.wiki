# Remote DS9 on Hotmilk with Xpra

Xpra lets DS9 run on Hotmilk while the DS9 window appears directly on your local Mac. It is much faster than normal `ssh -X/-Y` for remote GUI applications. 

For now I just make it work for DS9, latter (remind me if needed) I will do this for others like ftools (e.g. fitsview/fv).

## 1. Install Xpra on your Mac

Download and install the macOS version from the [Xpra GitHub page](https://github.com/Xpra-org/xpra) (`Installation` → `MacOS`).

### One-time Mac setup

Add this line to `~/.zshrc`:

```bash
alias xpra='/Applications/Xpra.app/Contents/MacOS/Xpra'
```

Add these lines to `~/.xpra/xpra.conf` (create the directory/file for the first time):

```text
ssh = /usr/bin/ssh
audio = no
```

Then restart Terminal, or run:

```bash
source ~/.zshrc
```

## 2. Start your Xpra session on Hotmilk

SSH to Hotmilk as usual and run:

```bash
xpra-start
```

Find your UID:

```bash
id -u
```

Example output:

```text
1013
```

## 3. Connect from your Mac

In a local Mac Terminal:

```bash
xpra attach ssh://USERNAME@SERVER/UID
```

For example:

```bash
xpra attach ssh://baotong@merate/1013
```
You can use a alias for short:
Add this line to your `~/.zshrc`:

```bash
alias xpra-init='xpra attach ssh://baotong@merate/1013'
```

Keep this Terminal running while using remote GUI applications.

> **Note:** use a lowercase SSH hostname/alias (for example `merate`, not `Merate`).

## 4. Open DS9

Now, in **any Hotmilk SSH terminal**:

```bash
xds9 image.fits &
```

The DS9 window will appear directly on your Mac.

You can open as many DS9 windows as needed:

```bash
xds9 image1.fits &
xds9 image2.fits &
```

That's it.

---

<details>
<summary><b>How does this work?</b></summary>

`xpra-start` creates a personal virtual X display on Hotmilk. The display number is your Unix UID, so different users do not conflict with each other.

For example, UID `1013` uses display `:1013`.

`xds9` is simply a convenient wrapper that runs DS9 on your Xpra display. Conceptually, it does:

```bash
DISPLAY=:1013 ds9 image.fits
```

DS9 and the FITS data remain on Hotmilk. Only the graphical window is forwarded to your Mac.

</details>

<details>
<summary><b>Disconnecting, reconnecting, and stopping Xpra</b></summary>

Press `Control-C` in the local Mac Terminal running `xpra attach` to disconnect. Applications on Hotmilk can remain alive, so you can reconnect with the same command:

```bash
xpra attach ssh://USERNAME@SERVER/UID
```

Check your sessions on Hotmilk:

```bash
xpra list
```

Stop your session manually if needed:

```bash
xpra stop ":$(id -u)"
```

Please close unused DS9 windows/sessions so that they do not continue using Hotmilk memory.

</details>

<details>
<summary><b>Troubleshooting</b></summary>

### `xpra: command not found` on Mac

Check that this line is in `~/.zshrc`:

```bash
alias xpra='/Applications/Xpra.app/Contents/MacOS/Xpra'
```

Then:

```bash
source ~/.zshrc
```

### Xpra cannot resolve the SSH hostname

First check that normal SSH works:

```bash
ssh SERVER
```

Use a lowercase hostname/SSH alias in the Xpra URI. You can also use the server IP address directly.

Make sure `~/.xpra/xpra.conf` contains:

```text
ssh = /usr/bin/ssh
```

### macOS GStreamer / ORC / audio error

DS9 does not need Xpra audio. Make sure `~/.xpra/xpra.conf` contains:

```text
audio = no
```

### No Xpra session

On Hotmilk:

```bash
xpra-start
xpra list
```

</details>


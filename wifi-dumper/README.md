# Wi-Fi Credential Dumper (USB Rubber Ducky / DuckyScript 3.0)

Dumps every saved Wi-Fi network (SSID + cleartext password + security type)
found on a Windows target into a neat report written to the Ducky's own
storage — silently. No window is flashed up and nothing is left open on the
target when it finishes.

* `payload.txt` – the DuckyScript 3.0 payload
* Output – `<DUCKY>:\WIFI_CREDS_<HOSTNAME>.txt`
  (fallback `%USERPROFILE%\Desktop\WIFI_CREDS_<HOSTNAME>.txt`)

## Example report

```
WIFI CREDENTIALS
==============================================
Host     : DESKTOP-7Q2L8F3
User     : alice
Exported : 2026-12-09 21:44:07
Profiles : 3

--- [1] SSID: HomeNet-5G
     Password: Str0ngPassphrase!
     Security: WPA2PSK

--- [2] SSID: CafeGuest
     Password: (open network / no key)
     Security: Open

--- [3] SSID: Кафе
     Password: gorjachij-kofe
     Security: WPA2PSK
```

## Deploy

1. Load `payload.txt` in [PayloadStudio](https://payloadstudio.hak5.org) or
   encode it with `duckencoder` to produce `inject.bin`.
2. Copy `inject.bin` to the root of the Ducky's microSD (with the existing
   `config.txt`).
3. Plug into a Windows 10/11 host and wait. A red LED means "working", two
   green blinks mean "done, creds written". Nothing appears on screen.
4. Unplug, mount the Ducky on your machine, take `WIFI_CREDS_*.txt`, and
   delete it before the next run.

## How it works

1. `ATTACKMODE HID STORAGE` makes the Ducky act as keyboard **and** flash
   drive at once, so the target mounts the volume the loot is written to.
2. The payload opens a PowerShell console with `-WindowStyle Hidden` (short
   Run-box command, hidden so nothing is visible) and drives an inline,
   self-contained script. It ends with `exit`, so no shell is left behind.
3. `netsh wlan export profile folder=... key=clear` exports every stored
   profile to a scratch folder; the payload parses each XML for the SSID and
   the cleartext `keyMaterial`, and writes a formatted block per network.
4. The scratch folder is removed, and the Ducky's volume is located by the
   `DUCKY` label (removable-drive fallback if the volume was renamed).

Why export instead of `netsh wlan show profiles`? The human-readable netsh
output has localized labels ("Key Content" vs. "Schlüsselinhalt"), so scraping
it breaks on non-English Windows. The exported XML is locale independent, and
SSIDs that netsh hex-encodes are decoded back to UTF-8 when the decode is
clean.

The exported `<keyMaterial>` is the plaintext PSK when `key=clear` is passed
(`<protected>true</protected>` stays in the file, but the payload never has to
decrypt anything). The report is therefore as sensitive as the target's
`netsh wlan show profile key=clear` output.

## Notes & limitations

* **Windows only.** macOS/Linux need a different code path
  (`security find-generic-password`, `nmcli`).
* No admin rights required, but keys of machine-wide profiles owned by another
  account are not readable and show as `(open network / no key)`.
* Timing: **5 s** is left after the drive mounts, and jitter is capped at
  15 ms. Slow or "scan and fix this drive" hosts may need that delay raised.
* Don't touch the target while it types — a focus steal mid-payload lands
  keystrokes in the wrong window (the hidden console is still the input
  target, so clicking elsewhere breaks the run).
* Debugging tip: drop `-WindowStyle Hidden` from the `STRING` line to watch
  the script run on screen.
* The payload ends with `exit`, so a hidden `powershell.exe` process does not
  linger in Task Manager after the run.
* Profile names are stored plaintext in the report. Treat the Ducky as a
  credential carrier.

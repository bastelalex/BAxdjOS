# BAcdjAUDIO-CAIAQ

Hardware USB 17cc:1978. Linux kernel 6.18.65+rpt-rpi-v8, aarch64. The driver derives from Linux snd-usb-caiaq (GPL); preserve source attribution and license notices.

## Patch record
V0.2: move output_running reset before stream_start.

V0.3: enable URB_ISO_ASAP in allocation and inbound requeue; use incoming descriptor frame rather than outframe for actual_length; release active output bit on failed submission; gate output_running on successful callback while streaming. The initial text patch failed due to a non-unique anchor; the corrected patch scoped the replacement to write_completed.

V0.4: experimental mutex serializes PCM prepare and close, cleans up all allocated output URBs and unwinds a partially started stream. Serialization alone did not resolve timeout.

V0.5: reduce N_URBS from 32 to 8, use kcalloc for transfer buffer initialization. Native PCM tests at 48 kHz and then 44.1 kHz completed. Final system standard is 44.1 kHz. Physical output was confirmed after enabling the audio bridge.

## Exact recorded release identity
- Pi-local release: drivers/BAcdjAUDIO-CAIAQ/releases/V0.5-20261209-202836
- Module: snd-usb-caiaq.ko
- srcversion: 00673E90C1B8CC18B2F5A90
- Prior V0.3: A983EB521971581459E0E1E
- Prior V0.4: F0810548ACF8DCBB460992D

## Reproduce the final V0.5 delta from the saved V0.4 tree
The following is a reconstructed patch recipe, not an independently tested new driver release. It must be applied only to a new copy of the original V0.4 build tree.

```python
import re
from pathlib import Path
root = Path("sound/usb/caiaq")
count = 0
for p in root.iterdir():
    if p.suffix not in (".c", ".h"):
        continue
    s, n = re.subn(r"(?m)^(\s*#define\s+N_URBS\s+)32\b", r"\g<1>8", p.read_text())
    if n:
        p.write_text(s)
        count += n
assert count >= 1
p = root / "audio.c"
s = p.read_text()
old = "kmalloc_array(BYTES_PER_FRAME, FRAMES_PER_URB,"
assert s.count(old) == 1
s = s.replace(old, "kcalloc(BYTES_PER_FRAME, FRAMES_PER_URB,")
p.write_text(s.replace("BAcdjV04:", "BAcdjV05:"))
```

Build against the exact running kernel headers:
```sh
make -C "/lib/modules/$(uname -r)/build" M="$PWD/sound/usb/caiaq" modules -j2
```

Do not replace the active driver or install this recipe blindly. The actual verified source and module from the Pi are the authoritative release. The current module was manually loaded; persistence and reboot have not yet been validated.

# GOLD V1 RC — recovery and Git export

## Preserve the working Pi
Do not reboot before persistent driver loading is implemented and tested. Do not delete previous releases, music, firmware, or temporary directories. Do not restart working services merely to collect a backup.

A prior broad copy failed on permissions in an extracted Linux source tree. A second targeted copy had no progress display. Verify completion before claiming a GOLD snapshot is valid.

```sh
ps -eo pid,stat,etime,args | grep '[c]p -a'
df -h "$HOME"
sudo du -sh "$HOME"/BAcdjOS/releases/GOLD-V1-RC-*
```

The snapshot is a software release, not a complete disk image.

## Intended export layout
- drivers/caiaq: exact V0.5 source, module and checksums; original driver and prior release manifests as appropriate.
- drivers/hid: CORE V0.7, JOY V0.1.
- engine: OpenDeck source patch, upstream commit, build instructions and license.
- firmware: Elecrow HMI RC3.4.1 source, board configuration and reviewed binaries.
- audio: bridge V0.8 and ALSA configurations.
- boot: BAcdjBOOT V1.0, service units and drop-ins.
- webui: native and component web interfaces.
- docs: technical development chronology and sanitized diagnostic evidence.
- releases: version manifests, test results and recovery instructions.

## Export safety
Use a fresh clone or a dedicated staging directory; never initialize or reset Git inside the live installation. Review staged content before pushing. Exclude music, credentials, Wi-Fi secrets, SSH keys, tokens, private logs, machine-specific runtime data, build caches and extracted full kernel trees. Check the upstream licenses for every component. GitHub's regular file size limit applies; use releases or an appropriate large-file mechanism for reviewed artifacts if needed.

The GitHub connector has write access but does not have SSH/filesystem access to the Pi. This document and the release history are reconstructed from the conversation; they are not a full export of the local source tree.

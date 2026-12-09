# BAxdjOS — GOLD V1 RC

Development record, 2026-12-09. Runtime project name: BAcdjOS.

## Confirmed milestone
User confirmed audible Audio 8 DJ output after enabling hardware output in the bridge. Native 44.1 kHz PCM test exited 0. Deck A loopback capture measured 69.93% / 78.14% peaks. Earlier user confirmation covers jogwheel, CUE, LEDs and waveform. Reboot, all four analog output pairs and long-term stability remain unverified.

## Components
- Raspberry Pi 4: native OpenDeck engine based on audiodestrukt/freedj-3000, upstream commit d08b57afad2b6efa8787611ebaf93da94b1c9cc3.
- Native Instruments Audio 8 DJ, USB 17cc:1978; CAIAQ V0.5, kernel 6.18.65+rpt-rpi-v8, srcversion 00673E90C1B8CC18B2F5A90.
- Hercules DJ Control MP3, USB 06f8:d001; HID CORE V0.7 and JOY V0.1.
- Elecrow CrowPanel Advance 7-inch ESP32-S3, 800x480; HMI RC3.4.1, serial LINK V1.7.
- BAcdjBOOT V1.0; audio bridge V0.8; routing V0.9.

## Audio architecture
OpenDeck → named ALSA PCM bacdj_deck_a → hw:Loopback,0,0 (S32_LE, stereo, 44100) → hw:Loopback,1,0 → bridge V0.8 → packed S24_3BE → hw:Audio8DJ,0,0. Four loopback substreams reserved for A–D. Only Deck A music and audible output confirmed. Hardware period 1024, buffer 4096 frames. No intended sample-rate conversion. Bridge WebUI port 8312; API /api/status.

## Driver development chronology
- V0.2: moved output_running reset before stream start; still timed out.
- V0.3: URB_ISO_ASAP, corrected input descriptor index, clear output active bit on submission failure, gate startup completion on successful callback. First successful USB transfers but unstable restarts.
- V0.4: experimental serialization of prepare/close and cleanup of outstanding URBs; timeout persisted.
- V0.5: reduce N_URBS from 32 to 8, zero-initialize transfer buffers; with WirePlumber stopped, exclusive 48 kHz silence test completed, then native 44.1 kHz test completed. Which change fixed scheduling is not isolated.
- Final bridge issue: earlier systemd override kept hardware output disabled. Adding zz-live-44100.conf with BACDJ_HARDWARE_OUTPUT=1 led to user-confirmed audible sound.

USB trace before V0.5: EP1 configuration accepted (0901); 32 EP2 submissions, 32 canceled completions, no EP6 output. ftrace showed prepare calling stream_stop after timeout. Do not treat canceled URBs or stale buffer bytes as audio data.

## Release and recovery
Preserve original driver and all previous builds. Do not delete music, firmware or snapshots. V0.5 loaded manually, persistent installation not yet validated. GOLD snapshot creation attempted; initial recursive copy failed on inaccessible temporary kernel source. Second targeted copy showed no progress output; completion not yet confirmed. Actual Pi sources/binaries are not included in this documentation commit. Export only reviewed source and release artifacts; exclude credentials, private logs, music, temporary kernel trees and build caches. Preserve upstream licenses and attribution.

## Next steps
Verify GOLD checksum, secure persistent module load, isolate Audio8 from automatic desktop audio probing, test reboot and four outputs, then implement mixer EQ/faders/PFL and native load/sync. Extend WebUIs and R36MAX integration.

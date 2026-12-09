# BAcdjAUDIO — GOLD V1 RC

## Audio contract
- Internal PCM: stereo, 44100 Hz, S32_LE.
- Hardware PCM: stereo, 44100 Hz, S24_3BE.
- Four loopback substreams, numbered 0–3.
- Deck A music and physical output were confirmed by the operator. Other decks and reboot remain to be tested.
- Hardware: Native Instruments Audio 8 DJ, CAIAQ V0.5.
- Bridge: V0.8, port 8312, GET /api/status.

## Working ALSA alias
Install only after reviewing existing ALSA configuration. Preserve existing files.

```conf
pcm.bacdj_deck_a {
    type plug
    slave {
        pcm "hw:Loopback,0,0"
        format S32_LE
        rate 44100
        channels 2
    }
    hint {
        show on
        description "BAcdj Deck A"
    }
}
```

OpenDeck service override: reset EnvironmentFile and set BACDJ_AUDIO_DEVICE=bacdj_deck_a. Capture from hw:Loopback,1,0. Bridge native output uses hw:Audio8DJ,0,0 with format S24_3BE, 44100 Hz, two channels, period 1024 frames, buffer 4096 frames. Decks B–D use substreams 1–3.

## Crucial live override
An older VU-only systemd override kept hardware output disabled. The confirmed working final override was named zz-live-44100.conf:

```ini
[Service]
Environment=BACDJ_HARDWARE_OUTPUT=1
```

Check effective service environment before changing routing. The bridge previously reported hardware_enabled=false despite an active loopback and music peaks.

## Diagnostics
```sh
systemctl show bacdj-engine bacdj-audiobridge -p Environment
curl -fsS http://127.0.0.1:8312/api/status
cat /proc/asound/Loopback/pcm0p/sub0/status
cat /proc/asound/Loopback/pcm1c/sub0/status
grep -H . /proc/asound/Audio8DJ/pcm0p/sub*/hw_params
grep -H . /proc/asound/Audio8DJ/pcm0p/sub*/status
cat /sys/module/snd_usb_caiaq/srcversion
```

Expected CAIAQ V0.5 source version: 00673E90C1B8CC18B2F5A90 (kernel 6.18.65+rpt-rpi-v8). A successful PCM test alone does not establish analog sound. The operator subsequently confirmed audible output after the bridge override.

WirePlumber was stopped during the successful exclusive tests. Do not assume it was the sole cause; queue depth and buffer initialization also changed. A targeted permanent exclusion of the Audio8 from desktop probing is still to be validated.

This document reconstructs the confirmed configuration from the development conversation. It is not a copy of the complete running bridge source.

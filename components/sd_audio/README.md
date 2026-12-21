# sd_audio

A `media_source` that plays audio files from the SD card through the ESPHome media player
(`speaker_source`), for example sounds or a theme tune that should not be built into the firmware.

When the device starts, a background task waits for the card (up to 30 seconds) and reads each file
into PSRAM. Playback then works like an `audio_file` source and does not depend on the card speed.
The format is chosen by the file extension: `.mp3`, `.flac`, `.wav`, `.opus`.

Whole files are loaded, so this is meant for sounds and short tracks, not for long albums.

## Configuration

```yaml
media_source:
  - platform: sd_audio
    id: sd_audio_source
    # base_path: /sdcard        # mount point of the card (default)
    files:
      - id: main_theme
        path: /audio/main_theme.mp3

media_player:
  - platform: speaker_source
    # ...
    announcement_pipeline:
      sources:
        - sd_audio_source
```

Play a file with the URI `sd-audio://<id>`:

```yaml
- media_player.play_media:
    id: my_player
    media_url: sd-audio://main_theme
    announcement: true
```

Wait until a file is loaded (for example right after boot):

```yaml
- wait_until:
    condition:
      lambda: return id(sd_audio_source)->is_loaded("main_theme");
    timeout: 10s
```

The log shows `'<path>' loaded: <bytes> bytes in <ms> ms` for each file.

## Requirements

- ESP32 with PSRAM, ESP-IDF
- ESPHome 2026.12 or newer (`media_source` and `micro_decoder`)
- the card mounted by `sd_mmc_card`

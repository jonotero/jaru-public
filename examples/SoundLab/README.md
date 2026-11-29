# SoundLab

SoundLab is a broader test project for the JARU `Sound` module.

The project intentionally does not test `Sound.S0` or `Sound.S1` yet. It stays
on the music/PSG side of the mixer:

- Tone channels 0, 1 and 2.
- Noise channel 3.
- Music loading, playback, pause/resume, volume and music changes.
- Tracker `.jms` music resources compiled by the IDE into `.jmu`.
- Priority sound effects over music.
- `stopAll`, `stopMusic`, `unloadMusic`, `Sound.close()` and warm `Sound.init()`.

## Main files

- `Code/Main_ESP32P4_ES8311.aru`: use this as main for the ESP32-P4 board with
  ES8311. It initializes I2C, configures the ES8311 driver from JARU code and
  then runs the common tests.
- `Code/Main_ESP32S3_FNK0086.aru`: use this as main for the Freenove FNK0086
  ESP32-S3 board. The audio module does not need I2C setup; the I2S pins live
  in the active ESP32 Device profile.

Both main files also run on Windows. Their board-specific initialization is
guarded by `platform()`, so Windows only calls `Sound.init()` and then executes
the same common test sequence.

## Common test files

- `Code/AudioTests.aru`: shared test sequence.
- `Code/MusicBuilders.aru`: two binary music builders used by the tests.
- `Music/ode_to_joy.jms`: public-domain Beethoven melody used to verify that
  tracker rows compile and play back as expected.
- `Music/speed_loop.jms`: original fast platformer-style tracker song used as
  a real music resource example.

`Code/AudioTests.aru` has `SOUNDLAB_TEST_MODE` at the top:

- `0`: run all tests.
- `1`: waveforms and pulse colors.
- `2`: slides and fades.
- `3`: noise drums.
- `4`: music A loop and music volume.
- `5`: music change A to B.
- `6`: music pause/resume.
- `7`: music with priority SFX over the music channels.
- `8`: stop/recovery and warm close/init.
- `9`: load and play the tracker resource `Music/ode_to_joy.jmu`.

## Device profiles

- The ESP32-P4 Device profile uses `jaru_app = "Main_ESP32P4_ES8311"` and the
  ES8311 I2S pins used by the existing sound tests.
- The ESP32-S3 Device profile uses `jaru_app = "Main_ESP32S3_FNK0086"` and the
  Freenove FNK0086 I2S pins.
- `Config/windows.cfg` is included so the same project can be opened and run on
  the Windows VM without adding a Windows-only source file.

# Apex Sprint

Original arcade road racer inspired by the 1982 perspective-racing era. Native JARU project for the classic ESP32 TTGO T4 V1.3 / ILI9341 profile at 320×240, with a Windows VM target for testing.

The road is rendered as 48 three-pixel perspective bands. Curves move the projected center, and rivals and roadside art use four/two precalculated sprite sizes to avoid per-frame scaling on ESP32. Source art is editable through JARU's `Sprites`, `Images` and tracker `Music` folders. The background bitmap, sprite atlas and tracker files are native project resources.

Controls: on TTGO, GPIO 39 steer left, GPIO 38 steer right, GPIO 37 accelerate/start. On Windows, Left/Right steer, Up accelerates, Down brakes, Enter starts, P pauses and Esc quits.

Gameplay: complete one qualifying lap before the 60-second limit; grid position depends on time. Then race three laps before the 120-second limit, earn points for speed and passing traffic, avoid collisions and stay on the road. The off-road strip slows the car. Audio is enabled in the Windows VM; enable it for ESP32 only after configuring a real output in the hardware profile.

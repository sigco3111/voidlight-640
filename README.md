# Voidlight Depths — 640×480 Web Prototype

A true 640×480 browser render of **Voidlight Depths**, ported from the M5Stack original.

- **Play it:** https://sigco3111.github.io/voidlight-640/
- **Original game:** https://github.com/lovisdotio/voidlight-m5stack (MIT, by Lovis Odin)

## About this port

The original renders at 320×240 on-device. This prototype keeps the original 4:3 framing and logical coordinates, but computes scene geometry, lighting, gouraud shading and dithering per physical pixel at 640×480. Sprites, HUD and text are faithful 2× pixel art — this is not a CSS upscale.

## Controls

| Input | Action |
| --- | --- |
| Arrows / WASD | Tilt (roll the ball; the deck leans with you) |
| Space / click | Tap (title: 1 trailer, 2 autopilot, 3 play; double tap = play now) |
| Shift | Dash |
| H | Heal |
| M | Mode |
| Touch | Drag left half = tilt joystick, tap right half = tap/burst; on-screen TAP / DASH / HEAL / MODE buttons on touch devices |

Idle 7 seconds and the game plays itself until you touch the controls again.

## Run locally

Any static server works (WASM needs http, not `file://`):

```bash
python3 -m http.server 8080
# open http://localhost:8080/
```

## Known limitations

- No audio in this prototype.
- Verified on desktop Chrome (keyboard) and mobile-emulated Chrome (touch) at a locked 60 fps. Physical phone performance is unverified.

## License

Code: MIT, same as the original — see [LICENSE](LICENSE). Original work © 2026 Lovis Odin. All credit for the game design, art and original code goes to the original author.

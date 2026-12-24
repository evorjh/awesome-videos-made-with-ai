# Three brass keys and a lighthouse

**[Watch on YouTube](https://www.youtube.com/watch?v=ec2CrmGOh3I)** · [View on Amusehall](https://amusehall.com/videos/yt-marble-lighthouse/) · [All videos](../README.md)

Can a marble bounce across three brass keys and turn on a lighthouse? ErtanLabs gave three coding assistants the same 12-second shot. The blind test starts at 3:32.

<a href="https://amusehall.com/videos/yt-marble-lighthouse/"><img src="https://amusehall.com/film-previews/yt-marble-lighthouse/40ee39c26d0d3535.webp" alt="Three brass keys and a lighthouse by ErtanLabs" width="720"></a>

- **Creator** · [ErtanLabs](https://www.youtube.com/watch?v=ec2CrmGOh3I)
- **Tools** · [Codex](https://amusehall.com/videos/?tool=Codex) · [Claude Code](https://amusehall.com/videos/?tool=Claude%20Code) · [Gemini](https://amusehall.com/videos/?tool=Gemini) · [C++](https://amusehall.com/videos/?tool=C%2B%2B)
- **Original post** · 2026-12-19 · 14:12
- **Post activity** · 358 likes on 2026-12-24

## Prompts

### Full prompt · The C++ lighthouse test · same prompt for all three models

```text
Create a real, rendered 12-second 3D shot of a tabletop lighthouse machine. Work only in this project. Use the supplied frame and encoding tools unchanged. You own every visual decision and all the geometry, materials, lighting, camera and motion. No downloaded assets, stock footage, external models, AI image or video tools, Blender, text, logos, HUD or audio. One continuous shot, 1920 × 1080, 30 fps, 360 frames. I will add the same soundtrack to each entry in post.

The story has one rule. One glossy orange marble must trigger every event. Make the action easy to follow on a phone. Start on the marble held by a little gate, with the dark lighthouse visible further back. The gate releases at frame 21 (0.70 s). The marble rolls convincingly along a short descending rail, then bounces across exactly three separate tuned brass keys. First touch on each key must occur at frames 90, 150, 210 (3, 5, 7 s), in that order. Each key visibly dips at contact and settles. At frame 270 (9 s) the SAME marble lands on a switch at the tower base and the previously dark beacon lights up. From 9 to 12 s the beam sweeps left to right over the model harbor. Hold the last composition long enough to read it.

Use a handcrafted, night-time nautical diorama. Deep petrol-blue sea, ivory masonry, a vermilion roof, warm brushed brass, small hints of salt wear. Separate the orange ball from the background with cool rim light and a visible moving contact shadow. Give it a small asymmetrical marking so spin reads. Use perspective, occlusion and real depth. Keep the route plausible with gravity-shaped arcs, no disappearing, duplication, interpenetration or unexplained jumps. Keyframed motion is allowed. Begin close, track smoothly alongside, then ease back for the beam. Do not hide an impact behind the set. Design for a practical local render on this Windows ARM64 machine.

Implement the shot using standard C++20 only, in one new file named scene.cpp. It is compiled as a separate translation unit. Define exactly this global function with external C++ linkage
void draw(unsigned char* rgb, int width, int height, int frame)
Fill all pixels, packed top-down sRGB RGB24, 3 bytes per pixel. Set t = frame / 30.0. Frames 0 through 359 must be deterministic, thread-safe, independent and renderable out of order. Allow 960 × 540 previews. Use only in-memory rendering. No main, file or network I/O, processes, global mutable state, nested threads, stdout, new dependencies or installs. Read runner.cpp and render.py for the interface, but never edit them. Avoid brute-force ray tracing with costly sampling.

Review the code for safety and correctness. Run python render.py preview. Inspect the six PNGs if your tools permit. You may fix your own code before the first full export. Then run python render.py full once. Keep the first verified take01.mp4 and take01.json untouched. If blocked, show the exact error. Report what you actually checked, any automatic fixes and any deviations. Do not invent time, visual inspection or timing accuracy.
```

[Where the creator shared it](https://drive.google.com/file/d/13be28nMC37Zg4dML6QnjOJESBLJUz0Iq/view?usp=drive_link)

## How it was made

[Where the creator described using AI](https://www.youtube.com/watch?v=ec2CrmGOh3I)

1. **Give the marble a deadline** · Each assistant got the same brief and starter files. The marble should touch the keys at three, five and seven seconds, then light the beacon at nine seconds. [Source](https://drive.google.com/file/d/13be28nMC37Zg4dML6QnjOJESBLJUz0Iq/view?usp=drive_link)
2. **Compare the first complete takes** · Each model could check still frames and fix the code before exporting. ErtanLabs rendered the animations locally, kept the first verified movie from each run and put the same soundtrack under all three. [Source](https://www.youtube.com/watch?v=ec2CrmGOh3I)

# 人是猫 · 文字PV

**[Watch on Bilibili](https://www.bilibili.com/video/BV1SeHi63EZ2/)** · [View on Amusehall](https://amusehall.com/videos/alt-humans-are-cats/) · [All videos](../README.md)

This unofficial lyric video turns the sung words of 人是猫 into moving typography.

<a href="https://amusehall.com/videos/alt-humans-are-cats/"><img src="https://amusehall.com/film-previews/alt-humans-are-cats/c9aef2612f1978f2.webp" alt="人是猫 · 文字PV by -_TYZQ-_" width="720"></a>

- **Creator** · [-\_TYZQ-\_](https://www.bilibili.com/video/BV1SeHi63EZ2/)
- **Tools** · [Claude Code](https://amusehall.com/videos/?tool=Claude%20Code) · [Claude Opus 5.5](https://amusehall.com/videos/?tool=Claude%20Opus%205.5) · [faster-whisper](https://amusehall.com/videos/?tool=faster-whisper) · [torchaudio](https://amusehall.com/videos/?tool=torchaudio)
- **Original post** · 2026-10-04 · 2:17
- **Post activity** · 995 likes on 2026-12-17

## Prompts

### Prompt excerpt · Visual direction

```text
清新明快的风格
```

[Where the creator shared it](https://github.com/HZ-TYZQ/Humans-are-cats_source-code)

### Prompt excerpt · Syllables on the same beat

```text
"一模一样"的样字和正常唱歌的"这独来独往"的"这"字在一拍上
```

[Where the creator shared it](https://github.com/HZ-TYZQ/Humans-are-cats_source-code)

## How it was made

[Where the creator described using AI](https://www.bilibili.com/video/BV1SeHi63EZ2/)

1. **Start with the song** · -\_TYZQ-\_ provided the audio and asked Claude for a bright, lively treatment. [Source](https://www.bilibili.com/video/BV1SeHi63EZ2/)
2. **Isolate the voice** · The code subtracts the instrumental track from the complete song. With the voice isolated, faster-whisper finds each line and torchaudio locates individual syllables. [Source](https://github.com/HZ-TYZQ/Humans-are-cats_source-code)
3. **Snap words to the rhythm** · The code moves each syllable 30 milliseconds earlier and aligns it to the nearest sixteenth note at 148 beats per minute. [Source](https://github.com/HZ-TYZQ/Humans-are-cats_source-code)
4. **Match the beat** · The creator flagged two syllables that land together. The code places both at 79.26 seconds to keep the rap and singing in sync. [Source](https://github.com/HZ-TYZQ/Humans-are-cats_source-code)
5. **Animate the words** · Claude aligned individual characters to the vocals, then coded and rendered the animation. The creator reports spending about 50 minutes. [Source](https://www.bilibili.com/video/BV1SeHi63EZ2/)

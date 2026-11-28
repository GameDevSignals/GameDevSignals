# Game Dev Signals

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GameDevSignals/GameDevSignals/main/assets/signal-station.gif">
  <img src="https://raw.githubusercontent.com/GameDevSignals/GameDevSignals/main/assets/signal-station.png" width="1200" alt="A little pixel-art radio station sends a signal from a cliff above the sea at dusk.">
</picture>

Welcome to our little signal station. We make field notes for people building games with AI. Around here, a hat that stays on through a sword swing and a drum loop that survives its hundredth repeat both deserve a closer look.

**[Explore Awesome AI Game Dev →](https://github.com/GameDevSignals/awesome-ai-game-dev#readme)**

| If you're working on… | Tune into… |
| --- | --- |
| A character that changes shape mid-attack | [Sprites and pixel animation](https://github.com/GameDevSignals/awesome-ai-game-dev/blob/main/papers/sprites.md) |
| A soundtrack for your next level | [Game music, loops and AI composition](https://github.com/GameDevSignals/awesome-ai-game-dev/blob/main/resources.md#music-for-games) |
| An agent that can change a playable scene | [Editor tools and a first test](https://github.com/GameDevSignals/awesome-ai-game-dev#engine-and-editor-automation) |

## The mystery cartridge

One maze, four copies. Then the same maze rotated four ways. The route is identical. What happens to the benchmark's diversity score?

<details>
<summary><strong>🅰️ Same score. I already know the way out.</strong></summary>

You’ve spotted what matters to a player. The measured route stays 103 steps long in every version. The benchmark also compares tile positions, which change when the map turns. [See the code and scores](https://github.com/GameDevSignals/awesome-ai-game-dev/blob/main/collections.md#one-maze-four-orientations)

</details>

<details>
<summary><strong>🅱️ Higher score. The tiles moved.</strong></summary>

Exactly. Diversity jumps from **0.25 to 1.00**. Quality stays at **1.00**. A good reason to play the level before declaring a generator more inventive. [Reproduce the run](https://github.com/GameDevSignals/awesome-ai-game-dev/blob/main/collections.md#one-maze-four-orientations)

</details>

Found a tool that behaves unexpectedly once it’s in-game? A tiny scene or a reproducible failure is our favorite kind of contribution. [Send a field note](https://github.com/GameDevSignals/awesome-ai-game-dev/blob/main/CONTRIBUTING.md)

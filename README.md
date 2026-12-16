# Engineering Cutaway 3D

> How-it-works 3D cutaways and exploded views of machines, chips and infrastructure.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.2.0.

Builds how-it-works 3D engineering explainers: studio-lit Three.js models of machines, engines, pumps, chips, batteries and infrastructure with animated section planes (clipping planes), exploded views, working-cycle animation, flow arrows and labelled callouts projected from 3D anchors, in 16:9 and 9:16. Includes a runnable Three.js scene template, model-building recipes from primitives, and rules for honest schematic simplification. Use when the user asks for "how it works", "cutaway", "exploded view", "inside a machine", "Jared Owen style", "Branch Education style", "Lesics-style engine animation", "3D teardown", "show the inside of a CPU/engine/pump/gearbox" or an engineering animation for YouTube.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/branch-education-cutaway-style.git ~/.claude/skills/branch-education-cutaway-style
```

Project-only install: clone into `<your-project>/.claude/skills/branch-education-cutaway-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `branch-education-cutaway-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the branch-education-cutaway-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  disc-brake-request.md
references/
  model-recipes.md
templates/
  mechanism-brief.md
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of Branch Education, Jared Owen, Animagraffs, Lesics. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).

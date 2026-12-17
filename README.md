# Hi, I’m Ethan

I study computer science at Columbia (SEAS ’28). I’ve built software with chefs in a Harlem kitchen and engineers on a factory floor in Shanghai.

[Portfolio](https://ethanzhang.page/) · [Writing](https://ethanzhang.page/#writing) · [LinkedIn](https://www.linkedin.com/in/ez24/) · [Email](mailto:ez2450@columbia.edu)

## Adaptive NPCs

**1st place** and **Best Use of Managed Agents** at the [Google DeepMind Gemini 4 NYC Hackathon](https://cerebralvalley.ai/e/gemini-4-nyc/hackathon/gallery/79)

We built an agentic runtime that lets game opponents adapt to how you play. Keep hitting drop shots in our tennis demo and your opponent learns to move closer to the net.

I built the tennis engine and [motion controls](https://github.com/GavinWongYF/gemini-hackathon/blob/main/client/src/hardware/HardwareInputManager.ts), combining webcam tracking with 100 Hz readings from a Bluetooth racket sensor. Gemini Decision 1 tracks your habits during play, and Gemini 4 Neon updates the opponent’s strategy between points. The game picks each shot locally, so a rally never waits on a model call.

[Watch the demo](https://www.youtube.com/watch?v=tLgkbpmL-qo) · [Play tennis](https://www.weilunlee.com/projects/adaptive-npcs/) (press **G**) · [Source code](https://github.com/GavinWongYF/gemini-hackathon) · [How the two loops work](https://github.com/GavinWongYF/gemini-hackathon/blob/main/agents/README.md)

## Columbia Software Solutions

I co-founded and lead [CSS](https://github.com/columbiasoftwaresolutions), where Columbia students build free software for nonprofits and research labs. In fall 2026, 56 of us worked on [14 projects](https://www.columbiasoftwaresolutions.com/projects), including a prototype for Woods Hole Oceanographic Institution that detects reef fish in underwater video.

- At **[Refettorio Harlem](https://github.com/columbiasoftwaresolutions/refettorio-bot)**, I worked with the chefs to build and test a WhatsApp bot for logging food donations and a guest check-in app that works offline.
- I’m piloting **[CSS Agent](https://ethanzhang.page/css-agent.html)**. Teammates can ask for a change in Slack and get a draft pull request and a tested preview in the same thread.
- **[Foldmark](https://github.com/etzhang24/foldmark)** lets nonprofit staff edit a shared draft of their website without changing the live site.

[CSS website](https://www.columbiasoftwaresolutions.com/) · [Columbia Daily Spectator feature](https://www.columbiaspectator.com/arts-and-culture/2026/12/09/columbia-software-solutions-is-matching-student-coders-with-nonprofits-in-need/)

## Other work

- During my **[Corning](https://ethanzhang.page/corning.html)** internship, I used Python and Google OR-Tools to cut fiber-optic spool selection from 30 minutes to under 30 seconds.
- At **[Columbia Robotics](https://github.com/AQUAS-mission/aquas-logging)**, I’m building a telemetry pipeline and map for AQUAS, a robot designed to monitor harmful algal blooms.

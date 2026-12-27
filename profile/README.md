# Jouleon

**Electro-thermal loss simulation for power electronics**, plus a 2D electrodynamic field
solver. Rust core, Flutter app for Windows, Linux and Android, MCP server and Python bindings.
Local first.

[![Jouleon in ten seconds: losses of a boost converter, a closed-loop simulation, a real switching edge, the junction temperatures over a load profile and the field of an inductor](https://raw.githubusercontent.com/jouleon/.github/main/profile/jouleon-intro.gif)](https://github.com/jouleon/.github/blob/main/profile/jouleon-intro.mp4)

[Intro video](https://github.com/jouleon/.github/blob/main/profile/jouleon-intro.mp4) (MP4, 28 seconds,
with sound). Recorded with Jouleon 3.10.0.

## Get started

[![Get started with Jouleon: a boost converter from 400 V to 850 V, 10 kW, from the first number to the report](https://raw.githubusercontent.com/jouleon/.github/main/profile/jouleon-get-started.jpg)](https://github.com/jouleon/.github/blob/main/profile/jouleon-get-started.mp4)

The [get-started video](https://github.com/jouleon/.github/blob/main/profile/jouleon-get-started.mp4)
(MP4, 20 MB, 9 minutes, with sound) designs a boost converter from 400 V to 850 V step by step:
losses, output capacitor, plot, a real switching edge, parameter sweep, load profile, inductor
with a real core, PDF report, schematic editor, a digital controller and the 2D field of the
inductor. Recorded with Jouleon 3.10.0, with a synthetic voice. Subtitles are in the video file
(English, German) and as separate files:
[English](https://github.com/jouleon/.github/blob/main/profile/jouleon-get-started.en.srt),
[German](https://github.com/jouleon/.github/blob/main/profile/jouleon-get-started.de.srt).

## Use it from Claude (MCP)

Jouleon has an MCP server (Model Context Protocol). Connect it to Claude Desktop, Claude Code or another
MCP client and describe what you need:

> Design a SEPIC converter from 24 V to 12 V, 2 A, 200 kHz with Jouleon. Simulate it and save the schematic.

Claude creates the circuit, simulates it with Jouleon's solvers on your computer and gives you a schematic
that opens in the app. It can also calculate the losses and temperatures of your projects, compare parts and
design inductors.

- **[Step-by-step guide](https://github.com/jouleon/jouleon/wiki/MCP-Server)** for Claude Desktop, Claude Code
  and other clients
- Downloads: MCP package for Claude Desktop on Windows (one file) and the program `jouleon` for Windows and Linux, in every
  [release](https://github.com/jouleon/jouleon/releases) from v3.12.0 on
- For developers: [jouleon-mcp](https://github.com/jouleon/jouleon-mcp), the server as a Rust crate

The name: Joule effect + **EON** – *Electro-thermal Operating Network*, *Electrical
Optimization and Numerical thermal analysis*, *Electro-thermal Orchestrated Numerics*,
*Energy Of Nets*.

- Start here: [jouleon/jouleon](https://github.com/jouleon/jouleon) (umbrella: releases,
  roadmap, reference cases, wiki)
- Web demo: <https://jouleon.github.io/jouleon/>
- Shared CI: [jouleon/jouleon-ci](https://github.com/jouleon/jouleon-ci)

Licence: AGPL-3.0-or-later plus a commercial licence
([LICENSING.md](https://github.com/jouleon/jouleon/blob/main/LICENSING.md)). Contributions need
the [CLA](https://github.com/jouleon/jouleon/blob/main/CLA.md).

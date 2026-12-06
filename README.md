# World In A Box Style Shorts

A Claude skill for building and running a faceless YouTube Shorts channel in the World In A Box format: a tiny 3D world with one big problem (a tsunami, a flood, a tornado), fixed one step at a time, with word by word captions, information labels and a transformation title.

The skill was built by observing the World In A Box channel (@worldinabox.3d) and its format patterns. It teaches the agent to research competitors, observe winning Shorts frame by frame, work out why the format goes viral, set the upload time from competitor data, and produce original videos — a new world and a new problem every time. Nothing is copied from the model channel.

## Layout

- `.claude-plugin/marketplace.json` — marketplace listing for this plugin
- `plugin/.claude-plugin/plugin.json` — plugin manifest
- `plugin/skills/world-in-a-box-shorts/SKILL.md` — the skill itself
- `plugin/skills/world-in-a-box-shorts/references/` — the observed channel DNA sheet, the frame observation sheet and the video blueprint with prompt templates

## Use

Add this repository as a Claude plugin marketplace, install the `world-in-a-box-shorts` plugin, then ask your agent to run a World In A Box style Shorts channel.

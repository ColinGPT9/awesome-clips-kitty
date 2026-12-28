# Awesome Clips Kitty

Pipelines, plugins, integrations, apps and tools that people have built with [Clips Kitty](https://github.com/ColinGPT9/clips-studio), the free app that turns long videos into short clips on your own PC. Everything here runs inside Clips Kitty or uses its local API or SDK. A project that does neither is not listed, however good it is.

This is a curated directory, not a list of everything: a maintainer checks each entry against the [inclusion criteria](CONTRIBUTING.md#what-gets-in) before it is listed in its section. Entries added by their authors and not checked yet are shown separately, under "Not yet checked". The same data, in [`registry/`](registry/), is what the Clips Kitty Marketplace shows, so adding a project here also makes it discoverable inside the app.

**How a project relates to Clips Kitty**

- **Built for Clips Kitty**: runs inside Clips Kitty. These are the pipelines and plugins you install from the Marketplace.
- **Built with Clips Kitty**: a separate app or tool that uses Clips Kitty's local API or SDK.

Like how another clipping app picks its moments? That belongs here as a pipeline: one that picks moments its way inside Clips Kitty, with that project's licence notice. A link to the other app is not an entry.

**Labels**

- **✓ Official**: made and maintained by the Clips Kitty project.
- **✓ Compatible**: this version passed Clips Kitty's automated checks (its manifest is valid, it installs, its requirements are met, and it runs on a sample video and gives an answer Clips Kitty accepts). A technical label, not a security review.
- **★ Featured**: picked by hand by a maintainer.
- Everything else is **Community**: made by someone outside the project, and nobody at Clips Kitty has read its code.

The numbers measure different things and are never added together: Clips Kitty installs, stars on GitHub, and a model's Hugging Face downloads. Every project keeps its own licence, shown like `MIT`, with a licence note where its models or parts have other terms. A ⚠ marks what to know before using a project: it sends your videos, audio or transcripts to an online service by default, downloads from sites whose terms may not allow it, has usage tracking switched on, or is archived or has had no commits for over a year.

<!-- generated: everything from here to the end marker comes from registry/ -->

## Contents

- [Apps](#apps)
  - [Built with Clips Kitty](#built-with-clips-kitty)
- [Pipelines](#pipelines)
  - [General](#general)
  - [Gaming](#gaming)
    - [League of Legends](#league-of-legends)
    - [Grand Theft Auto](#grand-theft-auto)
- [Integrations](#integrations)
  - [Streaming](#streaming)
  - [AI assistants](#ai-assistants)
- [Tools](#tools)
  - [For developers](#for-developers)
- [Wanted](#wanted)

## Apps

### Built with Clips Kitty

_Complete applications that use the Clips Kitty API or SDK, or are built from its code._

- [Clips Kitty Editor](https://github.com/ColinGPT9/clips-kitty-editor) - The video editor inside Clips Kitty's Editor page. Open a clip, then cut it on a timeline with captions, text, keyframes and effects, and save it back to your Library. It comes with Clips Kitty since version 3.0.0 and is made only for use inside it, so there is nothing to download separately. `AGPL-3.0-or-later` · ✓ Official · runs locally · ★ 0 on GitHub  
  Licence note: A modified build of Concat by jub0t, renamed as Concat's trademark policy asks. Concat's licence and notices are kept. Not made or endorsed by Concat's authors.
- [Clips Kitty Autopilot](https://github.com/ColinGPT9/clips-kitty-autopilot) - A self-hosted web app that watches a Twitch channel's viewer-made clips, makes the ones that reach your view target into whole vertical clips, and schedules them to your social accounts after you approve. Started from Clips Kitty's code; you bring your own keys. `Apache-2.0` · ✓ Official · local or cloud · needs technical setup (command line or Python) · ★ 0 on GitHub
- [Clips Kitty Basketball with NVIDIA Nemotron](https://github.com/ColinGPT9/clips-kitty-nebius-basketball) - An edition of Clips Kitty whose Sports > Basketball pipeline uses NVIDIA Nemotron on Nebius Token Factory, on your own key, to pick the plays and write the titles. One NBA game cost under a cent. Built for the Nebius x NVIDIA Global AI Hackathon. `AGPL-3.0-or-later` · ✓ Official · local or cloud · needs technical setup (command line or Python) · ★ 3 on GitHub
- [Clips Kitty Game Day](https://github.com/ColinGPT9/clips-kitty-gameday) - Turns a basketball game into vertical clips with Meta's models (Muse Voice Transcribe, Muse Spark and SAM 3.1), and asks on your phone before posting to Instagram and Facebook. An edition of Clips Kitty, built for the Meta Global AI Developer Hackathon. `Apache-2.0` · ✓ Official · local or cloud · needs technical setup (command line or Python) · ★ 4 on GitHub

## Pipelines

### General

_Pipelines for any kind of video._

- [Loud moments, cut on scene changes (example)](https://github.com/ColinGPT9/clips-studio/tree/HEAD/examples/pipelines/scene-cut-highlights) - An example pipeline. It finds stretches that are clearly louder than the rest of the video and starts each clip on the nearest scene cut before it, using FFmpeg only. It knows nothing about what is happening on screen: loud is not always interesting, and quiet highlights are missed. `MIT` · ✓ Official · ✓ Compatible · ★ 943 on GitHub

### Gaming

#### League of Legends

- [League of Legends Clips Kitty Plugin](https://github.com/ColinGPT9/League-of-Legends-Clips-Kitty-Plugin) - Finds multikills, team fights and other big moments in League of Legends videos by reading the score on the screen. Needs 720p or more with the score in view, and says so when it can't see it. Everything stays on your PC. Unofficial: not made or endorsed by Riot Games. `MIT` · ✓ Official · ★ 0 on GitHub

#### Grand Theft Auto

- [Grand Theft Auto 6 Clips Kitty Plugin](https://github.com/ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin) - An unofficial, independently developed GTA-style highlight pipeline. Finds explicit chase, crash, stunt, combat and reaction cues, plus source-grounded dialogue suggestions from the existing local model. Uses the host transcript, measured picture and sound changes and permitted viewer nominations. It does not recognize vehicles or police from pixels and has not been validated on GTA VI gameplay. Rendering stays in Clips Kitty. `MIT` · ✓ Official · ★ 71 on GitHub

## Integrations

### Streaming

- [Clips Kitty OBS Plugin](https://github.com/ColinGPT9/clips-kitty-obs-plugin) - An OBS Studio dock that hands your stream to Clips Kitty once it really ends and shows the progress. Nothing runs while you are live. Pre-release. Needs Clips Kitty 1.2.0 or newer. `GPL-2.0-or-later` · ✓ Official · runs locally · ★ 1 on GitHub

### AI assistants

- [Clips Kitty MCP server and agent skill](https://github.com/ColinGPT9/clips-studio#ask-an-ai-agent-to-do-it) - Lets Claude, Cursor or any MCP client make clips from a link or a file, follow the job and read back the clips, through Clips Kitty's local API. Its tools can also post clips through the accounts connected in Clips Kitty. Ships with Clips Kitty. `Apache-2.0` · ✓ Official · runs locally · ★ 943 on GitHub

## Tools

### For developers

- [Clips Kitty SDK for Python](https://github.com/ColinGPT9/clips-studio/tree/HEAD/sdk/python) - Write, check and test Clips Kitty plugins - the manifest validator, a local test host, and a client for the local API. MIT-licensed, so using it puts no licence on your plugin. `MIT` · ✓ Official · runs locally · ★ 943 on GitHub

## Wanted

Nothing is listed for these yet. Ideas for developers, not projects that exist:

- **Pipelines › Any game**: Game events for genres the big clipping apps barely cover, such as fighting games, racing, strategy, card games, MMOs, and retro or emulated games.
- **Pipelines › World of Warcraft**: PvP, Mythic+ and raid highlights, each knowing what a great moment looks like in that mode.
- **Pipelines › Marvel Rivals**: Team fights, multi-kills and ultimates.
- **Pipelines › Minecraft**: Builds, near-deaths and boss fights.
- **Pipelines › Valorant**: Clutches and aces.
- **Pipelines › Rocket League**: Goals, saves and aerials.
- **Pipelines › Ice hockey**: Goals, saves and fights from NHL-style broadcasts.

<!-- generated: end -->

## Contributing

Add one small file and open a pull request: [CONTRIBUTING.md](CONTRIBUTING.md) has the format and the criteria. A check tells you if anything is refused, and the list below is rebuilt once it is merged. Listing, updating and installing are free, and Clips Kitty takes no share of anything a developer earns.

## Licence

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

The list and its data are [CC0-1.0](LICENSE): to the extent possible under law, the contributors have waived all copyright and related rights to them. This covers the catalog only. Every project listed here keeps its own licence, and nothing here changes it.

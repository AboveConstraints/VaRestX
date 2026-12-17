![GitHub](https://img.shields.io/github/license/ufna/VaRest)
![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/ufna/VaRest?include_prereleases)

> [!WARNING]
> **VaRestX is being discontinued after Unreal Engine 5.9.**
>
> Vladimir Alyamkin is back working on the original plugin, now called **VaRest2**. VaRestX will not get updates for engine versions after 5.9. Please switch to the original: **https://github.com/ufna/VaRest**
>
> The [Fab.com page](https://www.fab.com/listings/910bf08c-c414-4f3a-8b0c-588ee098a443) will remain accessible.
>
> From now on we are moving towards new plugins built for the future, focusing on support and utilities for **Unreal Engine 6**, with full nativization with AI.
>
> **A big thank you to [Vladimir Alyamkin](https://github.com/ufna)** for creating VaRest, for years of work maintaining it, and for making the source open so this fork could exist at all. Everything VaRestX is was built on that foundation, and we're glad to see the original back in its creator's hands.
>
> Thank you also to everyone who used VaRestX and helped with issues and pull requests while the original was inactive.

> [!NOTE]
> This is a fork of the original VaRest made by Vladimir Alyamkin which we loved and used widely in our projects, unfortuntaly the support has come to an end, and projects still use it over the http blueprint plugin provided by epic, which could be less advanced and curated than this, we have decided to fork this project and bring it back for Unreal Engine 5.5+, however we ask the help of the entire community to keep it up to date and improve it with pull requests as we don't assure you any improvements or new features, however feel free to open issues and pull requests.
>
> Feel free to use the existing code as a foundation for your own projects.

# VaRestX

VaRestX is the plugin for [Unreal Engine 5](https://www.unrealengine.com/) that makes REST server communications easier to use.

Key features:

- Flexible Http/Https request management with support of different Verbs and Content Types
- **No C++ coding required**, everything can be managed via blueprints
- Blueprintable FJsonObject wrapper with almost full support of Json features: different types of values, **arrays**, **binary data** content, both ways serializarion to FString, etc.
- Blueprintable FJsonValue wrapper - **full Json features made for blueprints!**
- Both bindable events and **latent functions** are provided to control the asynchronous requests

Check the [Wiki](http://bit.ly/VaRest-Docs) for plugin usage examples and installation notes.

![SCREENSHOT](SCREENSHOT.jpg)

## AI skill

As a parting gift, this repo ships an AI agent skill ([`skills/varestx`](skills/varestx/SKILL.md)). It teaches coding assistants to use VaRestX correctly: the request lifecycle, JSON handling, streaming, uploads and OAuth helpers, plus the pitfalls that cause real bugs (HTTP errors arrive on `OnRequestComplete`, float precision, the default content type and more).

**Claude Code: install as a plugin**

```
/plugin marketplace add AboveConstraints/VaRestX
/plugin install varestx@varestx
```

**Claude Code: manual install.** Copy the `skills/varestx` folder into `~/.claude/skills/` (all projects) or `<YourProject>/.claude/skills/` (one project).

**Other agents** (Codex, Cursor, Copilot, etc.): the skill is plain Markdown. Point your agent at `skills/varestx/SKILL.md`, or copy it into your rules/instructions folder.

## Legal info

Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.

Unreal® Engine, Copyright 1998 – 2021, Epic Games, Inc. All rights reserved.

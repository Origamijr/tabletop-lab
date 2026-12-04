# Tabletop Lab

## What is tabletop lab

**CODEBASE IS GETTING A COMPLETE OVERHAUL AS OF DECEMBER 2026**

This is yet another board game framework along the lines of [ludii](https://ludii.games/), [RLCard](https://rlcard.org/), and [TAP](https://tabletopgames.ai/), with the general aim of creating AI to play various board games (primary interest on card games) towards easier self-feedback playtesting. From a user's perspective, it is similar to [TCG Arena](https://tcg-arena.fr/), but with a focus on scripting over ease of use (also multiplayer is not a part of this project's core philosophy).

The intended users for this web client are analog game designers that want any of the following:

- A quick-start framework for a prototype-level digital implementation
- An easily distributable platform for facilitating playtesting
- Tools to assess game balance at scale, via human-human, human-AI, and AI-AI play
- An interactive archive of mechanics from other games that may be difficult to explore otherwise

Also with the advent of vibe coding, this project can potentially act as a starting point to prompt an LLM with this "small" codebase and a set of rules to automatically implement games for people not so technically savvy.

**THIS PROJECT IS STILL UNDER DEVELOPMENT AND IS NOT READY FOR USE**. *(Ideally, a minimum viable product will be usable mid Summer 2026).* As this is mostly a for-fun side project, but the main ideas in priority are as follows:

Progress:

- Create board game description framework with emphasis on easy extendability (aiming towards TCG implementation)
- Create an interface for playing the games (vs simple generalized AI)
- Create interface for creating and editing games in a visual editor

TODO:

- Create an RL environment over the framework to train AI at various difficulty levels for board games
- Enable a richer play experience, including playing the more advanced AI as well as multiplayer
- Create a robust logging/replay system for analytics (perhaps automatically populating a google sheet or something)
- Explore feasibility of LLM for automatic scripting of card texts for TCGs via robust automated testing and system prompts to ease development

Moonshot:

- Explore methodologies towards general tabletop game AI (automatic state/action encoding, LLMs with inner monologue, etc.)
- Create framework for hybrid AI towards explainability via hybrid feature engineering and neural networks
- Revamp website with an actual backend for a better more persistent casual user experience
- Gamify the platform (per-game ELO, user trained AI a la zenonzard rip, etc.)
- 24/7 livestream featuring gameplay


## What tabletop lab is not

As of this moment, this project is CLIENT ONLY, reading data from only static resources. This means persistent accounts, and rich multi-user functionality such as matchmaking is not possible.

Also note that since this application is client only, all of the game state is held by at least one client, making this unsuitable for serious competitive play. I intend to try implementing some major IPs, but I'm somewhat approaching copyright with caution (as I've seen many fanmade digital clients being taken down).

The purpose of this project is to provide an open-source framework for tabletop game simulation with the explicit goal of easing playtesting and gameplay analysis.

## Implementation and design choices

As the main goal of the project is portability, extensibility, and performance, most of the core logic is implemented in Lua. 

The core of the logic is state management followed by action exposition and execution. State management is distributed, but is generally encoded by a combination of a state machine(s), placement of objects in zones, and global/object variables. Actions are exposed based on state, being defined globally, or extensibly via object scripts.

The core repositories contains two "host" frameworks for the lua core. The python framework is the core for headless analysis and base prototyping. The javascript framework is used for this website client, mainly for public playtesting. As I am generally not very practiced in web development, a good amount of the js framework is partially vibe coded.

Games are defined by a core game.json file, supplemented by csv files to describe game objects, a ui.json file for non-logic metadata, and supplementary game specific lua scripts.

Since I'm not currently in the position to host or pay for a server, this project is only being served via a static site (a server would be nice if this project receives support beyond my limited free time).

For this web client, games are retrieved via loading from a github repository link. This allows users outside myself to share and play games created via this framework. I've also provided a game editor interface (heavily vibe coded), but due to the serverless limitation, all files are handled via import (local or repository) and export.

For more information, see the [Docs](/docs/docs.html) (under construction)

## AI Disclosure

Non-code text and assets are all AI free, and there is no intention to use AI for this purpose.

The majority of functional code and documentation in this repository is coded by hand. The main exceptions are singular functions, and a good amount of web-client code, as I am not comparatively strong in html+js. While vibe coding this project may allow me to finish this project faster, I am fairly invested in the success of this project, so it is imperative I am an authority on the entire codebase (while I am the sole contributor).

Architecture and file structure was planned with the help of AI. I tried experimenting with how best to ethically use llm-coding, and for this project settled on giving the AI full specifications of the project, coding up a rough prototype to test robustness of the framework to minimize possible technical debt, then use the llm to create a sketch-up of what architectural decisions I should strongly consider. LLM-coded prototype is not and will not be committed, and its code is only used referentially with minimal copy/paste. There may exist some vibe coded slop in this repository in intermediate states (like the repository now at time of writing), but those files are for the most part temporary and do not reflect the final codebase.


## Contributing / Contact

Feel free to contact me via discord (username: origamijr), or [check out the codebase](https://github.com/Origamijr/tabletop-lab/).


## Games

### Card Games

Card games that can be played with a 52-card deck should hopefully require minimal implementation using this framework.

| Game | Status | Notes |
|---|---|---|
| Cuttle | in progress | First game to implement, as its a nice middle ground complexity to bridge traditional card games and TCGs |
| Hokm | hopefully | Engine should be able to support this game without any additional scripts |
| Cribbage | hopefully | Engine should be able to support this game with only one external script to score hands |

### Trading Card Games

These are what I'm primarily interested in for this framework. I'll probably only try to implement a couple starter decks for each. This table is basically just the TCGs I'm interested in implementing atm, but I want to have as many as possible, as a pseudo playable TCG archive.

| Game | Status | Notes |
|---|---|---|
| Caster Chronicles | in progress | I know a digital client is in the works, but this is mostly just to experiment |
| Wixoss | hopefully | rip EN, openbatoru already exists, but still gunna try |
| [Grand Archive](https://www.gatcg.com/) | hopefully | felt table exists, but I wanna have a go at it too |
| [Echoes of Astra](https://echoesofastra.com/) | maybe | Haven't played yet, but seems interesting |
| [Eikonic](https://www.eikonictcg.com/) | maybe | Haven't played yet, but seems interesting |
| Vividz | maybe | Seems like an interesting win condition |
| Legions! | maybe | Intersting timeline mechanic |
| Build Divide | maybe | I have some cards laying around, wouldn't hurt to try learning |
| Luck & Logic | maybe | Seems like it crashed on release, and it's rules are really complex, which can make it an interesting digital implementation |
| Hololive | maybe | Would rather figure out this than Pokemon. Sim exists for this |
| Cardfight Vanguard | maybe | Still sort of mechanically unique to this day somehow. Sims exist for this |
| Yu-gi-oh | lmao | EDOPro is already really good, but I would want to maybe push AI scripting to its limits |
| Pokemon | lmao | probably just archival for proof of concept |
| MTG | lmao | see above |
| Riftbound | lmao | see above |
| One Piece | lmao | see above |

### Board Games

Hypothetically board games should be doable via this framework as well, though "board games" in general is so broad that it's possible that the scripting I implement don't fit most genres here.

| Game | Status | Notes |
|---|---|---|
| Go | in progress | classic |
| Stratego | in progress | classic |
| Catan | hopefully | classic |
| Splendor | hopefully | classic |
| Dominion | maybe | classic modern card game to push limits farther than cuttle |
| [Re;Act](https://www.brotherminggames.com/react) | maybe | fun game, but no scripted client yet |
| Blade Rondo | maybe | would be interested the extent this game is "solvable" |

idk the legality of some of the games, but at the very least TCGs I should probably not host card images on github

## Installation

Clone this repository and run
```
pip install .
```
## Running

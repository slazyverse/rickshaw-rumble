<div align="center">

<a href="https://slazyverse.github.io/rickshaw-rumble/"><img src="docs/media/cover.jpg" alt="Rickshaw Rumble: a green and yellow auto rickshaw jumps over a moving red train" width="100%"></a>

# Rickshaw Rumble

**Race auto rickshaws across India. Steal your rivals' passengers on the way.**

A 3D racing game that opens in a browser tab. No download, no account.

[![Play now](https://img.shields.io/badge/▶_Play_now-in_your_browser-f2b62c?style=for-the-badge&labelColor=0f3d2a)](https://slazyverse.github.io/rickshaw-rumble/)
[![Watch the video](https://img.shields.io/badge/Watch_every_feature-87_seconds-c8281e?style=for-the-badge&labelColor=1a1510)](https://slazyverse.github.io/rickshaw-rumble/trailer.mp4)

![three.js r187](https://img.shields.io/badge/three.js-r187-000?logo=threedotjs)
![WebGL 2](https://img.shields.io/badge/WebGL-2-990000?logo=webgl)
![Size 4.5 MB](https://img.shields.io/badge/whole_game-4.5_MB-2b8a3e)
![Up to 4 friends](https://img.shields.io/badge/online-up_to_4_friends-1864ab)
[![Licence: all rights reserved](https://img.shields.io/badge/licence-all_rights_reserved-555)](LICENSE)

<img src="docs/media/race.webp" alt="Gameplay: an auto takes a ramp, flies over a moving train and races on through a city street" width="100%">

</div>

---

## The idea

You drive an old auto rickshaw. So do your rivals, and every one of them wants your passengers. Finishing first isn't enough: pull up beside another auto, stay there, and the passenger climbs over to you, fare included.

A race takes about a minute. The auto drives forward by itself, so anyone can start, and drifting, slipstreams and well-timed steals give you something to get good at.

## What's in it

| | |
|---|---|
| **19 story races** | Every one in a different place: a vegetable market, a railway crossing, mountain roads, a flood, Diwali night, snow |
| **Four bosses** | Raja hides the road in diesel smoke. Kabir drops banana peels. Meera overtakes on pure speed. Bunty throws chutney at your windscreen |
| **Six autos** | From an honest LPG Classic to the Rally Rocket, to buy, tune, paint and decorate |
| **Friends online** | Make a room, share a four-letter code and race with up to four players. No computer rivals and no chat |
| **Two players, one keyboard** | Split screen, just the two of you |
| **Every day** | A new race and three small jobs, plus a Non-stop mode that ends when you do |
| **Mystery matka** | Break the pot and everybody gets big heads, moon gravity or giant autos |

<table>
<tr>
<td width="50%"><img src="docs/media/train.jpg" alt="The auto in the air above a blue passenger train"><br><sub><b>Fatak!</b> The gate is shut and the train is coming. Take the ramp.</sub></td>
<td width="50%"><img src="docs/media/night.jpg" alt="A night race between neon signs"><br><sub><b>Night shift.</b> Neon, traffic and passengers in a hurry.</sub></td>
</tr>
<tr>
<td><img src="docs/media/mountain.jpg" alt="A mountain road beside a lake"><br><sub><b>Mountain roads.</b> A cliff on one side, nothing on the other.</sub></td>
<td><img src="docs/media/diwali.jpg" alt="A street with lamps and fireworks at Diwali"><br><sub><b>Diwali sirens.</b> Lamps, fireworks and a cow with no plans to move.</sub></td>
</tr>
<tr>
<td><img src="docs/media/snow.jpg" alt="Racing past a truck in the snow"><br><sub><b>Take him in.</b> Snow, trucks and very little grip.</sub></td>
<td><img src="docs/media/home.jpg" alt="The first page: a street photo with six picture buttons"><br><sub><b>The first page.</b> Pick a mode and go.</sub></td>
</tr>
</table>

## How to play

| | One player | Player 1 of 2 | Player 2 of 2 |
|---|---|---|---|
| **Steer** | <kbd>←</kbd> <kbd>→</kbd> or <kbd>A</kbd> <kbd>D</kbd> | <kbd>A</kbd> <kbd>D</kbd> | <kbd>←</kbd> <kbd>→</kbd> |
| **Boost** | <kbd>↑</kbd> or <kbd>W</kbd> | <kbd>W</kbd> | <kbd>↑</kbd> |
| **Brake, or drift while turning** | <kbd>↓</kbd> or <kbd>S</kbd> | <kbd>S</kbd> | <kbd>↓</kbd> |
| **Horn, or use a pick-up** | <kbd>Space</kbd> | <kbd>Q</kbd> | <kbd>/</kbd> |

<kbd>P</kbd> or <kbd>Esc</kbd> pauses. Phones and tablets get buttons on the screen, and gamepads are supported.

**To race with friends:** choose *Play with friends*, type your name, make a room and send the link. If a friend's game looks different from yours, both reload the page.

## Under the bonnet

- **Small.** All 19 places, the people, the music and the sounds come to about 4.5 MB. Most of the world is built by code when a race starts.
- **Online without a game server.** Players' browsers talk to each other directly. You steer your own auto on your own computer, so your controls never wait for the network.
- **Tested like software.** 67 automatic tests play every race with pretend drivers, check that every goal can be reached, and run online races over a slow line that loses messages.
- **Polite to slow computers.** The game measures itself and lowers the picture quality before it starts to stutter.

The longer story is in **[How it works](docs/how-it-works.md)**. What changed and when is in the **[changelog](CHANGELOG.md)**.

## About this repository

This is the game's public home: this page, the documents and, on the [`gh-pages`](https://github.com/slazyverse/rickshaw-rumble/tree/gh-pages) branch, the finished version that you play. The source code is private.

Found a bug or have an idea? [Open an issue](https://github.com/slazyverse/rickshaw-rumble/issues/new/choose).

## Licence and credits

© 2026 Slazyverse. **All rights reserved.** You're welcome to play, link to and stream the game. Copying it to another site, changing it or selling it is not allowed; the [licence](LICENSE) has the details.

The game stands on good work by other people: three.js, Microsoft Rocketbox, the Poki Networking Library, Freesound recordists and a photo by Abhyuday Majhi. Everyone is named in [NOTICE.md](NOTICE.md). It was made by Slazyverse with the help of Claude, an AI assistant.

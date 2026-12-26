# How it works

How a race with 19 places, real engine recordings and online rooms fits in about 4.5 MB of browser game.

## One set of rules, no graphics

The race itself (steering, stealing, boosts, police, bosses, passengers) knows nothing about pictures or sound. It moves in fixed steps of 1/60 second, and its randomness comes from a seed, so the same seed and the same driving always give the same race. Four features come out of that one decision:

- **Tests** can play thousands of seconds of racing in moments, without a screen.
- **The daily race** is the same for everybody without a server.
- **A challenge to a friend** fits in a link, because the link only needs the seed and what the player did.
- **Online play** can be tested by racing several pretend computers inside one test.

## Places built from code

A place is a short description: the shape of the road, the light, the weather, and what stands beside it. Streets, shops, hills, traffic and autos are built from it when the race loads, so a new place costs a few kilobytes instead of a few megabytes. The people are the exception. They're real 3D models, reduced and packed for the web.

## Racing friends without a game server

```mermaid
flowchart LR
  A["Room maker<br>drives own auto<br>+ referee"] <-- "directly, browser to browser" --> B["Friend<br>drives own auto"]
  A <--> C["Friend<br>drives own auto"]
  S(["Signalling service<br>only introduces them"]) -.-> A
  S -.-> B
  S -.-> C
```

- **Your own auto is always local.** Your computer decides where you are, so steering never waits for the network.
- **One player is the referee.** The room maker's computer settles what must have one answer: who got the passenger, who took the gift, who finished first.
- **Everyone else is predicted.** Between messages, each computer moves the other autos along the road at their last known speed and corrects small errors gently.
- **Lost connections are covered.** If a friend goes quiet for a few seconds, the computer takes the wheel. When they come back, they get it back.

There's no chat. Names are limited to 12 characters and filtered.

## Keeping it smooth

The game measures how long each picture takes. If the computer falls behind, it gives up some sharpness, then the glow effects, then far-away detail. If that doesn't help, the screen itself is the limit, and the good picture comes back.

## What is tested

67 automatic tests cover the rules of the race and the career, including damaged save files. Pretend drivers of different skill play every story race to check that no goal is impossible. Online races are run over a line that is slow and loses messages, and the computers must still agree on the result.

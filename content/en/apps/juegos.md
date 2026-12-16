---
title: The games
description: Chess, Cuarenta, Cards, Sudoku, Offroad, Critters, Diamonds, Trivia and GridGame — what each one is and how it plays.
---

# The games

They all open in the browser, can be [installed](/en/empezar/instalar-apps/), work
offline (the single-player ones) and **ask for no account**. Your progress lives on
your device.

## Two players or more

### Chess

[`chess.dotrino.com`](https://chess.dotrino.com/) · repo
[`dotrino-chess`](https://github.com/imdotrino/dotrino-chess)

Chess online. Create a **public** game (anyone sees it in the lobby and joins) or a
**private** one (you pass the link to whoever you want) and play in real time.

### Cuarenta

[`cuarenta.dotrino.com`](https://cuarenta.dotrino.com/) · repo
[`dotrino-cuarenta`](https://github.com/imdotrino/dotrino-cuarenta)

Ecuador's traditional card game, for **2 or 4 players**, with the rules everybody
grew up with.

### Cards

[`cards.dotrino.com`](https://cards.dotrino.com/) · repo
[`dotrino-cards`](https://github.com/imdotrino/dotrino-cards)

Card games whose **rules you write**: which cards there are, where they go, how a turn
works and what each card does. It comes with three to start: **Monsters** (spend your
energy on creatures and attack the rival hero), **Crazy Eights** and **Cuarenta**.

- **Play**: pick the game and how many players. It's played on one device, passed from
  hand to hand; if the game has cards in hand, the screen is covered between turns and
  each player taps "Show my hand" on their turn. Tap a card to play it, or pick the
  action below and then the cards.
- **Change the rules**: "Copy and edit" opens the rules in an editor that tells you right
  away if something can't be played. "Try it" plays it without saving.
- **Ask an AI**: "Copy instructions for an AI" copies the format explanation with an
  example. Paste it into the AI you use, describe the game you want and paste its answer
  into the editor. Cards doesn't talk to any AI.
- **Your games** are kept in your storage, with your profile, and reach your other devices.

### GridGame

[`gridgame.dotrino.com`](https://gridgame.dotrino.com/) · repo
[`dotrino-gridgame`](https://github.com/imdotrino/dotrino-gridgame)

**In development.** A cooperative world on a grid: each player builds their own
surroundings and explores an endless world with programmable props, characters and
enemies.

#### Your TikTok live in the game

If you stream on TikTok, you can see your live's chat and gifts inside GridGame, and
the people playing with you can link their TikTok account to their Dotrino profile.

You need a program running on your computer while you stream,
[`dotrino-tiktok-live`](https://github.com/imdotrino/dotrino-tiktok-live), paired with
your account like any other device:

```sh
npm ci
node bin/cli.js enroll '<invite from your vault>'
node bin/cli.js serve --user <your TikTok username>
```

- **You** open GridGame with the same account and see the chat and gifts in a panel.
  People with a linked TikTok are marked.
- **People playing with you** see "Link my TikTok". They get a code, type it in your
  live's chat and they are linked. "Remove the link" undoes it whenever they want.
- **Which TikTok account is which profile** is kept only by that program, encrypted on
  your computer. The person's profile shows "verified on TikTok", without their TikTok
  username.
- TikTok has no official way to read a live. The program uses a library that reads
  what the TikTok website reads, and the connection is signed by an outside service
  (Euler Stream), which sees which live you connect to. If TikTok changes something,
  it can stop working.

## Single player

### Sudoku

[`sudoku.dotrino.com`](https://sudoku.dotrino.com/) · repo
[`dotrino-sudoku`](https://github.com/imdotrino/dotrino-sudoku)

Sudoku with a **level adventure**: a map with branching paths and **bosses** that
open with **stars** (1 to 3 per level depending on how you solve it). Four
difficulties, a **daily challenge**, pencil notes, undo and a timer.

Every level is the **same for everyone**, so if you share one your friend plays
exactly that challenge — and sharing earns you **a hint** to spend.

### Offroad

[`offroad.dotrino.com`](https://offroad.dotrino.com/) · repo
[`dotrino-offroad`](https://github.com/imdotrino/dotrino-offroad)

**Off-road truck** racing with the whole track on screen, seen at an angle. You
race three computer-driven trucks on wide tracks with **ramps** that send you flying
a good distance, **rocks** to drive around, mounds, hills and mud that slows you down. **Nitros** and money bags
show up on the track: first truck there takes them. Trucks bump into each other and
bounce off.

- **Controls**: on a phone you get a **steering wheel** (the further from the centre
  you put your finger, the harder it turns) and two big buttons: the gas pedal
  and nitro. On a keyboard, `←` `→` to steer, `↑` for gas, `↓` to brake and the
  space bar for nitro. A gamepad works too. The track looks bigger with the phone
  held sideways.
- **Garage**: prize money from each race upgrades your tires, shocks, acceleration
  and top speed, with no cap (each level costs more), and buys more nitros. Upgrades
  also show in how the truck moves: better shocks bounce less on landing and better
  tires lean less in corners.
- **Map**: 24 races across four regions (desert, forest, snow and volcano), with
  branching paths and a **boss** at the end of each. A win gives 3 stars, second
  place 2 and third 1; finishing fourth does not count. Stars open bosses and
  regions.

- **Endless**: a button on the map that builds a new track every round. Rivals
  improve faster than your garage: a podium moves you up a round and fourth place
  sends you back to the first (your best round is kept). It pays a prize that grows
  with the round, but no stars.

Every race is the **same for everyone**: share one and your friend drives that same
track, and sharing gives you **3 nitros** (once per race).

### Critters

[`critters.dotrino.com`](https://critters.dotrino.com/) · repo
[`dotrino-critters`](https://github.com/imdotrino/dotrino-critters)

Collectible monsters that fight on their own. You build the lineup, give each
critter its role (attack, defence or support) and who to target first; the battle
resolves itself. Strategy wins, not reflexes. You can **fuse** critters to evolve,
reinforce or devolve them, and the campaign never ends.

### Diamonds

[`diamonds.dotrino.com`](https://diamonds.dotrino.com/) · repo
[`dotrino-diamonds`](https://github.com/imdotrino/dotrino-diamonds)

A matching game: swap neighbouring gems to line up three or more of the same
colour and chain cascading combos. Simple, for a spare minute.

### Trivia

[`trivia.dotrino.com`](https://trivia.dotrino.com/) · repo
[`dotrino-trivia`](https://github.com/imdotrino/dotrino-trivia)

Trivia **you build**. Paste your questions as a `JSON` file (the app comes with a
ready-made prompt if you would rather have an AI write them), pick one colour that
derives the whole palette, add your logo and background, and publish a clean link
for people to play. There is a scored quiz mode, true/false and flashcards.

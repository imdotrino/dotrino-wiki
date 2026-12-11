---
title: Terminal — your computer from your phone
description: Open a console on your own machine from another device's browser, end-to-end encrypted.
---

# Terminal — your computer from your phone

[`terminal.dotrino.com`](https://terminal.dotrino.com/) · repo
[`dotrino-terminal`](https://github.com/imdotrino/dotrino-terminal)

Terminal opens a console **on your own computer** from another device's browser:
your phone, a tablet, the laptop in the living room.

**Only** a device you have linked gets in, and everything typed travels end-to-end
encrypted.

## Install

On the computer you want to reach (Linux or macOS):

```
curl -fsSL https://install.dotrino.com/install.sh | sh -s -- @dotrino/terminal-agent
```

It asks for no admin rights and, if you have no Node, it brings it. When it finishes,
open a new terminal and start the agent with `dotrino-terminal-agent`. What else this
command does: [the Dotrino installer](/en/herramientas/instalar/).

**On Windows**, with [Node](https://nodejs.org/) installed, in PowerShell:

The `@dotrino/*` packages are not on npmjs: they come from Dotrino's registry. Tell npm once per machine:

```bash
npm config set @dotrino:registry https://dotrino-deps.s3.amazonaws.com/npm/
```

```
npm install -g @dotrino/terminal-agent
dotrino-terminal-agent
```

If PowerShell says "running scripts is disabled on this system", use `dotrino-terminal.cmd`
and `dotrino-terminal-agent.cmd`, which are the same commands.

The consoles you open from another device run **PowerShell**. On Windows there is the agent,
not the desktop app.

## What you need

1. [The vault](/en/vault/instalacion/) installed on one of your computers. It does not
   have to be the one you want to reach.
2. The agent running on the computer you want to reach: `dotrino-terminal-agent`
   (the command above left it there). If you already have Node, it works the same
   without installing anything: `npx @dotrino/terminal-agent`.

   The first time it asks you to **link** it to your vault: on the vault's computer run
   `dotrino-vault pair`, paste the invitation into the agent and approve the code it
   shows with `dotrino-vault approve <code>`. You only do this once.

3. The device you are connecting from, [linked to your vault](/en/vault/emparejar/).

## Getting in

Open [`terminal.dotrino.com/consoles`](https://terminal.dotrino.com/consoles) on the other device. Your computers with the agent
**running** show up in the list on their own, with the name you gave them when you
approved them: pick one and you are in.

If it does not show up, the agent is most likely not running. A computer that is off
stays out of the list until its agent starts again.

## Starting by itself at boot

Out of the box, the agent starts the first time you open a window on that computer. To have
it start by itself, with nobody sitting at it:

```bash
dotrino-terminal service install
```

- **Linux:** it becomes a service of your user, with no administrator password. It starts when
  the machine boots. If the system does not allow that without an administrator, it starts
  when you log in, and the command tells you what to run to change it.
- **macOS:** it starts when you log in.
- **Windows:** it starts when you log in, with no window and no admin password.
- With several profiles, each has its own: `dotrino-terminal service install --name work`.
- An agent that is already running is left alone, so your consoles stay open: the service
  takes over when it ends or at the next start.
- `dotrino-terminal service status` says whether it is installed and running.
- `dotrino-terminal service uninstall` removes it. It stops the agent, so its consoles close;
  if any is open, it asks first. The profile and its link are untouched.
- If you switch Node versions, run `service install` again.

## Closing the browser does not close the console

Whatever you leave running keeps running: if you reload, close the browser or lose the
connection, the console stays alive on your computer. When you come back, the tabs reopen
on their own (if you only reloaded), or the app offers to **resume** the consoles that are
still open, from this device or another one. You see them exactly as they were.

To really close a console, press the **×** on its tab. If the agent restarts, the consoles
are lost.

## Attaching an image

To show a photo or a screenshot to whatever runs in the console, press the image button (top
right of the console) and pick one. You can also paste it or drag it onto the console.
In the phone apps it is the **Image** key, in the row of keys above the keyboard. On Android
the keyboard's own image button works too (its clipboard, a GIF).

The image is sent encrypted to your computer, saved there, and its location is typed into the
console, ready to use (Claude Code shows it as `[Image #1]`). Large photos are reduced before they leave the device. On your computer
they are removed on their own after 7 days.

If the computer runs an earlier version of the terminal, the app tells you it needs updating.

## Your computer's windows

Dotrino Terminal is also the terminal of the computer itself (Linux and macOS): every window
you open there can be picked up from here. How to install the app, profiles and how to enroll
one: [Terminal on your computer](/en/herramientas/terminal-escritorio/). In the list, those
consoles show up as "window open on the machine".

## More than one agent on the same computer

Each agent has a **name** and its own link. If you give it none it is called
`default`, which is the usual case. To run another one on the same computer, give it
its own name; it is linked once and shows up separately in the list:

```
npx @dotrino/terminal-agent --name home
npx @dotrino/terminal-agent list      # the ones on this computer
```

Starting the same agent twice is not allowed: the second one stops and tells you.

Links are stored in `~/.dotrino/agent/terminal-agent/<name>/`. That folder holds the
computer's key: look after it like an SSH key.

## Setting a code on a computer

By default, any device of your account opens consoles on your computer. If you also want
a code to be typed (a PIN or a password), you set it **on the computer itself**:

```bash
dotrino-terminal lock            # set or change it
dotrino-terminal lock --off      # remove it
dotrino-terminal lock --status   # say whether there is one
```

In the desktop app it is in the **Profile** menu: *Set or change the code…* and *Remove
the code*. With several profiles, add `--name <name>`.

- The code belongs to the profile: all its consoles share it.
- Only your other devices are asked (the phone, the browser). The computer's own windows
  are not.
- It applies right away, with nothing to restart.
- The phone and the browser remember it while they stay open; closing them forgets it.
- After three failures in a row you have to wait, longer each time. That brake belongs to
  that computer and nothing else.
- And if the same device fails three times in a row, **your vault tells the devices that
  approve** (the phone, the browser with notices): they see who it was and choose **Block**
  or **Ignore**. Blocked, that device stops getting into your vault and your computers until
  you unblock it on the vault (`dotrino-vault unblock <ID>`) or from its admin console. It is
  not removed from the account: it is just kept out.
- After five wrong tries in a row you have to wait, longer each time.

It needs version 0.19.0 of the agent (`npm install -g @dotrino/terminal-agent`) and 0.8.9
of the app or the web.

## The other path: this device is the vault

If you have no vault installed yet, the computer itself can act as the vault for
this: the app shows a **QR code and a pairing code** that you confirm from the
other device. It is the same pattern as everywhere in the ecosystem —
[the device fills the role when there is no dedicated piece](/en/empezar/identidad/)—
and an installed vault only adds staying available with the app closed.

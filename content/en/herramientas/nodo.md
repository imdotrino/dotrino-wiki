---
title: The node — help the Dotrino network from your computer
description: A program that passes messages between devices that cannot reach each other directly, so they don't have to go around through the server.
---

# The node

Repo `dotrino-node`.

When two devices cannot talk directly, what they send goes around through Dotrino's server. The
node is a program you run on your computer so those messages go through it instead.

- **It cannot read what passes through.** Each message is encrypted for whoever receives it.
- **It cannot pretend to be anyone.** The sender signs each message, and the receiver checks it.
- **It is not part of your account.** The node has its own key, stored encrypted in its folder.

## Running it

You need Node 22 or newer.

```sh
npm i -g --@dotrino:registry=https://dotrino-deps.s3.amazonaws.com/npm/ @dotrino/node
dotrino-node serve    # keeps it running
dotrino-node claim    # with the node running: the link to say "this node is mine"
```

Open that link with your account and press the button that says the node is yours. Apps only use a
node that has an account.

## It updates itself

On Linux, the node looks once a day for a new version, checks that Dotrino signed it, tries it on the
side and installs it. It restarts to run it when nothing is passing through; for that, something has
to start it again, such as a service of your user.

- `dotrino-node info` tells you which version is running and whether there is a new one.
- `dotrino-node update --approval on` makes it wait for your permission, which you give with
  `dotrino-node update --now`.
- On Windows it does not install itself yet: it tells you, and you repeat the first command above.

## Status

It is just starting. The node already runs and passes messages, and apps find it on their own. If
a node stops delivering, apps stop using it and send through the server. A window to set it up
comes later.

<p align="center">
  <img src="assets/banner.svg" alt="EdgeCord: Discord by touch on the CORSAIR XENEON EDGE, an unofficial companion" width="100%">
</p>

# EdgeCord

**EdgeCord** turns the **CORSAIR XENEON EDGE** touchscreen into a Discord panel: your voice channel, who is speaking,
mute / deafen, channels, chat, DMs, soundboard and notifications, all by touch, while your game keeps the focus.

It is an **Edge** for [Raidtech Edge](https://github.com/raidoudou/raidtech-edge), the free touch hub for the Xeneon
Edge, installed in one tap from its **Store**.

> EdgeCord is an unofficial companion, **not affiliated with, endorsed or sponsored by Discord Inc.** It only talks to
> the Discord app on your PC through Discord's official local RPC, with a Discord application you create yourself:
> **no token grabbing, no self-bot**.

<p align="center">
  <img src="assets/edgecord-demo.gif" alt="EdgeCord on the Xeneon Edge: a voice call with who is speaking, a friend muted then heard again by holding their picture, a volume profile, a favorite sound, the favorite friends with an alert when one comes to voice, notifications cleared from the bell, then the Edge Island on the home screen with a favorite channel someone opened, an incoming call and a DM opened from it" width="100%">
</p>

<p align="center"><sub>Demo with made-up people and messages. <a href="assets/edgecord-demo.mp4">Full-size video (2560 × 720)</a></sub></p>

## What it does

- **Voice**: your voice channel, who is speaking, mute / deafen (hold Mic to talk), hang up, per-person volume; **hold someone's picture** to mute them for you, hold again to hear them
- **Volume profiles**: everyone's volume saved under a name (Game, Evening…), put back with one tap, also for those who join later
- **Favorite friends**: see where they are in voice and join them; an **alert** when one comes to voice on any server you share, or when someone opens one of your favorite channels
- **Channels**: favorite and recent voice channels, every server with who is inside, join with one tap
- **Chat**: voice channel chat or any text channel, formatting, spoilers, images, GIFs, replies, reactions, send messages and your own quick replies; hide it to give the call the whole width
- **Direct messages** and group DMs, **incoming calls** (answer / decline), mention and DM **notifications** you can clear one conversation at a time or all at once
- **Soundboard**, with your favorite sounds one tap away under the main keys; camera, screen share, microphone / output device, noise suppression, echo cancellation
- **Streamer mode** (hides messages and private names), themes, adjustable size for the touchscreen

### Edge Island

While another Edge is on screen, EdgeCord lives in a small black pill at the top of the Xeneon, like a phone's dynamic
island. It drops in from the top edge, morphs like a liquid drop and slips back when there is nothing to show.
Raidtech Edge Hub draws it with the other Edges' islands (0.16.0 or later): it never covers a button or text, an
incoming call goes first, and the control panel's **Edge Islands** card sets its place, its animations and whether it
shows. Next to other islands it goes compact: who is speaking, the time in the call and the mic.

| When | The island shows |
|---|---|
| You are in a voice channel | The faces of the people in the call, a green ripple around whoever speaks, how long you have been in the call, a mic key and hang up |
| A call comes in | The caller, a ringing phone, Answer / Decline, a green light running around the edge |
| A DM or a mention arrives | The sender and the start of the message for a few seconds; tap it to read the conversation |
| A favorite friend is in voice, or a favorite channel opens | Who and where, for 10 seconds, with a Join key |
| Someone joins or leaves | Their face for a moment: "joined" with a green shock wave, "left" fading to grey |

## Install

1. Install **[Raidtech Edge Hub](https://github.com/raidoudou/raidtech-edge/releases/latest)** on your PC (Windows 10
   or 11, no iCUE needed) and the Discord desktop app.
2. On the Xeneon, open the **Store**, pick **EdgeCord**, tap **Install**.
3. Follow the [Discord setup](https://github.com/raidoudou/raidtech-edge/blob/main/docs/DISCORD.md) (5 minutes, once).

Updates come through the Store. EdgeCord was called **Discord** in the Store before 1.1.0: if you had it, it updates
in place and keeps your settings.

## Logo

<p>
  <img src="assets/logo.svg" width="96" alt="EdgeCord logo in color">
  &nbsp;
  <img src="assets/logo-small.svg" width="96" alt="EdgeCord logo, small sizes">
</p>

Your voice channel: you in the middle, in the green ring of whoever speaks, your friends on each side, your voice
under you. In color in the Edges app and the Store; in one color (`assets/logo-mono.svg`, `currentColor`) in the
dock and on the home screen. Under 24 px, only you and the ring are kept (`logo-small.svg`, `logo-mono-small.svg`).

## Source code

EdgeCord is built from the [Raidtech Edge repository](https://github.com/raidoudou/raidtech-edge)
([`modules/discord`](https://github.com/raidoudou/raidtech-edge/tree/main/modules/discord), with the shared code in
`apps/hub/src/modules/discord` and `apps/widget/src/modules/discord`), because it shares the hub's packages. The files
the Store installs are in the [catalogue](https://github.com/raidoudou/raidtech-edge-modules/tree/main/modules/discord),
each one checked against its SHA-256 before it is installed.

Bugs and ideas: [issues](https://github.com/raidoudou/edgecord/issues). Changes: [CHANGELOG](CHANGELOG.md).

## License

[MIT](LICENSE). Discord is a trademark of Discord Inc. CORSAIR and XENEON are trademarks of CORSAIR. EdgeCord is not
affiliated with either.

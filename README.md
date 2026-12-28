# Elytra Pitch (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Elytra Pitch in the game](./docs/cover.webp)

![hidden](./docs/hidden.webp)

![sky](./docs/sky.webp)
<!-- /pictures -->

A flight HUD for elytra that shows your pitch, with pitch lock and snap keys, for Minecraft
`26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Client only: install it on the
client, it works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [kennethsible/elytrapitch](https://github.com/kennethsible/elytrapitch) (branch `main`, commit
> `fb39654e9791e5466a529627b0172717daad30e2`, MIT). It is not made by, endorsed by, or affiliated
> with the upstream author or Mojang Studios. It was written new in Blood after the behaviour of
> the upstream mod.

## Use

While you glide, the HUD shows your pitch. Brackets like `[ 40° ]` mean you are within 5 degrees of
the best angle to climb (-40) or to dive (40).

| Key | Does | Default |
|---|---|---|
| Toggle Flight HUD | Shows or hides the HUD | `H` |
| Toggle Pitch Lock | Holds your pitch while you glide | not set |
| Snap to Ascend, Descend, Glide | Turns you to -40, 40 or 0 degrees | not set |

Behind the mod's config button you can set, for first and third person each: position, colour,
shadow, delimiter, and whether to show yaw, height above sea level, speed, direction, durability
and the elytra itself. Also the three angles, the width of the best angle, and the warning for low
durability.

Some servers count pitch lock as an aid that plays for you. Ask before you use it there.

## Differences to know

- Only an elytra in the chest slot is read. There are no Trinkets or Accessories slots.
- The HUD is not drawn while an inventory or container is open.
- The angle settings go from -90 to 90.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Better than the original

- **You can read the messages.** With a nearly broken elytra the original writes its warning over
  "Flight Pitch Locked" in the next frame. Here the warning waits two seconds.
- **The right yaw at every angle.** The original shows 180 when you face exactly 0, and 0 when you
  face exactly 180.
- **A new world starts clean.** A lock does not carry the pitch of your last flight into a flight
  after you left the world.
- **Messages can be translated.** The original's are fixed English text.

## Install

In the Marrow launcher, or `marrow add elytrapitch`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/elytrapitch.json`](./tests/e2e/elytrapitch.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- From the original mod, text: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).

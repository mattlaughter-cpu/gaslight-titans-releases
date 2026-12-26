# Gaslight Titans

*Formerly Ironfall II.*

A 5v5 steampunk mech MOBA made in Unity 6. Three lanes cross a city that runs on steam, a shallow river winds from corner to corner through a clockwork jungle, and 40 mechs fight over it. You play one of them, with nine bots.

NUKE, the rocketeer with a map-crossing ICBM, PRISM, the laser gunslinger, WARDEN, the shield bearer, WIDOW, the oxide spider, TILT, a hovering pinball machine, APACHE, a gunship two players can share, THROTTLE, a steam three-wheeler, TREADNOUGHT, a battleship on tracks, BARON, a bomber airship, KRAKEN, a haunted diving bell, and MAESTRO, a walking pipe organ, are new to this game.

It follows on from [Ironfall](https://github.com/mattlaughter-cpu/ironfall), a separate game made in Godot, and was called Ironfall II until it was renamed. The two share their mechs, abilities, items and rules.

![The title screen](docs/title.jpg)

| | |
|---|---|
| ![Aiming the cluster bomb](docs/aim.jpg) | ![The upgrade tree](docs/shop.jpg) |

## Play it

Download from the [latest release](https://github.com/mattlaughter-cpu/gaslight-titans-releases/releases/latest).

- **Windows:** unzip `GaslightTitans-Windows.zip` and run `GaslightTitans.exe`. If SmartScreen appears, click More info, then Run anyway.
- **Linux (x86_64):** `tar xzf GaslightTitans-Linux.tar.gz`, then run `GaslightTitans/GaslightTitans.x86_64`.
- **macOS:** unzip `GaslightTitans-macOS.zip`, then right-click the app and choose Open the first time, because it is not notarized. If macOS calls it damaged, run `xattr -cr "Gaslight Titans.app"`.

Only the Linux build has been played. The Windows and macOS builds come from the same project but are untested.

## Play with friends

One player hosts and the others join. Everyone needs the same version.

Two of you can crew one APACHE: both pick it in the lobby, and the Seat button chooses who is pilot and who is gunner. The pilot flies, attacks and shops; the gunner aims Q, W and R, and steers the missile with the mouse. Either can call the barrel roll. If one leaves, the other gets both seats.

1. The host opens **Play online** on the title screen, presses **Host**, and gives the others the address shown there.
2. Friends open **Play online**, type that address and press **Join**. Pick mechs with the arrows.
3. The host chooses **Co-op** (up to 5 on one side) or **Versus** (friends split over both sides), then **Start match**. Bots fill the empty seats.

- **Same network:** use the host's local address. The host's firewall must allow UDP port 7777; on Linux with ufw that is `sudo ufw allow 7777/udp`.
- **Over the internet:** the host's router must also forward UDP 7777 to the host's PC. If it forwards a different port, friends type `address:port`.
- If a friend drops out, a bot takes over that mech. Rejoining a running match is not possible, and if the host leaves the match ends.

## Enemy bots

Normal, Hard or Impossible: the three buttons under the mech details, or the host's lobby online. Hard plays better by the same rules as you; Impossible also earns faster and hits 10% harder.

## Controls

| Key | What it does |
|---|---|
| Right-click | Move, or attack an enemy |
| Q W E R | Hold to aim, release to fire |
| Ctrl + Q W E R, or the + buttons | Rank up an ability |
| A, then click | Attack-move |
| S | Stop |
| Shift + right-click an enemy | Leave it alone, or stop leaving it alone |
| 1 2 3 | Repair kit, energy tonic, draught |
| 4, then click | Place a watch-lantern |
| F | Break an enemy lantern |
| B | Recall to base |
| P, or click the workshop | Buy parts |
| Tab | Scoreboard |
| Y / Space | Free the camera / centre it |

## Buying parts

The workshop stands beside your spawn pad. Pick a part family to see its tree, tier I to III, with lines showing what each part becomes. Click a part to inspect it, double-click or right-click to buy it. Owning the previous tier takes its price off the next. Click a fitted part along the bottom to sell it for 60%.

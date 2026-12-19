# Space & the Moon

The moon is Vincere's late-game frontier. Getting there takes a mid-season factory, and it's the only place to get **Helium-3**, the fuel for the most powerful machine in the game. Expect most factions to reach it around the middle of a season.

> The moon is small: about 2,500 by 2,500 blocks of grey craters, dark plains and a flat landing zone at 0, 0. The sky is black and full of stars, the sun never sets, and the Earth hangs in the sky above you.

## What you need

| Item | What it's for | Where it comes from |
| --- | --- | --- |
| Rocket Pad | Launches rockets | Industry machine (era 4) |
| Rocket | One trip up to the moon | Advanced Machine Table |
| Hydrogen | Rocket fuel | Electrolyser (water + power) |
| Space Suit (4 pieces) | Lets you breathe outside | Advanced Machine Table |
| Oxygen Tanks | Refill the suit | Electrolyser fills empty tanks |
| Canned food | The only food you can eat in space | Provisions |

The space machines are unlocked like other Industry machines: Electrolyser, Oxygen Generator, Rocket Pad, Helium-3 Drill, Fusion Reactor and ASAT Launcher.

## Getting there

1. **Make hydrogen.** An Electrolyser splits piped-in water, using power, into hydrogen and oxygen. It also fills Empty Oxygen Tanks.
2. **Fuel the pad.** Pipe hydrogen into a Rocket Pad, or right-click it holding hydrogen canisters. A pad holds exactly one launch: **3,000 mB** on Earth, **2,000 mB** on the moon.
3. **Suit up.** Wear all four pieces of the Space Suit and carry a few Oxygen Tanks and some canned food.
4. **Open the pad.** Right-click the pad with a Rocket in your inventory. Pick a destination, then press **Launch**.
5. **Board.** You get in when you press Launch. Up to 3 others can join by right-clicking the rocket during the 10 second countdown. Sneak to get out before liftoff.
6. **Fly.** You watch the liftoff from outside, then ride the rocket down to land on the other side.

### Destinations

- **The Landing Zone**: the flat area around 0, 0 on the moon.
- **Your own spot**: click *Pick a landing spot* and type an X and Z. You can't land inside another faction's claim or on a deposit someone else holds.
- **Your pads**: any Rocket Pad your faction has opened once becomes a landing spot, on the moon and back on Earth.
- **Home**: from the moon you can fly back to the pad you left from, any of your faction's pads, or world spawn.

Going up costs a Rocket and 3,000 mB of hydrogen. Coming home costs **2,000 mB of hydrogen** and no Rocket, so build a pad on the moon and keep it fuelled, or bring the hydrogen with you.

### Parked rockets

A landed rocket stays parked for 30 minutes. Hit it 5 times to take it down sooner.

> If you log out mid-flight, you log back in at your destination. If the server restarts during a flight, everyone aboard is put down at their destination.

## Living on the moon

### Gravity

Gravity is about a third of Earth's. Jumps carry you about 2.4 blocks high, falls are slow, and fall damage is much lower.

### Oxygen

Outside you need **all four pieces** of the Space Suit. The suit holds 10 minutes of air, shown on a bossbar.

- **Oxygen Tanks** add 5 minutes. Right-click one to use it. Below 30 seconds the suit takes a tank from your inventory by itself and gives you back the empty one.
- **Oxygen Generators** make a bubble of breathable air (12 blocks across from the machine) while they run. Inside, you don't need a suit and your suit tops up. A faint blue ring marks the bubble's edge. Build one in every base.
- **With no air** you take a heart of damage every second.

> Refill empty tanks at an Electrolyser back home, or at one on the moon.

### Food

Only **canned food** can be eaten in space. Normal food, raw or cooked, is refused. Medicine, potions and milk still work.

### The rules up there

- **No teleporting** to, from or around the moon: `/f home`, `/f warp`, `/home`, `/sethome`, `/spawn`, `/rtp`, `/tpa` and similar are all blocked. Ender pearls still work. Rockets are the only way up or down.
- **No portals** on the moon, and you can't set your spawn there. If you die on the moon you respawn on Earth.
- **Claims are capped at 32 chunks** of moon per faction. You can't claim on or near the Helium-3 deposit.

## Helium-3

Helium-3 is the strongest fuel in the game and the reason to go to the moon. One cell runs a **Fusion Reactor** at **12,000 W for 12 hours**. Fusion Reactors burn nothing else.

There are two ways to get it.

### The deposit (KOTH)

One Helium-3 deposit is active on the moon at a time. Its location is announced to the whole server, and on the moon it's marked by a glowing amethyst crystal inside a purple ring.

| Fights | Window | To win | Prize |
| --- | --- | --- | --- |
| Mon 19:00, Thu 19:00, Sat 15:00 | 20 minutes | Hold the zone 5 minutes | 8 hours of drilling, 6 cells |

Times are Pacific. You get warnings 60, 15 and 5 minutes before each fight.

1. When the window opens, get your faction into the zone (20 blocks across from the crystal).
2. The faction alone in the zone builds up time. If two factions are inside, it's **contested** and nobody gains.
3. Hold it for 5 minutes in total and you win straight away. Otherwise, whoever held it longest (at least a minute) wins when the window closes.
4. The winners get **drilling rights for 8 hours**. The zone works like their claim: nobody else can build, break or use anything in it.
5. Place a **Helium-3 Drill** in the zone and power it. It drills up to **6 cells** that round.

After **4 rounds** the deposit is used up. A new one appears somewhere else on the moon a day later. The first fight for a new deposit is always at least 20 hours after it's announced, so everyone gets a chance to prepare.

> Between rounds nobody can build in the zone, not even the last winners.

### Meteors

About every 3 days a meteor falls somewhere on Earth, never near claims. You get 5 minutes' warning with a rough location (within about 60 blocks). It leaves a crater with a meteorite at the bottom. Dig it out for **1 Helium-3 Cell and 3 Lunar Alloy Scrap**. First come, first served.

## Satellites

Satellites help your faction back on Earth. Craft one, then launch it from a Rocket Pad: open the pad holding the satellite and click **Launch satellite**. It uses a Rocket and a launch's worth of fuel, and flies unmanned.

| Satellite | While it's up |
| --- | --- |
| Radar Relay | Your faction's radars see **50%** further |
| GPS | Your faction's missiles fly **30%** further |
| Weather | Storm warnings when one heads your way, and `/orbit forecast` |
| Navigation | Your rocket launches use **25%** less fuel |

- Each faction can have one of each kind in orbit.
- A satellite has fuel for **7 days** and **3 health**. Launching the same kind again refuels and repairs it.
- `/orbit satellites` lists yours.

### Shooting them down

An **ASAT Launcher** shoots down other factions' satellites. Load it by right-clicking it holding ASAT Missiles (it holds 4). Right-click it to see every enemy satellite and when it next passes over.

Satellites pass over any spot about every 40 minutes and stay overhead for 90 seconds. Fire during a pass. Each missile has a **65%** chance to hit, and 3 hits destroy a satellite. The owners are told when their satellite is hit.

## Lunar attachments

**Lunar Alloy Scrap** (from meteorites and the moon) makes six top-tier attachments. Each is a stronger version of a normal one, fits the same guns, and can't be used together with it. On the gun they show silver rings with a violet line.

| Attachment | Based on | What it does |
| --- | --- | --- |
| Lunar Compensator | Muzzle Compensator | +20% damage, 20% less recoil |
| Titanium Barrel | Extended Barrel | Faster bullets that fly further, +8% damage |
| Baffled Suppressor | Sound Suppressor | Quieter, no muzzle smoke, less vertical recoil |
| Thermal Sight | Holo Sight | While aiming, players and mobs up to 64 blocks away are outlined for you only |
| Rangefinder Sight | Red Dot Sight | While aiming, shows the distance to what you're aiming at |
| Featherweight Grip | Vertical Foregrip | 30% less recoil, and you move a little faster |

See [Attachments](#combat-attachments) for the normal ones.

## Bragging rights

- The first faction to land on the moon is announced to the whole server, and so is every faction's first landing.
- Plant a **banner** on the moon to plant your faction's flag. Everyone hears about it, and your faction's name floats above it. One flag per faction. If someone tears yours down, the whole server hears that too.

## Commands

| Command | What it does |
| --- | --- |
| `/orbit satellites` | Your faction's satellites, their health and fuel |
| `/orbit forecast` | Every active storm (needs a Weather satellite) |

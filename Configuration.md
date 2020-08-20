This page details the various configuration settings exposed by Purpur in the purpur.yml file.

If you are looking for details on biome specific settings, check out [biomes.yml](biomes).

If you want information on settings in paper.yml, spigot.yml, and bukkit.yml you should see their respective documentation pages.

* [Bukkit Configuration (bukkit.yml)](https://bukkit.gamepedia.com/Bukkit.yml)

* [Spigot Configuration (spigot.yml)](https://www.spigotmc.org/wiki/)

* [Paper Configuration (paper.yml)](https://paper.readthedocs.io/en/latest/server/configuration.html)

Last updated for Purpur #688

# Table of Contents

<details>
<summary>Global Settings</summary>

* [verbose](#verbose)
* [config-version](#config-version)  
* [allow-water-placement-in-the-end](#allow-water-placement-in-the-end)
* [dont-send-useless-entity-packets](#dont-send-useless-entity-packets)
* [use-alternate-keepalive](#use-alternate-keepalive)
* [fix-item-position-desync](#fix-item-position-desync)
* [tps-catchup](#tps-catchup)
* [server-mod-name](#server-mod-name)
* [lagging-threshold](#lagging-threshold)
* [messages](#messages)
    * [afk-broadcast-away](#afk-broadcast-away)
    * [afk-broadcast-back](#afk-broadcast-back)
    * [afk-tab-list-prefix](#afk-tab-list-prefix)
    * [ping-command-output](#ping-command-output)
    * [cannot-ride-mob](#cannot-ride-mob)
* [blocks](#blocks)
    * [barrel](#barrel)
        * six-rows
    * [ender_chest](#ender_chest)
        * six-rows
        * use-permissions-for-rows
* [timings](#timings)
    * [url](#url)
* [logger](#logger)
    * [suppress-ignored-advancement-warnings](#suppress-ignored-advancement-warnings)
    * [suppress-init-legacy-material-errors](#suppress-init-legacy-material-errors)
* [seed](#seed)
    * [end-spike](#end-spike)
    * [dungeon](#dungeon)

</details>

<details>
<summary>World Settings</summary>


<ul>
    <li>
<details>
<summary>blocks</summary>

* [turtle_egg](#turtle_egg)
* [dispenser](#dispenser)
* [respawn_anchor](#respawn_anchor)
* [sign](#sign)
* [lava](#lava)
* [bamboo](#bamboo)
* [bed](#bed)
* [farmland](#farmland)
* [spawner](#spawner)

</details>
    </li>
</ul>

<ul>
    <li>
<details>
<summary>mobs</summary>

* [ender_dragon](#ender_dragon)
* [cave_spider](#cave_spider)
* [endermite](#endermite)
* [iron_golem](#iron_golem)
* [trader_llama](#trader_llama)
* [illusioner](#illusioner)
* [mooshroom](#mooshroom)
* [polar_bear](#polar_bear)
* [vindicator](#vindicator)
* [zombie_horse](#zombie_horse)
* [wither_skeleton](#wither_skeleton)
* [zombie_villager](#zombie_villager)
* [wandering_trader](#wandering_trader)
* [silverfish](#silverfish)
* [zombified_piglin](#zombified_piglin)
* [snow_golem](#snow_golem)
* [skeleton_horse](#skeleton_horse)
* [phantom](#phantom)
* [chicken](#chicken)
* [creeper](#creeper)
* [donkey](#donkey)
* [cow](#cow)
* [enderman](#enderman)
* [evoker](#evoker)
* [drowned](#drowned)
* [pillager](#pillager)
* [fox](#fox)
* [giant](#giant)
* [hoglin](#hoglin)
* [squid](#squid)
* [cat](#cat)
* [villager](#villager)
* [mule](#mule)
* [wolf](#wolf)
* [zoglin](#zoglin)
* [ocelot](#ocelot)
* [shulker](#shulker)
* [horse](#horse)
* [piglin](#piglin)
* [skeleton](#skeleton)
* [stray](#stray)
* [panda](#panda)
* [strider](#strider)
* [rabbit](#rabbit)
* [husk](#husk)
* [spider](#spider)
* [sheep](#sheep)
* [llama](#llama)
* [ravager](#ravager)
* [pig](#pig)
* [witch](#witch)
* [zombie](#zombie)

<!-- 
* [bat](#bat)
* [bee](#bee)
* [blaze](#blaze)
* [cat](#cat)
* [cave_spider](#cave_spider)
* [chicken](#chicken)
* [cod](#cod)
* [cow](#cow)
* [creeper](#creeper)
* [dolphin](#dolphin)
* [donkey](#donkey)
* [drowned](#drowned)
* [elder_guardian](#elder_guardian)
* [ender_dragon](#ender_dragon)
* [enderman](#enderman)
* [endermite](#endermite)
* [evoker](#evoker)
* [fox](#fox)
* [ghast](#ghast)
* [giant](#giant)
* [guardian](#guardian)
* [husk](#husk)
* [horse](#horse)
* [illusioner](#illusioner)
* [iron_golem](#iron_golem)
* [llama](#llama)
* [trader_llama](#trader_llama)
* [magma_cube](#magma_cube)
* [mooshroom](#mooshroom)
* [mule](#mule)
* [ocelot](#ocelot)
* [panda](#panda)
* [parrot](#parrot)
* [phantom](#phantom)
* [pig](#pig)
* [pillager](#pillager)
* [polar_bear](#polar_bear)
* [pufferfish](#pufferfish)
* [rabbit](#rabbit)
* [ravager](#ravager)
* [salmon](#salmon)
* [sheep](#sheep)
* [shulker](#shulker)
* [silverfish](#silverfish)
* [skeleton](#skeleton)
* [skeleton_horse](#skeleton_horse)
* [slime](#slime)
* [snow_golem](#snow_golem)
* [spider](#spider)
* [squid](#squid)
* [stray](#stray)
* [tropical_fish](#tropical_fish)
* [turtle](#turtle)
* [vex](#vex)
* [villager](#villager)
* [vindicator](#vindicator)
* [wandering_trader](#wandering_trader)
* [witch](#witch)
* [wither](#wither)
* [wither_skeleton](#wither_skeleton)
* [wolf](#wolf)
* [zombie](#zombie)
* [zombie_horse](#zombie_horse)
* [zombie_pigman](#zombie_pigman)
* [zombie-villager](#zombie-villager) 
-->

</details>
    </li>
</ul>

<ul>
    <li>
<details>
<summary>gameplay-mechanics</summary>

* [use-better-mending](#use-better-mending)
* [disable-drops-on-cramming-death](#disable-drops-on-cramming-death)
* [teleport-if-outside-border](#teleport-if-outside-border)
* [totem-of-undying-works-in-inventory](#totem-of-undying-works-in-inventory)
* [entities-pick-up-loot-bypass-mob-griefing](#entities-pick-up-loot-bypass-mob-griefing)
* [fix-climbing-bypassing-cramming-rule](#fix-climbing-bypassing-cramming-rule)
* [milk-cures-bad-omen](#milk-cures-bad-omen)
* [save-projectiles-to-disk](#save-projectiles-to-disk)
* [trident-loyalty-void-return-height](#trident-loyalty-void-return-height)
* [void-damage-height](#void-damage-height)
* [entity-lifespan](#entity-lifespan)
* [silk-touch](#silk-touch)
* [boat](#boat)
* [armorstand](#armorstand)
* [player](#player)
* [controllable-minecarts](#controllable-minecarts)
* [item](#item)
* [elytra](#elytra)

</details>
    </li>
</ul>

</details>  

| ⚠️**Warning**⚠️ |
| ----------- |
| Configuration values change frequently at times. It is possible for the information here to be incomplete. If you cannot find what you’re looking for or think something may be wrong, Contact us through our [Discord](https://discord.gg/mtAAnkk) server. |


# Global Settings

Global settings affect all worlds on the server as well as the core server functionality itself.


## verbose

* **default**: false
* **description**: Sets whether the server should dump all configuration values to the server log on startup

## config-version

* **Do not change this for any reason!** This is used internally to help automatically update your config

## allow-water-placement-in-the-end

* **default**: true
* **description**: Allows the placement of water in the end.

## dont-send-useless-entity-packets

* **default**: false
* **description**: Skips sending relative move packets for entities that didn't really move

| ⚠️**Warning**⚠️ |
| ----------- |
| The `dont-send-useless-entity-packets` option is highly experimental! Only enable this if you are feeling brave. |


## use-alternate-keepalive

* **default**: false
* **description**: Uses a different approach to keepalive ping timeouts. Enabling this sends a keepalive packet once per second to a player, and only kicks for timeout if none of them were responded to in 30 seconds. Responding to any of them in any order will keep the player connected. AKA, it won't kick your players because 1 packet gets dropped somewhere along the lines

## fix-item-position-desync

* **default**: false
* **description**: Update item positions according to the rounding the client does

| ⚠️**Warning**⚠️ |
| ----------- |
| The `fix-item-position-desync` option is highly experimental! Only enable this if you are feeling brave |

## tps-catchup

* **default**: true
* **description**: Control tps catch-up

| 📝**Note** |
| ----------- |
| TPS catchup makes your server tick faster than 20 TPS after any period of time that below 20. This is an attempt at keeping the average TPS as close to 20 as possible, but does come with its own set of side effects |

## server-mod-name
* **default**: Purpur
* **description**: This modified the server name that shows up when a client is outdated or when someone opens the debug screen [F3]

## lagging-threshold
* **default**: 19.0
* **description**: Purpur keeps track of when it is lagging in order to have the ability to change behaviors accordingly. This value is that threshold when you want to consider the server to be lagging. Right now this is only used for mob.villager.brain-ticks setting

## messages

### afk-broadcast-away
* **default**: §e§o%s is now AFK
* **description**: This is the message that gets broadcasted when a user goes AFK (must have `player-idle-timeout` set greater than 0 & [kick-if-idle](#kick-if-idle) set as true)
### afk-broadcast-back
* **default**: §e§o%s is no longer AFK
* **description**: This is the message that gets broadcasted when a user is no longer AFK (must have `player-idle-timeout` set greater than 0 & [kick-if-idle](#kick-if-idle) set as true)
### afk-tab-list-prefix
* **default**: '[AFK] '
* **description**: The prefix that shows up on the playerlist behind someone's name when they're AFK
### ping-command-output
* **default**: §a%s's ping is %sms
* **description**: Output when `/ping <user>` is run.
### cannot-ride-mob
* **default**: §cYou cannot mount that mob
* **description**: Message that shows when someone tries to mount a mob they're not allowed to.

## blocks

###  barrel
* six-rows
    - **default**: false
    - **description**: Barrels should have 6 rows of inventory space

###  ender_chest
* six-rows
    - **default**: false
    - **description**: Ender chests should have 6 rows of inventory space
* use-permissions-for-rows
    - **default**: false
    - **description**: Use permission nodes to determine the number of rows. `six-rows` MUST be enabled for this to work.

<table>
    <thead>
        <tr>
            <th>📝Note</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Enderchest row permissions: 
                <ul>
                    <li style="list-style-type: none"><code> purpur.enderchest.rows.six </code></li>
                    <li style="list-style-type: none"><code> purpur.enderchest.rows.five </code></li>
                    <li style="list-style-type: none"><code> purpur.enderchest.rows.four </code></li>
                    <li style="list-style-type: none"><code> purpur.enderchest.rows.three </code></li>
                    <li style="list-style-type: none"><code> purpur.enderchest.rows.two </code></li>
                    <li style="list-style-type: none"><code> purpur.enderchest.rows.one </code></li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

## timings

### url
- **default**: "https://timings.pl3x.net"
- **description**: The server where timing reports are posted to. To use Aikar's timings server use "http://timings.aikar.co"

## logger

### suppress-init-legacy-material-errors
- **default**: false
- **description**: Suppress warnings about plugins initializing the legacy material api

### suppress-ignored-advancement-warnings
- **default**: false
- **description**: Suppress warnings about unknown attributes in console and logs

## seed

### end-spike
- **default**: -1
- **description**: The default value is `-1` for "use the world seed". anything not -1 will be a custom seed. it can accept any Integer value (-2147483648 to 2147483647)

### dungeon
- **default**: -1
- **description**: The default value is `-1` for "use the world seed". anything not -1 will be a custom seed. it can accept any Integer value (-2147483648 to 2147483647)

# World Settings

World settings are on a per-world basis. The child-node <code>default</code> is used for all worlds that do not have their own specific settings

## blocks

### turtle_egg
* break-from-exp-orbs
    - **default**: true
    - **description**: Allow exp orbs to damage/break turtle eggs

* break-from-items
    - **default**: true
    - **description**: Allow dropped items to damage/break turtle eggs

* break-from-minecarts
    - **default**: true
    - **description**: Allow minecarts to damage/break turtle eggs

### dispenser
* apply-cursed-to-armor-slots
    - **default**: true
    - **description**: Should dispensers apply armor to armor slots if enchanted with curse of binding

### respawn_anchor
* explode
    - **default**: true
    - **description**: Whether respawn anchors explode. Setting this to false just makes the respawn anchors blip out of existence

* explosion-power
    - **default**: 5.0
    - **description**: The blast radius of the explosion. (For comparison, TNT is 4.0 and charged creepers are 6.0)

* explosion-fire
    - **default**: true
    - **description**: Whether the explosion can cause fire or not

* explosion-effect
    - **default**: DESTROY
    - **description**: What to do with the blocks that are effected by the explosion. `DESTROY` will destroy the blocks (no item drops). `BREAK` will naturally break the blocks (items will drop). `NONE` will not break any blocks


### sign
* allow-colors
    - **default**: false
    - **description**: Allow players to use color codes on signs

* right-click-edit
    - **default**: false
    - **description**: Ability to edit signs by right clicking them with another sign in hand

### lava
* infinite-source
    - **default**: false
    - **description**: Allow lava to take on infinite supply properties similar to water (two source blocks flowing together creates a new source block)

* speed
    * nether
        - **default**: 10
        - **description**: Delay in ticks between physics/flowing (lower is faster)

    * not-nether
        - **default**: 30
        - **description**: Delay in ticks between physics/flowing (lower is faster)

### bamboo
* max-height:
    - **default**: 16
    - **description**: Maximum height bamboo may grow to

* small-height:
    - **default**: 10
    - **description**: Maximum height bamboo may be small thickness

### bed
* explode
    - **default**: true
    - **description**: Whether beds explode. Setting this to false just makes the bed blip out of existence

* explosion-power
    - **default**: 5.0
    - **description**: The blast radius of the explosion. (For comparison, TNT is 4.0 and charged creepers are 6.0)

* explosion-fire
    - **default**: true
    - **description**: Whether the explosion can cause fire or not

* explosion-effect
    - **default**: DESTROY
    - **description**: What to do with the blocks that are effected by the explosion. `DESTROY` will destroy the blocks (no item drops). `BREAK` will naturally break the blocks (items will drop). `NONE` will not break any blocks

### farmland
* get-moist-from-below
    - **default**: false
    - **description**: Allow soil to moisten from water directly below it

### spawner
* deactivate-by-redstone
    - **default**: false
    - **description**: Allow spawners to be deactivated by redstone

## mobs

### ender_dragon
* always-drop-egg-block
    - **default**: false
    - **description**: When true all valid ender dragon deaths will place an ender egg block on top of the portal
* always-drop-full-exp
    - **default**: false
    - **description**: When true all valid ender dragon deaths will drop the full amount of experience orbs as if it were the first dragon death
* max-health
    - **default**: 200.0
    - **description**: Modify the ender dragon's max health

### cave_spider
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### endermite
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### iron_golem
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* can-swim
    - **default**: false
    - **description**: Set whether iron golems can swim or not

### trader_llama
* ridable
    - **default**: false
    - **description**: Makes this mob mountable and WASD controllable. Trader llama's must be tamed to be WASD controllable. Being saddled (carpet) is not a requirement since it technically always has a carpet.
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### illusioner
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* max-health
    - **default**: 32.0
    - **description**: Max health attribute
* movement-speed
    - **default**: 0.5
    - **description**: Movement speed attribute
* follow-range
    - **default**: 18.0
    - **description**: Follow range attribute

### mooshroom
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### polar_bear
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* breedable-item
    - **default**: ''
    - **description**: Item to tempt/feed polar bears and make them breed

### vindicator
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* johnny
    * spawn-chance
        - **default**: 0.0
        - **description**: Percent chance (0.0 - 1.0) a vindicator named "Johnny" will spawn instead of a vindicator

### zombie_horse
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* spawn-chance
    - **default**: 0.0
    - **description**: Percent chance (0.0 - 1.0) a zombie horse will spawn instead of a skeleton horse (natural spawns during thunderstorms)

### wither_skeleton
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* takes-wither-damage
    * **default**: false
    * **description**: Allows wither skeletons to receive the wither effect (from wither roses, etc)

### zombie_villager
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* jockey
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

### wandering_trader
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* can-be-leashed
    - **default**: false
    - **description**: Allow players to use leads on villagers (trader not included)
* follow-emerald-blocks
    - **default**: false
    - **description**: Villagers will be tempted by emerald blocks and follow players holding them

### silverfish
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### zombified_piglin
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* jockey
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

### snow_golem
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* leave-trail-when-ridden
    - **default**: false
    - **description**: Leaves a trail where a snowman walks when being ridden
* drops-pumpkin-when-sheared
    - **default**: false
    - **description**: Control if shearing a snowman makes the pumpkin drop to the ground
* pumpkin-can-be-added-back
    - **default**: false
    - **description**: Control if pumpkins can be placed back onto snowmen

### skeleton_horse
* can-swim
    - **default**: false
    - **description**: Can skeleton horses swim in water. False makes them sink to the bottom (vanilla default)
* ridable-in-water
    - **default**: true
    - **description**: Makes this mob ridable in water (it wont eject you)

### phantom
* attacked-by-crystal-range
    - **default**: 0.0
    - **description**: Radius crystals scan for phantoms to attack. Value of 0 disables feature
* attacked-by-crystal-damage
    - **default**: 1.0
    - **description**: Amount of damage per second crystals deal to phantoms. Value of 1.0 is half a heart
* orbit-crystal-radius
    - **default**: 0.0
    - **description**: Radius which phantoms scan for crystals to orbit. Value of 0 disables feature
* burn-in-light
    - **default**: 0
    - **description**: What light level the phantoms will burn at
* burn-in-daylight
    - **default**: true
    - **description**: Whether phantoms burn in daylight or not
* ignore-players-with-torch
    - **default**: false
    - **description**: Whether phantoms avoid players with a torch in their hand
* spawn
    * min-sky-darkness
        - **default**: 5
        - **description**: The amount of darkness in the sky (5 is dark enough for thunderstorms, but not regular rain)
    * only-above-sea-level
        - **default**: true
        - **description**: Only spawn on players above sea level
    * only-with-visible-sky
        - **default**: true
        - **description**: Only spawn on players that have visible sky above them
    * local-difficulty-chance
        - **default**: 3.0
        - **description**: Local difficulty must be greater than a random value chosen between 0.0 and this value
    * min-time-since-slept
        - **default**: 72000
        - **description**: Minimum number of ticks since the player has last slept before spawning
    * delay
        * min
            - **default**: 1200
            - **description**: Minimum time (in ticks) between spawn attempts (globally)
        * max
            - **default**: 2400
            - **description**: Maximum time (in ticks) between spawn attempts (globally)
    * overhead
        * min
            - **default**: 20
            - **description**: Minimum number of blocks to spawn at above players head
        * max
            - **default**: 35
            - **description**: Maximum number of blocks to spawn at above players head
        * radius
            - **default**: 10
            - **description**: Radius of blocks to spawn at above players head
    * per-attempt
        * min
            - **default**: 1
            - **description**: Minimum number of phantoms to spawn per attempt
        * max
            - **default**: -1
            - **description**: Maximum number of phantoms to spawn per attempt (Use -1 to base this off of world difficulty)

### chicken
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* retaliate
    - **default**: false
    - **description**: If a chicken is hit, it will attack back

### creeper
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* allow-griefing
    - **default**: true
    - **description**: Makes this mob able to grief
* naturally-charged-chance
    - **default**: 0.0
    - **description**: Chance creepers are charged (powered) when spawning (0.0 - 1.0)

### donkey
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### cow
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* feed-mushrooms-for-mooshroom
    - **default**: 0
    - **description**: Number of mushrooms to feed a cow to make it transform into a mooshroom. Value of 0 disables feature

### enderman
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* allow-griefing
    - **default**: true
    - **description**: Makes this mob able to grief

### evoker
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### drowned
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* jockey
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

### pillager
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### fox
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* tulips-change-type
    - **default**: false
    - **description**: Feeding a white/orange tulip changes type snow/regular

### giant
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* step-height
    - **default**: 2.0
    - **description**: How many blocks giants can walk up without having to jump
* jump-height
    - **default**: 1.0
    - **description**: Jump height modifier. Default value of 1.0 makes giants jump about as high as their waist
* max-health
    - **default**: 100.0
    - **description**: Max health attribute
* movement-speed
    - **default**: 0.5
    - **description**: Movement speed attribute
* attack-damage
    - **default**: 50.0
    - **description**: Attack damage (in half hearts)
* have-ai
    - **default**: false
    - **description**: Control if giant zombies have AI instead of just standing there
* have-hostile-ai
    - **default**: false
    - **description**: Control if giant zombies have hostile AI also

### hoglin
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### squid
* immune-to-EAR
    - **default**: true
    - **description**: Makes this mob immune to EAR (Entity Activation Range)

### cat
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* spawn-delay
    - **default**: 1200
    - **description**: Number of ticks between attempting to naturally spawn a cat
* scan-range-for-other-cats
    * swamp-hut
        - **default**: 16
        - **description**: Do not spawn a cat if another cat is found within this range. Set to 0 to disable
    * village
        - **default**: 48
        - **description**: Do not spawn a cat if another cat is found within this range. Set to 0 to disable

### villager
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* brain-ticks
    - **default**: 1
    - **description**: How often (in ticks) should villager's tick their brain logic. Vanilla value is to tick every tick (1). Higher amounts makes them tick less often to reduce lag, but setting it too high could result is unresponsive villagers
* use-brain-ticks-only-when-lagging
    - **default**: true
    - **description**: Only use the brain ticks setting when the server is lagging (see lagging-threshold above). If set to false, the brain ticks setting is always used
* bypass-mob-griefing
    - **default**: false
    - **description**: Ignores the `mobGriefing` gamerule and allows the villagers to drop items, allowing them to breed
* can-be-leashed
    - **default**: false
    - **description**: Allow players to use leads on villagers (trader not included)
* follow-emerald-blocks
    - **default**: false
    - **description**: Villagers will be tempted by emerald blocks and follow players holding them
* can-breed
    - **default**: true
    - **description**: Whether villagers can breed or not
* spawn-iron-golem
    * radius
        * **default**: 0
        * **description**: Radius villagers search for existing iron golems before spawning more. Value of 0 disables features
    * limit
        * **default**: 0
        * **description**: Maximum amount of iron golems villagers can spawn in configured radius

### mule
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### wolf
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### zoglin
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### ocelot
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### shulker
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### horse
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### piglin
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### skeleton
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### stray
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### panda
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### strider
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### rabbit
* spawn-killer-rabbit-chance
    - **default**: 0.0
    - **description**: Percent chance (0.0-1.0) the killer rabbit naturally spawns
* spawn-toast-chance
    - **default**: 0.0
    - **description**: Percent chance (0.0-1.0) to naturally spawn a rabbit named Toast

### husk
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* jockey
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

### spider
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### sheep
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### llama
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable. Llama's must be tamed and saddled (with carpet) to be WASD controllable.
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### ravager
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### pig
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* give-saddle-back
    - **default**: false
    - **description**: Shift and right-click a pig with a saddle on it's back to remove it with this option enabled

### witch
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### zombie
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* target-turtle-eggs
    - **default**: true
    - **description**: Should zombies target/stomp turtle eggs
* jockey
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

<!-- 
### bat
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden

### bee
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden

### blaze
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden

### cat
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* spawn-delay
    - **default**: 1200
    - **description**: Number of ticks between attempting to naturally spawn a cat
* scan-range-for-other-cats
    * swamp-hut
        - **default**: 16
        - **description**: Do not spawn a cat if another cat is found within this range. Set to 0 to disable
    * village
        - **default**: 48
        - **description**: Do not spawn a cat if another cat is found within this range. Set to 0 to disable

### cave_spider
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### chicken
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* dont-lay-eggs-when-ridden
    - **default**: false
    - **description**: Can chickens lay eggs while being ridden
* eggs-hatch-when-despawned
    * max
        - **default**: 0
        - **description**: Maximum number of chickens in an area allowed to spawn a chicken when an egg despawns. Set to 0 to disable feature
    * range
        - **default**: 10
        - **description**: The range in which to check for maximum number of allowed chickens

### cod
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### cow
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* feed-mushrooms-for-mooshroom
    - **default**: 0
    - **description**: Number of mushrooms to feed a cow to make it transform into a mooshroom. Value of 0 disables feature

### creeper
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* naturally-charged-chance
    - **default**: 0.0
    - **description**: Chance creepers are charged (powered) when spawning (0.0 - 1.0)

### dolphin
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### donkey
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### drowned
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* jockey
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

### elder_guardian
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### ender_dragon
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden
* always-drop-egg-block
    - **default**: false
    - **description**: When true all valid ender dragon deaths will place an ender egg block on top of the portal
* always-drop-full-exp
    - **default**: false
    - **description**: When true all valid ender dragon deaths will drop the full amount of experience orbs as if it were the first dragon death

### enderman
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### endermite
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### evoker
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### fox
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* tulips-change-type
    - **default**: false
    - **description**: Feeding a white/orange tulip changes type snow/regular

### ghast
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden

### giant
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* step-height
    - **default**: 2.0
    - **description**: How many blocks giants can walk up without having to jump
* jump-height
    - **default**: 1.0
    - **description**: Jump height modifier. Default value of 1.0 makes giants jump about as high as their waist
* max-health
    - **default**: 100.0
    - **description**: Max health attribute
* movement-speed
    - **default**: 0.5
    - **description**: Movement speed attribute
* attack-damage
    - **default**: 50.0
    - **description**: Attack damage (in half hearts)
* naturally-spawn
    - **default**: false
    - **description**: Control if giant zombies naturally spawn in the game
* have-ai
    - **default**: false
    - **description**: Control if giant zombies have AI instead of just standing there
* have-hostile-ai
    - **default**: false
    - **description**: Control if giant zombies have hostile AI also

### guardian
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### husk
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* jockey
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

### horse
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### illusioner
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* naturally-spawn
    - **default**: false
    - **description**: Control if illusioners naturally spawn in the game
* max-health
    - **default**: 32.0
    - **description**: Max health attribute
* movement-speed
    - **default**: 0.5
    - **description**: Movement speed attribute
* follow-range
    - **default**: 18.0
    - **description**: Follow range attribute

### iron_golem
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* can-spawn-in-air
    - **default**: false
    - **description**: Set whether iron golems can spawn in the air, like in 1.12 and below
* can-swim
    - **default**: false
    - **description**: Set whether iron golems can swim or not

### llama
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable. Llama's must be tamed and saddled (with carpet) to be WASD controllable.
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### trader_llama
* ridable
    - **default**: false
    - **description**: Makes this mob mountable and WASD controllable. Trader llama's must be tamed to be WASD controllable. Being saddled (carpet) is not a requirement since it technically always has a carpet.
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### magma_cube
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### mooshroom
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### mule
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)

### ocelot
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### panda
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### parrot
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden

### phantom
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden
* do-not-spawn-on-creative-players
    - **default**: false
    - **description**: Creative players will not cause phantoms to spawn
* only-attack-insomniacs
    - **default**: false
    - **description**: Make phantoms only attack insomniac players. Players that have slept recently will be ignored
* crystals-attack-range
    - **default**: 0.0
    - **description**: Radius crystals scan for phantoms to attack. Value of 0 disables feature
* crystals-attack-damage
    - **default**: 1.0
    - **description**: Amount of damage per second crystals deal to phantoms. Value of 1.0 is half a heart
* orbit-crystal-radius
    - **default**: 0.0
    - **description**: Radius which phantoms scan for crystals to orbit. Value of 0 disables feature
* flames
    * damage
        - **default**: 1.0
        - **description**: The amount of direct damage from phantom flames
    * fire-time
        - **default**: 8
        - **description**: Number of seconds an entity is set on fire when hit by flames
* spawn
    * delay
        * min
            - **default**: 1200
            - **description**: Minimum time (in ticks) between spawn attempts (globally)
        * max
            - **default**: 2400
            - **description**: Maximum time (in ticks) between spawn attempts (globally)
    * min-sky-darkness
        - **default**: 5
        - **description**: The amount of darkness in the sky (5 is dark enough for thunderstorms, but not regular rain)
    * only-above-sea-level
        - **default**: true
        - **description**: Only spawn on players above sea level
    * only-with-visible-sky
        - **default**: true
        - **description**: Only spawn on players that have visible sky above them
    * local-difficulty-chance
        - **default**: 3.0
        - **description**: Local difficulty must be greater than a random value chosen between 0.0 and this value
    * min-time-since-slept
        - **default**: 72000
        - **description**: Minimum number of ticks since the player has last slept before spawning
    * overhead
        * min
            - **default**: 20
            - **description**: Minimum number of blocks to spawn at above players head
        * max
            - **default**: 35
            - **description**: Maximum number of blocks to spawn at above players head
        * radius
            - **default**: 10
            - **description**: Radius of blocks to spawn at above players head
    * per-attempt
        * min
            - **default**: 1
            - **description**: Minimum number of phantoms to spawn per attempt
        * max
            - **default**: -1
            - **description**: Maximum number of phantoms to spawn per attempt (Use -1 to base this off of world difficulty)

### pig
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### pillager
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* limit-outpost-spawns
    * **default**: 0
    * **description**: Limit the number of pillagers allowed to spawn at an outpost at any given time. 0 disables the limit
* leader
    * chance
        * **default**: 0.06
        * **description**: Chance a pillager spawns as a leader at an outpost (0.0 - 1.0)
    * range-check-for-other-leaders
        * **default**: 0
        * **description**: If there is another leader within this radius range, do not make new outpost spawn a leader. (0 disables feature)

### polar_bear
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* breedable-item
    - **default**: ""
    - **description**: Item to tempt/feed polar bears and make them breed

### pufferfish
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### rabbit
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* spawn-killer-rabbit-chance
    - **default**: 0.0
    - **description**: Percent chance (0.0-1.0) the killer rabbit naturally spawns
* spawn-toast-chance
    - **default**: 0.0
    - **description**: Percent chance (0.0-1.0) to naturally spawn a rabbit named Toast

### ravager
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### salmon
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### sheep
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### shulker
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### silverfish
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### skeleton
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### skeleton_horse
* can-swim
    - **default**: false
    - **description**: Can skeleton horses swim in water. False makes them sink to the bottom (vanilla default)
* ridable-in-water
    - **default**: true
    - **description**: Makes this mob ridable in water (it wont eject you)

### slime
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### snow_golem
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* leave-trail-when-ridden
    - **default**: false
    - **description**: Leaves a trail where a snowman walks when being ridden
* drops-pumpkin-when-sheared
    - **default**: false
    - **description**: Control if shearing a snowman makes the pumpkin drop to the ground
* pumpkin-can-be-added-back
    - **default**: false
    - **description**: Control if pumpkins can be placed back onto snowmen

### spider
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### squid
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### stray
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### tropical_fish
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### turtle
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### vex
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden

### villager
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* use-brain-ticks-only-when-lagging
    - **default**: true
    - **description**: Only use the brain ticks setting when the server is lagging (see lagging-threshold above). If set to false, the brain ticks setting is always used
* brain-ticks
    - **default**: 1
    - **description**: How often (in ticks) should villager's tick their brain logic. Vanilla value is to tick every tick (1). Higher amounts makes them tick less often to reduce lag, but setting it too high could result is unresponsive villagers
* can-be-leashed
    - **default**: false
    - **description**: Allow players to use leads on villagers (trader not included)
* follow-emerald-blocks
    - **default**: false
    - **description**: Villagers will be tempted by emerald blocks and follow players holding them
* spawn-iron-golem
    * radius
        * **default**: 0
        * **description**: Radius villagers search for existing iron golems before spawning more. Value of 0 disables features
    * limit
        * **default**: 0
        * **description**: Maximum amount of iron golems villagers can spawn in configured radius

### vindicator
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### wandering_trader
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* can-be-leashed
    - **default**: false
    - **description**: Allow players to use leads on villagers (trader not included)
* follow-emerald-blocks
    - **default**: false
    - **description**: Villagers will be tempted by emerald blocks and follow players holding them

### witch
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### wither
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* ridable-max-y
    - **default**: 256
    - **description**: Maximum height this mob can fly to while being ridden

### wither_skeleton
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* takes-wither-damage
    * **default**: false
    * **description**: Allows wither skeletons to receive the wither effect (from wither roses, etc)

### wolf
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount

### zombie
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* target-turtle-eggs
    - **default**: true
    - **description**: Should zombies target/stomp turtle eggs
* transform-to-villager-chance
    - **default**: -0.1
    - **description**: Chance that a villager can turn into a zombie upon death. Overrides world difficulty. Set to a negative number to use vanilla's default behavior
* jockey
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

### zombie_horse
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* spawn-chance
    - **default**: 0.0
    - **description**: Percent chance (0.0 - 1.0) a zombie horse will spawn instead of a skeleton horse (natural spawns during thunderstorms)

### zombie_pigman
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* dont-target-unless-hit
    - **default**: false
    - **description**: Prevent pigmen from targetting players unless they are hit. (fixes MC-56653)
* jockey
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on

### zombie_villager
* ridable
    - **default**: false
    - **description**: Makes this mob WASD controllable
* ridable-in-water
    - **default**: false
    - **description**: Makes this mob ridable in water (it wont eject you)
* require-shift-to-mount
    - **default**: true
    - **description**: Required to crouch (hold shift) and right click to mount
* jockey
    * chance
        - **default**: 0.05
        - **description**: Chance of riding a chicken when spawned
    * only-babies
        - **default**: true
        - **description**: Only babies can ride chickens
    * try-existing-chickens
        - **default**: true
        - **description**: Scan for existing chickens to spawn on 
-->

## gameplay-mechanics

### use-better-mending
- **default**: false
- **description**: Set to true for mending enchantment to always repair the most damaged equipment first

### disable-drops-on-cramming-death
- **default**: false
- **description**: Stops entities from dropping loot on death, if killed by cramming gamerule

### teleport-if-outside-border
- **default**: false
- **description**: Teleports you to spawn if you somehow get outside the world border

### totem-of-undying-works-in-inventory
- **default**: false
- **description**: Allows the totem of undying to work in your inventory, not just your offhand

### entities-pick-up-loot-bypass-mob-griefing
- **default**: false
- **description**: Mobs that can pick up loot will continue to pick up loot even if the `mobGriefing` gamerule is disabled

### fix-climbing-bypassing-cramming-rule
- **default**: false
- **description**: Stops entities from bypassing the cramming gamerule by climbing

### milk-cures-bad-omen
- **default**: true
- **description**: Allow players to drink milk to cure bad omen status effect

### save-projectiles-to-disk
- **default**: true
- **description**: Save projectile entities to the world/chunk so they can be reloaded later

### trident-loyalty-void-return-height
- **default**: 0.0
- **description**: The void height at which a trident with loyalty will return to it's thrower. A value of 0.0 or higher disables this feature.

### void-damage-height
- **default**: -64.0
- **description**: Lower limit where void damage starts to happen

### entity-lifespan
- **default**: 0
- **description**: Disabled by default (0), Amount of ticks an entity will live before disappearing. Interacting with a player resets the timer

### silk-touch

Requires perms `purpur.drop.spawner` & `purpur.place.spawner` ([Permissions](Permissions))

* enabled
    * **default**: false
    * **description**: Makes it so you can silk touch spawners 
* tools
    * **default**: 
        <table>
            <tr>
                <td>
                    - minecraft:iron_pickaxe <br>
                    - minecraft:golden_pickaxe <br>
                    - minecraft:diamond_pickaxe <br>
                    - minecraft:netherite_pickaxe <br>
                </td>
            </tr>
        </table>
    * **description**: Whitelist of tools that can silk touch spawners

### boat
* eject-players-on-land
    - **default**: false
    - **description**: Boats should eject players when on land

### armorstand
* step-height
    - **default**: 0.0
    - **description**: Set the default step height of armorstands. Useful for plugins that utilize armorstands as vehicles to be able to drive over blocks without jumping, etc

### player
* spawn-invulnerable-ticks
    * **default**: 60
    * **description**: Gives you the ability to control how long a player is invulnerable when they first spawn in.

* invulnerable-while-accepting-resource-pack
    * **default**: false
    * **description**: Sets the player as invulnerable while they download the resource pack.

* idle-timeout
    * kick-if-idle
        - **default**: true
        - **description**: Kick players if they become idle (see server.properties for player-idle-timeout time)

    * tick-nearby-entities
        - **default**: true
        - **description**: Should entities tick normally when nearby players are afk. False will require at least 1 non-afk player in order to tick

    * count-as-sleeping
        - **default**: false
        - **description**: Should AFK players count as sleeping? (allows active players to skip night by sleeping, even if AFK players are not in bed)

    * update-tab-list
        - **default**: false
        - **description**: Should AFK players have their name updated in the tab list (puts `[AFK]` in front of their name)

* exp-dropped-on-death
    * equation
        - **default**: expLevel * 7
        - **description**: How much exp to drop on death. Available NMS variables are `expLevel`, `expTotal`, and `exp`

    * maximum
        - **default**: 100
        - **description**: Maximum amount of exp value to drop on death

### controllable-minecarts
* enabled
    - **default**: false
    - **description**: Whether minecarts can be controlled with WASD when not on rails

* place-anywhere
    - **default**: false
    - **description**: Whether minecarts can be placed anywhere, not just on rails

* step-height
    - **default**: 1.0
    - **description**: The step height in which a minecarts can go up to the next block without jumping

* hop-boost
    - **default**: 0.5
    - **description**: Jump power when pressing spacebar on a controllable minecart

* base-speed
    - **default**: 0.1
    - **description**: Base speed of minecart when controlled with WASD

* block-speed
    - **default**:
        <table>
            <tr>
                <td>
                    grass-block: 0.3 <br>
                    stone: 0.5 <br>
                </td>
            </tr>
        </table>
    - **description**: List of speed overrides per block type

<table>
    <thead>
        <tr>
            <th>📝Note</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><b>Example of block-speed overrides:</b>
                <ul>
                    <li><b>block-speed:</b></li>
                    <ul>
                        <li>minecraft:sand: 0.1</li>
                        <li>minecraft:stone: 0.6</li>
                        <li>minecraft:black_concrete: 1.0</li>
                    </ul>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

### item

* immune
    * explosion
        - **default**: []
        - **description**: List of items that are immune to explosions

    * fire
        - **default**: []
        - **description**: List of items that are immune to fire

<table>
    <thead>
        <tr>
            <th>📝Note</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><b>Example of item immune list:</b>
                <ul>
                    <li><b>explosions:</b></li>
                    <ul>
                        <li>minecraft:diamond</li>
                        <li>minecraft:diamond_block</li>
                        <li>minecraft:diamond_sword</li>
                    </ul>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

| ⚠️**Warning**⚠️ |
| ----------- |
| These item immune lists can cause client desync issues, such as invisible items on the ground! There is nothing I can do about that from the server side, but I have patched this in my client mod, [PurpurClient](https://ci.pl3x.net/job/PurpurClient/), starting with build #12. |

### elytra
* damage-per-second
    - **default**: 1
    - **description**: How much damage an elytra takes during flight each second

* damage-multiplied-by-speed
    - **default**: 0.0
    - **description**: Damage is multiplied by speed if flight is faster than set speed. Value of 0 disables this multiplier

* ignore-unbreaking
    - **default**: false
    - **description**: Should elytras ignore the unbreaking enchantment

* damage-per-boost
    * firework
        - **default**: 0
        - **description**: How much damage to deal to the elytra when firework boost activates

    * trident
        - **default**: 0
        - **description**: How much damage to deal to the elytra when trident riptide boost activates


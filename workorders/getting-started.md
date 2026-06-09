---
description: From zero to a working golem crew in about a minute.
---

# Getting started

Work Orders is **server-side only** — drop the jar in, and there's nothing for your players to install.

## Install

1. Download the latest `WorkOrders.jar`.
2. Drop it into your server's `plugins/` folder.
3. Restart the server. A `config.yml` is generated on first run — everything works out of the box, no setup required.

## The whole loop, in three steps

1. **Craft** the Work Order for the job you want (see [recipes](#recipes) below).
2. **Right-click** a copper golem while holding it — the golem takes the job.
3. **Tap a container** to set the pickup, then **tap another** for the drop-off. It gets to work.

That's it. The golem walks the route, carries one stack at a time, and keeps at it as long as a player is nearby.

{% hint style="success" %}
Every transfer is a real item move — **never duplicated, never voided**. If the destination is full, the golem simply holds the cargo until there's room.
{% endhint %}

## Recipes

Every Work Order shares the same frame — **copper ingots around a sheet of paper** — with the **job's tool** in the bottom-center slot. Craft the one you want, then hand it to a golem.

**Courier** — the template: a copper-ingot frame, paper in the centre, the hopper below.

|                                                                                                  |                                                                                            |                                                                                                  |
| :----------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------: |
| <img src="https://mc.nerothe.com/img/1.21.4/minecraft_copper_ingot.png" alt="Copper Ingot" width="44"> | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_copper_ingot.png" alt="Copper Ingot" width="44"> | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_copper_ingot.png" alt="Copper Ingot" width="44"> |
| <img src="https://mc.nerothe.com/img/1.21.4/minecraft_copper_ingot.png" alt="Copper Ingot" width="44"> | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_paper.png" alt="Paper" width="44">               | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_copper_ingot.png" alt="Copper Ingot" width="44"> |
| <img src="https://mc.nerothe.com/img/1.21.4/minecraft_copper_ingot.png" alt="Copper Ingot" width="44"> | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_hopper.png" alt="Hopper" width="44">             | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_copper_ingot.png" alt="Copper Ingot" width="44"> |

→ **Work Order: Courier**

For the other five jobs, keep the copper-and-paper frame and just **swap the bottom-center tool**:

| Job           | Tool                                                                                                              |
| ------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Courier**   | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_hopper.png" alt="Hopper" width="32"> Hopper                |
| **Stoker**    | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_furnace.png" alt="Furnace" width="32"> Furnace            |
| **Restocker** | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_barrel.png" alt="Barrel" width="32"> Barrel              |
| **Janitor**   | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_brush.png" alt="Brush" width="32"> Brush                  |
| **Sorter**    | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_comparator.png" alt="Comparator" width="32"> Comparator   |
| **Farmhand**  | <img src="https://mc.nerothe.com/img/1.21.4/minecraft_iron_hoe.png" alt="Iron Hoe" width="32"> Iron Hoe         |

{% hint style="info" %}
Recipes are fully configurable — server owners can change the shape, ingredients, and cost in [`config.yml`](configuration.md).
{% endhint %}

Next: meet [**the jobs**](jobs.md) →

---

_Work Orders is built by [**Machina**](https://wearemachina.com) — custom Minecraft plugins and more at [wearemachina.com](https://wearemachina.com)._

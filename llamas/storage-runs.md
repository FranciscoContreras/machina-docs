---
description: Record depots with the Khipu and send your overflow home — no backtracking.
---

# Storage runs

A storage run is the heart of Llamas: when your packs fill up out in the world, send half the caravan back to deposit cargo while you keep exploring. They leave on foot, slip out of sight, bank the goods in the depots you've recorded, and wander back empty a few minutes later.

It's all driven by the **Khipu** — the knotted-cord ledger.

## Khipu gestures

| Gesture | What it does |
| --- | --- |
| **Right-click a barrel or chest** | Record it as a depot |
| **Sneak + right-click that container** | Forget that depot |
| **Right-click the air** | Read the ledger (following / guarding / depots / runs out) |
| **Sneak + right-click the air** | Send a storage run (crouch-whistle again to confirm) |

## How a run works

1. **Record at least one depot** — tap the containers you want cargo dropped into. They fill in the order you recorded them.
2. **Dispatch** — sneak-whistle with the Khipu. Half of your nearby chest-llamas split off, carrying half the caravan's cargo.
3. **They leave on foot.** A courier only vanishes once it's genuinely out of your sight — outside your view cone, hidden by terrain, or after a stuck-timeout — so it never pops away in front of you.
4. **They deposit** the cargo into your depots (loading the chunk if needed — items are never lost), and a few minutes later **reappear behind you and walk back in**, rejoining the caravan empty.

While a run is out, a **boss bar** tracks it — counting down while the packs are away, flipping to _returning_ on the way home, and clearing when the last courier is back. Quiet particle puffs mark each llama leaving and returning.

{% hint style="success" %}
Every transfer is a real item move — cargo is **never duplicated or voided**. If a depot is full, the leftovers simply ride back with the llama.
{% endhint %}

## Timing & tuning

The trip length, how far a llama must walk before it's allowed to slip away, and the view/occlusion rules are all in [Configuration](configuration.md) under `storage-run` and `out-of-view`.

---

_Llamas is built by [**Machina**](https://wearemachina.com) — custom Minecraft plugins and more at [wearemachina.com](https://wearemachina.com)._

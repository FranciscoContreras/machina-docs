---
description: Carry far more than 15 — paged storage that keeps the vanilla llama screen.
---

# Saddlebags

A vanilla llama is capped at **15 storage slots** (a strength-5 llama; most wild ones are weaker). Caravans lifts that cap with **saddlebags** — multiple **15-slot pages** per pack-llama — without leaving the vanilla llama screen.

## How it works

* The **active page is the llama's real native inventory** — the normal screen you open by right-clicking it. It looks and behaves exactly like vanilla.
* The other pages are stashed on the llama itself. **Flipping** swaps the page you're looking at out to the stash and the next one in.
* Every pack-llama is set to **strength 5**, so each page is a full **15-slot** grid. By default there are **6 pages = 90 slots** per llama (configurable).

{% hint style="info" %}
There's no custom menu and no resource pack — every page is the genuine vanilla llama inventory. The extra capacity rides along on the llama and is saved with it.
{% endhint %}

## Working the saddlebags — the Khipu

| Gesture | What it does |
| --- | --- |
| **Right-click a llama** | Read its load — `page x/N · items here · total` |
| **Sneak + right-click a llama** | Flip to the next page (the visible page swaps out, the next swaps in) |

To browse: sneak-tap to flip to the page you want, then right-click the llama with an empty hand to open it as usual.

## With the rest of the caravan

* **Recruiting** a llama with the Drover's Stick (or working it with the Khipu) makes it a full strength-5 pack-llama automatically — no breeding for strength required.
* A **storage run** carries a courier's **whole** load — every page, not just the one on screen — so nothing is left behind when it slips away to deposit.

## Tuning

| Key | Default | What it does |
| --- | --- | --- |
| `storage.pages` | `6` | 15-slot pages per llama (6 × 15 = 90 slots). Set `1` for vanilla — no extra pages. |

Apply changes live with `/caravan reload`.

---

_Caravans is built by [**Machina**](https://wearemachina.com) — custom Minecraft plugins and more at [wearemachina.com](https://wearemachina.com)._

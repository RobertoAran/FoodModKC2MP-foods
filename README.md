# FoodModKC2MP-foods

🇪🇸 [Versión en español](README.es.md)

New foods and drinks for the **[FoodModKC2MP](https://github.com/RobertoAran/FoodModKC2MP)** cooking mod for KCD:MP.

> **Status: design.** There is no code yet. This page describes **how** the module would work. For **what** foods and drinks are proposed and their historical background, see the [foods design](https://github.com/RobertoAran/FoodModKC2MP/blob/main/docs/en/foods.md).

## What this module provides

A **catalog** of new items, all set in Bohemia in 1403, plus the **Banquet versions** of dishes and drinks:

| Group | What it is | Example |
|---|---|---|
| Everyday dishes | Elaborate dishes for normal cooking (stews, soups, pies…) | *to be designed* |
| Components | Parts of a combined dish, prepared first and put together later | Roast boar, stewed vegetables |
| Combined dishes | Full dishes made from components | Boar with vegetables |
| New drinks | New brewery recipes | Spiced wine, almond milk, grape must |
| Banquet versions | Generated **automatically** for every dish or drink allowed at banquets. Not new foods: the same item cooked with the "Banquet" checkbox ticked | Wine (Banquet), Roast Boar (mastercooked) (Banquet) |

This module **only defines the items**. Cooking them belongs to the server's cooking system, and the banquet logic belongs to [`FoodModKC2MP-banquets`](https://github.com/RobertoAran/FoodModKC2MP-banquets).

## Requirements

| Needs | Why |
|---|---|
| [`FoodModKC2MP-core`](https://github.com/RobertoAran/FoodModKC2MP-core) | Config, texts |

## Banquet versions

The server's kitchen already has a **"Master"** checkbox that produces *Dish (mastercooked)*. The **"Banquet"** checkbox works the same way. In the kitchen both can be ticked together:

| Checkboxes (kitchen) | Item |
|---|---|
| — | Roast Chicken |
| Master | Roast Chicken (mastercooked) |
| Banquet | Roast Chicken (Banquet) |
| Master + Banquet | Roast Chicken (mastercooked) (Banquet) |

The **brewery** only has **Banquet**, because drinks cannot be mastercooked: *Wine* → *Wine (Banquet)*.

For every dish or drink allowed at banquets, this module **generates** its Banquet version (and, for dishes, also the Banquet version of its mastercooked variant) when the server starts. Nobody has to create them by hand.

*Which dishes and drinks are allowed is still to be decided.*

## How items are created

KCD:MP lets a game mode create items with `DefineItem(name, def)`, called in `OnGameModeInit`. A new item is always a **variant of an existing game item** (its *base*):

| Field | Meaning |
|---|---|
| `base` | Game item it is built on (**required**). Its **use effects** (nourishment, health, alcohol, buffs) come from here. |
| `name` / `text` | Name and description shown to players |
| `weight`, `price` | Per piece |
| `health` | Freshness 0–100 |
| `quality` | 1–4. For Banquet versions this is the **rank** |
| `model` | Another item whose look and inventory icon it uses |
| `stack` | Whether pieces stack in one row |

Because effects come from the base item, **the base has to be chosen carefully**:

| Item | Base | Why |
|---|---|---|
| Spiced wine | `wine` | Keeps the alcohol |
| Almond milk | `milk` | No alcohol |
| Grape must | `water` or `milk` | No alcohol |
| Everyday dishes and components | A similar cooked food | Their nourishment **is** used, so the base sets how much they feed |
| Banquet versions | The original dish or drink | Same look and alcohol; nourishment is cancelled by the banquets module |

### Naming rules

KCD:MP item names allow only `a-z`, `0-9`, `_`, `-`, `.`, up to 36 characters, starting with a letter, and must not clash with a game item. Proposed convention, with a prefix so nothing clashes:

```
fm_<item>                 everyday dish, component, combined dish or new drink
fm_<item>_banquet         Banquet version (generated)
```

Examples: `fm_roast_boar`, `fm_boar_with_vegetables`, `fm_spiced_wine`, `fm_spiced_wine_banquet`, `fm_wine_banquet`.

The ID of the *mastercooked + Banquet* variant depends on how the server names its mastercooked items.

The **name players see** comes from the texts file (English for now).

## Catalog entry

Each item is one entry in a data table. Proposed fields:

| Field | Example | Used by |
|---|---|---|
| `id` | `fm_roast_boar` | everything |
| `base` | a cooked boar item | `DefineItem` |
| `model` | same as `base` | `DefineItem` (icon) |
| `menuType` | `meat` | cooking menu grouping |
| `kind` | `dish` / `drink` / `component` | cooking, banquets |
| `banquetAllowed` | `true` | generates the Banquet version |
| `course` | `main` (`starter`, `soup`, `main`, `dessert`) | banquets (order) |
| `mainCategory` | `meat` (`meat`, `rabbitFish`, `vegetables`) | banquets (buff attribute) |
| `level` | `8` | cooking (who can make it; max rank = level ÷ 2) |
| `basePrice` | `20` | cooking (cost = base + 5 gr per rank) |
| `components` | `fm_roast_boar`, `fm_stewed_vegetables` | cooking (combined dishes) |
| `weight` | `0.5` | `DefineItem` |

Base game dishes and drinks that are allowed at banquets get a short entry with only `banquetAllowed`, `course` and `mainCategory`.

*All values above are examples. The real menu is still to be designed.*

## Menu types

Every item has a `menuType` so the cooking menu can be grouped:

`meat` · `fish` · `breads` · `soups` · `vegetables` · `dairy` · `desserts` · `preparations`

## Configuration (proposed)

```
foods.enabled             = true
foods.everyday.enabled    = true    # everyday dishes
foods.combined.enabled    = true    # components and combined dishes
foods.drinks.enabled      = true    # new drinks
foods.banquet.enabled     = true    # Banquet versions
```

### ⚠ Turning a group off

KCD:MP loads saved items whose name is no longer defined as **plain base items**. If an admin turns a group off, players who already own those items keep them, but they become the base item (for example, *Wine (Banquet)* turns into normal wine). Turning it back on restores them.

## KCD:MP API that would be used

| Need | API |
|---|---|
| Create items | `DefineItem` (in `OnGameModeInit`) |
| Check items | `GetItemDefinition`, `GetItemDefinitions` |
| Give items with a rank | `GivePlayerItem(pid, item, amount, health, quality)` |

Limit: 4096 defined items per server, far more than this mod needs.

## Open issues

- **Menu:** the actual dishes, components, ingredients, levels and prices are still to be designed.
- **Banquet:** which dishes and drinks can be made as Banquet, and which course each one belongs to.
- **Mastercooked:** how the server creates its mastercooked items, so the Banquet versions follow the same pattern.
- **Icons:** `DefineItem` can only reuse another item's look. Custom icons would need a client-side `.pak`, which depends on the new auto-downloading mods update (no documentation yet).
- **Components:** not decided whether they can be eaten on their own.

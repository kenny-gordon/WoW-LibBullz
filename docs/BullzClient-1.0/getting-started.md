# Getting started

BullzClient-1.0 is part of [Bullz](../README.md). It doesn't need any other Bullz library.

## Requirements

- [LibStub](https://www.wowace.com/projects/libstub). Bullz includes a copy in `LibStub/`.
- Any currently playable official client: Retail (and its PTR), WoW: Forever, Classic Era (including Season of Discovery and Hardcore), Burning Crusade Anniversary, Mists Classic, or Wrath: Titan Reforged in China. Older or newer interface numbers also load; see [Client detection](client-detection.md#flavors).

BullzClient creates no frames, registers no events and saves no variables.

## Embedding

BullzClient is meant to be embedded: each addon ships its own copy, and LibStub makes sure only the newest copy loaded is used.

1. Copy the `Bullz` folder into your addon, for example to `Libs/Bullz/`. If you only want BullzClient, copying `Bullz/LibStub/` and `Bullz/BullzClient-1.0/` is enough.
2. Load LibStub first, then BullzClient, from your TOC:

```text
Libs\Bullz\LibStub\LibStub.lua
Libs\Bullz\BullzClient-1.0\BullzClient-1.0.xml
MyAddon.lua
```

If your addon already embeds LibStub, skip the first line. If you prefer XML, add `<Include file="Libs\Bullz\BullzClient-1.0\BullzClient-1.0.xml"/>` to your embeds file instead.

### Packaging with the BigWigs packager

Add Bullz as an external in your `.pkgmeta`:

```yaml
externals:
  Libs/Bullz:
    url: <repository URL>
```

Bullz's `.pkgmeta` excludes `tests/` and `docs/`, so packaged copies contain only the code.

### Standalone install

Players can install Bullz as a standalone addon in `Interface/AddOns/Bullz/`. Its `Bullz.toc` loads every Bullz library, BullzClient included. Embedding is still the recommended way.

## Loading

```lua
local BC = LibStub("BullzClient-1.0")
```

`LibStub("BullzClient-1.0")` raises an error if the library isn't loaded. To make it optional, pass `true` as the second argument and check the result:

```lua
local BC = LibStub("BullzClient-1.0", true)
if not BC then return end
```

You can store module tables in locals for speed. Each module stays the same table even when a newer copy of BullzClient loads later, so your locals always reach the newest code:

```lua
local Client, Secret, Aura = BC.Client, BC.Secret, BC.Aura
```

## A first example

This prints the player's buffs, skipping any the client hides, and shows how many stacks each has without risking an error on secret values.

```lua
local BC = LibStub("BullzClient-1.0")

local function PrintBuffs()
    local count = BC.Aura.ForEach("player", "HELPFUL", function(aura, index)
        local name = BC.Secret.String(aura.name, "?")
        local stacks = BC.Secret.Number(aura.applications, 0)
        print(index, name, stacks > 1 and stacks or "")
    end)
    print(("%d buffs on %s (%s)"):format(count, BC.Client.flavor, BC.Client.version))
end
```

It runs unchanged on every supported client: on clients without `C_UnitAuras`, `Aura.ForEach` adapts the older `UnitAura` API to the same shape.

## Next steps

- [API reference](api.md) for every function.
- [Secret values](secret-values.md) before you touch combat data on Retail or Forever.
- [Addon chat lockdown](chat-lockdown.md) if your addon sends addon messages.

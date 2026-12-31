---
sidebar_position: 15
---

# Npc
Overall npc functions

```lua
Npc.buy(id, amount, ignoreCap, inBackpacks)
Npc.sell(id, amount, ignoreEquipped)
Npc.getShopData()
```

### Code

```lua
--- Buy items from the NPC.
-- This function is a wrapper around the external function npcBuy.
-- @param id (number) - The ID of the item to buy.
-- @param amount (number) - The amount of the item to buy.
-- @param ignoreCap (boolean) - Whether to ignore the capacity check when buying.
-- @param inBackpacks (boolean) - Whether to place the bought items in backpacks.
-- @return The result of the npcBuy function call, or nil if an error occurs.
function Npc.buy(id, amount, ignoreCap, inBackpacks)

--- Sell items to the NPC.
-- This function is a wrapper around the external function npcSell.
-- @param id (number) - The ID of the item to sell.
-- @param amount (number) - The amount of the item to sell.
-- @param ignoreEquipped (boolean) - Whether to ignore equipped items when selling.
-- @return The result of the npcSell function call, or nil if an error occurs.
function Npc.sell(id, amount, ignoreEquipped)

--- Get the latest NPC shop data received from the server.
-- @return The shop data table, or nil if no NPC shop has been opened in this session.
function Npc.getShopData()
```

## NPC shop data

`Npc.getShopData()` returns the latest cached NPC shop snapshot, or `nil` until a shop has been opened. The same table is delivered by `Game.Events.NPC_SHOP_UPDATE` when the server sends the shop offers (`0x7A`) or updates the sellable item list (`0x7B`).

```lua
local shop = Npc.getShopData()
if shop then
    for _, offer in ipairs(shop.offers) do
        -- buyPrice > 0: NPC sells this item to the player
        -- sellPrice > 0: NPC accepts this item from the player
        print(offer.itemId, offer.name, offer.buyPrice, offer.sellPrice)
    end
    for _, item in ipairs(shop.saleItems) do
        print(item.itemId, item.count)
    end
end
```

Fields:

- `npcName`, `currency`, `currencyName`
- `offers`: array of `{ itemId, subType, name, weight, buyPrice, sellPrice }`; hidden shop entries with item ID `0` are omitted
- `saleItems`: array of `{ itemId, count }` from the latest sellable-item list (`0x7B`), reflecting the player's current inventory items accepted by the NPC

The shop data is cleared on logout/disconnect. `Npc.buy` and `Npc.sell` return `true` when the request packet was sent, or `nil` when it could not be sent; use the updated shop data or inventory counts to confirm the server-side result.
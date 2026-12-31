---
sidebar_position: 15
---

# Npc
Funções gerais para NPCs

```lua
Npc.buy(id, amount, ignoreCap, inBackpacks)
Npc.sell(id, amount, ignoreEquipped)
Npc.getShopData()
```

### Código

```lua
--- Compra itens do NPC.
-- Esta função é um wrapper em torno da função externa npcBuy.
-- @param id (número) - O ID do item a ser comprado.
-- @param amount (número) - A quantidade do item a ser comprado.
-- @param ignoreCap (boolean) - Se deve ignorar a verificação de capacidade ao comprar.
-- @param inBackpacks (boolean) - Se deve colocar os itens comprados em mochilas.
-- @return O resultado da chamada da função npcBuy, ou nil se ocorrer um erro.
function Npc.buy(id, amount, ignoreCap, inBackpacks)

--- Vende itens para o NPC.
-- Esta função é um wrapper em torno da função externa npcSell.
-- @param id (número) - O ID do item a ser vendido.
-- @param amount (número) - A quantidade do item a ser vendido.
-- @param ignoreEquipped (boolean) - Se deve ignorar itens equipados ao vender.
-- @return O resultado da chamada da função npcSell, ou nil se ocorrer um erro.
function Npc.sell(id, amount, ignoreEquipped)

--- Obtém os dados mais recentes da loja do NPC recebidos do servidor.
-- @return A tabela de dados da loja, ou nil se nenhuma loja de NPC foi aberta nesta sessão.
function Npc.getShopData()
```

## Dados da loja do NPC

`Npc.getShopData()` retorna o último snapshot em cache da loja de NPC, ou `nil` até que uma loja seja aberta. A mesma tabela é entregue por `Game.Events.NPC_SHOP_UPDATE` quando o servidor envia as ofertas da loja (`0x7A`) ou atualiza a lista de itens vendáveis (`0x7B`).

```lua
local shop = Npc.getShopData()
if shop then
    for _, offer in ipairs(shop.offers) do
        -- buyPrice > 0: NPC vende este item para o jogador
        -- sellPrice > 0: NPC aceita este item do jogador
        print(offer.itemId, offer.name, offer.buyPrice, offer.sellPrice)
    end
    for _, item in ipairs(shop.saleItems) do
        print(item.itemId, item.count)
    end
end
```

Campos:

- `npcName`, `currency`, `currencyName`
- `offers`: array de `{ itemId, subType, name, weight, buyPrice, sellPrice }`; entradas ocultas da loja com ID de item `0` são omitidas
- `saleItems`: array de `{ itemId, count }` da última lista de itens vendáveis (`0x7B`), refletindo os itens atuais do inventário do jogador aceitos pelo NPC

Os dados da loja são limpos ao sair/desconectar. `Npc.buy` e `Npc.sell` retornam `true` quando o pacote de solicitação foi enviado, ou `nil` quando não foi possível enviá-lo; use os dados atualizados da loja ou as contagens do inventário para confirmar o resultado no servidor.
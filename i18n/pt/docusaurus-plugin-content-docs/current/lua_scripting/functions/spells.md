---
sidebar_position: 12
---

# Spells
Funções gerais de spells

```lua
Spells.getIdByName(name)
Spells.getIdByWords(words)
Spells.getDataById(id)
Spells.isInCooldown(id)
Spells.getLeftCooldownTime(id)
Spells.getLeftGroupCooldownTime(groupId)
Spells.groupIsInCooldown(groupId)
Spells.castAt(words, x, y, z)
```

### Código

```lua
--- Obtém o ID de um feitiço pelo seu nome.
-- Esta função é um invólucro em torno da função externa spellGetIdByName.
-- @param name (string) - O nome do feitiço.
-- @return O ID do feitiço, ou -1 se não houver feitiço disponível.
function Spells.getIdByName(name)

--- Obtém o ID de um feitiço pelas suas palavras.
-- Esta função é um invólucro em torno da função externa spellGetIdByWords.
-- @param words (string) - As palavras do feitiço.
-- @return O ID do feitiço, ou -1 se não houver feitiço disponível.
function Spells.getIdByWords(words)

--- Verifica se um feitiço está em cooldown.
-- Esta função é um invólucro em torno da função externa spellIsInCooldown.
-- @param id (number) - O ID do feitiço.
-- @return True se o feitiço estiver em cooldown, caso contrário, false.
function Spells.isInCooldown(id)

--- Obtém o tempo restante de cooldown de um feitiço específico.
-- Esta função é um invólucro em torno da função externa spellGetLeftCooldownTime.
-- @param id (number) - O ID do feitiço.
-- @return O tempo restante de cooldown do feitiço, ou -1 para as seguintes condições: o feitiço não existe, o feitiço não está em cooldown.
function Spells.getLeftCooldownTime(id)

--- Verifica se um grupo de feitiços está em cooldown.
-- Esta função é um invólucro em torno da função externa spellGroupIsInCooldown.
-- @param groupId (number) - O ID do grupo de feitiços, consulte o valor do parâmetro como Enums.SpellGroups
-- @return True se o grupo de feitiços estiver em cooldown, caso contrário, false.
function Spells.groupIsInCooldown(groupId)

--- Lança uma spell de mira em uma posição específica do mapa, independentemente do alvo atual.
--- Disponível apenas em versões do cliente 15.25 ou mais recentes.
-- @param words (string) - As palavras da spell a ser lançada.
-- @param x (number) - A coordenada x do tile alvo.
-- @param y (number) - A coordenada y do tile alvo.
-- @param z (number) - A coordenada z do tile alvo.
-- @return true se a solicitação de lançamento foi enviada, ou nil se não pôde ser enviada.
function Spells.castAt(words, x, y, z)
```

<!-- current-core-api:start -->
## Dados da spell e cooldown do grupo

- `Spells.getDataById(id)` retorna `{id, name, words, primaryGroup, secondaryGroup, vocations}`, ou `nil` para uma spell desconhecida. Os IDs de vocação usam `Enums.Vocations`.
- `Spells.getLeftGroupCooldownTime(groupId)` retorna o cooldown restante do grupo em milissegundos. Retorna `-1` quando o grupo é desconhecido ou não está em cooldown. Use `Enums.SpellGroups`.
- `Spells.castAt(words, x, y, z)` envia uma solicitação de spell de mira visando um tile. Retorna `true` quando o pacote foi enviado, ou `nil` quando a solicitação não pôde ser enviada, incluindo versões do cliente anteriores a 15.25 ou `words` vazio. O retorno `true` significa que a solicitação foi enviada, não que o servidor aceitou o lançamento.
<!-- current-core-api:end -->

---
sidebar_position: 0
---

# Runtime Lua

O ZeroBot utiliza LuaJIT e carrega automaticamente os arquivos de `Documents/ZeroBot/Scripts/core`. Esses arquivos expõem os globais documentados nesta seção; o script não deve carregar os arquivos do core novamente.

## Globais do ZeroBot

### `wait(milliseconds)`

Pausa o script atual pela quantidade solicitada de milissegundos. Um valor negativo gera um erro.

Use `wait` para sequenciar uma série curta de ações:

```lua
Game.talk("hi", Enums.TalkTypes.TALKTYPE_PRIVATE_PN)
wait(500)
Game.talk("trade", Enums.TalkTypes.TALKTYPE_PRIVATE_PN)
```

`wait` bloqueia o script atual durante a espera. Para trabalhos repetidos ou de longa duração, use um `Timer`.

### `dofile(path)`

Carrega e executa outro arquivo Lua. Caminhos relativos são resolvidos a partir de `Documents/ZeroBot/Scripts`.

Diferentemente da função padrão do Lua, a implementação do ZeroBot retorna `true` em caso de sucesso ou `nil, errorMessage` em caso de falha:

```lua
local ok, err = dofile("helpers_lib/inventory.lua")
if not ok then
    print(err)
    return
end
```

Prefira caminhos relativos em scripts que serão compartilhados com outros usuários.

### `HTTP.get(url[, headers])` e `HTTP.post(url, body[, headers])`

O core empacotado carrega `HTTP` automaticamente. `HTTP.get` e `HTTP.post` encapsulam os globais nativos `httpGet` e `httpPost` e fazem uma requisição HTTP ou HTTPS síncrona a partir do script atual. `httpPost` envia `body` como bytes brutos; strings Lua com bytes NUL são preservadas. `headers` é uma tabela opcional com nomes e valores do tipo string, como `{ ["Content-Type"] = "application/json" }`.

Ambas retornam uma tabela:

| Campo | Significado |
| --- | --- |
| `ok` | `true` somente quando a transferência termina com status HTTP 2xx. |
| `status` | Código de status HTTP, ou `0` se nenhuma resposta foi recebida. |
| `body` | Bytes da resposta como string Lua. Vazio quando a transferência falha. |
| `error` | Erro de transferência ou validação, ou `nil` quando uma resposta HTTP termina, inclusive com status 4xx/5xx. |

```lua
local url = "https://example.com/" -- substitua pelo seu endpoint
local response = HTTP.get(url, { Accept = "application/json" })
if not response.ok then
    print(response.error or ("HTTP " .. tostring(response.status)))
end

local posted = HTTP.post(url, "hello", { ["Content-Type"] = "text/plain" })
```

A URL deve começar com `http://` ou `https://`; redirecionamentos não são seguidos. Os corpos da requisição e da resposta têm limite de 1 MiB cada, a URL de 8 KiB e os headers de 16 entradas. O timeout de conexão é de 3 segundos e o total de 8 segundos. `Host`, `Content-Length` e `Transfer-Encoding` são controlados pelo cliente e não podem ser informados em `headers`. A API retorna a resposta em memória e não a grava nem executa. A requisição bloqueia o script que a chamou até terminar ou atingir o timeout.

## Funções padrão modificadas

- `print(...)` junta argumentos compatíveis do tipo string/número com tabulações e envia o resultado para a saída de debug do ZeroBot. Use `JSON.encode(value)` antes de imprimir uma tabela.
- `require("ffi")` sempre gera um erro no ambiente de scripting de produção.
- `os.execute(...)`, `io.popen(...)` e `os.remove(...)` estão desativadas. Chamá-las não executa a operação solicitada; apenas imprime uma mensagem de função desativada.
- O core inicializa o gerador aleatório do Lua com `os.time()` durante o carregamento.

Essas restrições fazem parte do ambiente de scripting de produção. Scripts compartilhados não devem depender de contorná-las.

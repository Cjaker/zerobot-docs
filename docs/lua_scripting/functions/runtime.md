---
sidebar_position: 0
---

# Lua runtime

ZeroBot embeds LuaJIT and automatically loads the files in `Documents/ZeroBot/Scripts/core`. Those files expose the globals documented in this section; scripts must not load the core files again.

## ZeroBot globals

### `wait(milliseconds)`

Pauses the current script for the requested number of milliseconds. A negative value raises an error.

Use `wait` to sequence a short series of actions:

```lua
Game.talk("hi", Enums.TalkTypes.TALKTYPE_PRIVATE_PN)
wait(500)
Game.talk("trade", Enums.TalkTypes.TALKTYPE_PRIVATE_PN)
```

`wait` blocks the current script while it sleeps. Use a `Timer` for repeated or long-running work.

### `dofile(path)`

Loads and executes another Lua file. Relative paths are resolved from `Documents/ZeroBot/Scripts`.

Unlike the standard Lua function, ZeroBot's implementation returns `true` on success or `nil, errorMessage` on failure:

```lua
local ok, err = dofile("helpers_lib/inventory.lua")
if not ok then
    print(err)
    return
end
```

Prefer relative paths in scripts that will be shared with other users.

### `HTTP.get(url[, headers])` and `HTTP.post(url, body[, headers])`

The packaged core library loads `HTTP` automatically. `HTTP.get` and `HTTP.post` wrap the native `httpGet` and `httpPost` globals and make a synchronous HTTP or HTTPS request from the current script. `httpPost` sends `body` as raw bytes; Lua strings containing NUL bytes are preserved. `headers` is an optional table with string names and string values, such as `{ ["Content-Type"] = "application/json" }`.

Both functions return a table:

| Field | Meaning |
| --- | --- |
| `ok` | `true` only when the transfer succeeds with an HTTP 2xx status. |
| `status` | HTTP status code, or `0` if no response was received. |
| `body` | Response bytes as a Lua string. Empty when the transfer fails. |
| `error` | Transfer or validation error, or `nil` when an HTTP response completes, including 4xx/5xx responses. |

```lua
local url = "https://example.com/" -- replace with your endpoint
local response = HTTP.get(url, { Accept = "application/json" })
if not response.ok then
    print(response.error or ("HTTP " .. tostring(response.status)))
end

local posted = HTTP.post(url, "hello", { ["Content-Type"] = "text/plain" })
```

URLs must start with `http://` or `https://`; redirects are not followed. The request and response bodies are limited to 1 MiB each, URLs to 8 KiB, and headers to 16 entries. Connection timeout is 3 seconds and total timeout is 8 seconds. `Host`, `Content-Length`, and `Transfer-Encoding` are managed by the client and cannot be supplied in `headers`. The API returns the response in memory and does not save or execute it. A request blocks its calling script until it completes or times out.

## Modified standard functions

- `print(...)` joins compatible string/number arguments with tab characters and writes the result through ZeroBot's debug output. Use `JSON.encode(value)` before printing a table.
- `require("ffi")` always raises an error in the production scripting environment.
- `os.execute(...)`, `io.popen(...)`, and `os.remove(...)` are disabled. Calling them does not perform the requested operation; it only prints a disabled-function message.
- The core seeds Lua's random number generator with `os.time()` while loading.

These restrictions are part of the production scripting environment. Shared scripts must not depend on bypassing them.

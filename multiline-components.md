# Multi-line components

How you create multi-line text within a component really depends on the renderer
you are using. At the moment there is only one renderer called
`buffer-renderer`. To create a multi-line text, just use `\n` anywhere.

To render the following

```txt
hello
world
```

You can use any of the following components

```lua
local function App()
    return {
        'Hello\nWorld'
    }
end
```

```lua
local function App()
    return {
        'Hello\n', 'World'
    }
end
```

```lua
local function App()
    return {
        'Hello', '\n', 'World'
    }
end
```

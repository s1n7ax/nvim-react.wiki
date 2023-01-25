# Using signal for reactivity

```lua
local Renderer = require('react.renderers.buffer-renderer')
local core = require('react.core')

local create_signal = core.create_signal

-- A signal is similar to a useState hook in react (except you can define them
-- outside a component)

-- You can pass in an initial value to create_signal(<initial value>)

-- create_signal returns a getter and a setter function

-- When you call getter function, it returns the latest value
-- When you call the setter function with a value, it sets the current value
-- to the passed one
local info, set_info = create_signal({
    name = 's1n7ax'
})

local function App()
    local render = {}

    local name = info().name
    local score = info().score

    table.insert(render, 'Welcome ' .. name)

    if not score then
        return render
    end

    local result

    if score > 70 then
        result = 'A'
    elseif score > 50 then
        result = 'B'
    elseif score > 40 then
        result = 'C'
    elseif score > 30 then
        result = 'D'
    else
        result = 'F'
    end

    table.insert(render, '\n')
    table.insert(render, 'Your result is :: ' .. result)

    return render
end

-- vim defer fn call the given callback function after given number of
-- milliseconds
-- set_name is a signal, so following statement will set the signal value to
-- 'changed' after 2000 milliseconds
vim.defer_fn(function()
    set_info({
        name = info().name,
        score = 70
    })
end, 2000)

local buffer = vim.api.nvim_create_buf(false, true)

local win_conf = {
    width = 100,
    height = 100,
    relative = 'editor',
    row = 1,
    col = 1,
}

vim.api.nvim_open_win(buffer, true, win_conf)

Renderer:new({
    buffer = buffer
}):render(App)
```

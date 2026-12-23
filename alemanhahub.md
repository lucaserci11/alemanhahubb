end))

    keepConnection(UserInputService.InputChanged:Connect(function(input)
        if dragging and dragInput and input == dragInput then
            local delta = input.Position - dragStart
            Main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end))
end

-- Global cleanup used when the script is executed again.
ENV.ALEMANHA_HUB_CLEANUP = function()
    Settings.Enabled = false
    EnableToken = EnableToken + 1
    CounterToken = CounterToken + 1

    for _, hook in ipairs(HookedMethods) do
        if hook.module[hook.key] == hook.wrapper then
            hook.module[hook.key] = hook.original
        end
    end
    table.clear(HookedMethods)

    if AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        pcall(Block.Unblock)
    end

    for _, connection in ipairs(Connections) do
        safeDisconnect(connection)
    end

    for _, connections in pairs(CharacterConnections) do
        for _, connection in ipairs(connections) do
            safeDisconnect(connection)
        end
    end

    pcall(function()
        ScreenGui:Destroy()
    end)
end

log("Loaded. Auto Parry starts OFF. Incoming direction filter, server-timed M1/M2 parry, and confirmed-hit Auto Counter (+1s retry window) are ready.")

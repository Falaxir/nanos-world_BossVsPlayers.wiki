To create a new BossModel, you must have at least 1 function and a `Package:Export` to properly export your function to the gamemode so that the gamemode can process this ability.
* 1 Lua file is 1 BossModel! keep it simple

Exemple if you want to create a `Trump` Boss, create a new lua file `Trump.lua`:
```
function BossModel_Trump(player, BossData)
    -- Minimum Required
    local BossCharacter = BossCreateStartRound(BossData, "INSERT YOUR BOSS ASSET")
    player:Possess(BossCharacter)
    -- End minimum required
end

Package:Export("BossModel_Trump", BossModel_Trump)
```
* Simply name your function BossModel_[NAME].
* Replace `INSERT YOUR BOSS ASSET` by your new Boss asset
* Then on Package:Export, put your function name on the first parameter, then the function at the second one.

Once that done, you can go to your Boss config json file, then put the function name to `BossModelFunction`!
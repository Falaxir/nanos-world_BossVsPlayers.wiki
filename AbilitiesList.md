To create a new ability, you must have at least 1 function and a `Package:Export` to properly export your function to the gamemode so that the gamemode can process this ability.
* 1 Lua file is 1 ability! keep it simple

Exemple if you want to create a `Jump` Ability, create a new lua file `Jump.lua`:
```
function Ability_Jump(player)
   -- Your ability function
end

Package:Export("Ability_Jump", Ability_Jump)
```
* Simply name your function Ability_[NAME].
* Then on Package:Export, put your function name on the first parameter, then the function at the second one.

Once that done, you can go to your Boss config json file, then put the function name to ability category!
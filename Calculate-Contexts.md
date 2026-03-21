High Roller implements several new calculate contexts for interacting with Dice. Every context has access to `context.hrlr_die`, which is the card object of the relevant Die.

***

#### context.hrlr_dice_mod
This context is used to modify each Die's roll (including within rerolls). Return `hrlr_roll_value = x` in a calculate function's return table to set the roll's value to x.
```lua
if context.hrlr_dice_mod then
```
```lua
context.hrlr_die
context.hrlr_dice_mod -- boolean value to flag this context, always TRUE
context.hrlr_die_sides -- the number of sides that the currently rolling Die has
context.hrlr_roll_value -- the current value of the roll, before this calculating object potentially modifies it.
                        -- this updates similar to the numerator and denominator during context.mod_probability
```

***

#### context.hrlr_modify_bounds
This context is used to modify the minimum and maximum value of a Die's roll (only once for the whole rolling process). Return `hrlr_min_mod = x` and/or `hrlr_max_mod = y` in a calculate function's return table to **add** (not set) x and y to the lower and upper bounds respectively.
```lua
if context.hrlr_modify_bounds then
```
```lua
context.hrlr_die
context.hrlr_modify_bounds -- boolean value to flag this context, always TRUE
context.hrlr_die_sides -- the number of sides that the currently rolling Die has
```

***

#### context.hrlr_add_rerolls
This context is used to make Dice roll multiple times, picking one specific roll out of that set to proceed with. Return `hrlr_rerolls = x` to make the Die reroll x times, and optionally return `hrlr_reroll_determiner = f` to have a custom function decide what the final roll should be. f should be a function that takes a table of numbers (the total set of rolls) as its only argument, and returns a single number.
```lua
if context.hrlr_add_rerolls then
```
```lua
context.hrlr_die
context.hrlr_add_rerolls -- boolean value to flag this context, always TRUE
context.hrlr_roll_value -- the initial roll value, before any rerolls but after context.hrlr_dice_mod runs
```

***

#### context.hrlr_post_roll
This context runs after the whole roll process is complete. There is nothing special you can return here.
```lua
if context.hrlr_post_roll then
```
```lua
context.hrlr_die
context.hrlr_post_roll -- boolean value to flag this context, always TRUE
context.hrlr_roll_value -- the final value that the Die rolled.
```
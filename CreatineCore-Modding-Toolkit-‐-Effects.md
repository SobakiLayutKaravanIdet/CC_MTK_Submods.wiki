CONTROL FLOW STATEMENTS

| Name | Syntax | Effect | Comment |
|---|---|---|---|
| `IF;ELSE_IF;ELSE` | `IF = { limit = { condition_1 } effect_1 } ELSE_IF = { limit = { condition_2 } effect_2 } ELSE = { effect_3 }` | IF statements allow to execute commands only if certain conditions are met | It serves as an equivalent of `any_owned = { limit = { owner = ... } owner = { ... }`. Each subsequent block does not require all three to be present. For example: `IF = { limit = { tag = PRU } any_pop = { militancy = 1 } } ELSE_IF = { limit = { tag = FRA } any_pop = { militancy = 2 } } ELSE = { militancy = 3 }` means if country is Prussia any POP will receive 1 militancy, if it's not Prussia but France all POPs will receive 2 militancy and if it's not Prussia and not France any country that see this effect will gain 3 militancy to its POPs. You can use blocks in different ways like `IF = {} ELSE = {}` or `IF = {} ELSE_IF = {}` without `ELSE` |
| `join_war` | Страна | Присоединяет страну к войне | `join_war = { ... }` |

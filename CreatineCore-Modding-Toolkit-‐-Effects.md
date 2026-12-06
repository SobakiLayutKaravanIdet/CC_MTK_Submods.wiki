## CONTROL FLOW STATEMENTS

| Name | Syntax | Effect | Comment |
|---|---|---|---|
| `IF;ELSE_IF;ELSE` | `IF = { limit = { condition_1 } effect_1 } ELSE_IF = { limit = { condition_2 } effect_2 } ELSE = { effect_3 }` | IF statements allow to execute commands only if certain conditions are met | It serves as an equivalent of `any_owned = { limit = { owner = ... } owner = { ... }`. Each subsequent block does not require all three to be present. For example: `IF = { limit = { tag = PRU } any_pop = { militancy = 1 } } ELSE_IF = { limit = { tag = FRA } any_pop = { militancy = 2 } } ELSE = { militancy = 3 }` means if country is Prussia any POP will receive 1 militancy, if it's not Prussia but France all POPs will receive 2 militancy and if it's not Prussia and not France any country that see this effect will gain 3 militancy to its POPs. You can use blocks in different ways like `IF = {} ELSE = {}` or `IF = {} ELSE_IF = {}` without `ELSE` |

## EVENT\DECISION EFFECTS 

| Name | Syntax | Effect | Scope | Comment |
|---|---|---|---|---|
| `assimilate` | `assimilate = { culture = culture_name religion = religion_name amount = % }` | Converts the specified percentage of POPs to the specified culture and (or) religion | POP | The vanilla `assimilate` effect works the same without the block. Can be used with just culture or just religion, as well as both together within the same block. |
|---|---|---|---|---|

## OTHER

| Name | Syntax | Effect | Comment |
|---|---|---|---|
| `goods_consumption` | `goods_consumption = { good_1 = amount good_2 = amount }` | Used to assign daily maintenance to in-game buildings (such as forts and railroads) using resources and their purchase. | Set this block after goods_cost={}. Up to 16 goods per building are enabled. Only buildings with `province = yes` are supported (forts, railroads, naval bases). Add a label with name `naval_base_expense` to country_budget.gui to see amount of money you spend to purchase goods for building maintenance. |
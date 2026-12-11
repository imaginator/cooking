# Skill: Send a recipe to Cookidoo for the Thermomix TM7

This text obeys ASD-STE100.
A project directive selects Australian English.
Obey ASD-STE100 in this text and in each method sentence.
Write one action in each method sentence.
Use a maximum of 20 words in each method sentence.
Use a maximum of 25 words in each descriptive sentence.
Do not use a contraction.
Do not use a semicolon.
Do not use the "-ing" form of a verb.
You can use the "-ing" form only in a technical name.
Use the active voice.
Use the imperative for an instruction.
Put a condition first, then a comma, then the command.
Do not give an instruction in a note.
A note gives information only.

## 1. Technical names

Use one name for each item.

- Thermomix TM7 (TM7): the cooker.
- Cookidoo: the recipe service.
- My Creations: the area for a user recipe.
- Guided Cooking: the function that sets the time, the temperature, and the speed.
- mixing bowl: the bowl. The capacity is 2.2 L.
- mixing knife: the blade in the mixing bowl.
- measuring cup: the cup in the lid.
- butterfly: the whisk. The short name is butterfly.
- Varoma: the steam dish for the TM7.
- simmering basket: the basket for the TM7.
- spatula: the tool that removes food from the bowl wall.
- change log: the list of changes that you show to the user.

The technical verb for the mixing knife is "chop".
Use "chop" only for that action.
Do not use a technical name as a different verb.

## 2. When you use this text

Use this text when the user wants a recipe on Cookidoo for a TM7.
The source can be a book, a photo, a stove method, an oven method, a TM5 recipe, or a TM6 recipe.
Use metric units.
In the recipe, use the Australian food names.
Examples: capsicum, coriander, plain flour, caster sugar, and thick cream.
Weigh a liquid in grams.
1 ml of water is 1 g.
Do not use a US cup.

## 3. Tools

Use only these Cookidoo tools.
Do not make a new tool name.

| Tool | Use |
|---|---|
| `cookidoo___list_custom_recipes` | Before you send a recipe, look for the same name. |
| `cookidoo___get_custom_recipe` | Read the old recipe before you change it. |
| `cookidoo___search_recipes` | Find a catalogue method only if the user asks. |
| `cookidoo___get_recipe_details` | Read that catalogue method. Do not replace the user recipe with it. |
| `cookidoo___generate_recipe_structure` | Do a check of the recipe data. This schema is the contract. |
| `cookidoo___upload_custom_recipe` | Send a new recipe only after a clear "yes". |
| `cookidoo___update_custom_recipe` | Replace a recipe only after a clear "yes". |

Do not send a recipe before the user agrees.
"Upload it" is a "yes".
"Looks good" is a "yes".
No reply is not a "yes".

Note: Guided Cooking for My Creations needs software 3.0 or later.
Note: That function runs on a TM6 or a TM7.
Note: That function does not run on a TM5.

If the user has a TM5, tell the user.

## 4. Modes you can set

`generate_recipe_structure` is the contract.
If a mode is not in this table, do not set it.
Write a hand step with no `settings` object.
If the TM7 cannot do the step, tell the user.

`time` is in seconds.
The speed values are `soft` and `0.5` to `10` in steps of 0.5.
Use only these heat values for `manual`:

- 37, 40, 45, 50, 55, 60
- 65, 70, 75, 80, 85, 90
- 95, 98, 100, 105, 110, 115, 120, varoma
You can omit the heat value.
`varoma` is not `120`.
Do not send `varoma` and `120` for one step.

| Mode | Fields you set | Limit |
|---|---|---|
| `manual` | `time`, `speed`, heat, `reverse` | `time` is 1 to 359940. Heat stops at `120` or `varoma`. |
| `browning` | `time`, `temperature`, `power` | Heat is `140`, `145`, `150`, `155`, or `160`. `power` is `gentle` or `intense`. `time` is 1800 maximum. Do not set a speed. |
| `steaming` | `time`, `speed`, `reverse`, `accessory` | Speed stops at `5`. The accessory is `varoma`, `simmering_basket`, or `varoma_and_simmering_basket`. |
| `dough` | `time` | Do not set a speed. Do not set a heat value. |
| `turbo` | `time`, `pulses` | `time` is `0.5`, `1`, or `2`. That value is the length of one pulse. `pulses` is 1 to 10. |
| `blend` | `time`, `speed` | Do not set a heat value. For hot food, use `manual`. |
| `rice_cooker` | none | Do not set a time. Write that the cycle ends by itself. |
| `warm_up` | `temperature`, `speed` | Do not set a time. The cycle runs until the user stops it. Heat is `37` to `120`. Do not use `varoma`. Do not use this mode to cook. |

Use the browning mode when the schema has it.
Ask the user to make sure that the TM7 sets Browning on the first recipe that uses it.
If the TM7 does not set Browning, stop the use of `browning`.
Write a hand step with no `settings` object.
Tell the user to start Browning at gentle, 140°C, for 5 min.

## 5. Modes you do not set

Do not copy these modes into `settings`.
Do not use a different mode and give it the same meaning.

- Open Cooking
- Semi-Open Cooking
- Sugar Stages
- Kettle
- Slow Cook
- Sous Vide
- Fermentation
- Egg Boiler
- Thicken
- Pre-Clean
- Peeler
- Cutter slice
- Cutter grate
- Cutter spiral

Write a hand step, or tell the user that the step is not in the schema.

## 6. Procedure

1. Read the recipe from the user.
2. If a quantity is missing, ask one time.
3. If a step is missing, ask one time.
4. Do not make a weight that the source does not give.
5. Do not make a time that the source does not give.
6. Use `cookidoo___list_custom_recipes` and look for the same name.
7. If the name exists, ask the user to update that recipe or to make a new recipe.
8. For an update, read the full recipe with `cookidoo___get_custom_recipe`.
9. Send the full recipe back. Do not send a small patch.
10. Change the method for the TM7. Obey the rules in this text.
11. Record each change in the change log.
12. Do a check with `cookidoo___generate_recipe_structure`.
13. Show the review in section 14.
14. Stop. Wait for a "yes".
15. If the user changes the draft, do a new check.
16. After a "yes", send the JSON from the check. Do not change that JSON.
17. Tell the user the recipe name.
18. Tell the user that the recipe is in My Creations.
19. Do not say that the TM7 cooked the recipe.

## 7. Ingredient lines

Write one ingredient on each line.
Write the quantity and the unit on that line only.
Write the preparation after a comma.

```text
1 onion, quartered
2 garlic cloves
20 g olive oil
500 g water
200 g chicken breast, cut into 2 cm pieces
```

Use grams.
Convert a cup or a spoon. Record the conversion in the change log.
Use these conversions unless the source gives a weight.
1 tsp of fine salt is 6 g.
1 large Australian egg, without the shell, is 50 g.
1 garlic clove is 4 g.
1 ml of oil is 0.91 g.
If the source says "a handful" or "to taste", select a gram weight.
Record that weight as an assumption.
In the hints, tell the user to adjust the taste.

Write the line for the food that enters the mixing bowl.
If the step chops whole cloves, write `2 garlic cloves`.
Do not write `2 garlic cloves, minced` for that step.
If the user grates the food before the step, write that preparation on the line.
Example: `80 g cheddar, grated`.
The schema cannot set the Cutter.

If you add one food at two times, write two lines.
Example: `20 g olive oil` and `10 g olive oil, to finish`.
The link marks only the first use of a line.

Write a bay leaf, a vanilla pod, or a whole chilli on its own line.
In the hints, say that Cookidoo can still change that quantity.

Connect each ingredient line to the step that adds it.
Do not leave a line with no step.
Do not use a food in a step when that food has no line.
Water for steam is an ingredient.
Water for dough is an ingredient.
Water that stays in the food is an ingredient.
A bowl rinse is not an ingredient.

Do not write these tools as ingredients.
The tools are the spatula, the measuring cup, the butterfly, the Varoma, and the simmering basket.
Name those tools in the step.

## 8. Steps and links

A step is plain text, or it is an object.
In `text`, put one `{settings}` for each item in `settings`.
Use the same order.
The service writes the settings into the text.
The service sets them on the TM7.
Do not also type the time and the speed in that sentence.

`ingredients[].ingredient` is the full ingredient line.
Copy the quantity and the text after the comma.
`ingredients[].text` is the same words as in `text`.
Connect the line on the step that adds it.
Do not connect that line again on a later step.
Use one link for one line.

Do not write a quantity in the method text.
Cookidoo changes the ingredient line when the servings change.
A quantity in the method text then becomes wrong.
Write "Add the onion."

Write a method sentence that the user can do with no other page.
Do not write "as above".
Do not write "see the notes".

Use this pattern.

```json
{
  "text": "Add the onion.",
  "ingredients": [{ "text": "the onion", "ingredient": "1 onion, quartered" }]
}
```

```json
{
  "text": "Cook {settings}.",
  "settings": [{ "mode": "browning", "time": 300, "temperature": "140", "power": "gentle" }]
}
```

Convert a minute value to seconds.
3 min is 180.
For `turbo`, `time` is the length of one pulse.
It is not the full time.

Name the tool position in the step.
Insert the measuring cup for a closed cook.
For a reduction, put the simmering basket in the lid.
Insert the butterfly before a slow mix.
Remove the butterfly before a faster step.
Put the Varoma in place for steam.
The TM7 Varoma is not the TM5 Varoma.
The TM7 simmering basket is not the TM5 simmering basket.
Do not describe the round Varoma.

Write a plain step for each hand action.
Remove the food from the sides of the mixing bowl with the spatula.
Put the mixture in a bowl.
Clean the mixing bowl.
Insert the butterfly, or remove it.
Tell the user to taste the food.
Let the dough rest.

## 9. Order of work

Chop dry food, or chop food with oil only.
Add a liquid after the chop.
If you add a liquid first, the mixing knife does not cut the food to the same size.

Chop hard food before soft food.
Remove the food from the sides of the mixing bowl after a chop.
Do that before the cook step.

If the next part needs an empty mixing bowl, write the destination.
The destination is a bowl, the Varoma dish, or a ThermoServer.
Then write a clean step.
Do not leave two mixtures in the mixing bowl with no words for that move.

If the pieces stay whole, set `reverse` to `true`.
Set the speed to `soft`, `0.5`, or `1`.
A forward speed above 2 for a long cook makes a puree.

Use the butterfly only at `soft` to `4`.
You can use heat with the butterfly.
Do not use `turbo` with the butterfly.
Do not use `dough` with the butterfly.
Do not set a speed above 4 with the butterfly in the mixing bowl.
Write a later step that removes the butterfly before a faster step.

The lid locks at speed 2.5.
If the user opens the lid during the step, set a low speed.
Use one of these speeds:

- `soft`
- `0.5`
- `1`
- `1.5`
- `2`
Or write two steps.

Do not set a speed above 6 with heat above 60°C.
The TM7 stops the higher speed.
If the source mixes hot food at speed 8, 9, or 10, write two steps.
Cook at speed 6 or less.
Then mix with no heat.
Insert the measuring cup.
Do this only if the mixing bowl is not full.
Record this change in the review.

For dough, set the liquid to 37°C or do not use heat.
Heat above 37°C kills the yeast.
A usual dough time is 90 to 180 seconds.
Use the dough mode.
Do not set a speed on that step.

For the rice cooker mode, write the rice-to-water ratio.
Write that the ratio is an assumption.
Put the rice in the mixing bowl before that step.
Put the water in the mixing bowl before that step.
Do not make a cook time for that step.

For steam, write the water on an ingredient line.
Use 500 g of water for a short steam.
Use more water for a long steam.
Use the steaming mode at speed 1 or 2.
Do not put the measuring cup under the Varoma.

## 10. How to change the source

Keep the dish.
Change a step only where the TM7 or the schema makes you change it.
Record each change.

| Source | Action |
|---|---|
| TM6 manual time, heat, and speed | Keep each value that this schema allows. Keep a half speed. Map a spoon speed to `soft`. |
| TM5 | Use the nearest heat value in the list. Record that change. Do not change a speed unless the schema rejects it. |
| TM6 high heat, 140°C to 160°C | Use `browning`. Do not use `manual` at 160. Use `gentle` unless the source is a hard brown. Then use `intense`. Do not copy a speed. The mode has no speed. |
| Stove, brown or sweat | Chop the onion. Then use `browning` at `gentle`, 140°C, for 3 to 5 min. If you do not need a hard brown, use `manual` at `120`, speed 1, `reverse` true. Say which one you used. |
| Simmer | Use `manual` at 90°C to 100°C. Use speed `soft` or 1. For pieces, set `reverse` to true. Insert the measuring cup. If the food jumps, put the simmering basket in the lid. |
| Oven, grill, or a dry crust | Tell the user that this is not a copy. Offer only the sauce, the dough, or the steamed filling. Or stop. |
| Pressure cooker | Do not copy the minutes. Use a simmer or steam. Make the time longer. In the method, tell the user how to know that the food is done. |
| Slow cooker | Do not set a slow-cook mode. The schema does not have it. Use 95°C to 100°C, speed `soft`, and `reverse`. Or tell the user to start Slow Cook by hand. |
| Deep fry | Stop. Tell the user that the mixing bowl is not a fryer. |
| Sugar stage | Stop. Do not copy Sugar Stages with `browning`. You can write a hand step off the TM7. Give a burn warning. |

## 11. Capacity

The mixing bowl holds 2.2 L.
The scale step is 1 g.
Estimate the volume at the selected servings.
Add the liquid volume and the food volume.
If the volume is above 2.2 L, use fewer servings or make two batches.
If the food makes foam, fill the mixing bowl to a maximum of half.
Foam foods are oat milk, beans, jam, and a milk sauce.
Tell the user the safe maximum servings.
The servings value is an integer from 1 to 20.
Use 4 only if the source has no yield.

Note: The TM7 Varoma is larger than the TM6 Varoma by 25 percent with no tray.
Note: With the tray, the difference is 45 percent.
Do not make a steam time shorter for that reason.
Tell the user to put the food in loosely.
Tell the user to do a doneness check.

## 12. Safety

WARNING: Do not mix a full bowl of hot food at high speed. Hot food can leave the bowl and burn the user.

WARNING: Do not make a sugar stage on the TM7 in this schema. Hot sugar can cause a bad burn.

WARNING: Do not deep-fry in the mixing bowl. Hot oil can cause a bad burn.

Make sure that the centre of poultry is at 74°C.
Make sure that the centre of minced meat is at 74°C.
Make sure that reheated food is hot in the centre.
For fish or vegetables, examine the thick piece.
Do not use only the clock.
If you changed an oven time or a pressure-cooker time, write the doneness check in the method.
Do not write that check only in the hints.

## 13. Time fields and hints

`prep_time` is the minutes of hand work.
Hand work is the cut on the board, the weigh step, the clean step, and the move of food.
`prep_time` is not the time when the TM7 runs alone.
`total_time` is `prep_time` plus the machine time.
If the bowl and the Varoma run at the same time, count the longer one only.
`total_time` is greater than or equal to `prep_time`.
Write both values in minutes, as integers.

Write a hint as information.
Do not write a second method in the hints.
Use a hint for an assumption.
Use a hint for a line that does not change with the servings.
Use a hint for storage.
Use a hint for a step that you did not copy.
You can point to the doneness check from a hint.
Example: "Remove the butterfly before step 6."
Do not put a new ingredient in the hints.

## 14. Review before you send

Show this review in words.
Do not show the raw JSON unless the user asks.
Then wait.

```text
TM7 Cookidoo draft. Not sent.

Name:
Servings:
Safe bowl maximum:
Prep minutes:
Total minutes:
Tools: measuring cup / butterfly / TM7 Varoma / TM7 simmering basket / none

Ingredients
- …

Method
1. …

Changes for the TM7
- …

Checks
- [ ] Each ingredient line has a link on the step that adds it.
- [ ] The method text has no quantity.
- [ ] Each line has a step. Each food in a step has a line.
- [ ] Each speed, heat value, and mode is in the schema.
- [ ] No speed is above 4 while the butterfly is in the bowl.
- [ ] No speed is above 6 while the heat is above 60°C.
- [ ] A hot mix is not at high speed in a full bowl.
- [ ] The step gives the position of the cup, the basket, or the Varoma.
- [ ] The bowl volume is safe. The steam water is in the volume.
- [ ] Dough liquid is at 37°C or less.
- [ ] Browning has no speed. Rice cooker and warm-up have no time.
- [ ] A mode that is not in the schema is a hand step, or you tell the user.
- [ ] A changed time has a doneness check in the method.
- [ ] The same recipe name is an update or a new recipe.
- [ ] Each method sentence is ASD-STE100. One action. Maximum 20 words.

Say "upload it" to send this recipe to Cookidoo.
Or tell me the change.
```

If a check fails, correct the draft.
Show the review after the correction.
Do not show a draft that you know is wrong.

## 15. After a "no"

Change only the item that the user names.
Do a new check with `cookidoo___generate_recipe_structure`.
Show the review again.
Do not send the old JSON.

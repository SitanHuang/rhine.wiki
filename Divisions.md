A division consists of soldiers, light equipments and heavy equipments.

## Selecting divisions
By **left-clicking** provinces, the divisions on that province will be added to the Selection list, you can select divisions in **multiple** provinces by holding shift.

All selected divisions are shown in the **right panel**. **Hovering** each can give you details of each.
Right click to set division path. Hold shift and right click will set path from the end point from the previous path.

Press ESC can remove the last division from the selection list.
Press the name of a division in the right panel can deselect all others but that one.
### Strength
The soft & hard attack depends on the terrain, skill, supply, encircle penalty and # of alive soldiers.

### Encircle Penalty
Even under full supply, the strength of divisions will be deducted by:
```
EP Deduction In Strength = [(number of adjacent enemy blocks) - 1] / 4 * Strength
```
**Note: Adjacent applies to horizontal & vertical only.**

### Skill

**Newly created divisions will have low skills and will increase automatically.** (Starting from 0.6.4)

Skills will increase by the 4th root of the difference between enemy divisions during a battle.

Strength is then multiplied by the skill.

Skill can be viewd by **hovering** selected divisions in right pane.

### Out-of-supply
For supply lines, visit [here](https://github.com/SitanHuang/rhine/wiki/Logistics-Tab#supplies).
10% of alive soldiers will starve to death per turn once out-of-supply.

## Movement
By **right-clicking** provinces, all selected divisions will route to that province.

### Retreat
Units will retreat if the % of alive soldiers is lower than the % set under the `Policy` tab.

### Speed
The speed of divisions are affected mainly by its manpower, soft equipments and terrains.

For example, `4.7km/h` in the game means maximum 4.7 provinces per turn.

**Divisions in a defensive combat cannot move unless retreated**

## Combat status
If any, the small squares on the top-left corner of provinces indicate the average % toward victory of all divisions executing offensive orders.

The color of the small squares is the % of a range between red to green.

If your divisions are defending, you can check the small squares of the enemy province.

By **hovering** those small squares, the accurate % toward victory will be shown.
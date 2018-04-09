## Cities
The number of cities is counted as the # of provinces with the [Urban](https://github.com/SitanHuang/rhine/wiki/Terrains#urban) terrain

## Recruitable Manpower
Manpower represents the pool of people available for military service.
It is spent in [deploying](https://github.com/SitanHuang/rhine/wiki/Deploy-tab) new divisions and reinforcing combat divisions through [supply lines](https://github.com/SitanHuang/rhine/wiki/Logistics-Tab#supplies).

Recruitable Manpower grow exponentially over time.

The # of cities affect this number.

### Casualties
Casualties can lose Recruitable Manpower, it can happen when:
* in battle casualties
* out-of-supply starvation

Normally, a division with less than full health will be reinforced, unless:
* supply line is longer than 20 blocks
* supply line is blocked
* no recruitable manpower left

A divsion with less than full health will have proportional strengths. [More here.](https://github.com/SitanHuang/rhine/wiki/Divisions)

## Factories
Factories produce equipments used in deploying new a division.

Factories also produce construction points which currently are used for building new factories.

The above happen once a turn.

New factories can be built in any terrain of friendly territory, the maximum building slots varies in terrains. It can be **captured and utilized** by the enemy.

The number of factories in each province can be viewed from `Toggle Factories View` button;

### Production ratio
Can be adjusted by the slider under `Production Ratio`. The numbers below indicate how many factories are producing light or heavy equipments.

## Supplies
All divisions must be supplied by at least one city. Without any supply, a division will starve.

The button `Toggle Supplies View` will show numbers on the map that indicates how many cities are supplying a province.

Supplies of individual divisions can be viewed by selecting divisions and hover on their names on the right pane.
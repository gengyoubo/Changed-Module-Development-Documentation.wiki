This tutorial is somewhat similar to the principles of special latex, but the difference is that this tutorial will analyze the principles of the display screen when a dicord player enters the game.
# PatreonBenefits.java
This one manages two elements:
> Reading special latex files
> Reads if the player is in discord, and the leveling.
The second one is mainly explained here.
```
public enum Tier {
        NONE(-1),
        LEVEL0(0),
        LEVEL1(1),
        LEVEL2(2),
        LEVEL3(3),
        LEVEL4(4);

        final int value;

        Tier(int value) {
            this.value = value;
        }

        public static Tier ofValue(int v) {
            for (Tier l : Tier.values())
                if (l.value == v)
                    return l;
            return null;
        }
    }
```
Tier is an enumeration type used to represent the level of a player in a game. The enumeration uses integer values (value fields) to represent the logical meaning of each tier.
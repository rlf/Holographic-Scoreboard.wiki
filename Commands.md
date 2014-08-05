# Table of Content
1. [Introduction](#introduction)
2. [Commands](#commands)
    1. [Create Command](#create)

# Introduction
The commands listed below uses the following syntax:

```/command <mandatory> [optional] [this|or|that]```

Meaning anything in `<>` must be present for the command to be successful (without the brackets), anything in `[]` MAY be present (is optional), and anything separated with a `|`, will be either one or the other.

# Commands

```
Holographic Scoreboard v1.3.4 by R4zorax
/hgs list                                           - Lists all the current scoreboards
/hgs create <id> <interval> <player|console> <cmd>  - Creates a new board
/hgs move <id>                                      - Moves the board to your current position.
/hgs move <id> <x> <y> <z> [world]                  - Moves the board to the supplied position
/hgs remove <id>                                    - Removes the board
/hgs reload                                         - Reloads configuration
/hgs save                                           - Saves configuration
/hgs cleanup                                        - Removes all holograms
/hgs refresh [id]                                   - Refreshes scoreboards now
```

## Create Command
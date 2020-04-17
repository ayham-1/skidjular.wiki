# Welcome to the skidjular wiki!

## Features:

+ Project list manegment.
+ Day-Based project manegment.
+ Modification/Access history.
+ Integration with todo(app not ready yet).

## Commands:
+ `skidjular init`
   - creates a skidjular directory in `$(pwd)`
+ `skidjular proj add $(name)`
   - Adds `$(name)` to list of projects.
+ `skidjular proj rm $(name)`
   - Removes `$(name)` from list of projects.
+ `skidjular proj list/ls`
   - Outputs to stdout the project list.
+ `skidjular skids init`
   - creates the next uncreated week.
+ `skidjular skids init now`
   - Force creates the week.
+ `skidjular skids this`
   - Outputs to stdout this week's project.
+ `skidjular set`
   - sets next unset week's projects interactively.
+ `skidjular history`
   - outputs to stdout the history.
+ `skidjular info`
   - outpus to stdout information about skids directory
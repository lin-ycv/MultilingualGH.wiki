#### Components with the same full name cannot be annotated differently
> Unfortunately this is how it is. Still looking for solutions, preferably one that doesn't complicates translation process<br>
> Priority: Low
#### Translation file format is terrible
> Considering other formating, but not something to be changed soon<br>
> Priority: Low
***
### Fixed
#### Sometimes an error occurs (1. Solution exception:One or more errors occurred.) and stops the plugin from annotating
> Fixed in version: 0.4.1
> - A weird case where an array of 1 item would return out of index when retriving said item using [0]. Fixed with foreach loop.<br>
> - In a specific situation, where a component that creates other components and deletes itself triggers recompute, NullReferenceException gets triggered and hangs the plugin. Fixed by manually calling the SolveInstance instead of relying on ExpireSolution.
#### Components with the same full name cannot be annotated differently
> Unfortunately this is how it is. Still looking for solutions, preferably one that doesn't complicates translation process<br>
> Priority: Low
#### Translation file format is terrible
> Considering other formatting, but not something to be changed soon<br>
> Priority: Low
***
### Fixed
#### Sometimes an error occurs (1. Solution exception:One or more errors occurred.) and stops the plugin from annotating
> Fixed in version: 0.5.0<br>
> Due to use of multithreading, synchronization errors may occur under specific situations. Parallel tasking has been removed to prevent this situation. If you are experiencing this issue, please make sure you're on the latest release.
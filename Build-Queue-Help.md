## Overview ##

If MMT was started with a server (i.e. by command "server on 8080") the build queue can be observed on the page "http://localhost:8080/buildqueue.html". 

The page starts with a box to control the refresh rate. Periodic refresh is needed to observe the changing queue state.
It follows the actual build queue that should get empty after some time. The top entry (if any) should be the currently "running" job.

Below the build queue is a list of blocked jobs whose dependencies could not be found.
These jobs are processed nevertheless after the actual build queue became empty. Usually
dependencies (that can be found) are simply inserted into the build queue automatically before the requested job.

At the end all finished jobs processed via the queue are shown (at most 200) with there result information.
(After more than 200 jobs the bottom 100 jobs are removed.)

### Queue Entries ###

For a queue entry usually only the relative name within an archive is shown, the target in parenthesis and the list of dependencies in square brackets. For directory tasks also the group and repository name separated by a slash are shown.

The top queue entry may be shown with a leading "running" string.

### Blocked Entries ###

Blocked entries are those whose dependencies could not be computed. They are displayed like queue entries with their missing dependencies.

### Finished Entries ###

Finished entries have been processed via the queue. They are shown with their build result possibly including a list of provided modules. More recently finished entries are shown nearer to the top.

The page starts with a box to control the refresh rate. Periodic refresh is needed to observe the changing queue state.
It follows the actual build queue that should get empty after some time. The top entry (if any) should be the currently "running" job.

Below the build queue is a list of blocked jobs whose dependencies could not be found.
These jobs are processed nevertheless after the actual build queue became empty. Usually
dependencies (that can be found) are simply inserted into the build queue automatically before the requested job.

At the end all finished jobs processed via the queue are shown (at most 200) with there result information.
(After more than 200 jobs the bottom 100 jobs are removed.)

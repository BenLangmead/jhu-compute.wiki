The [Homewood High Performance Cluster] ([HHPC]) is the main computing resource available to us.  The Langmead Lab owns a "share" of the cluster.  This gives us priority access to about 8 of its worker nodes, but we can also use a much larger fraction of the cluster, albeit with reduced priority.  Programs and scripts ("jobs") can be run on the worker nodes by submitting them via the batch scheduler.  [HHPC] uses [TORQUE](http://en.wikipedia.org/wiki/TORQUE_Resource_Manager)/[Maui](http://en.wikipedia.org/wiki/Maui_Cluster_Scheduler) for this purpose, but it works a lot like other batch schedulers you have be familiar with, such as Sun Grid Engine (SGE).  See the HHPC [Cluster Information page] for details on software installed on the workers and how to schedule jobs.

Besides the worker nodes, the Langmead Lab also owns two dedicated nodes that aren't part of the worker pool.  If you need to do "interactive" work -- as opposed to "batch" work -- then you can log into

When working interactively on cluster nodes, it's always a good idea to learn all about the `screen` command.  `screen` is your friend.

[Homewood High Performance Cluster]: https://hhpc.idies.jhu.edu/wiki/index.php/Main_Page
[HHPC]: https://hhpc.idies.jhu.edu/wiki/index.php/Main_Page
[Cluster Information page]: https://hhpc.idies.jhu.edu/wiki/index.php/Cluster_Information
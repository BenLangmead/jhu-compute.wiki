We have access to the [Stampede 2](https://www.tacc.utexas.edu/systems/stampede2) resource at the [Texas Advanced Computing Center (TACC)](https://www.tacc.utexas.edu).  To get an account to use it, you must:

* Create an account on the [XSEDE user portal](https://portal.xsede.org/#/guest)
* Send me an email, that includes your username, requesting that I add you to the relevant projects

When you want to access any XSEDE resource, including Stampede, you first have to log into `login.xsede.org`, the [XSEDE single sign-on hub](https://www.xsede.org/web/xup/single-sign-on-hub).  If you are just starting out with XSEDE resources, I recommend you read the information on the [single sign-on page](https://www.xsede.org/web/xup/single-sign-on-hub).

So to log into Stampede 2, you take two steps:

* `ssh -l <user>@login.xsede.org`
* `gsissh -p 2222 <user>@stampede2.tacc.utexas.edu`

More documentation on Stampede 2:

* [Running Jobs on the Stampede2 Compute Nodes](https://portal.tacc.utexas.edu/user-guides/stampede2#running)
* [Stampede 2 production queues](https://portal.tacc.utexas.edu/user-guides/stampede2#table-stampede2queues)
* [Stampede 2 shared file systems](https://portal.tacc.utexas.edu/user-guides/stampede2#overview-sharedfilesystems)
    * `$HOME` (10GB), `$WORK` (1TB) or `$SCRATCH` (many PB)
* [Stampede phase 1 KNL nodes](https://portal.tacc.utexas.edu/user-guides/stampede2#overview-phase1computenodes)

To perform data transfers into and out of XSEDE resources, including Stampede 2, you will need a sign up for a globus account, and you will need to add your XSEDE account to your globus profile.  Relevant instructions:

* [Sign up for globus](https://www.globus.org)
* [Add your XSEDE account](https://portal.xsede.org/software/globus#addxsede)
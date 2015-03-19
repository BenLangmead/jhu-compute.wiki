We don't have root access and the cluster administrators aren't able to respond to requests to install new software, so it's pretty much up to us to install software, and we must do so as non-root users.

Please try to put software packages that others might also find useful in the shared software directory: `/scratch0/langmead-fs1/shared/`.  I have an environment variable `SHARED_DIR` that points there.

Some tools installed there:
* [Python](https://www.python.org/) ([Anaconda](http://continuum.io/downloads) distribution): `$SHARED_DIR/anaconda`
* [PyPy](http://pypy.org/): `$SHARED_DIR/pypy-*` ([Portable PyPy](https://github.com/squeaky-pl/portable-pypy))
* [Oracle JDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html): `$SHARED_DIR/jdk1.7.*`
* [Oracle JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html): `$SHARED_DIR/jdk1.8.*`
* [Scala](http://www.scala-lang.org/): `$SHARED_DIR/scala-*`
* [Spark](http://spark.apache.org/): `$SHARED_DIR/spark-*`
* [Bowtie](http://bowtie-bio.sourceforge.net/index.shtml): `$SHARED_DIR/bowtie-*`
* [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2): `$SHARED_DIR/bowtie2-*`
* [SAMtools](http://samtools.sourceforge.net/): `$SHARED_DIR/samtools-*`
* [TopHat](http://tophat.cbcb.umd.edu/): `$SHARED_DIR/tophat-*`

Note that because we're installing as non-root users and we're all in the same `langmead` group, it's not possible for other users to later write to the install directory (unless we make them world read/writable).  This can be a problem e.g. if one user wants to install a Python package but the Python install was made by another user.
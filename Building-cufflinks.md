Some instructions on how to build Cufflinks from source on HHPC.  I did all this on `langmead-login`.

1. `git clone git@github.com:cole-trapnell-lab/cufflinks.git` (or `git clone git@github.com:BenLangmead/cufflinks.git` for my fork)
2. `cd cufflinks`
3. `sh autogen.sh`
4. `mkdir -p src/libbam/lib src/libbam/include/bam`
5. `cp /scratch0/langmead-fs1/shared/samtools-1.2/*.a src/libbam/lib/`
6. `cp /scratch0/langmead-fs1/shared/samtools-1.2/*.h src/libbam/include/bam/`
7. `export BOOST_ROOT=/scratch0/langmead-fs1/shared/boost_1_47_0`
8. ``./configure --prefix=`pwd`/install-root --with-bam=`pwd`/src/libbam``
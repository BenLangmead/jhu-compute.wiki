Some instructions on how to build Cufflinks from source on HHPC.  I did all this on `langmead-login`.

1. `git clone git@github.com:cole-trapnell-lab/cufflinks.git` (or `git clone git@github.com:BenLangmead/cufflinks.git` for my fork)
2. `sh autogen.sh`
3. `mkdir -p src/libbam/lib src/libbam/include/bam`
4. `cp /scratch0/langmead-fs1/shared/samtools-1.2/*.a src/libbam/lib/`
5. `cp /scratch0/langmead-fs1/shared/samtools-1.2/*.h src/libbam/include/bam/`
6. `./configure`
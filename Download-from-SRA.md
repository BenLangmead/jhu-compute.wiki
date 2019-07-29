Downloading from SRA is a common task for us.
It's also not completely straightforward.

First, it's helpful to know there's some fairly up-to-date info from the SRA folks themselves:
https://github.com/ncbi/sra-tools/wiki

Those pages appear to be updated from time to time.

As of 2019-07-29 the most consistently stable approach to downloading
from SRA (public data) is to use the following strategy:

* prefetch https to download cSRA formatted files
* parallel-fastq-dump to convert from cSRA to actual FASTQ

`parallel-fastq-dump` allows the use of multiple CPU cores;
it essentially wraps the call to `fastq-dump` and starts up multiple processes passing on the `fastq-dump` specific options.  We have found this to consistently work with certain options (e.g. `--split-3`?) better than `fasterq-dump`.

If for some reason `parallel-fastq-dump` isn't available, you can fall back to using good old `fastq-dump` it'll just be slower (and the options may be a little different).


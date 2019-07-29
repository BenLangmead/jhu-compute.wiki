Downloading from SRA is a common task for us.
It's also not completely straightforward.

First, it's helpful to know there's some fairly up-to-date info from the SRA folks themselves:
https://github.com/ncbi/sra-tools/wiki

Those pages appear to be updated from time to time.

As of 2019-07-29 the most consistently stable approach to downloading
from SRA (public data) is to use the following strategy:

* prefetch HTTPS to download cSRA formatted files
* parallel-fastq-dump to convert from cSRA to actual FASTQ

generic `prefetch` command line:

`prefetch --max-size 200G -L info -t http -O <outputdir> <RUN_ACCESSION>`

working example:

`prefetch --max-size 200G -L info -t http -O ./ ERR204946`

If you do want to use Aspera for speed (and you know it'll work on your particular accession), just swap the `http` in the `-t` option with `fasp`.

`parallel-fastq-dump` allows the use of multiple CPU cores;
it essentially wraps the call to `fastq-dump` and starts up multiple processes passing on the `fastq-dump` specific options.  We have found this to consistently work with certain options (e.g. `--split-3`?) better than `fasterq-dump`.

generic `parallel-fastq-dump` command line:

```
parallel-fastq-dump --sra-id /path/to/downloaded_cSRA_files --threads <num_fastq_dump_processes> --tmpdir /path/to/temporary_working_dir -L info --split-3 --skip-technical --outdir ./ --gzip
```

NOTE: the argument to `--tmpdir` needs to exist before running the command.

working example:
```
parallel-fastq-dump --sra-id ./ERR204946.sra --threads 4 --tmpdir ./tmp -L info --split-3 --skip-technical --outdir ./ --gzip 
```

If for some reason `parallel-fastq-dump` isn't available, you can fall back to using good old `fastq-dump` it'll just be slower (and the options may be a little different).

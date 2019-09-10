We often use Singularity to run our Docker containers on HPC systems (e.g. MARCC, JHPCE, Stampede2).

This is typically the only way we can run containers on HPCs since Singularity doesn't require `root/sudo` to start a container.

Singularity can `pull` from a Docker repo (e.g. quay.io) and build a Singularity version of the Docker container image.

example:
`singularity pull docker://quay.io/benlangmead/recount-rs5:0.9.0`

This will either generate a `.simg` file if on the older Singularity version MARCC runs (`2.6.0-dist`) or it will be a `.sif` file is using the newer Singularity version which JHPCE runs (`3.3.0-rc.1.72.g58018d3`).

Turns out the older `.simg` files are forward compatible with the newer versions of Singularity---I'd guess the other way doens't work but I haven't tried it.




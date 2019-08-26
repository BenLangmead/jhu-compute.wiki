We work with Docker containers quite a bit in the lab.

Here is a very non-exhaustive list of some of the Docker issues we've run into.

# Manually removing a running container

If for some reason a container won't die/be killed/rm'd, you can manually remove it:

`rm -rf /var/lib/docker/<underlying_filesystem/<container_id>*`

Example:
`rm -rf /var/lib/docker/overlay2/4d1df8b6e31b5e4*`

Then do a:
`docker rm -f <container_id>`

And then make sure it's not in a network (e.g. `bridge`):
`docker network disconnect -f bridge <container_name>`
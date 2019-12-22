Now that you have docker set up on your computer there will be a few commands 
that you'll need to know.

# `docker-compose up [-df]`
While not strictly a *docker* command, we do use docker-compose as our primary
way of managing the actual running of docker. See [Docker Compose](https://github.com/cloyne/servers/wiki/Docker-Compose)
on how to set up a docker-compose file.

The command `docker-compose up` will run the file named `docker-compose.yaml`
and start up any services specified there. This will run in your current terminal,
allowing you to ^C the running services but blocking you from using that window.
If you aren't using something like [tmux](https://github.com/tmux/tmux) then you
likely will want to add the `-d` flag, which "detaches" the process from the
current terminal's stdout. To stop the processes when using `-d` run `docker-compose down`.
If you want to use a different file then add the 
`-f alternate-file.yaml` flag along with the different file you want to use.

An example usage of the command from the [clonm/docker-openldap](https://github.com/clonm/docker-openldap)
is

    docker-compose up -f docker-rocketchat.yaml -d

# `docker container prune`
This is how you remove old not in use docker containers.


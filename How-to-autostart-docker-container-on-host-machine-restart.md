## First approach `docker run --restart=always ...`
This one comes from documentation to `docker run`: https://docs.docker.com/engine/reference/run/#restart-policies-restart.

> **Examples**
> 
> `$ docker run --restart=always redis`
> 
> This will run the redis container with a restart policy of always so that if the container exits, Docker will restart it.
> 
> `$ docker run --restart=on-failure:10 redis`
> 
> This will run the redis container with a restart policy of on-failure and a maximum restart count of 10. If the redis container exits with a non-zero exit status more than 10 times in a row Docker will abort trying to restart the container. Providing a maximum restart limit is only valid for the on-failure policy.

## Second approach: use OS service control
This one comes from documentation for Docker Engine: https://docs.docker.com/engine/admin/host_integration/.
The point is simple in this: use `docker start $CID`.
> The examples below show configuration files for two popular process managers, upstart and systemd. In these examples, we’ll assume that we have already created a container to run Redis with --name=redis_server. These files define a new service that will be started after the docker daemon service has started.
>
> **upstart**
> 
> ```
description "Redis container"
author "Me"
start on filesystem and started docker
stop on runlevel [!2345]
respawn
script
  /usr/bin/docker start -a redis_server
end script
```
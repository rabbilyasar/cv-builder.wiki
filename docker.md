# Docker

Container operations

## Build

Create a docker image from a Docker file. Docker file is a step by step instruction of how to build your image.

Analogy => ISO files or snapshots of virtual machines.

Build process is Dockerfile -> Image.

## Up & Down

Image is blueprint.

Up: Image -> running machine.

Down: Destroys the running machine. Clears memory and configuration.

## Start & Stop

Stop - Turn OFF
Start - Turn ON


Build Image -> Up the container -> Stop the container -> Start container -> Down the container.

# Docker-compose

Build container

```nix
docker-compose build

# zsh alias
dcb
```

Up the container

```nix
docker-compose up

# zsh alias
dcup

# running in daemon mode (background)
docker-compose up -d

# zsh alias
dcupd
```

Check status

```nix
docker-compose ps

# zsh alias
dcps
```

Stop & Start

```nix
docker-compose stop

dcstop

docker-compose start

dcstart
```

Down the container

Destroy the container

```nix
docker-compose down

dcdn
```

Restart the container

```nix
docker-compose restart

dcrestart
```

Execute command inside a container

```nix
docker-compose exec

dce

e.g. dce testa-web bash
```

Show logs of container

```nix
docker-compose logs

dcl
```

Show logs and follow output

```nix
docker-compose logs -f

dclf

e.g. dclf testa-web
```

to clear out space
```
docker volume prune
```
```
docker image prune
```
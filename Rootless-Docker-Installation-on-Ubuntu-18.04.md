Rootless docker is an experimental feature that provided in the latest docker development version. It will be released in docker 19.03. Rootless docker is able to run in the user space without root access. However, some features may be missing.

We're implementing the ROSE demo using this rootless docker for better security.

## Prerequisite

Ubuntu 18.04, uidmap.

## Installation

```bash
cd ~
sudo apt install uidmap
curl -sSL https://get.docker.com/rootless | sh
```

## Start docker daemon

#### Run in the front

```bash
~/bin/dockerd-rootless.sh --experimental
```

#### Run in the background

```bash
~/bin/dockerd-rootless.sh --experimental &
```

## Configuration

```bash
# it's optional. Please use it only if you don't want to input the long argument.
set alias docker="docker -H unix://$XDG_RUNTIME_DIR/docker.sock"
```

## Run

```bash
# if the alias has been set up.
docker run hello-world
```

## References

https://medium.com/@tonistiigi/experimenting-with-rootless-docker-416c9ad8c0d6
https://github.com/moby/moby/blob/master/docs/rootless.md
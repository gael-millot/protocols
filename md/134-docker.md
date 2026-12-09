---
title: Docker
protocol: 134
revision: 0
date: 2026-11-25
category: "Clusters, containers and workflows"
public: true
source: "Protocol 134-rev0 DOCKER.docx"
---

# Documentations

`C:\Users\gael\Documents\Formation\20210621 reproductibility`

<https://docs.docker.com/learn/>

# Video

C:\\Users\\gael\\Documents\\Formation\\20210621 reproductibility\\

Formation Reproductibilité - Docker - Singu - Groupe TP 3.mp4

# Acronyms and definition

|  |  |
|----|----|
| Dockerfile | file of script that will be used to build a docker image |
| Image | Docker images are the basis of containers. An image typically contains a union of layered filesystems stacked on top of each other. An image does not have state and it never changes |
| Container | A container is a runtime instance of a docker image. It contains: |

> A Docker image
>
> An execution environment
>
> A standard set of instructions
>
> ![](img/134-docker/image1.png){width="55%"}

# Basic description

Written in Go language:

[https://en.wikipedia.org/wiki/Docker\_(software)](https://en.wikipedia.org/wiki/Docker_%28software%29)

[https://en.wikipedia.org/wiki/Go\_(programming_language)](https://en.wikipedia.org/wiki/Go_%28programming_language%29)

# Main commands

<https://docs.docker.com/reference/cli/docker/> (and the Dockerfile instructions: <https://docs.docker.com/reference/dockerfile/>)

All the commands start with `docker`.

All commands require `sudo`, unless the user is in the docker group (see section [Overview](#overview)).

|  |  |
|----|----|
| `build` | create an image from a dockerfile |
| `pull` | retrieve images from public repositories (such as [DockerHub](https://hub.docker.com/)). Example `sudo docker pull gmillot/bash-extended_v1.0:gitlab_v1.0` |
| `images` | list the local images (all those built or pulled, wherever they were built). They are also listed in the docker desktop here: |

![](img/134-docker/image2.png){width="65%"}

|  |  |
|----|----|
| `run` | use the specified image to create a container and execute the code in the container. All the path are those of the container |
| `exec` | run a command in a container that is running, e.g., `sudo docker exec -it <CONTAINER_ID> bash` (`run` creates a new container from an image) |
| `login` | login to DockerHub |
| `push` | push the local image into DockerHub. Example `sudo docker push <YOUR_DOCKERHUB_USERNAME>/fastp:0.21.0` |
| `rmi <ID>` | remove image by ID |
| `rmi fastp:0.21.0` | remove image by their name and repository:tag |
| `container ls -a` | list all the containers (not only the ones running) |
| `rm -vf <ID>` | remove a container by ID |
| `run fastp:0.21.0 -v` | check the version |
| `ps -a` | display all the containers, even those finished. useful to clean a bit because each time the same image is run, a new container is created |

# Installation

## Warning

1.  Docker compromises a lot the security of machines. Indeed:

1\) any execution requires admin rights.

2\) An executed docker image can do anything, and because of the admin rights, lots of damages can happen.

Of note, the docker group, that allows to run docker without `sudo` (section [Overview](#overview)), gives the same root-level rights. Docker can also run without root rights (rootless mode, <https://docs.docker.com/engine/security/rootless/>).

It is thus better to use singularity, now apptainer ([protocol 135](135-apptainer.md)), that does not have this problem. On the Pasteur cluster, only singularity/apptainer is available.

<https://docs.docker.com/get-docker/>

## On Linux

No need to do this for WSL2. See installation for windows in section [On windows](#on-windows). This will then work for WSL2. Do not install both: the Docker documentation asks to uninstall any Docker Engine installed inside a WSL distribution before installing Docker Desktop, to avoid conflicts.

For Ubuntu (commands of this documentation, checked in November 2026 but not tested here; Ubuntu 22.04, 24.04, 26.04 and 26.10 are supported):

<https://docs.docker.com/engine/install/ubuntu/>

Uninstall old versions (unofficial packages that conflict with the official ones; apt may report that none of them is installed)

```
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

Update the apt package index and install the packages needed to download the Docker key:

```
sudo apt update
sudo apt install ca-certificates curl
```

Add Docker’s official GPG key:

```
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Use the following command to set up the stable repository (the `$(...)` write the codename and the architecture of the system, e.g., `resolute` and `amd64` on Ubuntu 26.04):

```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
```

Do not use nightly or test repositories.

Install Docker Engine

```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Of note, `sudo apt install docker.io` installs instead the Docker package of Ubuntu (universe repository, version 29.1.3 on Ubuntu 26.04), without the Docker repository above: use one or the other, not both.

Check that Docker is correctly installed

```
docker --version
```

Check that the daemon process is running

```
ps aux | grep docker
sudo service docker status
sudo docker run hello-world # downloads a test image and runs it in a container, that prints a message and exits
```

To run docker without `sudo`, see section [Overview](#overview).

## On windows

General infos regarding install are here:

<https://docs.docker.com/desktop/features/wsl/>

Procedure:

Download Docker Desktop Stable 2.3.0.2 or a later release.

<https://docs.docker.com/desktop/setup/install/windows-install/>

Install the downloaded file.

![](img/134-docker/image3.png){width="70%"}

For information, all the versions of docker for windows:

<https://docs.docker.com/desktop/release-notes/>

Start Docker Desktop from the Windows Start menu (run as admin). Of note, admin rights are not required anymore: Docker Desktop installed per user (the default) is installed, updated and run without admin rights (<https://docs.docker.com/desktop/setup/install/windows-permission-requirements/>).

From the Docker menu, select Settings / General.

Select the Use WSL 2 based engine check box (selected by default, and then possibly not displayed, when WSL 2 is available).

Then, in Settings / Resources / WSL integration, turn on the WSL distributions that must have the docker commands (by default, only the default WSL distribution).

Then Open WSL ([protocol 140](140-wsl2-linux-on-windows.md))

Check that the WSL mode is V2:

```
wsl.exe -l -v
```

In case, to set v2 as the default version for future installations, run:

```
wsl.exe --set-default-version 2
```

Then close and reopen Docker Desktop from the Windows Start menu (run as admin).

Then check:

![](img/134-docker/image4.png)

![](img/134-docker/image5.png)

To check that the install was ok, open WSL and:

```
sudo docker run hello-world
```

![](img/134-docker/image6.png)

Warning:

WSL ([protocol 140](140-wsl2-linux-on-windows.md)) requires the simultaneous running of Docker Desktop in order to have access to docker commands in WSL. Otherwise this kind of error message appears:

![](img/134-docker/image7.png)

More exactly, when running Docker Desktop in admin mode, different files are running, including this background process (daemon):

![](img/134-docker/image8.png)

That stays open, even if the Docker Desktop interface app is closed.

![](img/134-docker/image9.png){width="65%"}

Of note, when Docker desktop is not started in admin mode, the interface does not open but the background files including the daemon runs.

# Local container handling

## Dockerfile

A Dockerfile is the recipe file for docker.

Must have this format (`FROM`, `RUN`, etc., see section [Structure of a dockerfile](#structure-of-a-dockerfile)):

```
# base image: Ubuntu
FROM ubuntu:16.04
RUN apt-get update --fix-missing \
# update apt-get
&& apt-get install -y git make g++ zlib1g-dev \
# install the dependencies git make g++ zlib1g-dev
&& cd /usr/local/ \
&& git clone https://github.com/OpenGene/fastp.git \
# clone fastp
&& cd fastp \
&& make \
&& make install \
&& cd /usr/local \
&& rm -rf fastp \
&& apt-get remove -y git make g++ zlib1g-dev \
# important to remove the dependencies after installation to save space in the image that will be built
&& apt-get autoremove -y \
&& apt-get clean \
&& rm -rf /var/lib/apt/lists/*
# run fastp when this image is run (exec mode writing)
ENTRYPOINT ["/usr/local/bin/fastp"]
```

To create a dockerfile, go into:

`C:\Users\gael\Documents\Git_projects\dockerfiles`

And create a new fastp file.

Then copy-paste the code above into that file.

And, from WSL2, copy the file into the linux environment

```
cp /mnt/c/Users/Gael/Documents/Git_projects/dockerfiles/fastp /home/gael/dockerfiles/
```

## Structure of a dockerfile

<https://docs.docker.com/reference/dockerfile/> (use the outline on the right of the page)

|  |  |
|----|----|
| `#` | comment character, only at the beginning of a line: a `#` after an instruction is not a comment (it is taken as an argument), and nothing, not even a comment, is allowed after the \\ that ends a line. Comment lines are allowed between the lines of a multi-line instruction. See the example section [Dockerfile](#dockerfile) |
| `FROM` | call another image. In general it is an OS. Warning: the name must be exactly what is written in the docker images interface, or `sudo docker image ls`. In addition, several `FROM` can be used in a single Dockerfile (multi-stage build, <https://docs.docker.com/build/building/multi-stage/>): each `FROM` starts a new stage, and the image is made by the last stage |
| `LABEL` | See <https://docs.docker.com/reference/dockerfile/#label>. Very important field as it can be inspected for certain fields using `docker image inspect <myimage>`. Several labels fields can be used. Use "\\" to cut a string by a carriage return. Use quotes for spaces: |

```
LABEL version="1.0"
LABEL image.description="This image \
    is good"
```

> Or in a single field:

```
LABEL version="1.0" \
      image.description="This image \
    is good"
```

|  |  |
|----|----|
| `MAINTAINER` | deprecated. Use `LABEL` |
| `COPY` | adds files from your Docker client’s current directory |
| `RUN` | execute the following POSIX shell commands, i.e., builds your application with `make`. Use `&&` and \\ when using ends of line: \\ to specify that the command is not finished and `&&` to say that it is a continuation of a command. Warning: the language is not bash, it is POSIX shell (`/bin/sh -c`), that, for instance, 1) does not support array but only single values, 2) does not like `((COUNT++))` but `COUNT=$((COUNT+1))`, 3) does not like long string (written after `Rscript -e` for instance). To use bash instead, add `SHELL ["/bin/bash", "-c"]` before the `RUN` |
| `CMD` | specifies what command to run within the container |
| `ENTRYPOINT` | before the entrypoint, all the code is only for the image creation. With entrypoint, it is possible to thereafter directly create the container and run some commands inside the container. Two forms: (1) the exec form `ENTRYPOINT ["executable", "param1", "param2"]` and (2) the shell form `ENTRYPOINT command param1 param2`. The exec form is parsed as a JSON array, which means that you must use double-quotes (") around words not single-quotes ('). See <https://docs.docker.com/reference/dockerfile/#entrypoint>. Beware of the difference between the login shell and the classical (non-login) shell, since the login shell sources `/etc/profile` then `~/.bash_profile`, `~/.bash_login` or `~/.profile`, while the classical interactive shell sources `~/.bashrc`, when the container is activated. Examples: `ENTRYPOINT ["/bin/bash", "-l"]` for the former and `ENTRYPOINT ["/bin/bash"]` for the latter (`/usr/bin/bash` does not exist in old images such as ubuntu:16.04). |

## Dockerfile versioning

Use a git repo to version all Dockerfiles (see protocol 88).

## Image building

Images are built using a recipe called Dockerfile (section [Structure of a dockerfile](#structure-of-a-dockerfile)).

### Classical errors and solutions

1\) Always add the dockerhub account name in the tag (`-t` option of `build`) if the image has to be pushed.

2\) Use `--no-cache` to completely rebuild the image. Otherwise, the cache is used to save time.

3\) The language of the dockerfile is not bash, but POSIX shell, that, for instance, 1) does not support array but only single values, 2) does not like `((COUNT++))` but `COUNT=$((COUNT+1))`, 3) does not like long string (written after `Rscript -e` for instance).

4\) Writing all the prints in a log is possible but limited to 1 MiB per step (2 MiB in recent versions of BuildKit, the builder of docker), triggering the error message:

```
[output clipped, log limit 1MiB reached]
```

To overcome this, use:

```
docker buildx create --use --name larger_log --driver-opt env.BUILDKIT_STEP_LOG_MAX_SIZE=1000000000
docker buildx build --load <normal build instructions> # --load: puts the image into docker images, which is not done by default with such a builder (docker-container driver)
```

Even if the message still appears, it should be ok (the log is also limited to 200 KiB per second on average: add `--driver-opt env.BUILDKIT_STEP_LOG_MAX_SPEED=-1` to `docker buildx create` to remove this limit).

Of note, the larger_log file is created here:

\\\\wsl\$\\Ubuntu-20.04\\home\\gael\\.docker\\buildx\\instances

Another way to get a building log is to use:

```
sudo docker build <...> 2>&1 | tee -a building.log
```

### From a remote repository

[From docker]{.underline}

<https://docs.docker.com/build/concepts/context/#git-repositories>

Git URLs accept context configuration in their fragment section (`#ref:dir`), separated by a colon (:). The first part represents the reference that Git will check out, and can be either a branch, a tag, or a commit (full 40-character hash). The second part represents a subdirectory inside the repository that will be used as a build context (where the Dockerfile is). `#ref` alone uses the root of the repository, `#:dir` the default branch. Example (tag v5.1.0, subdirectory ubuntu/v16.04/coreutils/v8.30):

```
sudo docker build https://gitlab.pasteur.fr/gmillot/dockerfiles.git#v5.1.0:ubuntu/v16.04/coreutils/v8.30
```

Example with a public repository (branch master, subdirectory amd64, that contains the Dockerfile and the hello file it copies):

```
sudo docker build -t hello_git https://github.com/docker-library/hello-world.git#master:amd64
sudo docker run --rm hello_git # prints "Hello from Docker!"
```

The documentation now recommends the URL query syntax, with `docker buildx build`: `sudo docker buildx build -t hello_git 'https://github.com/docker-library/hello-world.git?branch=master&subdir=amd64'` (also `?tag=` and `?ref=`). A private repository needs credentials, e.g., an SSH address (`git@...`) with `--ssh default` (see the documentation).

[From gitlab]{.underline}

<https://docs.gitlab.com/ci/docker/using_docker_build/>

### Local building

First, clone or pull the remote repository:

Pull:

```
cd /home/gael/dockerfiles
git pull
```

Clone:

```
cd /home/gael/dockerfiles
git clone git@gitlab.pasteur.fr:gmillot/dockerfiles.git /home/gael/dockerfiles/
```

Then, build from the cloned or pulled dockerfile. The usage is:

```
sudo docker build <PATH> --no-cache -f <FILE_NAME> -t <IMAGE_NAME>:<VERSION_NAME>

# --no-cache	completely rebuild the image. Otherwise, the cache is used to save time
# -f, --file	Name of the Dockerfile input (Default is <PATH>/Dockerfile)
# -t	Name and optionally a tag in the 'name:tag' format of the image that will be built. Name is the repo name with at least 2 letters, tag is a tag of the repo (version usually)
```

Example using full writing:

```
sudo docker build /home/gael/dockerfiles/ubuntu/v16.04/bash-extended/v1.0/ --no-cache -f /home/gael/dockerfiles/ubuntu/v16.04/bash-extended/v1.0/Dockerfile -t bash-extended_v1.0:gitlab_v1.0
```

Here the name of the image is "bash-extended_v1.0".

Example with no -f required because the name of the file is "Dockerfile" in \<PATH\>

```
sudo docker build --no-cache -t gmillot/bash-extended_v88.0:gitlab_v1.0 --progress=plain .
```

Here the name of the image is "gmillot/bash-extended_v88.0". This is just to distinguish between my own images and the images pulled from docker hub (other than from my account), which do not have "gmillot/".

The dot at the end can be used when the prompt is where the dockerfile is, for instance:

```
/home/gael/dockerfiles/ubuntu/v16.04/bash-extended/v1.0/
```

Such window indicates that everything was fine:

![](img/134-docker/image10.png)

To confirm that the images are well created:

![](img/134-docker/image11.png)

1)  Warning : it seems that it is not possible to get the file of the built image. The reason is that a docker image is not a single file but a combination of layers. However, `sudo docker save -o <FILE_NAME>.tar <IMAGE_NAME>:<VERSION_NAME>` exports an image (with all its layers) into a single tar file, that `sudo docker load -i <FILE_NAME>.tar` loads back.

## Image managing

### Overview

First:

`id` display all the groups I am in (from the g field of `chmod`, see [protocol 44](044-bash.md)).

Check that I am in the docker group. Allows to execute docker commands without being root (without `sudo`):

![](img/134-docker/image12.png)

Otherwise use usermod to add the user to the docker group (group created by the Docker Engine install on Ubuntu, otherwise `sudo groupadd docker`), then log out and log back in (WSL: close the terminal and open a new one; if `id` still does not show docker, restart WSL with `wsl.exe --shutdown` from Windows), or use `newgrp docker`, that gives the group in the current terminal only:

```
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world # works without sudo
```

Warning: the docker group grants root-level privileges to the user (<https://docs.docker.com/engine/install/linux-postinstall/>). With Docker Desktop on Windows, the Windows group `docker-users` is not required for the WSL 2 engine (only for Hyper-V and Windows containers, see <https://docs.docker.com/desktop/setup/install/windows-install/>).

All the commands start with `docker`.

All the commands require `sudo` if the user is not in the docker group (the password is asked only the first time the `docker` command is used per session).

|  |  |
|----|----|
| `pull` | retrieve images from public repositories (such as [DockerHub](https://hub.docker.com/)). Example `sudo docker pull gmillot/bash-extended_v1.0:gitlab_v1.0` |
| `images` | list the local images (all those built or pulled, wherever they were built). They are also listed in the docker desktop here: |

![](img/134-docker/image13.png){width="70%"}

|  |  |
|----|----|
| `run` | use the specified image to create a container and execute the code in the container. All the path are those of the container |
| `exec` | run a command in a container that is running, e.g., `sudo docker exec -it <CONTAINER_ID> bash` (`run` creates a new container from an image) |
| `push` | push the local image into DockerHub. Example `sudo docker push gmillot/fastp:0.21.0`. Use first `docker login`. An alternative is the docker interface (see section [Image pushing](#image-pushing)) |
| `rmi <ID>` | remove image by ID. Use `-f` to force deletion. Use `sudo docker rmi $(sudo docker image ls -q)` to remove all local images |
| `rmi fastp:0.21.0` | remove image by their repository name:tag, sometimes uses: `rmi gmillot/fastp:0.21.0` |
| `tag OldName:tag NewName:tag` | rename a local image (in fact, adds a second name to the same image: remove the old one with `rmi OldName:tag`) |

### Image pulling

Images are pulled from Dockerhub.

Usage:

```
sudo docker pull <IMAGE_NAME>:<VERSION_NAME>
```

Example:

```
sudo docker pull gmillot/bash-extended_v1.0:gitlab_v1.0
```

### Image pushing

The best is to use command lines.

First, check that you are logged. Then push the image:

```
sudo docker login -u gmillot
sudo docker push gmillot/r_v4.1.2_ig_clustering_v1.2:gitlab_v9.8
```

An alternative is to use the interface:

![](img/134-docker/image14.png){width="61%"}

But sometimes, it awkwardly does not work, with the following message:

denied: requested access to the resource is denied

In that case, use command lines as above.

See then section [Image handling in the remote repository](#image-handling-in-the-remote-repository) to complete information on the distant repo.

### Image running

See section [Image running](#image-running-1).

## container managing

### Commands

All the commands start with `docker`.

All the commands require `sudo` if the user is not in the docker group (the password is asked only the first time the `docker` command is used per session).

|  |  |
|----|----|
| `container ls -a` | list all the containers (not only the ones running) |
| `container stop <ID>` | stop a container (image not used anymore) |
| `rm -vf <ID>` | remove a container by ID |
| `run fastp:0.21.0 -v` | check the version |
| `ps -a` | display all the containers, even those finished. useful to clean a bit because each time an image is run, a new container is created |

Other commands:

<https://docs.docker.com/reference/cli/docker/container/>

### Erase all containers

function to add in the .bashrc to remove all the containers that have finished to run (status exited):

```
function docker_rm_all {
    docker rm $(docker ps --all -q -f status=exited)
}
```

Then

```
sudo docker container ls -a # to see all the containers
docker_rm_all # to remove all of them
```

Or `sudo docker container prune`, that removes all the stopped containers (after confirmation).

### Modification in a container, then saved in a new image

Open a container (section [Overview](#overview)) and perform any install.

Then exit the container and:

```
sudo docker container ls -a # to see all the containers
sudo docker commit <CONTAINER_ID> <NEW_IMAGE_NAME>
```

### Go inside a running container

I never had a container with the running status (`Up` in the STATUS column) when using `sudo docker ps -a`.

But if it is the case, then `sudo docker exec -it <CONTAINER_ID> bash` opens a bash session inside it.

For a stopped (exited) container, `docker start` restarts it with the command it was created with (e.g., bash if created with `docker run -it ... bash`), and `-a -i` attach the terminal to it:

```
docker start -a -i `docker ps -q -l`

# docker start start a container (requires name or ID)
# -a attach to container
# -i interactive mode
# docker ps List containers
# -q list only container IDs
# -l list only last created container
```

Or see <https://stackoverflow.com/questions/21928691/how-to-continue-a-docker-container-which-has-exited>

### Go inside an exited container

If the container was not created with a shell (e.g., it ran a script that failed), `docker start` above reruns the same command. Then, commit the exited container into a new image and run the new image with bash:

```
sudo docker ps -a
sudo docker commit 0dfd54557799 debug/ubuntu
# open a new container from the "broken" image
docker run -it --entrypoint bash debug/ubuntu
```

# Image running

Running an image creates a container and potentially run commands inside it. In such case the container remains closed. Depending on the options, it is also possible to open the container and be in the container environment with the system and soft inside of the corresponding image. Once opened, we can work inside it.

Warning: opening an image to use a python session, for instance, can create problems of path, i.e., packages will not be found even if they are in the image because the container looks into the local packages, not into the container. To overcome this, open the image with `--entrypoint bash` and then open a python session.

## Options

|  |  |
|----|----|
| `-v` | Bind mount a host directory into the container, e.g., `-v $PWD:$PWD` links your current directory to a directory with the same absolute path in the container. First path is from the host (local machine), second is the path inside the docker. If the second one does not exist, it is created directly. If the first one does not exist, it is created (empty) on the host. Example: -v /mnt/c/Users/:/tmp means that the tree starting at Users in the local system is mounted into /tmp in the container. Then, to call this folder C:\\\\Users\\\\gael\\\\Documents in the container, we have to write /tmp/gael/Documents |
| `--mount` | same bind mount as `-v`, with a more explicit syntax (preferred by the Docker documentation, <https://docs.docker.com/engine/storage/bind-mounts/>), but error if the host path does not exist (instead of creating it). Example: `--mount "type=bind,src=/mnt/c/Users/Gael/,dst=/caca/"` |
| `--entrypoint` | overwrite the entrypoint inside the image. Useful when the default entrypoint is R but we want to be in the ubuntu environment (hence --entrypoint bash) |
| `-i` | interactive: keeps the standard input (STDIN) of the container open. Needed to pipe commands into the container (section [Example when running a script](#example-when-running-a-script)) and, with `-t`, to stay in the container environment through a TTY (teletypewriter, see <https://stackoverflow.com/questions/43099116/error-the-input-device-is-not-a-tty>) system. Warning: to work interactively, we can do nothing without -t |
| `-t` | allocates a pseudo-TTY, i.e., to be able to write inside the container env. Mandatory with -i to work interactively, but not to use when piping into docker run (see section [Coreutils](#coreutils)) |
| `-w` | `--workdir`. Equivalent to a cd made once the container is opened. If the path does not exist in the container, it is created |
| `--rm` | remove the container after running. Otherwise, it stays (exited, see `docker ps -a`), whatever the use of -ti or not |

see also <https://pandorafms.com/blog/docker-run/>

## Example

```
docker run -v <PATH>:<PATH> --entrypoint bash -i -t <IMAGE_NAME>:<VERSION_NAME>
```

Here `--entrypoint bash -it` just opens the container.

## Example when running a script

No container in use:

![](img/134-docker/image15.png){width="63%"}

```
echo 'echo "HELLO"' | sudo docker run -i gmillot/bash-extended_v1.0:gitlab_v1.0
# never forget -i with the pipe
```

Warning: container still in use after that:

![](img/134-docker/image16.png){width="61%"}

Use `--rm` to prevent that.

## Example when working interactively inside a container

No container in use:

![](img/134-docker/image15.png){width="63%"}

```
sudo docker run -it gmillot/bash-extended_v1.0:gitlab_v1.0
```

Warning: -t is mandatory when using -i, otherwise bug.

The prompt has changed:

![](img/134-docker/image17.png){width="81%"}

Use `exit` to quit the container

Warning: container still in use after that:

![](img/134-docker/image16.png){width="61%"}

Use `--rm` to prevent that.

## Mounting a drive in a container using -v

Example:

```
sudo docker run -v $PWD:$PWD -ti gmillot/bash-extended_v1.0:gitlab_v1.0
```

\$PWD is the pwd displayed in the console before running the image. Here it means: 1) before the colon, mount that path inside the container and 2) after the colon, create inside the image a path (by creating all the intermediate directories) from the root that is \$PWD. Thus, if PWD = `/mnt/c/Users/Gael/Documents/Git_projects/project_a/`, it means that this path is mounted into the container at this destination inside the container: `/mnt/c/Users/Gael/Documents/Git_projects/project_a`. This facilitate the use of script inside the container because it looks like the local folder

Example:

```
sudo docker run -v /mnt/c/Users/Gael/Documents/Git_projects/project_a/:/caca -ti --entrypoint bash 1e828c256ff0
```

Here `/mnt/c/Users/Gael/Documents/Git_projects/project_a` from the local machine is mounted into the `/caca` path inside the container.

Warning: mounting a drive using -v does not work when this drive is a distant drive using WSL. Example:

```
FOLDER="\\\helix.pasteur.fr\projects\BioIT\gmillot"
sudo mkdir /mnt/share
sudo mount -t drvfs "$FOLDER" /mnt/share
sudo docker run -v /mnt/share/:/caca -ti --entrypoint bash gmillot/r_v4.1.2_extended_v2.1:gitlab_v8.8
```

Nothing is present in /caca.

See <https://github.com/docker/for-win/issues/2151>

## The -w option

Set directly the working directory in the container.

```
sudo docker run -w $PWD -ti --entrypoint bash 1e828c256ff0
```

![](img/134-docker/image18.png)

Without `-v`, the folder is created empty in the container (as above): add `-v $PWD:$PWD` to see the files.

# Docker files repositories

## Trustable repo

<https://github.com/evolbioinfo/dockerfiles>

## Create a repo

This is optional, since the remote repo can be created when pushing from a local repo.

<https://hub.docker.com/repositories>

Click on "create"

![](img/134-docker/image19.png){width="87%"}

Then fill the name (warning: at least 2 letters) and click "create"

![](img/134-docker/image20.png){width="79%"}

## Cluster

Not possible to do:

```
sudo docker pull <NAME>
```

On the cluster. Only singularity pull is allowed (now `apptainer pull`, see [protocol 135](135-apptainer.md)).

# Docker image repositories

## Docker Hub

<https://hub.docker.com>

Trustable repo:

<https://hub.docker.com/u/genomicpariscentre>

<https://hub.docker.com/u/evolbioinfo>

## Bioconda repo for Python packages

Each package in bioconda (see [protocol 136](136-nextflow-dsl1.md)), Python package or not, is automatically associated/embedded to a docker container (BioContainer, uploaded to Quay.io) that contains all the dependencies in order to correctly run this package, e.g., `sudo docker pull quay.io/biocontainers/samtools:1.15.1--h1170115_0`. Each new version of the package in bioconda gets its own container. Of note, these are bioconda (conda) packages, not Pypi (<https://pypi.org/>) packages.

The repo of all these automatic container is:

<https://biocontainers.pro>

# Image handling in the remote repository

## Add the gitlab commit

From my dockerhub website

<https://hub.docker.com>

Login (if not automatic)

Click on the repo that need the gitlab connection

Click on "Manage repository"

![](img/134-docker/image21.png)

Click on "Description" (100 characters max) and update

![](img/134-docker/image22.png){width="77%"}

Or click on "Readme" and update

![](img/134-docker/image23.png){width="58%"}

## Deletion of an image

Using dockerhub website:

![](img/134-docker/image24.png){width="81%"}

To obtain the setting tab, click on an image or use this url kind (name/settings):

<https://hub.docker.com/repository/docker/gmillot/r_base/settings>

## Deletion of a tag

Using dockerhub website:

![](img/134-docker/image25.png){width="76%"}

# Docker on the cluster

Because of what is said in section [Acronyms and definition](#acronyms-and-definition), the easiest is to go through dockerhub.

Push local images on dockerhub

Then pull images from dockerhub when on the cluster, using singularity.

Warning:

1\) sudo docker pull cannot be performed from any location on the cluster (security issue).

2\) singularity pull can only be done from the head of the cluster, not from the nodes. But then, we can use the pulled images on nodes.

# Docker configuration

## Settings

The configuration daemon.json file is here:

`C:\Users\Gael\.docker`

Use these advices to modify the settings:

<https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-docker/configure-docker-daemon#configure-docker-with-a-configuration-file>

## Image storage

<https://stackoverflow.com/questions/62441307/how-can-i-change-the-location-of-docker-images-when-using-docker-desktop-on-wsl2>

## No more space on disk (huge .docker file)

Open the Docker Desktop client, click the settings icon in the top bar, click Clean/Purge, select all the possibilities (WSL, container, etc.) and purge.

![](img/134-docker/image26.png){width="84%"}

# Examples

## Coreutils

Dockerfile in

`C:\Users\Gael\Documents\Git_projects\dockerfiles\ubuntu\v16.04\coreutils\v8.30`

```
# coreutils - GNU core utilities
# https://www.gnu.org/software/coreutils/
# v8.30

# base image: ubuntu:16.04
FROM ubuntu:16.04
# Warning: the name must be exactly what is written in the docker images interface, or sudo docker image ls. But here, since the image is not present locally, docker will search it on docker hub. Thus, gmillot/ubuntu:16.04 is not correct

# File Author / Maintainer
MAINTAINER Gael Millot <gael.millot@pasteur.fr>

RUN apt-get update --fix-missing \
# update apt-get
&& apt-get upgrade -y \
# end update apt-get
# install the required dependencies
&& apt-get install -y wget tar xz-utils make gcc dpkg libblkid1 libreadline6 \
# end install the required dependencies
# coreutils install
&& cd /usr/local/ \
&& wget http://ftp.gnu.org/gnu/coreutils/coreutils-8.30.tar.xz \
&& tar -xf coreutils-8.30.tar.xz \
&& cd coreutils-8.30 \
&& chmod u=rwx configure \
&& export FORCE_UNSAFE_CONFIGURE=1 \
&& ./configure \
&& make \
&& make install \
&& cd /usr/local/ \
&& rm -rf coreutils-8.30 \
# end coreutils install
# && apt-get remove -y wget tar xz-utils make gcc \ # inactivated because generate errors of pkg dependency
# important to remove the dependencies after installation to save space in the image that will be built
&& apt-get autoremove -y \
&& apt-get clean \
&& rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["/bin/bash"]
```

Git push on the remote gitlab account, with the correct commit text to clearly identify the versions of each Dockerfile

Run the docker daemon

Open WSL2

Clone the gitlab repository (or pull if already cloned):

```
git clone git@gitlab.pasteur.fr:gmillot/dockerfiles.git /home/gael/dockerfiles/
```

Build the image

```
sudo docker build --no-cache /home/gael/dockerfiles/ubuntu/v16.04/coreutils/v8.30 -t gmillot/coreutils:8.30
# -f, --file	Name of the Dockerfile input (Default is 'PATH/Dockerfile'). Do not use -f if only Dockerfile file in the path indicated for sudo docker build, which is the case here
# -t	Name and optionally a tag in the 'name:tag' format of the image that will be built. Name is the repo name with at least 2 letters, tag is a tag of the repo (version usually)
```

Warning: at least 2 letters required for the repo name in -t (Docker Hub rule: 2 to 255 characters), i.e., -t gmillot/r:4.0.5 does not work

Verif

```
sudo docker images
```

![](img/134-docker/image27.png)

Check that the image is not already present in the dockerhub repo:

![](img/134-docker/image28.png){width="88%"}

Push on dockerhub

```
sudo docker login
sudo docker push gmillot/coreutils:8.30
```

Check that the image is now present in the distant dockerhub repo:

![](img/134-docker/image29.png){width="85%"}

Then see section [Add the gitlab commit](#add-the-gitlab-commit) to add the gitlab commit in the description or the readme window.

To use the remote image:

```
echo "echo 'Hello world'" | sudo docker run -i gmillot/coreutils:8.30
# never forget -i with the pipe
```

Warning: do not use -t when piping into docker run.

To work inside the remote image env:

```
sudo docker run --entrypoint bash -i -t gmillot/coreutils:8.30
# Here -t must be used to have the TTY, i.e., to be able to write inside the container env

echo 'Hello world'
exit
```

To remove the containers

```
docker_rm_all
```

## R

Dockerfile in

`C:\Users\Gael\Documents\Git_projects\dockerfiles\R\v4.0.5\base`

```
# R
# https://cran.r-project.org/
# v4.0.5

# base image: r-base:4.0.5, see https://hub.docker.com/_/r-base for details
FROM r-base:4.0.5
# Warning: the name must be exactly what is written in the docker images interface, or sudo docker image ls. But here, since the image is not present locally, docker will search it on docker hub. Thus, gmillot/r-base:4.0.5 is not correct. This comment must be on its own line: after FROM, it would be taken as arguments of FROM

# File Author / Maintainer
LABEL maintainer=gael.millot@pasteur.fr

RUN apt-get update \
&& apt-get install -y procps
# nextflow needs procps for usage stats, cpu and process memory. Normally, this package is present by default in ubuntu. But in the R base image, it seems that there is a problem

ENTRYPOINT ["/usr/bin/R"]
```

Then as in section [Coreutils](#coreutils) but using:

Clone the dockerfile:

```
git clone git@gitlab.pasteur.fr:gmillot/dockerfiles.git /home/gael/dockerfiles/
```

Build the image

```
sudo docker build --no-cache /home/gael/dockerfiles/R/v4.0.5/base/ -f /home/gael/dockerfiles/R/v4.0.5/base/Dockerfile -t gmillot/r_base:4.0.5
```

Warning: at least 2 letters required for the repo name in -t (Docker Hub rule: 2 to 255 characters), i.e., -t gmillot/r:4.0.5 does not work

By default, R and Rscript executions files are in:

```
/usr/bin/
```

## R extended

Dockerfile in

`C:\Users\gael\Documents\Git_projects\dockerfiles\R\v4.0.5\extended`

```
# to get all the packages:
## open a R session
## use
# ip = as.data.frame(installed.packages()[,c(1,3:4)])
# ip = ip[is.na(ip$Priority),1:2,drop=FALSE]
# ip


# R v4.0.5 with packages:
#   Package Version
#   SARTools    1.7.3
...
#   zlibbioc    1.36.0


# base image: r-base:4.0.5
FROM gmillot/r-base:4.0.5
# Warning: the name must be exactly what is written in the docker images interface, or sudo docker image ls. Here, the image is present locally, or distantly on the gmillot repo. Thus, gmillot/r-base:4.0.5 is correct

# File Author / Maintainer
LABEL maintainer=gael.millot@pasteur.fr

# cran.irsn.fr no longer exists (2026): the CRAN cloud mirror is used instead
ENV CRANREPO="'https://cloud.r-project.org/'"
# use the code above to get the list of the installed packages
ENV RLIB="'SARTools' 'abind' 'annotate' 'AnnotationDbi' 'askpass' 'assertthat' 'backports' 'base64enc' 'BH' 'Biobase' 'BiocGenerics' 'BiocManager' 'BiocParallel' 'BiocVersion' 'Biostrings' 'bit' 'bit64' 'bitops' 'blob' 'brew' 'brio' 'broom' 'cachem' 'Cairo' 'callr' 'car' 'carData' 'caTools' 'cellranger' 'CGHbase' 'CGHcall' 'cli' 'clipr' 'colorspace' 'commonmark' 'conquer' 'corrplot' 'covr' 'cpp11' 'crayon' 'credentials' 'crosstalk' 'curl' 'data.table' 'DBI' 'dbplyr' 'DelayedArray' 'desc' 'DESeq2' 'devtools' 'diffobj' 'digest' 'DNAcopy' 'dplyr' 'DT' 'dtplyr' 'edgeR' 'ellipsis' 'emmeans' 'estimability' 'evaluate' 'ExPosition' 'fansi' 'farver' 'fastmap' 'forcats' 'formatR' 'fs' 'futile.logger' 'futile.options' 'future' 'future.apply' 'gargle' 'genefilter' 'geneplotter' 'generics' 'GenomeInfoDb' 'GenomeInfoDbData' 'GenomicRanges' 'gert' 'GGally' 'ggdendro' 'ggplot2' 'ggrepel' 'gh' 'gitcreds' 'githubinstall' 'globals' 'glue' 'googledrive' 'googlesheets4' 'gplots' 'gridExtra' 'gtable' 'gtools' 'haven' 'HiCcompare' 'highr' 'hms' 'htmltools' 'htmlwidgets' 'httr' 'ids' 'impute' 'ini' 'InteractionSet' 'IRanges' 'isoband' 'jpeg' 'jsonlite' 'kableExtra' 'knitr' 'labeling' 'lambda.r' 'later' 'lazyeval' 'lemon' 'lifecycle' 'limma' 'listenv' 'lme4' 'lmerTest' 'locfit' 'lubridate' 'magrittr' 'maptools' 'markdown' 'marray' 'MatrixGenerics' 'MatrixModels' 'matrixStats' 'memoise' 'mime' 'minqa' 'mockery' 'modelr' 'munsell' 'mvtnorm' 'nloptr' 'numDeriv' 'openssl' 'openxlsx' 'parallelly' 'pbkrtest' 'pheatmap' 'pillar' 'pkgbuild' 'pkgconfig' 'pkgload' 'plogr' 'plyr' 'png' 'praise' 'prettyGraphs' 'prettyunits' 'processx' 'progress' 'promises' 'ps' 'pspearman' 'purrr' 'QDNAseq' 'quantreg' 'R.methodsS3' 'R.oo' 'R.utils' 'R6' 'rappdirs' 'rcmdcheck' 'RColorBrewer' 'Rcpp' 'RcppArmadillo' 'RcppEigen' 'RCurl' 'readr' 'readxl' 'rematch' 'rematch2' 'remotes' 'reprex' 'reshape' 'reshape2' 'reticulate' 'rex' 'rhdf5' 'rhdf5filters' 'Rhdf5lib' 'Rhtslib' 'rio' 'rlang' 'rmarkdown' 'roxygen2' 'rprojroot' 'Rsamtools' 'RSQLite' 'rstudioapi' 'rversions' 'rvest' 'S4Vectors' 'SARTools' 'scales' 'selectr' 'sessioninfo' 'snow' 'snowfall' 'sp' 'SparseM' 'statmod' 'stringi' 'stringr' 'SummarizedExperiment' 'SuppDists' 'svglite' 'sys' 'systemfonts' 'testthat' 'tibble' 'tidyr' 'tidyselect' 'tidyverse' 'tinytex' 'translations' 'usethis' 'utf8' 'uuid' 'vctrs' 'viridisLite' 'waldo' 'webshot' 'whisker' 'withr' 'xfun' 'XML' 'xml2' 'xopen' 'xtable' 'XVector' 'yaml' 'zip' 'zlibbioc'"

# nextflow needs procps for usage stats, cpu and process memory. Normally, this package is present by default in ubuntu. But in the R base image, it seems that there is a problem
RUN apt-get update && apt-get install -y procps                       \
  && for i in $RLIB ; do R -e "install.packages(pkgs = $i, lib = '/usr/local/lib/R/site-library', dependencies=TRUE, repo=$CRANREPO)" ; done \
  && apt-get autoremove -y                                            \
  && apt-get clean                                                    \
  && rm -rf /var/lib/apt/lists/*


ENTRYPOINT ["/usr/bin/R"]
```

Then as in section [Coreutils](#coreutils) but using:

Clone the dockerfile:

```
git clone git@gitlab.pasteur.fr:gmillot/dockerfiles.git /home/gael/dockerfiles/
```

Build the image

```
sudo docker build --no-cache /home/gael/dockerfiles/R/v4.0.5/extended/ -f /home/gael/dockerfiles/R/v4.0.5/extended/Dockerfile -t gmillot/r_extended:4.0.5
```

Warning: at least 2 letters required for the repo name in -t (Docker Hub rule: 2 to 255 characters), i.e., -t gmillot/r:4.0.5 does not work

By default, R and Rscript executions files are in:

```
/usr/bin/
```

# Migrate your existing images away from docker hub

Of note, in March 2023, Docker announced the deletion of the free organizations ("Free Team") of Docker Hub, then cancelled it on 2023-03-24 (<https://www.docker.com/blog/no-longer-sunsetting-the-free-team-plan/>).

The crane tool (<https://github.com/google/go-containerregistry/tree/main/cmd/crane>) by Google's open source office is able to mirror images in a much more efficient way than running docker pull, tag and push. The pull, tag and push approach also doesn't work with multi-arch images.

Here's an example command to list tags for an image:

```
crane ls ghcr.io/openfaas/gateway | tail -n 5
```

The crane cp command doesn't require a local docker daemon and copies directly from one registry to another:

```
crane cp docker.io/openfaas/gateway:0.26.3 ghcr.io/openfaas/gateway:0.26.3
```

On Twitter, a full-time employee on the CNCF's Harbor project also explained that it has a "mirroring" capability.

# Building the Docker image

Check the Dockerfile before building the Docker image. Edit the Dockerfile to customize the resulting Docker image.

```bash
docker build -t claude-code:2.1.333 .
```

# Running the Docker container

Run the Docker container with your workspace mounted into the container's home directory.

```bash
docker run -it --rm -v ~/workspace:/home/claude/workspace claude-code:2.1.333
```

The ```/voice``` command in Claude Code only works if your host sound card is added to the container and the container recognizes the sound card. See https://docs.docker.com/reference/cli/docker/container/run/#device.
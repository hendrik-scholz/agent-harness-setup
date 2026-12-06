# Building the Docker image

Check the Dockerfile before building the Docker image. Edit the Dockerfile to customize the resulting Docker image.

Run the following command to build the Docker image.

```bash
docker build -t vibe:3.2.1 .
```

# Running the Docker container

Run the Docker container with your workspace mounted into the container's home directory.

```bash
docker run -it --rm -v ~/workspace:/home/vibe/workspace vibe:3.2.1
```

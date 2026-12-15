# Building the Docker image

Check the Dockerfile before building the Docker image. Edit the Dockerfile to customize the resulting Docker image.

Since not every LLM works well with pi-subagents, check which package works with your LLMs. The following table contains the package and the LLMs that worked on my setup.

**Local LLMs with llama.cpp**

| Package      | LLMs                                         |
|--------------|----------------------------------------------|
| pi-subagents | unsloth/Qwen3.5-4B-GGUF                      |
|              | XHToken/Spark-X2.6-4B-GGUF                   |
| pi-sub-agent | mistralai/Ministral-3-8B-Reasoning-2512-GGUF |
|              | unsloth/Qwen3.5-4B-GGUF                      |
|              | XHToken/Spark-X2.6-4B-GGUF                   |

**Cloud LLMs**

| Package      | LLMs              |
|--------------|-------------------|
| pi-subagents | Claude Sonnet 5.5 |
|              | Ministral 3 (14B) |
|              | Mistral Large 4   |
| pi-sub-agent | Claude Sonnet 5.5 |
|              | Ministral 3 (14B) |
|              | Mistral Large 4   |

Run the following command to build the Docker image.

```bash
docker build -t pi:1.10.0 .
```

# Running the Docker container

Run the Docker container with the time zone set and your workspace mounted into the container's home directory.

```bash
docker run -it --rm -e TZ=America/Toronto -v ~/workspace:/home/pi/workspace pi:1.10.0
```

FROM debian:bookworm-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

RUN apt-get update && apt-get install -y --no-install-recommends \
    bash ca-certificates curl git libatomic1 && \
    rm -rf /var/lib/apt/lists/*

# additional tools
# none
    
RUN adduser vibe
RUN mkdir -p /home/vibe/.vibe

# additional files
ADD config.toml /home/vibe/.vibe

RUN chown -R vibe:vibe /home/vibe/.vibe
USER vibe

WORKDIR /home/vibe

# Uncomment the following lines to install Node.js. Node.js is a prerequisite for the BMad Method https://www.bmadcode.com/method.
#RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash && \
#    \. "$HOME/.nvm/nvm.sh" && \
#    nvm install 26

RUN uv tool install --python 3.14 mistral-vibe==3.2.1
ENV PATH="/home/vibe/.local/bin:/home/vibe/.local/share/uv/python/cpython-3.14-linux-x86_64-gnu/bin:$PATH"

CMD ["/bin/bash"]
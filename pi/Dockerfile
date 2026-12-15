FROM alpine:3.24.4

RUN apk add --no-cache curl fd nodejs npm ripgrep tzdata && \
    npm install -g --ignore-scripts @earendil-works/pi-coding-agent@1.10.0 && \
    npm cache clean --force

RUN adduser -h /home/pi -D pi
RUN addgroup pi pi
RUN mkdir -p /home/pi/.pi/agent

# additional tools
RUN apk add --no-cache git
# Uncomment the following line to install additional tools for the BMad Method https://www.bmadcode.com/method.
# RUN apk add --no-cache bash python3 uv

# additional files
ADD mcp.json /home/pi/.pi/agent

RUN chown -R pi:pi /home/pi/.pi
USER pi

# Pi packages
RUN pi install git:github.com/hendrik-scholz/pi-today
RUN pi install npm:pi-context-view
# Uncomment the following line to add llama.cpp integration.
# RUN pi install npm:pi-llama-cpp
# Uncomment one of the following lines to add subagent functionality.
# RUN pi install npm:pi-subagents
# RUN pi install npm:pi-sub-agent

# Uncomment the following lines to install additional tools for OpenSpec https://openspec.dev/.
# RUN curl -fsSL https://openspec.dev/cli/install.sh | sh
# ENV PATH="/home/pi/.local/bin:$PATH"

WORKDIR /home/pi

CMD ["/bin/sh"]
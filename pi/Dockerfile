FROM alpine:3.24.4

RUN apk add --no-cache fd nodejs npm ripgrep tzdata && \
    npm install -g --ignore-scripts @earendil-works/pi-coding-agent@1.8.0 && \
    npm cache clean --force

RUN adduser -h /home/pi -D pi
RUN addgroup pi pi
RUN mkdir -p /home/pi/.pi/agent

# additional tools
RUN apk add --no-cache git
# uncomment the following line to install additional tools for the BMad Method https://www.bmadcode.com/method
# RUN apk add --no-cache bash python3 uv

# additional files
ADD mcp.json /home/pi/.pi/agent

RUN chown -R pi:pi /home/pi/.pi
USER pi

# Pi packages
RUN pi install git:github.com/hendrik-scholz/pi-today
RUN pi install npm:pi-context-view
# uncomment the following line to add llama.cpp integration
# RUN pi install npm:pi-llama-cpp
# uncomment one of the following lines to add subagent functionality
# RUN pi install npm:pi-subagents
# RUN pi install npm:pi-sub-agent

WORKDIR /home/pi

CMD ["/bin/sh"]